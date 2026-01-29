# Core Examples

This directory contains small, focused examples that demonstrate how to
use parts of the Hive core framework directly.

Currently included:

- `mcp_integration_example.py` – Demonstrates how to initialize an
  `AgentRuntime` and interact with MCP servers.
- `mcp_servers.json` – Example MCP server configuration used by the script.

These examples are intended for developers who want to understand or
experiment with the core runtime without going through the full
agent-building workflow.

## Prerequisites

- Python 3.11+
- Hive installed in editable mode (`./scripts/setup-python.sh`)
- At least one LiteLLM-compatible API key, for example:

```bash
export OPENAI_API_KEY="your-key"
# or
export GROQ_API_KEY="your-key"
