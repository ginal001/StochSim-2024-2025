# StochSim 2024/2025

Solutions to the laboratory exercises from the **Stochastic Simulation**
course (*Symulacje stochastyczne*), taught in 2024/2025 at the Faculty of
Mathematics, Informatics and Mechanics of the University of Warsaw (MIMUW).

## Course material

The exercises come from the lecture notes by **Wojciech Niemiro**,
*Symulacje stochastyczne i metody Monte Carlo* (in Polish). A copy is included
in this repository as [`Notes_StochSim.pdf`](Notes_StochSim.pdf). When a lab
refers to an "Exercise X.Y", it means an exercise from these notes.

## Contents

Each `LabN/` directory contains an R Markdown source (`.Rmd`) and the
rendered PDF report.

| Lab | Topic |
|-----|-------|
| [Lab 1](Lab1)   | Basics of generating random variables |
| [Lab 3](Lab3)   | Basics of generating random variables, continued |
| [Lab 4](Lab4)   | Generating the multivariate normal distribution |
| [Lab 5](Lab5)   | Poisson process |
| [Lab 6](Lab6)   | Markov chains |
| [Lab 7](Lab7)   | Simulating experiments with a Markovian structure |
| [Lab 8](Lab8)   | Markov processes with a continuous state space and Monte Carlo methods |
| [Lab 9](Lab9)   | Importance sampling |
| [Lab 10](Lab10) | Importance sampling: self-avoiding walks (SAW) |
| [Lab 11](Lab11) | Asymptotic variance |
| [Lab 12](Lab12) | The Gibbs sampler |
| [Lab 13](Lab13) | The Ising model and the Gibbs sampler |
| [Lab 14](Lab14) | Boltzmann machines |

## Reproducing the reports

The project uses [`renv`](https://rstudio.github.io/renv/) to pin package
versions. To restore them and render a report:

```r
renv::restore()
rmarkdown::render("Lab13/Lab13.Rmd")
```

Rendering to PDF requires a LaTeX distribution (e.g. TinyTeX).

## Use of AI tools

I wrote the solutions myself. [Claude Code](https://claude.com/claude-code)
was used to **polish the code and the text**: refactoring and vectorising R
code, improving comments, expanding and correcting the theoretical
explanations, and editing the language of the reports.
