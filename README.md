# Distributed Discrepancy Minimization in Hypergraphs

This repository contains the report of my **Master’s Research Project (18 ECTS)** completed as part of the M.Sc. Computer Science program at the University of Freiburg.

**Grade:** 1.3 (German grading system)

## Overview

The project studies distributed algorithms for discrepancy minimization in hypergraphs in the LOCAL model of distributed computing.

The main objective is to design distributed coloring procedures that achieve low discrepancy while using only local communication. The report explores several approaches based on degree reduction, balanced orientations, clustering, and localized variants of the Beck–Fiala method.

## Main Result


Let $H=(V,E)$ be a hypergraph of rank at most $r$ and maximum degree $\Delta$, and let $\varepsilon > 0$.

The main algorithm computes a two-coloring such that, for every vertex $v$,

\mathbb{E}[\operatorname{disc}(v)] \leq 2r(1+\varepsilon)

in

O\left(\frac{\Delta \log n}{\varepsilon^2 r^2}\right)

rounds with high probability in the LOCAL model.

This is stated as Theorem 5.2.5 in the project report.

## Report

The final project report is available here:

[`distributed-discrepancy-minimization-in-hypergraphs.pdf`](./distributed-discrepancy-minimization-in-hypergraphs.pdf)

## Topics

The project covers, among other topics:

- discrepancy minimization in hypergraphs,
- the Beck–Fiala theorem,
- distributed graph and hypergraph algorithms,
- balanced orientations,
- graph and hypergraph clustering,
- randomized distributed algorithms.

## Academic Context

**Program:** M.Sc. Computer Science  
**Institution:** University of Freiburg  
**Project type:** Master’s Research Project  
**Workload:** 18 ECTS  
**Grade:** 1.3 (German grading system)  
**Year:** 2026

## Author

Oguz Kuyucu
