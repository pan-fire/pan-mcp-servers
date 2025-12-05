# Pan's MCP Memory Server

A forked and improved version of the official [@modelcontextprotocol/server-memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) with fixes for GitHub Copilot CLI compatibility.

## Why This Fork?

The official MCP Memory Server has two issues when used with GitHub Copilot CLI:

### Issue 1: Environment Variables Lost on Server Restart

**Bug**: Copilot CLI passes `env` variables correctly on the first MCP server start, but **loses them when the server restarts** (which happens when you make a request). This causes the server to fall back to a default memory path instead of your configured path.

**Workaround**: This fork adds support for a config file at `~/.config/pan-mcp-memory/config.json` as a fallback when the `MEMORY_FILE_PATH` environment variable is missing.

### Issue 2: Schema Validation Error on Read

**Bug**: The official server includes a `type` field in entities/relations when loading from JSONL, but the output schema doesn't allow additional properties. This causes a `-32602` MCP error.

**Fix**: This fork strips the `type` field when loading entities/relations to match the output schema exactly.

## Installation

```bash
# Clone the repository
git clone https://github.com/modelcontextprotocol/servers.git pan-mcp-memory
cd pan-mcp-memory/src/memory

# Install dependencies
npm install

# Build
npm run build
```

## Configuration

### 1. Create the config file

```bash
mkdir -p ~/.config/pan-mcp-memory
```

Create `~/.config/pan-mcp-memory/config.json`:

```json
{
  "memoryFilePath": "/path/to/your/memory.jsonl"
}
```

### 2. Configure Copilot CLI

Edit `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "memory": {
      "type": "local",
      "command": "node",
      "args": [
        "/path/to/pan-mcp-memory/src/memory/dist/index.js"
      ],
      "tools": ["*"],
      "env": {
        "MEMORY_FILE_PATH": "/path/to/your/memory.jsonl"
      }
    }
  }
}
```

### 3. Configure VS Code (optional - for shared memory)

Edit `~/.config/Code/User/mcp.json`:

```json
{
  "servers": {
    "memory": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/path/to/pan-mcp-memory/src/memory/dist/index.js"
      ],
      "env": {
        "MEMORY_FILE_PATH": "/path/to/your/memory.jsonl"
      }
    }
  }
}
```

## Path Resolution Priority

1. **`MEMORY_FILE_PATH` environment variable** - Standard MCP configuration
2. **`~/.config/pan-mcp-memory/config.json`** - Fallback for Copilot CLI bug
3. **Default path** - `memory.jsonl` next to the server script

## Debug Mode

Debug logging is enabled by default and outputs to stderr. Look for `[PAN-MCP-DEBUG]` messages in:

- **Copilot CLI**: `~/.copilot/logs/session-*.log`
- **VS Code**: Output panel → "MCP" channel

## Discovered Bugs in Copilot CLI

### Bug: Environment Variables Lost on MCP Server Restart

**Affected Version**: Copilot CLI 0.0.367 (and likely earlier)

**Reproduction**:
1. Configure an MCP server with `env` in `~/.copilot/mcp-config.json`
2. Start `copilot`
3. Make a request that uses the MCP server
4. Observe in logs that the first server start has env vars, but the second doesn't

**Evidence from logs**:
```
# First start - env var IS passed ✅
2025-12-05T22:33:51.337Z [LOG] [mcp server memory stderr]
"MEMORY_FILE_PATH": "/home/pan/Documents/vscode-mcp-memory/memory.jsonl"

# Second start (on request) - env var is MISSING ❌
2025-12-05T22:34:26.792Z [LOG] [mcp server memory stderr]
"MEMORY_FILE_PATH": "(not set)"
```

**Status**: Should be reported to https://github.com/github/copilot-cli/issues

## Changes from Official Server

1. Added debug logging with `[PAN-MCP-DEBUG]` prefix
2. Added config file support (`~/.config/pan-mcp-memory/config.json`)
3. Fixed schema validation by stripping `type` field from loaded entities/relations

## License

MIT (same as original)
