# Factor Analysis of CI&T Data Projects

Factor analysis of survey data from 84 data-science projects at CI&T,
assessing project-manager perceptions against performance KPIs.

## Context

This analysis was conducted during my time as Senior Director of Data
Science & AI at CI&T, where we ran a broad portfolio of client-facing
data projects across industries (financial services, retail, CPG,
energy). The question: which project attributes — team composition,
methodology, stakeholder engagement, data readiness — actually correlate
with perceived delivery performance?

## Method

- Survey instrument covering 84 projects, multi-dimensional Likert scales
- Exploratory factor analysis to identify latent dimensions of project
  performance
- Interpretation mapped back to operational levers teams could actually
  influence

## What's in this repo

- `data/` — anonymized survey responses
- `notebooks/` — factor extraction, rotation, interpretation
- `results/` — final factor loadings and discussion

## Why share it

The specific findings are CI&T-contextual, but the methodology is
portable. If you're trying to understand why some data projects deliver
and others don't, factor analysis on structured post-mortem surveys is
a practical tool.
