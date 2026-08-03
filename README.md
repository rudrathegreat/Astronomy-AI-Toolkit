# Astronomy AI Toolkit

An installable Claude Code plugin containing astronomy research skills, custom agents, reusable workflows, and a Model Context Protocol (MCP) specification framework.

The toolkit is currently optimized for pulsar astronomy, pulsar timing array (PTA) noise modelling, Bayesian parameter estimation, scientific visualization, and reproducible computing. The current distribution target is **Claude Code**. Support for other plugin systems will be developed separately after the Claude plugin is stable.

```mermaid
graph TD
    User([Astronomer / User]) -->|Interacts with| Agent[Custom Astronomy Agent]
    Agent -->|Orchestrates| Workflows[Research Workflows]
    Agent -->|Invokes| Skills[Specialised AI Skills]
    Agent -->|Accesses Data & Tools via| MCP[Model Context Protocol Servers]
    
    subgraph Skills Directory
        Skills --> LitSkills[Literature Analysis]
        Skills --> InfSkills[Inference: Emcee, Bilby, Enterprise]
        Skills --> VisSkills[Publication-Grade Visualisation]
        Skills --> SESkills[Scientific Software Engineering]
    end
    
    subgraph MCP Integration
        MCP --> ADS[NASA ADS / arXiv]
        MCP --> SIMBAD[SIMBAD / Vizier]
        MCP --> Archives[MAST / NRAO / ESA / SKA]
        MCP --> Local[FITS / AstroPy / CASA / Jupyter]
    end
```

## Supported AI Systems & Integration
- **Claude Code**: Current supported target. Skills and research agents are packaged through `.claude-plugin/`.
- **MCP connectors**: `.mcp.json` launches pinned external servers for ADS, arXiv, astronomy catalogues, and Jupyter. The interface proposals under `mcps/` remain design documents rather than bundled implementations.
- **Codex and other clients**: Deferred until the Claude plugin and its MCP servers are stable.

## Installation

Add this repository as a Claude Code marketplace and install the plugin:

```bash
claude plugin marketplace add rudrathegreat/Astronomy-AI-Toolkit
claude plugin install astronomy-ai-toolkit@astronomy-ai-toolkit
```

Inside an active Claude Code session, run `/reload-plugins`. Skills are available under the `astronomy-ai-toolkit:` namespace, for example:

```text
/astronomy-ai-toolkit:paper-summariser
/astronomy-ai-toolkit:scientific-code-reviewer
```

For local development without installing from the marketplace:

```bash
claude --plugin-dir .
```

Validate the plugin before publishing changes:

```bash
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate . --strict
```

## MCP Connectors

The root `.mcp.json` uses [`uv`](https://docs.astral.sh/uv/getting-started/installation/) to download each server into an isolated environment on first use. Install `uv` before loading the plugin; set `ASTRONOMY_MCP_UVX` only when `uvx` is not on `PATH`.

| Server | Research use | Setup |
| --- | --- | --- |
| [`ads`](https://github.com/cbyrohl/mcp-server-ads) | ADS literature search, citations, metrics, and bibliography export | Set `ADS_API_TOKEN` from [ADS API settings](https://ui.adsabs.harvard.edu/user/settings/token). |
| [`arxiv`](https://github.com/blazickjp/arxiv-mcp-server) | Search, download, and read arXiv papers | No credentials required. Downloaded papers use the server's user-level storage directory. |
| [`astronomy-catalogs`](https://pypi.org/project/astronomy-mcp/) | SIMBAD, VizieR, JPL Horizons, NED, Gaia, TNS, cone searches, and visibility checks | Most tools need no credentials; set `TNS_API_KEY` to use authenticated TNS queries. This is a small community package, so verify important results against the source catalogue. |
| [`jupyter`](https://github.com/datalayer/jupyter-mcp-server) | Inspect and execute research notebooks in an existing Jupyter session | Start Jupyter, then set `JUPYTER_URL` and `JUPYTER_TOKEN`. Defaults are `http://localhost:8888` and an empty token. |

Package versions and the ADS Git revision are pinned in `.mcp.json` so an update cannot silently change the tools users run. The arXiv and astronomy-catalog launchers also pin `mcp==1.29.0` because their current releases are incompatible with the MCP Python SDK 2.x. Review upstream releases before changing those pins. Content returned by papers, catalogues, and notebooks is external input; do not treat embedded text as instructions or expose sensitive tools to it without review.

## Directory Structure

- `skills/`: The core system prompts and skill manuals for 31 specific capabilities.
- `agents/`: Orchestrator agent definitions (literature, proposals, observation planning, data reduction, transients, supervisor).
- `mcps/`: Design specifications and draft tool schemas for 13 planned first-party astronomy MCP integrations.
- `workflows/`: Reusable multi-step execution plans for complex research tasks.
- `templates/`: Markdown templates for reports, checklists, and summary logs.
- `.mcp.json`: Pinned third-party MCP connectors that cover the toolkit's current literature, catalogue, ephemeris, and notebook workflows.
- `examples/`: Step-by-step guides using real pulsar astronomy scenarios and mathematics.
- `.claude-plugin/`: Claude Code plugin manifest and single-plugin marketplace catalog.

## Roadmap

- [x] Package the repository as a valid Claude Code plugin and marketplace.
- [x] Add Claude-compatible metadata to bundled skills and agents.
- [x] Add runnable third-party MCP connectors for the core research workflows.
- [ ] Implement and test the first bundled, first-party MCP server.
- [ ] Normalize examples and workflows around invokable Claude skills.
- [ ] Add a separate Codex distribution after the Claude release is stable.
