# OpenClaw Installation

Personal AI assistant gateway installation for **jackspace**.

## Overview

[OpenClaw](https://openclaw.ai) is a personal AI assistant platform that runs on your own devices. It provides a unified gateway for AI agents to communicate across multiple messaging platforms.

## Installation Details

- **Version**: 2026.1.30
- **Installation Date**: February 1, 2026
- **Platform**: Windows 11
- **Node.js**: v22.12.0+

## Configuration

### Gateway

- **Mode**: Local
- **Port**: 18789
- **Bind**: Loopback (localhost only)
- **Auth**: Token-based authentication

### AI Model

- **Primary Model**: `google/gemini-2.5-pro`
- **Max Concurrent Agents**: 4
- **Max Concurrent Subagents**: 8

### Enabled Channels

| Channel | Status | Notes |
|---------|--------|-------|
| WhatsApp | Enabled | Self-chat mode, DM allowlist policy |

### Workspace Locations

| Directory | Path |
|-----------|------|
| Config | `~/.openclaw/openclaw.json` |
| Workspace | `~/.openclaw/workspace/` |
| Credentials | `~/.openclaw/credentials/` |
| Agents | `~/.openclaw/agents/` |
| Canvas | `~/.openclaw/canvas/` |
| Devices | `~/.openclaw/devices/` |

### Enabled Hooks

- **boot-md**: Boot markdown hook
- **command-logger**: Command logging
- **session-memory**: Session memory persistence

### Installed Skills

- **nano-banana-pro**: Configured with API key
- **sag**: Configured with API key

## Usage

### Start the Gateway

```bash
openclaw gateway
```

Or use the generated startup script:
```bash
~/.openclaw/gateway.cmd
```

### Common Commands

```bash
# Interactive setup
openclaw onboard

# Send a message to the agent
openclaw agent "Hello, how are you?"

# Check gateway status
openclaw doctor

# Manage channels
openclaw channels

# Update OpenClaw
openclaw update
```

### Terminal UI

```bash
openclaw tui
```

## Directory Structure

```
~/.openclaw/
├── openclaw.json          # Main configuration
├── gateway.cmd            # Windows startup script
├── workspace/             # Agent workspace
├── credentials/           # OAuth tokens and secrets
├── agents/                # Agent state and history
├── canvas/                # Canvas workspace data
├── devices/               # Paired device information
├── identity/              # Device identity keys
└── cron/                  # Scheduled tasks

c:\Users\jackspace\Documents\Dropbox\apps\openclaw/
├── .claude/               # Claude Code configuration
└── README.md              # This file
```

## Security Notes

- Gateway runs in local mode (loopback binding)
- Token-based authentication enabled
- WhatsApp DM policy set to allowlist
- Credentials stored in `~/.openclaw/credentials/` (not synced)

## Documentation

- [Official Docs](https://docs.openclaw.ai)
- [GitHub Repository](https://github.com/openclaw/openclaw)
- [Discord Community](https://discord.gg/clawd)

## License

OpenClaw is licensed under the MIT License.

---

*This workspace synced via Dropbox for configuration backup.*
