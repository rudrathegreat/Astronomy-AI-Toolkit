# Architecture Design - Astronomy AI Toolkit

The Astronomy AI Toolkit functions as a modular intelligence layer that couples Large Language Models (LLMs) with astronomical data systems and physical modeling engines. 

## Component Overview
1. **Agents (Orchestration Layer)**: High-level planners configured as markdown files with frontmatter. They delegate tasks to specific workflows or execute iterative loops.
2. **Workflows (Execution Logic)**: Standardized scripts of interaction guidelines specifying required inputs/outputs and execution steps.
3. **Skills (Capabilities)**: Self-contained system prompts and expert instructions for specific research domain subfields (e.g. MCMC debugging, timing residual plots).
4. **MCP Specs (Data/Computation Interfaces)**: Formal definitions for servers that expose tools to the agent, providing access to astronomical databases (NASA ADS, SIMBAD) and execution kernels (Astropy, Jupyter).

## State and Context Flow
- The **Agent** maintains the state of the active project.
- It queries the **MCP Servers** for paper searches, database lookups, or local data extraction.
- Results are piped through the **Skills** for synthesis or generation (e.g., transforming MCMC walker coordinates into posterior analysis summaries).
