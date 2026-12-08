# Proposal: Turn On the NATS MQTT Listener, and Fix NCP's State Semantics

**Status:** Proposal (draft)
**Date:** 2026-10-25
**Scope:** `gorai` (core), `gorai-kauflight`, `gorai-tasmota`, `gorai-shelly`, `gorai-docs`, `gorai/VISION.md`
**Not in scope:** filamesh / LoRa tier, GSP/2 wire format, the Synadia agent protocol

---

## 1. Summary

Gorai stays on NATS. This proposal makes the NATS bus reachable by the large set of devices
and tools that only speak MQTT. It does this by turning on the MQTT listener that is already
built into `nats-server`, and it uses that change to fix some weak spots in how NCP defines
state.

Six changes:

1. **Embedded MQTT listener.** `pkg/embeddednats` can serve MQTT 3.1.1 alongside NATS, configured from RDL.
2. **Authentication on the embedded server.** Today it has none, and opening an MQTT port on the LAN without auth is not acceptable.
3. **MQTT transports for the device adapters.** Tasmota, ESPHome and Shelly devices connect to the robot's bus directly. The adapters stop polling over HTTP and react to pushed state. HTTP stays available as a fallback.
4. **NCP state semantics.** `.state` gets one meaning, which is the *last-known value*, stored by the broker. Capabilities also get a broker-driven *death notice*, and MQTT clients get a way to call tools.
5. **NCP becomes transport-agnostic.** The NCP spec is written as transport-neutral semantics with a NATS binding (the reference binding) and an MQTT binding.
6. **Sparkplug B, both directions.** A robot can appear as a standard Sparkplug edge node to industrial SCADA and historians. In a later phase, gorai can also ingest third-party Sparkplug equipment as NCP resources and guarded tools. NCP also borrows three Sparkplug ideas natively: session epochs, sequence numbers with gap detection, and uplink presence with historical marking.

Nothing existing breaks. Every change is either opt-in or adds to what is there.

---

## 2. Motivation (short version)

- The device families gorai already supports (Tasmota, ESPHome, Shelly Gen2+/Gen4) all
  ship MQTT clients. Gorai talks to them over HTTP instead. `gorai-kauflight` polls every
  `poll_interval` (30s in its README), so a wall-switch change takes up to 30s to show up. Over MQTT,
  the device pushes the change immediately.
- Each new device family currently needs a full Go adapter for its HTTP API. With MQTT,
  most of the adapter becomes a mapping from topics to NCP.
- A robot that accepts MQTT can be seen by Home Assistant, Node-RED and SCADA/IIoT tools
  without `gorai-mcp` or a custom bridge.
- MQTT's retained messages and Last Will show two things NCP doesn't do well today: last-known
  state and immediate death detection (§6).

---

## 3. Verified constraints of the nats-server MQTT listener

Checked against `nats-server/v2@v2.14.4/server/mqtt.go` (the version the workspace resolves):

| Constraint | Source | Consequence for gorai |
|---|---|---|
| **MQTT 3.1.1 only** (`mqttProtoLevel = 0x4`) | `mqtt.go:60`, `:3763` | No MQTT 5 response topic, correlation data or user properties. Tool calls from MQTT clients need an in-payload convention (§6.3). |
| **`server_name` must be set** | `errMQTTServerNameMustBeSet` | `embeddednats` must set `Options.ServerName`. Today it does not. |
| **JetStream required** in standalone mode | `errMQTTStandaloneNeedsJetStream` | RDL validation: `nats.mqtt.enabled` together with `jetstream: false` is an error. |
| **QoS 0, 1, 2 supported**; sessions and retained messages are stored in JetStream (`$MQTT_sess`, `$MQTT_rmsgs`, `$MQTT_qos2in`) | `mqtt.go:122-141` | Uses the existing JetStream store dir. On SD-card robots, size and limit this storage (§4.4). |
| **Topic ↔ subject mapping:** `/`→`.`, `.`→`//`, `+`→`*`, `#`→`>`, space is an error | `mqtt.go:5876-5886` | `gorai.r1.relay.command` appears to MQTT clients as `gorai/r1/relay/command`. Component and instance names must not contain spaces. Avoid `.` in device topic prefixes. |
| MQTT-originated messages carry an `Nmqtt-Pub` header | `mqtt.go:475-485` | Adapters and audit can tell MQTT-sourced traffic apart. |
| Auth: `mqtt.username/password/token` *override* regular auth, and `mqtt.username` can't be combined with `users`/`nkeys` | `errMQTTUserMixWithUsersNKeys` | Use the regular `Users` list with per-user permissions, not the MQTT-specific single user (§5). |

**Retain is MQTT-only in both directions (verified).** `client.go:4387` runs the retain handler
only `if c.isMqtt()`, and retained messages are replayed only on an MQTT SUBSCRIBE. So:
- A publish from a **NATS** client is never stored as retained. Late **MQTT** subscribers don't
  get the last value of gorai-native capabilities (§6.1).
- A **NATS** subscriber never gets **MQTT** retained messages. A gorai adapter that starts after
  a device can't see that device's retained Last Will or state over a NATS subscription (§7.1).
- Live (non-retained) traffic flows fully both ways. Only the "last value" behavior is split.
- Don't read the `$MQTT_rmsgs` stream directly. Its layout is internal and has already been
  migrated once (`mqtt.go:3239`).

The server also has Sparkplug B–aware handling (`mqtt.go:4590+`). Note it for §8.

**To verify during Phase 1:**
- What subject permissions an MQTT user needs beyond its own topics (internal `$MQTT.>` delivery subjects for QoS 1/2). Settle this with an integration test that uses restricted permissions.

---

## 4. Change 1: MQTT listener in the core

### 4.1 `gorai/pkg/embeddednats/server.go`

Add to `Config`:

```go
// MQTTConfig enables the nats-server built-in MQTT 3.1.1 listener.
type MQTTConfig struct {
	Host string // default: same as NATS Host
	Port int    // default: 1883
	TLS  *TLSConfig
	// AckWait, MaxAckPending: pass through to natsserver.MQTTOpts; zero = server default.
	AckWait       time.Duration
	MaxAckPending uint16
}

type Config struct {
	// ...existing fields...
	ServerName string      // required when MQTT is set; default "gorai-<robot_id>"
	MQTT       *MQTTConfig // nil = MQTT disabled (today's behavior)
	Auth       *AuthConfig // see §5
}
```

In `New`:

```go
options.ServerName = config.ServerName
if config.MQTT != nil {
	if !config.JetStream {
		return nil, fmt.Errorf("mqtt listener requires JetStream")
	}
	if config.ServerName == "" {
		return nil, fmt.Errorf("mqtt listener requires a server name")
	}
	options.MQTT = natsserver.MQTTOpts{
		Host: firstNonEmpty(config.MQTT.Host, config.Host),
		Port: orDefault(config.MQTT.Port, 1883),
		// TLSConfig built from config.MQTT.TLS via natsserver.GenTLSConfig
	}
}
```

Also:
- Log the MQTT URL in `Start()` next to the NATS URL.
- Add an `MQTTURL()` accessor so tests and the CLI can print it.
- Fix `go.mod`. It lists `nats-server/v2 v2.12.6 // indirect`, but `embeddednats` imports it directly. Run `go mod tidy` and pin a version of at least 2.10 so QoS 2 is available. The workspace already resolves 2.14.4.

### 4.2 `gorai/pkg/config/config.go`: RDL

```go
type NATSConfig struct {
	// ...existing...
	ServerName string          `json:"server_name,omitempty"`
	MQTT       *MQTTListenConf `json:"mqtt,omitempty"`
	Auth       *NATSAuthConf   `json:"auth,omitempty"` // §5
}

type MQTTListenConf struct {
	Enabled bool       `json:"enabled"`
	Listen  string     `json:"listen,omitempty"` // "0.0.0.0:1883"
	TLS     *TLSConfig `json:"tls,omitempty"`
}
```

RDL example:

```json
"nats": {
  "listen": "0.0.0.0:4222",
  "mqtt": { "enabled": true, "listen": "0.0.0.0:1883" },
  "auth": { "users_file": "/etc/gorai/nats-users.json" }
}
```

Validation, added to the config validation pass:
- `mqtt.enabled` together with `jetstream: false` is an error.
- `mqtt.enabled` together with `external: true` is an error, because MQTT has to be enabled on the external server instead. Log the reason.
- `mqtt.enabled` on a non-loopback `listen` with no `auth` is an **error**. An `"insecure_no_auth": true` escape hatch is allowed for bench work and logs a loud warning.

Update `gorai-docs/docs/specifications/robot-definition-language.md` and `service-rdl-schema.json` to match.

### 4.3 `gorai/pkg/robot/robot.go`: `startEmbeddedNATS`

- Default `ServerName` is `"gorai-" + robotID`. It must be unique among servers joined by leaf nodes.
- Copy `cfg.NATS.MQTT` into `embeddednats.Config.MQTT`, parsing the listen address with the existing `parseHostPort`.
- Add `mqtt_url` to the robot-ready startup event metadata.

### 4.4 JetStream storage hygiene

MQTT sessions and retained messages persist in the existing store dir. Two steps:
- Set `JetStreamMaxStore` in `embeddednats.Config`. It is currently unbounded. Default to something like 256 MB, configurable from RDL.
- Document that `$MQTT_*` streams appear in `nats stream ls`. Make `gorai mesh` hide them by default.

### 4.5 Tests and CLI

- `pkg/embeddednats/server_test.go`: start the server with MQTT on an ephemeral port. Connect with `github.com/eclipse/paho.mqtt.golang` (a test-only dependency). Check that publishing `gorai/r1/x/data` arrives on NATS `gorai.r1.x.data`, and the other way. Check that a retained publish is delivered to a late subscriber. Check that the Last Will fires on an abrupt disconnect.
- A restricted-permission test (§5) that checks a device user can't publish outside its own topic tree.
- `gorai mesh status` (or the closest existing command) prints the MQTT listener URL.

**Phase 1 is done when** a stock Tasmota device, with only MQTT host, user and password configured, appears on `nats sub 'stat.>'` on the robot.

---

## 5. Change 2: Authentication on the embedded server

`gorai-docs/docs/architecture/gorai-nats-auth.md` specifies auth, but `embeddednats.New` passes
no auth options. Today, `listen: 0.0.0.0:4222` puts an unauthenticated bus on the LAN, so any
host can publish `…command`. Adding MQTT widens that exposure to every IoT device on the network.

### 5.1 What to add

- `embeddednats.AuthConfig` holds a list of users. Each has `{user, password_bcrypt | nkey, permissions{publish{allow,deny}, subscribe{allow,deny}}}`. They map to `natsserver.Options.Users` / `Nkeys`. MQTT clients authenticate with username and password against this same list. Don't use `MQTTOpts.Username`, which is single-user and conflicts with `users`.
- `users_file` in RDL keeps secrets out of `robot.json`.
- `gorai auth add-device <name> --profile tasmota|esphome|shelly` generates a password and writes a user entry with the right permission template.

### 5.2 Permission templates (subjects as NATS sees them)

| Principal | Publish allow | Subscribe allow |
|---|---|---|
| `tasmota:<topic>` | `stat.<topic>.>`, `tele.<topic>.>` | `cmnd.<topic>.>` |
| `esphome:<prefix>` | `<prefix>.>` minus `<prefix>.*.*.command` | `<prefix>.*.*.command` |
| `shelly:<id>` | `<id>.>`, `gorai-shelly.rpc` | `<id>.rpc` |
| `gorai` (robot services) | `>` | `>` |
| `observer` (HA, Node-RED, read-only) | none | `gorai.>` |
| `operator` (HA/Node-RED with control) | `gorai.*.*.call`, `gorai.*.*.*.call` | `gorai.>` |

**This is a safety rule, not only a security rule.** Only the gorai adapter principal can
publish `cmnd.>`, `<prefix>.*.*.command` or `<id>.rpc`. Otherwise an MQTT client could drive a
relay directly and skip the capability node's clamps and interlocks. That would break the
VISION rule that "safety lives at the capability." External MQTT clients act **only** through
NCP subjects (§6.3), so every command passes through the capability.

### 5.3 TLS caveat (be honest in the docs)

Stock Tasmota builds don't support MQTT TLS. ESPHome supports it only on ESP32. Shelly Gen2+
supports it. In practice the LAN MQTT link will often be plaintext with password auth. Say so in
the docs, and recommend an IoT VLAN. Offer 8883 with TLS for clients that can use it.

---

## 6. Change 3: NCP state semantics

### 6.0 The problem today: `.state` means three different things

| Code | What `.state` is |
|---|---|
| `gorai/pkg/ncp/server.go` (`publishState`) | Published after each successful command and once at expose time |
| `gorai-shelly/service/controller/controller.go:257` | **Request/reply only** (REQ-MSG-2). Never published. |
| `gorai-kauflight/service/controller/controller.go:265,371` | Published on poll and after commands |
| `gorai/VISION.md` NCP table | "Snapshot via request/reply on `…state`" |

An agent can't know whether to subscribe to `.state` or send a request to it. This needs one answer.

### 6.1 Decision: `.state` is the last-known value, kept by the broker

- **Every capability publishes** `.state` whenever its state changes, and once at startup.
  It is never request/reply only.
- **The core creates a JetStream stream `GORAI_STATE`**: subjects `gorai.*.*.state` and
  `gorai.*.*.*.state`, `MaxMsgsPerSubject: 1`, file storage, `AllowDirect: true`. This is the
  NATS equivalent of an MQTT retained message. A reader gets the last value with
  `js.GetLastMsgForSubject` / Direct Get, **even if the capability is down or busy**.
- **Fresh reads move to a new suffix** `.read`, which is request/reply. The capability samples
  the hardware now and replies. That keeps the current Shelly behavior under an honest name.
  A shim in Shelly answers `.state` requests for one release cycle, then it's removed.
- Every `.state` payload gets a `ts` (RFC 3339, capability clock) and `seq` (monotonic per
  capability), so readers can judge how stale it is.

**Changes:**
- `pkg/subjects`: add `Read = "read"`, `ComponentRead()`, and update the package doc.
- `pkg/ncp/server.go`: add `ts` and `seq` to published state. Subscribe `.read` to `cap.state`.
- New `pkg/ncp/state.go`: `EnsureStateStream(js)`, called from `robot.Start` when JetStream is
  on, and `LastState(js, subject) (map[string]any, time.Time, error)` for clients.
- `pkg/mesh/schema.go:446` already declares `QoSRetained`. Make `GORAI_STATE` the
  implementation of it, so the declared QoS matches what actually happens.
- `gorai-shelly`: publish `.state` on change and on a status interval, and add `.read`.
- `gorai-mcp`: MCP `resources/read` uses `LastState` first and falls back to `.read`. It returns
  `ts` so the model can see staleness.

**One last-value store.** `GORAI_STATE` is the source of truth for every reader. Its subjects
also cover the device-native state and presence subjects from §7.2 (`stat.*.>`, `tele.*.LWT`,
`*.status`, `*.online`, …). This works because an MQTT publish arrives as an ordinary NATS
message on the mapped subject, and the stream captures it whatever its origin. The server's
`$MQTT_rmsgs` is treated only as a cache for MQTT clients. If the two disagree, `GORAI_STATE`
is correct.

**MQTT side:** MQTT clients subscribing to `gorai/+/+/state` get live updates. They **do not**
get the last value when they subscribe late (§3), so a restarted Home Assistant shows
gorai-native capabilities as unknown until the next change. Device-native retained state is
unaffected. If an MQTT consumer needs last values, add an optional `mqtt-retain-mirror`. It
watches `GORAI_STATE` and republishes through a real in-process MQTT connection with RETAIN
set. Two problems come with it:
- **Loop.** The mirrored publish arrives back on the same NATS subject and is captured by
  `GORAI_STATE` again. The mirror must skip any message that carries the `Nmqtt-Pub` header,
  and must not republish a `seq` it has already mirrored.
- **Duplicates.** Native NATS subscribers to `.state` receive every update twice. Either
  consumers dedupe on `seq` (the NCP client helpers do this), or the mirror retains on a sibling
  topic `…/state/retained` instead. The sibling topic breaks subject uniformity but avoids
  the duplicates.

Build the mirror only for a real late-joining MQTT consumer (open decision #2).

### 6.2 Death notices driven by the broker, not by timeouts

Today, liveness is a 10s heartbeat into a 30s-TTL KV entry (`pkg/mesh/kv.go:33-36`), plus a
30s/3× heartbeat for agents. A crashed capability looks alive for up to 30–90s. MQTT's Last Will
reports death as soon as the connection drops. NATS can do the same:

- Turn on the **system account** in `embeddednats`. nats-server then publishes
  `$SYS.ACCOUNT.<acct>.DISCONNECT` advisories, which include the client name, as soon as a
  connection drops.
- Every gorai process sets `nats.Name("gorai:<robot>:<service-id>")` on its connection. Check
  what `pkg/nats/client.go` sets today and standardize it.
- New `pkg/mesh/reaper.go`, run by the robot that hosts the embedded server. It subscribes to
  disconnect advisories. When it sees a gorai client name, it immediately:
  1. deletes that service's `gorai-services` KV entry. Watchers already treat a delete as departure.
  2. publishes `gorai.<robot>.<component>.status` = `{"online":false,"reason":"disconnect","ts":…}`
     for each component the service registered, as listed in its `ServiceDescriptor`.
- On startup, each component publishes `.status` = `{"online":true,…}`, and `GORAI_STATE`'s
  subjects grow to include `…status`. "Is it alive" then becomes a last-value read, just like MQTT's
  retained `LWT` topic.
- **The reaper must check session epochs.** Without them, a fast crash-and-restart can be marked
  dead by the *old* connection's disconnect advisory. See §9.8(a) for the fix (epoch plus CID plus KV CAS).
- Keep the TTL and heartbeat as the backstop for partitions where no disconnect is seen, such as a
  leaf-node link that is still up while the remote host is wedged.

**For MQTT devices**, the adapter maps the device's own Last Will onto the same `.status` subject:
Tasmota `tele/<t>/LWT` (`Online`/`Offline`), ESPHome `<prefix>/status` (`online`/`offline`),
Shelly `<id>/online` (`true`/`false`). One status model then covers both native and MQTT
capabilities.

**There is still an asymmetry for MQTT readers.** A device's Last Will is published by the
server *for an MQTT client*, so it is retained. The reaper's `.status = offline` is a NATS
publish, so it is not (§3). NATS readers see both through `GORAI_STATE`. Late MQTT subscribers
see device presence but not gorai-native presence, unless the retain mirror (§6.1) also covers
`…status`.

**Clearing stale retained values.** A retained value left by a removed device can only be
cleared through MQTT, with an empty retained publish to that topic. Add `gorai mqtt
clear-retained <topic>`, which connects as an MQTT client to do it. `gorai auth remove-device`
calls it for that device's topics.

### 6.3 MQTT clients calling NCP tools

MQTT 3.1.1 has no reply-to field. Add an asynchronous variant of `.command`:

- New suffix `.call`. The payload is the existing `ncp.Request` plus two optional fields:

  ```go
  type Request struct {
      Method  string         `json:"method"`
      Args    map[string]any `json:"args,omitempty"`
      ID      string         `json:"id,omitempty"`       // caller correlation id
      ReplyTo string         `json:"reply_to,omitempty"` // subject/topic for the Response
  }
  ```

- `pkg/ncp/server.go` subscribes `.call` with the same handler. If `msg.Reply` is empty and
  `ReplyTo` is set, it publishes the `Response` (now carrying `ID`) to `ReplyTo`.
- `ReplyTo` must be under `gorai.<robot>.reply.>` (MQTT `gorai/<robot>/reply/...`). Anything else
  is rejected, so `.call` can't be used to inject messages into arbitrary subjects.
- Native NATS callers keep using `.command` request/reply. `.call` exists for MQTT, Node-RED and
  Home Assistant.

Node-RED example: publish `{"method":"set","args":{"on":true},"id":"7","reply_to":"gorai/r1/reply/nodered"}`
to `gorai/r1/relay/call`, subscribe to `gorai/r1/reply/nodered`, and match on `id`.

---

## 7. Change 4: MQTT transports in the device adapters

All three adapters already define a `Device` interface: `gorai-kauflight/internal/device/device.go:23`,
`gorai-shelly/internal/device/device.go:54`, `gorai-tasmota/internal/device/device.go:13`. Add an
MQTT implementation next to the HTTP one. A device's RDL entry chooses between them:

```json
{ "name": "desk", "transport": "mqtt", "mqtt_topic": "tasmota_A1B2C3" }
{ "name": "porch", "transport": "http", "address": "192.168.1.50" }   // unchanged default
```

The MQTT transport is a NATS subscriber and publisher on the robot's bus. It needs no MQTT client
library, because the devices speak MQTT to the listener and the adapter speaks NATS.

### 7.1 Shared helper: new `gorai/pkg/mqttdev`

- `TopicToSubject(string) (string, error)` and `SubjectToTopic(string) string`, mirroring the
  server's rules from §3 and tested against them.
- `Presence`: watches a device's Last Will subject and maps it to the NCP `.status` from §6.2.
  **The watch alone isn't enough.** The adapter subscribes over NATS, so it never gets the
  device's *retained* Last Will or state (§3). An adapter that starts after its devices would
  otherwise report presence as unknown until each device reconnects. At startup and on NATS
  reconnect, `Presence` therefore:
  1. reads the last presence and state for the device from `GORAI_STATE`, if present;
  2. **actively queries the device anyway**: Tasmota `cmnd.<t>.STATE`, ESPHome a no-op command
     whose state echo confirms it, Shelly RPC `Shelly.GetStatus`. A reply means `online` with
     fresh state. A timeout (default 3s) means `offline`.

  The active query decides. The stored value only fills the gap until the reply arrives.
- `Correlator`: per-device request serialization and timeout for protocols that have no
  correlation id (Tasmota). It also matches JSON-RPC `id` for protocols that have one (Shelly).

### 7.2 Per-family mapping

| Family | Command (adapter publishes) | State (device pushes) | Liveness | Correlation |
|---|---|---|---|---|
| **Tasmota** (`gorai-kauflight`, Sonoff in `gorai-tasmota`) | `cmnd.<t>.<Cmd>` (e.g. `cmnd.<t>.Dimmer` ← `80`) | `stat.<t>.RESULT`, `tele.<t>.STATE`, `tele.<t>.SENSOR` | `tele.<t>.LWT` | none: serialize per device, take the next `stat.<t>.RESULT` within timeout |
| **ESPHome** (Kauf bulbs in `gorai-tasmota`) | `<p>.light.<id>.command` (JSON) | `<p>.light.<id>.state` (JSON) | `<p>.status` | none: serialize, confirm by matching state |
| **Shelly Gen2+/Gen4** (`gorai-shelly`) | `<id>.rpc` ← `{"id":n,"src":"gorai-shelly","method":"Switch.Set","params":{"id":0,"on":true}}` | `<id>.events.rpc` (`NotifyStatus`), `<id>.status.switch:0` | `<id>.online` | JSON-RPC `id`; response on `gorai-shelly.rpc` |

Effects per repo:
- **`gorai-kauflight`**: with MQTT, polling stops and `.state` updates on push. `poll_interval`
  only applies to HTTP. The existing `light.Command` → Tasmota command builder is reused
  unchanged, since only the carrier changes from `GET /cm?cmnd=` to a publish.
- **`gorai-shelly`**: `CommandResult.HTTPStatus` leaks the transport. Rename it to a neutral
  `Code int` plus `Transport string`. Map the RPC error codes.
- **`gorai-tasmota`**: same split for Sonoff (Tasmota MQTT) and Kauf/ESPHome.
  **Caveat:** Kauf bulbs ship ESPHome with the native API, and their MQTT component has to be
  turned on in firmware (reflash with `mqtt:` in the YAML). Document it, and keep HTTP as the
  default for ESPHome.

### 7.3 Device onboarding docs (`gorai-docs/docs/guides/mqtt-devices.md`)

For each family: the device-side settings (Tasmota `MqttHost/MqttUser/MqttPassword/Topic`,
Shelly *Settings → MQTT* with `RPC status notifications` on, ESPHome `mqtt:` block), the
`gorai auth add-device` command, and a `nats sub` check.

---

## 8. Change 5: Make NCP transport-agnostic

Today NCP is defined as subject conventions inside `VISION.md` and `pkg/subjects`. Instead:

- **New spec `gorai-docs/docs/specifications/ncp.md`** with three parts:
  1. **Semantics**, with no transport named: capability, resource (last-known value, fresh read,
     stream), tool (invoke, sync or async), event, status/presence, catalog, schema. Each has its
     guarantees: ordering, staleness metadata, at-most-once vs at-least-once.
  2. **NATS binding** (reference): subjects, request/reply for `.command`/`.read`,
     `GORAI_STATE` for last value, `$SYS` advisories plus KV for presence, mesh KV for the catalog.
  3. **MQTT 3.1.1 binding**: topic forms (the `/` mapping), `.call` + `reply_to` for tools,
     retain semantics (MQTT-only on the server, so last values for native capabilities need the
   optional mirror), Last Will for presence, a note on Sparkplug B (the server is
   Sparkplug-aware) as a possible typed-discovery profile, QoS guidance (`.command`/`.call`
     QoS 1, `.data` QoS 0, `.state`/`.status` QoS 1 + retain).
- **`gorai/VISION.md`**: point the NCP table at the spec. Replace "Snapshot via request/reply on
  `…state`" with the §6.1 definition. Add a short "Reaching MQTT devices" section under
  *What This Means for the Architecture*.
- **The name.** "NATS Capability Protocol" ties the abstraction to one transport. Options:
  (a) keep the acronym and change what it stands for, e.g. *Native Capability Protocol*;
  (b) keep the name and accept the coupling, with NATS as the reference binding.
  **This is the author's call (§11).** The technical changes don't depend on it.

---

## 9. Change 6: Sparkplug B edge profile, and what NCP borrows from Sparkplug

Sparkplug B is the MQTT convention used by industrial SCADA, historians and Unified Namespace
deployments (Ignition and similar). It is a *telemetry-to-host* model: hub and spoke, metric
writes rather than tool calls, no log. So it is **not** a candidate core for gorai. It works as
an **edge profile** that makes a gorai robot appear as a standard Sparkplug edge node, with no
custom integration on the plant side.

This section has two parts:
- **§9.1–9.7** describe the profile.
- **§9.8** lists three Sparkplug ideas NCP should adopt *natively*, whether or not the profile is ever built.

### 9.1 Mapping

| Sparkplug | gorai |
|---|---|
| `group_id` | RDL `sparkplug.group_id` (site or fleet). Default `gorai` |
| `edge_node_id` | `robot_id` |
| `device_id` | component name (with instance: `<component>:<instance>`) |
| Metrics in `DBIRTH` | fields of the component's `.state` schema in `gorai-schemas` |
| Metric types | JSON Schema `number`→`Double`, `integer`→`Int64`, `boolean`→`Boolean`, `string`→`String`, object→`Template` |
| Metric properties | from schema annotations: `x-units`→`engUnit`, `minimum`/`maximum`→`engLow`/`engHigh` |
| `DDATA` | changed fields of `.state` only (report by exception), timestamp from the payload `ts` |
| `DDEATH` | component `.status` → `online:false` (§6.2) |
| `NBIRTH` / `NDEATH` | edge service session start, and the MQTT Last Will of that session |

**Naming rules:** Sparkplug IDs may not contain `/`, `+` or `#`. RDL validation also rejects `.` in
`robot_id` and component names when the profile is on, because of the `.`→`//` subject
mapping (§3).

**Topic note:** the namespace `spBv1.0` contains a `.`. On the NATS side, Sparkplug traffic
therefore appears as `spBv1//0.<group>.<type>.<node>[.<device>]`. Any NATS-side tooling and
permissions must use that form.

### 9.2 Architecture: the edge service must be a real MQTT client

Three Sparkplug rules can't be met by a NATS client:
- `NDEATH` **must** be the MQTT Last Will of the edge node's session.
- The primary host's `STATE` is **retained**. NATS subscribers never see retained messages (§3).
- `bdSeq` is tied to the MQTT session.

So the profile is a service, `services/sparkplug-edge` (RDL `type: sparkplug`, `model: edge`).
It reads NCP over NATS and speaks Sparkplug through an in-process MQTT client
(`eclipse/paho.mqtt.golang`). It connects to one of two brokers:
- **the plant's broker**, which is the common case: Ignition's MQTT Distributor, HiveMQ, EMQX. The robot's MQTT listener isn't needed for this.
- **the robot's own listener** (§4), for small sites where the SCADA host connects to the robot directly.

```json
"services": [{
  "name": "sparkplug", "type": "sparkplug", "model": "edge",
  "attributes": {
    "broker_url": "ssl://plant-mqtt:8883",
    "group_id": "line-3",
    "primary_host_id": "ignition-01",
    "commands": "readonly",
    "store_forward": { "max_age": "24h", "max_bytes": "256MB" }
  }
}]
```

New code:
- `gorai/pkg/sparkplug`: protobuf codec generated from Eclipse Tahu's `sparkplug_b.proto` with
  the existing `buf` setup (`gorai/api/buf.gen.yaml`); the `seq` and `bdSeq` counters; BIRTH
  builders from mesh schemas; JSON Schema → metric type mapping.
- `gorai/services/sparkplug-edge`: session lifecycle, plus the NCP ↔ Sparkplug translation below.

### 9.3 Lifecycle

1. Load `bdSeq` from a KV bucket `gorai-sparkplug` (it must survive restarts), increment it, and
   connect with Will = `NDEATH{bdSeq}`.
2. Publish `NBIRTH`: the required `bdSeq` and `Node Control/Rebirth` metrics, plus robot-level
   metrics (robot status, agent count, uplink state).
3. For each component in the mesh catalog, publish `DBIRTH`, built from its schema and from
   `LastState` (§6.1). A component that joins later gets its own `DBIRTH` when it appears in a mesh watch.
4. Each `.state` change becomes `DDATA` with changed metrics only. A `.status` offline becomes `DDEATH`.
5. On NCMD `Node Control/Rebirth = true`, publish a fresh `NBIRTH` and all `DBIRTH`s from `GORAI_STATE`.
6. On graceful shutdown, publish `NDEATH` explicitly, then disconnect.
7. `seq` runs 0–255 per node across `NBIRTH`, `DBIRTH`, `DDATA` and `DDEATH`, as the spec requires.

### 9.4 Store-and-forward comes from JetStream

Sparkplug requires an edge node to stop sending live data while its primary host is offline,
then forward the buffered data marked `is_historical`. In gorai this needs no custom buffer:
- A stream `GORAI_SPB_SF` holds `gorai.*.*.state` and `gorai.*.*.*.state`, bounded by
  `store_forward.max_age` and `max_bytes`. It isn't `GORAI_STATE`, which keeps only the last value.
- The edge service reads it through a **durable consumer**. While `STATE/<primary_host_id>` is
  online, it consumes and publishes live. While it's offline, it stops acknowledging.
- When the host comes back, the consumer resumes where it stopped. Messages older than the
  resume point are sent with `is_historical = true` and their original timestamps. Then live
  data continues.

This is a concrete case of NATS doing a job a Sparkplug-centric stack has to build by hand.

### 9.5 Commands go through the capability, never around it

- `DCMD` is translated into an NCP request on the component's `.command`. It never goes straight to a
  device. Interlocks, clamps and audit at the capability node apply exactly as they do for any agent.
- **Simple setters:** a schema annotation such as `"x-sparkplug-cmd": {"method": "set", "arg": "on"}`
  maps a metric write to a tool call. A `DCMD` writing `Relay = true` becomes `{"method":"set","args":{"on":true}}`.
- **Setters only (decided).** No non-standard general-tool extension: no `Tools/<method>` JSON
  metric, no writable Templates. A tool that doesn't fit a single annotated metric write can't be
  reached from SCADA. It stays reachable through NCP, `.call` (§6.3) or MCP. This keeps the
  profile fully standard Sparkplug.
- **`commands` is `readonly` by default (decided).** That rejects every `DCMD`/`NCMD` except
  Rebirth. `allow` enables only metrics that have a `x-sparkplug-cmd` annotation. Both are
  needed: an annotation alone doesn't grant SCADA control. Each accepted command is logged
  with the Sparkplug host ID as its source.
- **Setter results.** A `DCMD` has no reply. The outcome is the next `DDATA`, which reports the
  value the capability actually applied. That may be the clamped value, or unchanged if the
  command was refused. A refused command also bumps a `Last Command/Error` String metric on
  the device, so the SCADA operator can see why.

### 9.6 Testing

- Unit tests: codec round trips against Tahu's reference payloads; `seq` wraparound; `bdSeq`
  persisting across restarts.
- Conformance: run the **Eclipse Sparkplug TCK** against `sparkplug-edge` connected to the robot's listener.
- Interop: Ignition with MQTT Engine (trial license). The robot appears in the tag browser with typed tags,
  survives a broker restart (rebirth), and backfills after a host outage (§9.4).

### 9.7 What the profile doesn't do

- It doesn't put gorai's *internal* traffic on Sparkplug. NCP stays the peer-to-peer model on NATS.
- The edge service isn't a Sparkplug *host*. Ingesting other vendors' Sparkplug nodes is a
  separate service, `sparkplug-host`, in Phase 7 (§9.9).
- It doesn't stream large payloads (camera frames, maps) through Sparkplug. Those stay on NATS and the object store.

### 9.8 What NCP borrows from Sparkplug (native, no Sparkplug required)

These change NCP itself. They belong in Phase 2, alongside §6.

**(a) Session epochs, to fix a race in the §6.2 reaper.** Sparkplug pairs every death with the
birth it ends (`bdSeq`), so a late death can't kill a newer session. §6.2 as written has exactly
that bug. A service crashes and restarts within a second. The disconnect advisory for the *old*
connection reaches the reaper *after* the new registration. The reaper then deletes the live
KV entry and marks the components offline.

Fix:
- Every service registration carries an `epoch`: a per-service-ID counter in KV, incremented
  on each start.
- The registration also records the NATS client ID (`CID`) of the connection that made it.
- The reaper deletes the KV entry only when the disconnect advisory's CID matches the stored one. It uses a KV
  compare-and-set on the entry's revision, so it never deletes a newer registration.
- `.status` payloads carry `epoch`. Readers ignore any `online:false` whose `epoch` is older
  than the newest `online:true` they have seen.

Changes:
- `pkg/mesh/types.go`: add `Epoch uint64` and `ConnID uint64` to `ServiceDescriptor`.
- `pkg/mesh/registration.go`: allocate the epoch on register.
- `pkg/mesh/reaper.go` (§6.2): CID match plus CAS delete.

**(b) Sequence numbers and rebirth, for detecting loss without JetStream.** Sparkplug detects lost
messages with a cheap per-node `seq` and recovers with a rebirth request. Core NATS is
at-most-once, and a slow consumer or a leaf-link drop silently loses messages.

Fix:
- `.state`, `.data` and `.event` from one capability share one `seq` counter. It's 64-bit, so it
  doesn't wrap. Each message also carries `epoch` (from (a)).
- Client helpers (`pkg/ncp`, `gorai-mcp`) detect a gap: a `seq` jump within the same `epoch`.
- On a gap, the client calls `.read` to resync one capability. For a whole service it sends the
  new `gorai.<robot>.<service>.rebirth` command, which republishes the registration, every
  `.state` and every `.status`.
- This extends the `seq` field already proposed in §6.1 from `.state` to every message a capability publishes.

**(c) Uplink presence and historical marking, for safe behavior offline.** Sparkplug's primary-host
`STATE` tells edge nodes when nobody upstream is listening. NATS already does the buffering:
leaf nodes, plus a hub stream that *sources* the robot's stream and resumes after reconnect.
What NCP lacks is the **meaning**:
- **Uplink status as a capability.** The robot exposes `gorai.<robot>.uplink.status`
  (`online`/`offline`, plus the hub ID). It's derived from leaf-node connect and disconnect
  events on the embedded server. Behaviors and agents can then switch policy when nobody is
  watching: tighter safety limits, no waiting for remote approval.
- **Historical marking, a safety rule.** Data replayed after an outage must not be treated as
  current. Suppose a fault event replays two hours late: an agent must not e-stop the robot
  *now* because of it. Every NCP message already carries `ts` (§6.1). The NCP client helpers add
  `Historical()`, which is true when the message is older than a freshness threshold in the
  capability's schema (`x-max-age`), or when it was delivered through a sourced or replayed
  stream. The spec (§8) says agents and behaviors **must** check it before acting on events.

### 9.9 Phase 7: Sparkplug host direction (ingest third-party equipment)

**Goal:** third-party Sparkplug edge nodes (PLCs, gateways, plant sensors) appear on the gorai
mesh as NCP capabilities. Their metrics become **resources**. Selected writable metrics become
**guarded tools** (decided): gorai agents can read factory equipment, and can operate it only
through a gorai capability node that enforces limits.

#### 9.9.1 Role on the plant broker

- New service `services/sparkplug-host` (RDL `type: sparkplug`, `model: host`). It reuses
  `pkg/sparkplug` from Phase 5 (codec, seq tracking, type mapping), so the two halves share one
  implementation.
- It is a Sparkplug **host application** with its own `host_id`. It publishes its retained
  `spBv1.0/STATE/<host_id>` as the spec requires. **It is never the plant's primary host**,
  meaning edge nodes must not be configured to treat it as primary, unless gorai is the only
  host on that broker. Otherwise gorai's restarts would trigger store-and-forward behavior on
  the plant's equipment. The docs and the RDL validator warn when `primary: true` is set.
- **Scope is allow-listed:** RDL lists the groups and nodes to ingest. Optional metric-name
  filters keep a plant with thousands of tags from flooding the mesh. Default: nothing is ingested.
- **Loop guard:** it ignores the robot's own edge node (§9.1: same `group_id` and `edge_node_id`
  = `robot_id`). Otherwise, with Phase 5 running, gorai would re-ingest its own data.

#### 9.9.2 Per-node state machine

- Track `bdSeq`, `seq` and the metric **alias table** for each node from `NBIRTH`/`DBIRTH`.
  `DDATA` uses aliases after the birth.
- **Data before birth, a seq gap, or a `bdSeq` mismatch:** mark the node `stale` and send an `NCMD`
  `Node Control/Rebirth`. A rebirth request is standard host behavior and doesn't change
  equipment state, so it's allowed by default. It's **rate-limited**, by default once per minute
  per node, and can be turned off (`rebirth: never`) for plants that forbid any host writes.
- `NDEATH` with the matching `bdSeq` sets the node and all its devices offline. A `DDEATH` sets one device offline.

#### 9.9.3 Mapping onto NCP

| Sparkplug | NCP |
|---|---|
| node `N`, device `D` in group `G` | capability `gorai.<robot_id>.spb-<N>.<D>` (component `spb-<N>`, instance `D`). The group goes in registry metadata |
| ID characters outside `[A-Za-z0-9_-]` (including `.`) | replaced with `_`. The original IDs are kept in registry metadata, and a collision fails registration loudly |
| `NBIRTH`/`DBIRTH` metrics | mesh registration (`Model: "sparkplug"`, metadata `group`/`node`/`device`) plus a generated JSON Schema (types from §9.1 in reverse, `engUnit`→`x-units`, `engLow`/`engHigh`→`minimum`/`maximum`) |
| merged current metric values | `.state` (§6.1), published on change, captured by `GORAI_STATE` |
| each `DDATA` | `.data` |
| `NDEATH`/`DDEATH`/birth | `.status` with **`epoch = bdSeq`**: the §9.8(a) epoch rule, using Sparkplug's own counter |
| `is_historical` metrics | published on `.data` marked historical (§9.8c). They **never** overwrite `.state` with older values |
| a metric's quality or "stale" property | carried as a field on `.state`, so agents can see bad-quality data |

#### 9.9.4 Guarded tools

Writable metrics are **not** tools by default. A tool exists only if RDL declares it, and the
`sparkplug-host` service itself acts as that tool's capability node:

```json
"tools": [{
  "node": "plc-7", "device": "conveyor",
  "metric": "Speed_SP", "type": "Double",
  "method": "set_speed", "arg": "rpm",
  "min": 0, "max": 1200, "max_step": 200, "min_interval": "2s",
  "require": [
    { "subject": "gorai.r1.spb-plc-7.safety.state", "field": "Guard_Closed", "equals": true }
  ],
  "confirm_timeout": "3s"
}]
```

Every call to `gorai.<robot>.spb-plc-7.conveyor.command` with `{"method":"set_speed","args":{"rpm":…}}` goes through these steps in order:
1. **Validate** the argument against the declared type.
2. **Clamp** it to `min`/`max`, and limit the change per call to `max_step`. A clamp is reported in the response, never applied silently.
3. **Rate-limit** with `min_interval`.
4. **Interlocks:** every `require` condition is checked against `LastState` (§6.1). A missing,
   stale or historical value counts as **failed**, so the default is to deny.
5. **Audit:** caller identity, arguments, the clamped value and the decision are published to
   `gorai.<robot>.spb-plc-7.conveyor.event` and recorded by JetStream.
6. **Send** a `DCMD` writing only that metric.
7. **Confirm:** wait up to `confirm_timeout` for a `DDATA` showing the new value. Reply
   `ok:true` with the confirmed value, or `ok:false, error:"unconfirmed"`. This matters because a `DCMD` itself has no acknowledgement.

Hard rules:
- There is no raw "write any metric" passthrough, and no wildcard tools.
- The broker ACL for the gorai host principal allows publishing `DCMD` only to allow-listed nodes. That's a second layer if the RDL is wrong.
- Global e-stop: on `gorai.<robot>.system.estop`, every guarded tool refuses calls until the e-stop is cleared.
- Documentation states that commanding third-party plant equipment requires the plant owner's sign-off. The interlocks here supplement the equipment's own safety systems. They don't replace them.

#### 9.9.5 Testing

- The Eclipse Sparkplug TCK **host application** profile.
- Simulated edge nodes, based on the Eclipse Tahu examples, covering: alias handling, rebirth on gap,
  `bdSeq` pairing, historical backfill, `.` in IDs, and the loop guard alongside Phase 5.
- Guarded-tool tests for each step in §9.9.4: clamp, step limit, rate limit, interlock deny on a
  missing or stale value, confirmation timeout, e-stop.

---

## 10. Phasing

| Phase | Work | Repos | Exit criteria |
|---|---|---|---|
| **1. Listener + auth** | §4, §5 | `gorai`, `gorai-docs` | Stock Tasmota on `nats sub`. Restricted-perm test passes. LAN MQTT without auth refused. |
| **2. State semantics** | §6.1, §6.2, §9.8 | `gorai`, `gorai-shelly`, `gorai-mcp` | One `.state` meaning everywhere. `LastState` works while the capability is stopped. `kill -9` of a service shows up on `.status` within 1s. A crash-and-restart within 1s leaves the service registered and online (epoch test). A forced gap triggers resync. |
| **3. Device transports** | §7 | `gorai-kauflight`, `gorai-tasmota`, `gorai-shelly`, `gorai` (`pkg/mqttdev`) | A wall-switch toggle on a Tasmota bulb shows up on `.state` in under 1s with no polling. HTTP config still works unchanged. |
| **4. MQTT tool calls** | §6.3 | `gorai` | Node-RED flow toggles a relay through `.call`. Direct `cmnd/…` from the `operator` principal is denied. |
| **5. Sparkplug edge profile** | §9.1–9.7 | `gorai` (`pkg/sparkplug`, `services/sparkplug-edge`) | Eclipse Sparkplug TCK passes. Robot appears in Ignition with typed tags. Backfill after a host outage is marked `is_historical`. A `DCMD` goes through the capability's interlocks. |
| **6. Spec + vision** | §8 | `gorai-docs`, `gorai` | `ncp.md` merged, including §9.8 semantics and the Sparkplug profile. VISION updated. |
| **7. Sparkplug host** | §9.9 | `gorai` (`services/sparkplug-host`) | TCK host profile passes. Simulated PLC appears as NCP resources with schemas. A guarded tool call is clamped, interlocked, audited and confirmed. An interlock on a stale value denies. The robot's own edge node is not re-ingested. |

Phases 1 and 2 don't depend on each other and can run in parallel. Phase 3 depends on 1 and 2.
Phase 5 depends on 2 (`LastState`, `.status`, epochs), not on 1. It can target a plant broker
without the robot's listener. Phase 7 depends on 5 (it shares `pkg/sparkplug`) and on 2.
Phase 6 can start any time but should be finished after 5. Its Sparkplug host section is
updated after 7.

---

## 11. Open decisions

1. **NCP name** (§8): change what the acronym stands for, or keep it.
2. **Retain mirror** (§6.1): build it now, or wait for a real late-joining MQTT consumer.
3. **Default `.state` → `.read` cutover**: how long the Shelly request/reply shim lives (one tagged release is proposed).
4. **MQTT-only MCUs**: should networked MCUs (Pico W, ESP32) get a TinyGo MQTT path as an alternative to GSP/2 + `gorai-nats-gw`? This proposal leaves GSP/2 alone. It's still the right answer for wired, no-network MCUs.
5. **Account isolation**: per-principal permissions (§5.2) are enough for one robot. A fleet hub may want a separate `DEVICES` account with subject-mapped exports/imports. Defer until there is a fleet deployment.
6. **Guarded-tool interlock language** (§9.9.4): the `require` list of equality checks is deliberately minimal. Should it reuse a general NCP interlock mechanism (if one is defined for native capability nodes), or stay specific to Sparkplug?

**Decided (2026-10-25):**
- Sparkplug host direction: **planned as Phase 7** (§9.9), not deferred.
- Ingested metrics become **resources plus guarded tools**. Tools are allow-listed in RDL, and `sparkplug-host` is their capability node.
- Edge profile commands: **annotated setters only**. No `Tools/<method>` extension and no writable Templates (§9.5).
- Edge profile default: **`commands: readonly`** (§9.5).

---

## 12. Risks

| Risk | Mitigation |
|---|---|
| MQTT clients can actuate around the capability node | §5.2: only adapter principals publish device command topics, and external clients go through `.call` |
| JetStream store growth from MQTT sessions/retained on SD cards | `JetStreamMaxStore` default, and document `$MQTT_*` stream limits |
| Plaintext MQTT on the LAN (device TLS limits) | Required auth, VLAN guidance, TLS listener where devices support it |
| Retain is MQTT-only (verified, §3): adapters miss device state on restart, and MQTT readers miss native last values | Startup active query in `Presence` (§7.1), `GORAI_STATE` as the one store (§6.1), optional retain mirror with a loop guard |
| nats-server MQTT stays 3.1.1 | §6.3 doesn't need MQTT 5. If MQTT 5 lands, its response topic maps onto `ReplyTo` |
| Reaper race deletes a freshly restarted service (§6.2 as first written) | Epoch plus CID match plus KV CAS (§9.8a) |
| Agents act on replayed, stale events after an outage | `Historical()` check required by the spec (§9.8c) |
| Sparkplug `DCMD` bypasses safety | Translated to NCP `.command` only. `readonly` by default (§9.5) |
| gorai agents command third-party plant equipment (Phase 7) | No tools unless allow-listed. Clamp, step and rate limits. Interlocks that deny on missing or stale values. DDATA confirmation. E-stop. Broker ACL as a second layer. Plant-owner sign-off documented |
| gorai's host restarts disturb plant equipment | Never primary host by default. Rate-limited rebirths. `rebirth: never` option |
| Go Sparkplug tooling is immature | Generate the codec from Tahu's `.proto`. Conformance through the Eclipse TCK |
| `.state` semantic change breaks consumers | Additive (`.read` new, `.state` now always published), with a one-release Shelly shim |
