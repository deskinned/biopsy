# Confidence Score Review

Review and adjust confidence scores for adapter strategies based on observed stability.

## Scoring guidelines

- ARIA roles/labels: 0.85-0.95 (accessibility contracts rarely change)
- data-* attributes: 0.75-0.90 (internal markers, moderately stable)
- Structural heuristics: 0.40-0.65 (depends on DOM structure)
- Class names: 0.20-0.40 (most brittle, change frequently)

## Current adapters

{{ADAPTERS}}
