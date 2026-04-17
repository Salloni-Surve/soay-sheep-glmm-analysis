# Soay Sheep Phenotypic Analysis — GLMM in R 🐑

A longitudinal statistical analysis of 8,928 observations investigating 
the ecological and climatic drivers of body mass change in the St. Kilda 
Soay sheep population.

## Research Questions
- Does the North Atlantic Oscillation (NAO) index predict body mass?
- How do age and sex interact to determine growth trajectories?
- Does population density create competitive pressure on body mass?
- How much phenotypic variation is attributable to individual identity 
  vs. environmental factors?

## Methods & Tools
- **Language:** R (Tidyverse, ggplot2, glmmTMB, DHARMa, ggeffects)
- **Models:** GLM → GLMM with Gaussian family, backward elimination
- **Diagnostics:** DHARMa residual simulation, Q-Q plots, 
  goodness-of-fit assessment
- **Data:** 8,928 longitudinal sheep observations + NAO climate index

## Key Findings
1. NAO index is the strongest predictor of body mass (p < 2e-16)
2. Body mass increases significantly with age, males heavier than females
3. Individual identity accounts for substantial random variance
4. Reproductive effort showed no significant effect on annual weight

## Files
| File | Description |
|------|-------------|
| `main.Rmd` | Full analysis with code and narrative |
| `main.html` | Rendered report (open in browser) |
| `data/` | NAO strength + sheep mass datasets |
