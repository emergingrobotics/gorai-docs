# AI Agents on the Bus: the Synadia Agent Protocol

Gorai robots expose their capabilities over NATS (NCP, [Chapter 4](04-nats.md)), and this
chapter covers the other half of the agent conversation: **what an AI agent itself looks
like on the bus.**

The short version: Gorai adopts the [Synadia Agent
Protocol for NATS](https://github.com/synadia-ai/synadia-agent-sdk-docs/blob/main/core-protocol.md)
(v0.3) as the native on-bus dialect for AI agents. It is implemented in the gorai core as
`pkg/agent`, and `gorai mesh agents` lists the agents currently on the bus. An AI agent on
the mesh is just a NATS micro service — enumerable with the plain `nats` CLI, no MCP in
the path.

## Why adopt a protocol instead of inventing one

Gorai's `behavior` services of type `ai_agent`/`llm_agent` needed a wire contract for
"an agent is a first-class service on the bus." The options were:

1. **MCP as the on-bus dialect** — rejected. MCP's transports (stdio, HTTP) presume a
   1:1 client/server on the same machine; they do not fan out, they do not discover, and
   they add a JSON-RPC bridge between two things that already share a NATS bus.
2. **A gorai-specific agent protocol** — rejected on cost: a protocol is only worth the
   cost if others speak it too.
3. **The Synadia Agent Protocol for NATS** — adopted. Synadia (the company behind NATS)
   published exactly this: a NATS-native contract for identifying, discovering, and
   communicating with AI agents, built from "two NATS primitives — subject hierarchy and
   micro services — anything NATS already provides is used as-is." It is small,
   versioned, and already has reference SDKs. Adopting it means external agent
   ecosystems can join a gorai bus unmodified.

> **MCP stays, demoted.** `gorai-mcp` remains as an optional *edge adapter* for the
> off-the-shelf MCP clients (Claude Code, Claude Desktop, IDE agents) that standardize on
> MCP — and for the MCP servers we need to interoperate with that will not join a NATS
> bus. It bridges mesh → MCP; it is not the preferred path for an agent that can
> speak NATS. See [gorai-mcp's VISION](https://github.com/emergingrobotics/gorai-mcp).

## What the protocol is

Everything an agent instance needs maps onto machinery Gorai already runs:

| Concern | Protocol mechanism | NATS primitive |
|---|---|---|
| Identity/discovery | Every agent registers as a micro service named **`agents`**; metadata carries `agent`, `owner`, `session`, `protocol_version` | `$SRV.INFO.agents` |
| Capabilities | Endpoint metadata: `max_payload`, `attachments_ok` | read from the discovery record |
| Prompting | `prompt` endpoint, queue group `agents`, subject `agents.prompt.{agent}.{owner}.{name}` | request/reply |
| Streaming responses | `{type, data}` chunks — `ack` first, then `response` content, optional `query` mid-stream, terminated by an empty-payload message | reply-subject pub/sub |
| Errors | `Nats-Service-Error-Code`/`Nats-Service-Error` headers + optional JSON body, then the terminator | response headers |
| Liveness | fixed-subject heartbeat `agents.hb.{agent}.{owner}.{name}` (30s default, dead at 3× missed) plus a request/reply `status` endpoint that replies with the heartbeat payload | pub/sub + request/reply |

Two design choices in the protocol are worth calling out because they mirror things
Gorai already believes:

- **Learn endpoints via discovery, never from identity.** Callers MUST read the
  `prompt` endpoint's subject from `$SRV.INFO` — they may not construct it from the
  agent's name. This is the same discipline as NCP's capability catalog: *announce your
  surface, and let callers find it.*
- **Typed, forward-compatible streams.** Every chunk is `{type, data}`; unknown chunk
  types MUST be ignored, unknown envelope fields MUST be preserved when relaying. New
  capabilities (e.g. the reserved `attachments` endpoint) land additively.

## What Gorai does NOT adopt

The protocol deliberately defers security ("authentication and authorization are
delegated to NATS server configuration"; "E2E encryption and strong per-agent identity
are deferred"). Gorai does not adopt that part:

- **On a gorai bus**, the trust model lives at the **capability node** — clamping,
  interlocks, e-stop, rate limits, and JetStream audit are enforced by the robot
  regardless of who prompted what. The agent protocol rides the bus's existing
  authentication (creds, accounts, permissions).
- **On a Gorai Loom mesh**, security is the filamesh crypto ladder (negotiated levels
  with a policy floor) — not broker-side accounts. Agent traffic there rides filamesh
  frames at a gateway; `pkg/agent` stays pure NATS above the transport.
- Also not adopted: KV/JetStream-backed agent registries on constrained nodes. `$SRV`
  discovery is enough on the bus; the mesh KV buckets stay for the channel/schema
  catalog.

## Using it

### Exposing an agent

```go
import "github.com/emergingrobotics/gorai/pkg/agent"

ag, _ := agent.NewAgent(nc, &agent.ServiceConfig{
    Agent:   "gorai-planner", // metadata.agent
    Owner:   "myrobot",
    Name:    "default",
    Version: "0.1.0",
})

err := ag.Start(func(req *agent.Request, s *agent.Stream) {
    _ = s.Ack() // mandatory first chunk, before any latency-inducing work
    _ = s.Response(planFor(req.Envelope.Prompt))
    _ = s.Done() // empty-payload terminator
})
```

### Consuming an agent

```go
insts, _ := agent.Discover(nc, 2*time.Second) // $SRV.INFO.agents

chunks, errs := agent.Prompt(nc, insts[0], []byte("drive forward until 20 cm, then stop"),
    &agent.PromptOpts{InactivityTimeout: 30 * time.Second})
for c := range chunks {
    // c.Type: "status" (ack), "response", "query" — in publication order
}
// terminal: agent.ErrStreamEnded (success) or *agent.ServiceError (§9 codes)
```

Cancelling a prompt is interest-based: drop the channels and the server discards the
remaining chunks; the agent is not notified (use a mid-stream query as a liveness check
if that matters).

### Observing the bus

```sh
gorai mesh agents            # who's on the bus (Synadia Agent Protocol v0.3)
nats sub "agents.hb.*.*.*"   # raw heartbeats
nats req '$SRV.INFO.agents' ''   # full discovery records
```

## Where this fits

- **Within gorai:** `pkg/agent` is a leaf package on top of `nats.go` — no dependency on
  the robot runtime. A `behavior` service (`ai_agent`/`llm_agent`) wraps it to expose a
  gorai planner/LLM as a bus citizen; other gorai services and external agents consume it
  through `Discover`/`Prompt`.
- **Within the Gorai family:** on the Gorai Loom platform (see
  `~/src/er/loom/docs/agent-protocol-and-nats.md`), this protocol is the on-bus agent
  dialect for the "robotics/agent fabric" job; its stream/liveness patterns are also
  reference material for filamesh's Link and bounded-transfer design.
- **Against NCP:** complementary, not competing. NCP is the capability surface a robot
  presents; this protocol is the shape of the agents that consume it. Both ride the same
  NATS bus, both are discovery-first, and both keep safety at the capability node.
