---
title: "AI Agents on the Bus"
description: "Run and discover AI agents on the NATS bus with the Synadia Agent Protocol (pkg/agent)"
weight: 32
---

# AI Agents on the Bus

Gorai's native on-bus dialect for AI agents is the
[Synadia Agent Protocol for NATS](https://github.com/synadia-ai/synadia-agent-sdk-docs/blob/main/core-protocol.md)
(v0.3), implemented in the core as [`pkg/agent`](https://github.com/emergingrobotics/gorai/tree/main/pkg/agent).
An AI agent on the mesh is a NATS micro service named `agents` — enumerable with the plain
`nats` CLI, with no MCP in the path.

> **Prefer NATS over MCP.** Agents that can join the bus should do that first.
> `gorai-mcp` remains only as an *edge adapter* for the off-the-shelf MCP clients
> (Claude Code, Claude Desktop, IDE agents) that standardize on MCP, and for MCP servers
> we need to interoperate with that will not join a NATS bus.

## Quick reference

| Task | API / command |
|------|---------------|
| Register an agent on the bus | `agent.NewAgent(nc, cfg)` + `Start(handler)` |
| Discover agents | `agent.Discover(nc, timeout)` — `$SRV.INFO.agents` |
| Prompt an agent (streamed) | `agent.Prompt(nc, inst, payload, opts)` |
| Track liveness | `agent.NewLiveness(nc)` — dead at 3× missed heartbeat |
| CLI | `gorai mesh agents` |

## Exposing an agent

```go
import "github.com/emergingrobotics/gorai/pkg/agent"

ag, _ := agent.NewAgent(nc, &agent.ServiceConfig{
    Agent:   "gorai-planner",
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

The service registers under the shared `agents` name with:

- a **prompt** endpoint (`agents.prompt.{agent}.{owner}.{name}`, queue group `agents`,
  metadata `max_payload` + `attachments_ok`);
- a **status** endpoint (`agents.status.…`) that replies with the heartbeat payload;
- a **heartbeat** on the fixed subject `agents.hb.{agent}.{owner}.{name}` (30s default).

## Consuming an agent

```go
insts, _ := agent.Discover(nc, 2*time.Second)

chunks, errs := agent.Prompt(nc, insts[0], []byte("drive forward until 20 cm, then stop"),
    &agent.PromptOpts{InactivityTimeout: 30 * time.Second})
for c := range chunks {
    // c.Type: "status" (ack), "response", "query" — publication order
}
// terminal: agent.ErrStreamEnded (success) or *agent.ServiceError (codes 400/404/429/500/…)
```

Notes:

- **Never construct endpoint subjects from identity** — `Prompt` uses the subject
  reported by `$SRV.INFO`, per the protocol.
- **Cancellation is interest-based**: drop the channels; the server discards remaining
  chunks and the agent is not notified.
- **Mid-stream queries**: set `PromptOpts.OnQuery` to answer `query` chunks (the agent
  pauses to ask you something) instead of letting them time out.

## Observing the bus

```sh
gorai mesh agents              # agents on the bus (protocol v0.3)
nats sub "agents.hb.*.*.*"     # raw heartbeats
nats req '$SRV.INFO.agents' '' # full discovery records
```

## What we do NOT adopt from the protocol

- **Security delegated to the broker.** On gorai the trust model lives at the capability
  node (clamp, interlock, e-stop, audit — see
  [VISION](https://github.com/emergingrobotics/gorai/blob/main/VISION.md)); the agent
  protocol rides the bus's existing authentication. On the Gorai Loom mesh, security is
  the filamesh crypto ladder instead.
- **KV/JetStream agent registries on constrained nodes.** `$SRV` discovery is enough;
  the mesh KV buckets stay for the channel/schema catalog.

Full treatment, including the adopt/don't-adopt rationale and Gorai-family context:
the [AI Agents on the Bus](/docs/book) book chapter, and
`loom/docs/agent-protocol-and-nats.md` in the Gorai Loom platform docs.
