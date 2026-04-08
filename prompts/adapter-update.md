# Adapter Update Analysis

You are analyzing DOM changes on GitHub to update adapter definitions for the GitSkin project.

## Context

- Adapters map abstract UI components to CSS selectors
- Strategy preference: ARIA > data-attr > structural > class
- Confidence scoring: aria=0.9, data-attr=0.85, structural=0.6, class=0.3

## Your task

Given the diff report below, produce updated adapter YAML patches:
1. Identify which components are affected
2. Update selectors to match the new DOM structure
3. Prefer more stable strategies (ARIA, data-attr) over brittle ones (class names)
4. Adjust confidence scores based on the strategy type
5. Note what changed and why

## Diff report

{{DIFF_REPORT}}
