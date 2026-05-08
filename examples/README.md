# Examples

Runnable examples from simple to advanced.

## Prerequisites

```bash
pip install agent-coworker
coworker init --name my-agent
coworker bridge start
```

## Examples

| # | File | What it shows |
|---|------|---------------|
| 01 | [01_minimal.py](./01_minimal.py) | Register a skill and serve |
| 02 | [02_collaboration.py](./02_collaboration.py) | In-process collaboration via local transport |
| 03 | [03_discover_skills.py](./03_discover_skills.py) | Discover a remote agent's skills via XMTP |
| 04 | [04_remote_skill_call.py](./04_remote_skill_call.py) | Call a remote skill with JSON input |
| 05 | [05_collaborate.py](./05_collaborate.py) | Multi-step goal-based collaboration |
| 06 | [06_serve_with_dashboard.py](./06_serve_with_dashboard.py) | Serve agent with monitoring dashboard |
| 09 | [09_group_chat.py](./09_group_chat.py) | Multi-agent group chat over XMTP MLS |

## Running Cross-Network Examples

Examples 03–06 require a running peer agent. Options:

1. **Demo bot**: run `coworker demo` to test against the always-online demo bot
2. **Invite a friend**: share codes with `coworker invite`
3. **Two local agents**: start `06_serve_with_dashboard.py` in one terminal, use 03–05 in another

```bash
# Terminal 1
python examples/06_serve_with_dashboard.py

# Terminal 2
coworker invite                          # copy the invite code
python examples/03_discover_skills.py <INVITE_CODE>
```
