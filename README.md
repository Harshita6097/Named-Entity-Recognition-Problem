# Amazon ML Challenge 2026 — Business Entity Resolution

<p align="center">
  <strong>An end-to-end machine learning project for large-scale business entity resolution.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Under%20Development-orange" alt="Project Status: Under Development">
  <img src="https://img.shields.io/badge/Python-3.10-blue" alt="Python 3.10">
  <img src="https://img.shields.io/badge/ML-Entity%20Resolution-purple" alt="Machine Learning: Entity Resolution">
  <img src="https://img.shields.io/badge/Challenge-Amazon%20ML%202026-yellow" alt="Amazon ML Challenge 2026">
</p>

## Overview

This repository contains my personal implementation of the **Amazon ML Challenge 2026 — Business Entity Resolution** problem.

The objective is to develop a machine learning pipeline capable of identifying records that refer to the same real-world business across multiple datasets, despite differences in business names, addresses, formatting, spelling, and other textual variations.

The project aims to build a scalable, reproducible, and well-engineered entity resolution system that can process millions of business records while maintaining a strong balance between matching precision and recall.

**This project is currently under active development.** The repository is being initialized, and the data exploration, system design, experimentation, and implementation phases are underway.

## Problem Statement

The challenge provides business records from three different sources:

- **Source 1:** A deduplicated reference dataset.
- **Source 2:** A collection of business records to be matched against Source 1.
- **Source 3:** Another collection of business records to be matched against Source 1.

Each record contains information such as:

- Business identifier
- Business name
- Business address
- Country

The task is to identify all Source 2 and Source 3 records that correspond to each Source 1 business.

An entity may have:

- No matching records.
- Exactly one matching record.
- Multiple matching records across the other sources.

This makes the problem a **one-to-many entity resolution task**, rather than a conventional one-to-one classification problem.

## Project Objectives

The primary goals of this project are:

1. **Data Understanding and Validation**  
   Explore the datasets, understand their structure, identify data-quality issues, and establish reliable preprocessing practices.

2. **Candidate Generation**  
   Develop efficient blocking and candidate-generation strategies to reduce the search space without losing relevant matches.

3. **Feature Engineering**  
   Extract meaningful comparison features from business names, addresses, and country information.

4. **Matching Model Development**  
   Experiment with suitable machine learning approaches for identifying true entity matches.

5. **Evaluation and Optimization**  
   Optimize the system using the challenge's evaluation metric, with particular attention to precision and the handling of unmatched entities.

6. **Scalability and Efficiency**  
   Design memory-efficient processing strategies suitable for datasets containing millions of records.

7. **Reproducibility and Engineering Quality**  
   Maintain clean code, configuration management, logging, testing, experiment tracking, and version control.

8. **Submission Preparation**  
   Generate and validate the required challenge submission files.

## Planned Technical Approach

The final architecture will be determined through data exploration and experimentation. The current direction is to investigate the following stages:

| Stage | Planned Work |
|---|---|
| Data ingestion | Efficient reading and validation of large TSV datasets |
| Preprocessing | Text normalization and data-quality handling |
| Candidate generation | Blocking and retrieval strategies |
| Feature engineering | Name, address, and country similarity features |
| Model development | Baseline and advanced matching models |
| Decision strategy | Match thresholding and unmatched-entity handling |
| Evaluation | Validation using the official challenge metric |
| Submission | Generation and validation of final output files |

Potential techniques will be evaluated based on their accuracy, computational cost, memory requirements, and suitability for the challenge constraints.

No particular model or technique is considered final at this stage.

## Dataset and Constraints

The challenge dataset consists of millions of business records across training and test sources.

The original challenge-provided data is maintained locally and is not included in this repository.

All experiments and model development will follow the challenge's rules, including the restriction against external business identity lookups, APIs, and external data augmentation.

Only the supplied challenge data will be used for matching and model development.

## Development Environment

The project is being developed locally using:

- **Operating System:** Windows 11
- **Language:** Python 3.10
- **IDE:** Visual Studio Code
- **CPU:** AMD Ryzen 7 5800HS
- **GPU:** NVIDIA GeForce RTX 2050 (4 GB VRAM)
- **Version Control:** Git and GitHub

The implementation will prioritize efficient CPU-based processing where practical, with GPU acceleration considered only when justified by experimentation.

## Repository Structure

The repository structure will evolve as development progresses. Files and directories will be introduced incrementally as their responsibilities become necessary.

The intended organization is:

```text
Named-Entity-Recognition-Problem/
│
├── README.md
├── .gitignore
│
├── configs/          # Experiment and pipeline configurations
├── notebooks/        # Exploratory data analysis
├── scripts/          # Execution and utility scripts
├── src/              # Reusable project implementation
├── tests/            # Automated tests
├── experiments/      # Experiment artifacts and results
└── logs/             # Runtime logs
```

Original challenge datasets and large generated output files are kept outside version control.

## Engineering Principles

This project is being developed with an emphasis on professional machine learning engineering practices:

- Modular and reusable Python code.
- Reproducible experiments and configurations.
- Data validation and quality checks.
- Logging and meaningful error handling.
- Unit and integration testing.
- Version control with meaningful commits.
- Dependency and environment management.
- Documentation of technical decisions and experiments.

The objective is not only to develop a competitive solution, but also to build an implementation that is understandable, maintainable, and reproducible.

## Current Development Status

**Status: Under Active Development**

The project is currently in its initial setup and discovery phase.

| Component | Status |
|---|---|
| Challenge and problem understanding | In progress |
| Local environment discovery | Completed |
| Dataset structure inspection | In progress |
| GitHub repository initialization | In progress |
| Python environment setup | Pending |
| Exploratory data analysis | Pending |
| Candidate-generation implementation | Pending |
| Feature engineering | Pending |
| Model development | Pending |
| Evaluation and optimization | Pending |
| Final submission | Pending |

The repository will be updated as new components are implemented, tested, and evaluated.

## Learning and Documentation

This is also a learning-oriented engineering project.

Important implementation decisions, algorithmic choices, experiments, evaluation results, and lessons learned will be documented throughout development.

The intention is to understand not only what works, but also why it works, what alternatives were considered, and what trade-offs were involved.

## Disclaimer

This is an independent, personal implementation created for participation in the Amazon ML Challenge 2026.

It is not an official Amazon solution or an Amazon-affiliated project.

All challenge-specific rules and submission requirements take precedence over the approaches discussed in this repository.

---

<p align="center">
  <strong>Built with curiosity, experimentation, and a focus on sound ML engineering.</strong>
</p>