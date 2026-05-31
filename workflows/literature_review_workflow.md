# Workflow: Literature Review Workflow

## Inputs
Topic query or key paper list, target ADS search query parameters.

## Outputs
Comprehensive Markdown Literature Review referencing parsed paper summaries and identifying research gaps.

## Required Skills
- paper_summariser, methodology_extractor, literature_review_builder, research_gap_analysis

## Required MCPs
- ADS MCP, arXiv MCP

## Execution Sequence
1. Run query on NASA ADS MCP.\n2. Filter papers by citations and publication year.\n3. Feed papers through paper_summariser skill.\n4. Run methodology_extractor on methods sections.\n5. Synthesize findings using literature_review_builder.\n6. Run research_gap_analysis to compile open questions.
