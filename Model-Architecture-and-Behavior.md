# Model Architecture and Behavior

## Core Question 2: How does the model work?
Document model behavior using a **C4 narrative mapping**:
- **Context (C1):** external users/systems interacting with Farm Monitor
- **Container (C2):** services for ingestion, feature processing, inference, and reporting
- **Component (C3):** internal modules (data validation, feature engineering, model runtime, post-processing)
- **Code/Runtime (C4):** key classes/functions, model version loading, and execution flow

## Baseline Inference Flow
1. Input data is collected and schema-validated.
2. Features are computed and normalized.
3. Model inference runs with versioned artifacts.
4. Outputs are post-processed and emitted with metadata.

## Required References
- Diagram or narrative section for each C4 level
- Source links to relevant modules and commits
