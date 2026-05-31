# Workflow: PTA Noise Modelling Workflow

## Inputs
Pulsar TOA datasets and initial timing models.

## Outputs
Bayesian evidence files, best-fit parameters, noise parameters (EFAC/EQUAD), and red noise posteriors.

## Required Skills
- noise_model_builder, pta_model_designer, enterprise_debugger, corner_plot_specialist

## Required MCPs
- Astronomy Notebook MCP, Astropy MCP

## Execution Sequence
1. Load Pulsar objects using noise_model_builder.\n2. Select single-pulsar white noise parameters (EFAC/EQUAD/ECORR).\n3. Set up red noise priors and GWB search parameters in pta_model_designer.\n4. Execute Enterprise chains. If matrix failures occur, invoke enterprise_debugger.\n5. Generate corner_plot_specialist visualizations.
