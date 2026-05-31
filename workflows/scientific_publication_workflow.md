# Workflow: Scientific Publication Workflow

## Inputs
Draft manuscript files, python plotting code, and raw posterior chains.

## Outputs
Journal-ready LaTeX files, high-resolution figures (PDF), and reproducibility logs.

## Required Skills
- figure_critic, publication_figure_designer, astronomy_style_guide, reproducibility_auditor

## Required MCPs
- ADS MCP, Astronomy Notebook MCP

## Execution Sequence
1. Run figure_critic on current matplotlib figures.\n2. Stylize figures using publication_figure_designer and astronomy_style_guide.\n3. Run reproducibility_auditor on scripts and environments.\n4. Verify BibTeX values via ADS MCP.\n5. Compile LaTeX files for journal submission.
