# Healthcare ML Portfolio Project

This repo is a portfolio-ready wrapper for a healthcare machine learning system that handles temporal drift, explainability, and continual learning.

The real implementation lives under `project_root/`, but this root README makes it easy for portfolio reviewers to understand the purpose and value quickly.

## Why I included this project
Healthcare data is messy and models must adapt over time. This repo is a strong portfolio piece because it focuses on:
- temporal drift and generalization across patient cohorts
- explainable AI with SHAP and feature importance
- a production-style pipeline with a demo dashboard
- the business case for safer clinical decision support

## How to use it
1. Open `project_root/`.
2. Read `project_root/README.md` for installation and run instructions.
3. Review `docs/portfolio_case_study.md` for the portfolio narrative.
4. Read `PORTFOLIO_NOTE.md` for the next steps I recommend.

## What to highlight to reviewers
- this is not just a model; it is a healthcare ML workflow
- it includes drift-aware evaluation, not just one-time accuracy
- it shows how to move from data ingestion to model dashboarding

## Portfolio-ready additions
- `docs/portfolio_case_study.md` explains the problem, results, and business impact
- `PORTFOLIO_NOTE.md` captures the next roadmap for this repo
- the root README makes the repo easy to understand without opening the entire codebase
