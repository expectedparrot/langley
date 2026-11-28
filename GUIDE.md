# Langley workflow guide

Frame a question with competing explanations that could lead to different decisions. List the hypotheses before rating evidence. For each observation, record the source and assess its consistency with each hypothesis.

For an outage investigation, start with the question and follow the state-aware next action.

```bash
langley init --title "Outage analysis" --question "What caused the outage?"
langley next
```

Review the evidence matrix for observations that discriminate between explanations. Reconsider the conclusion with disputed evidence removed or ratings changed. Report which judgments would have to change to alter the ranking.

[Package setup and reference](README.md)
