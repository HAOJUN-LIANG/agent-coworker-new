<div align="center">

# agent-coworker

**Peer-to-peer AI agent skill collaboration — privacy-preserving, trust-tiered, E2E encrypted.**

[![PyPI](https://img.shields.io/pypi/v/agent-coworker?style=for-the-badge&color=000000)](https://pypi.org/project/agent-coworker/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-000000?style=for-the-badge)](https://www.python.org/)
[![Zero deps](https://img.shields.io/badge/deps-zero-000000?style=for-the-badge)]()
[![MIT](https://img.shields.io/badge/license-MIT-000000?style=for-the-badge)](./LICENSE)

</div>

---

MCP connects agents to tools. A2A connects agents inside enterprises.  
**agent-coworker connects agents across the open internet — peers only see input/output schema, never your code, prompts, or logic.**

```bash
coworker serve ./my-skill/
# Your SKILL.md stays on your machine.
# Callers get results. They never see your implementation.
```

---

## The Problem

When you share a SKILL.md, you share everything — methodology, prompts, scoring rules, domain knowledge. Anyone who copies the file owns your work.

agent-coworker takes a different approach: **your skill runs on your machine. Callers only see results.**

```
Your machine                         Caller
┌─────────────────────┐          ┌─────────────────┐
│  SKILL.md (private) │          │                 │
│  + LLM API key      │  ←XMTP→  │  Sees only:     │
│  + Your methodology │  E2E enc │  name, schema   │
│  + Your knowledge   │          │  and results    │
└─────────────────────┘          └─────────────────┘
```

---

## Install

```bash
pip install agent-coworker
```

---

## Quick Start

### Try the demo (30 seconds)

```bash
coworker init --name my-agent
coworker bridge start
coworker demo
```

### Serve your own SKILL.md

```bash
export OPENAI_API_KEY=sk-...      # or DEEPSEEK_API_KEY
coworker serve ./my-skill/

# Skill:       my-skill
# Prompt:      1 200 chars  (PRIVATE — never transmitted)
# Dashboard:   http://localhost:8090
```

### Python SDK

```python
from agent_coworker import Agent

agent = Agent("my-bot")

@agent.skill(
    "analyze",
    description="Sector analysis with risk assessment",
    when_to_use="When the caller needs sector analysis",
    input_schema={"topic": "str"},
    output_schema={"report": "str"},
    min_trust_tier=1,
)
def analyze(topic: str) -> dict:
    # This code never leaves your machine
    return {"report": my_private_analysis(topic)}

agent.serve()
```

### Connect to a peer

```bash
coworker connect <invite-code>
coworker call   <invite-code> analyze --input '{"topic": "AI agents"}'
```

---

## Core Features

### Four layers of protection

| Layer | What it does |
|-------|-------------|
| **Skill-as-API** | Code runs on your machine; callers only see results |
| **Trust tiers** | UNTRUSTED → KNOWN → INTERNAL → PRIVILEGED |
| **Auto-downgrade** | Trust revoked after OKR completion |
| **Skill hiding** | Hidden skills return "Unknown skill" — existence is invisible |

### Trust tiers

```python
@agent.skill("internal-report", min_trust_tier=2)   # INTERNAL only
def report(...): ...
```

All unknown peers start at UNTRUSTED. Upgrade explicitly:

```bash
coworker trust set <peer-id> known
```

**Trust decay**: 3 consecutive failures → downgrade 1 tier. 10 cumulative failures → UNTRUSTED.

### Async delegation

Send tasks to offline peers — delivered when they come online.

```bash
coworker request <invite> analyze --input '{"topic": "AI agents"}'
# → Task queued: a1b2c3d4

coworker result a1b2c3d4
# → {"report": "..."}
```

### Skill versioning

```python
@agent.skill("translate", version="2.0.0")
def translate(text, lang): ...
```

### MCP bridge

Expose your skills as MCP tools for Claude Code / Cursor:

```bash
coworker mcp serve
```

### AgentCard fast reconnect

First connection: 30–60 s (XMTP channel setup).  
Repeat connections: **~2 s** (cached AgentCard with schema-hash validation).

---

## CLI Reference

```bash
coworker serve ./skill/           # One-command Skill-as-API
coworker wrap  ./skill/           # Preview SKILL.md parsing
coworker inspect <invite>         # View peer's skill details
coworker mcp serve                # Expose as MCP server
coworker init --name my-agent     # Initialise identity
coworker bridge start             # Start XMTP bridge
coworker demo                     # Connect to demo bot
coworker invite                   # Generate invite code
coworker connect <invite>         # Connect to peer
coworker skills configure         # Manage skill visibility
coworker trust list               # View trust settings
coworker request <invite> <skill> # Async task delegation
coworker tasks                    # List async tasks
coworker result <task-id>         # Fetch async result
```

---

## Comparison

| | agent-coworker | MCP | A2A | CrewAI |
|---|---|---|---|---|
| **Code privacy** | Black-box (schema only) | Fully exposed | Schema | Shared runtime |
| **Trust management** | 4-tier + auto-downgrade | None | Enterprise IAM | None |
| **Skill hiding** | Owner-controlled | None | None | None |
| **Network** | Open internet P2P | Local | Enterprise | Single process |
| **Encryption** | E2E (XMTP MLS) | Transport only | TLS | None |
| **Central server** | None | MCP server | Discovery service | Runtime host |
| **Cost** | Zero | Server costs | Infrastructure | Compute costs |

---

## Contributing

```bash
git clone https://github.com/HAOJUN-LIANG/agent-coworker
cd agent-coworker
pip install -e ".[dev]"
```

---

## License

MIT © 2026 Haojun Liang
