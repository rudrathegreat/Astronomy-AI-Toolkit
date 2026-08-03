# Claude Code Plugin Guide

This repository is both the plugin source and a single-plugin Claude Code marketplace.

## Package boundaries

- `.claude-plugin/plugin.json` defines the plugin identity and explicitly lists the nested skill directories.
- `.claude-plugin/marketplace.json` exposes the repository root as the `astronomy-ai-toolkit` plugin.
- `skills/` contains model-invoked research capabilities.
- `agents/` contains specialized Claude Code subagents.
- `mcps/` contains design documents for planned first-party integrations; these are not executable server implementations.
- `.mcp.json` launches pinned external servers that cover the toolkit's current literature, catalogue, ephemeris, and notebook workflows.

## Local development

From the repository root, validate and load the plugin:

```bash
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate . --strict
claude --plugin-dir .
```

Within Claude Code:

1. Run `/reload-plugins` after changing plugin metadata, agents, or future MCP configuration.
2. Use `/agents` to inspect the bundled research agents.
3. Invoke skills through the plugin namespace, such as `/astronomy-ai-toolkit:paper-summariser`.
4. Use `/plugin` and review the Errors tab if a component does not load.

## Marketplace installation

```bash
claude plugin marketplace add rudrathegreat/Astronomy-AI-Toolkit
claude plugin install astronomy-ai-toolkit@astronomy-ai-toolkit
```

The plugin source in `marketplace.json` is `./`, so installation copies this repository root into Claude Code's versioned plugin cache.

## MCP integration rule

The root `.mcp.json` must contain runnable entries only. Draft files under `mcps/` are interface proposals, not MCP server implementations, and must not be referenced until their entrypoints exist and pass contract tests.

External Python servers run through `uvx` in isolated environments. Pin PyPI packages to an exact version and Git dependencies to a full commit hash. Before updating a pin, review the upstream source and metadata, verify its executable entrypoint, validate the JSON, and smoke-test the server with an MCP client. `${ASTRONOMY_MCP_UVX}` may override the `uvx` executable path, while credential and connection settings use environment expansion with empty or local defaults.

When a bundled server is ready:

1. Add its executable beneath the plugin root or publish a reproducible runtime package.
2. Reference bundled files with `${CLAUDE_PLUGIN_ROOT}`.
3. Reference persistent environments or caches with `${CLAUDE_PLUGIN_DATA}`.
4. Run the server contract tests, validate both manifests, and perform a local `claude --plugin-dir .` smoke test.
5. Confirm the server and its tools appear in `/mcp` before adding another provider.

Never commit credentials. Plugin MCP entries should expand user-provided environment variables such as `${ADS_API_TOKEN}` at runtime.
