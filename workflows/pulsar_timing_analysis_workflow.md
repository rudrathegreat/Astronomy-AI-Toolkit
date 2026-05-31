# Workflow: Pulsar Timing Analysis Workflow

## Inputs
Raw or clean timing files (.par and .tim format).

## Outputs
Best-fit timing model, post-fit residuals, timing residual plot, and parameter uncertainty report.

## Required Skills
- python_analysis_architect, timing_residual_visualisation, publication_figure_designer

## Required MCPs
- FITS MCP, JPL Horizons MCP, Astropy MCP, Astronomy Notebook MCP

## Execution Sequence
1. Load par and tim files in PINT/TEMPO2.\n2. Execute initial timing fit cell using astronomy_notebook.\n3. Identify outliers and remove them (RFI/glitch mitigation).\n4. Compute post-fit parameters and parameter uncertainties.\n5. Generate timing_residual_visualisation plots.
