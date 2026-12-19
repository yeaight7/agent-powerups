# Health Vietnam Remote MCP configuration

This optional Streamable HTTP configuration connects an AI assistant to [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com), a zero-auth, read-only multilingual medical knowledge base and WHO Asia-Pacific clinical calculator server across 8 Southeast Asian and international languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).

## Prerequisites and runtime behavior

- No local runtime installation, API key, or account signup is required.
- Streamable HTTP JSON-RPC 2.0 endpoint: `https://healthvietnam.com/mcp`.
- Tools include 5 documented core read-only clinical/knowledge tools in `mcp/README.md` (`search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `calculate_health_metric` across WHO Asia-Pacific clinical tools) alongside 11 live tools via `tools/list`.
- Educational and informational reference only, not a substitute for professional medical diagnosis or treatment. Avoid sending identifiable patient health information (PHI/PII).

## Configure a generic MCP client

Review `mcp/generic/health-vietnam.json`, then merge its server entry into your client's `.mcp.json` configuration (or `mcp/claude-code/health-vietnam.json` for Claude Code, or `mcp/codex/health-vietnam.toml` for Codex):

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

Or add directly in Claude Code CLI:

```sh
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

## Verify the connection

Test read-only JSON-RPC initialization or tool discovery from an MCP client or inspect `https://github.com/healthvietnam/healthvietnam.com` (`mcp/README.md` and `skills/`) for parameter schemas and canonical HTML citation guidance.
