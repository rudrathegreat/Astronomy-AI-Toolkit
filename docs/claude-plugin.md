# Claude Code Plugin Guide

This repository is both the plugin source and a single-plugin Claude Code marketplace.

## Package boundaries

- `.claude-plugin/plugin.json` defines the plugin identity and explicitly lists the nested skill directories.
- `.claude-plugin/marketplace.json` exposes the repository root as the `astronomy-ai-toolkit` plugin.
- `skills/` contains model-invoked research capabilities.
- `agents/` contains specialized Claude Code subagents.
- `mcps/` currently contains design documents only. It is not advertised as a plugin MCP component until runnable servers exist.
- `templates/.mcp.json` is the single consolidated configuration template for all planned servers.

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

Do not add `mcpServers` to `plugin.json` and do not copy the template to the plugin root until its commands point to runnable, tested servers. Draft files under `mcps/` are interface proposals, not MCP server implementations.

The template uses `${CLAUDE_PLUGIN_ROOT}` for installed server paths, `${CLAUDE_PROJECT_DIR}` for project-local data roots, and environment expansion for credentials. Empty defaults keep optional credentials from making the entire JSON file fail to parse.

When the first server is ready:

1. Add its executable beneath the plugin root or publish a reproducible runtime package.
2. Reference bundled files with `${CLAUDE_PLUGIN_ROOT}`.
3. Reference persistent environments or caches with `${CLAUDE_PLUGIN_DATA}`.
4. Update the corresponding entry in `templates/.mcp.json`.
5. Once every enabled entry is runnable, copy the template to the root `.mcp.json` and declare it from `plugin.json` if explicit declaration is desired.
6. Run the server contract tests, validate both manifests, and perform a local `claude --plugin-dir .` smoke test.
7. Confirm the server and its tools appear in `/mcp` before adding another provider.

Never commit credentials. Plugin MCP entries should expand user-provided environment variables such as `${ADS_API_TOKEN}` at runtime.
