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
- **MCP connectors**: Design specifications exist under `mcps/`, but runnable servers are not bundled yet.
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

## Directory Structure
- `skills/`: The core system prompts and skill manuals for 31 specific capabilities.
- `agents/`: Orchestrator agent definitions (literature, proposals, observation planning, data reduction, transients, supervisor).
- `mcps/`: Design specifications and draft tool schemas for 13 planned astronomy-related MCP integrations.
- `workflows/`: Reusable multi-step execution plans for complex research tasks.
- `templates/`: Markdown templates for reports, checklists, and summary logs.
- `templates/.mcp.json`: Consolidated template for all planned Claude MCP server entries.
- `examples/`: Step-by-step guides using real pulsar astronomy scenarios and mathematics.
- `.claude-plugin/`: Claude Code plugin manifest and single-plugin marketplace catalog.

## Roadmap

- [x] Package the repository as a valid Claude Code plugin and marketplace.
- [x] Add Claude-compatible metadata to bundled skills and agents.
- [ ] Implement and test the first runnable MCP server.
- [ ] Promote `templates/.mcp.json` to the plugin root after its server entrypoints are runnable.
- [ ] Normalize examples and workflows around invokable Claude skills.
- [ ] Add a separate Codex distribution after the Claude release is stable.
