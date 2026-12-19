
# Network Construction and Validation Report

## 1. Overview

Three empirical communication datasets were used to construct
agent networks for the cross-layer prompt injection study.

The datasets are:
- Email-Eu-core
- CollegeMsg
- ca-GrQc

Each dataset was sampled to obtain 200 agents.

## 2. Agent Network Construction

A breadth-first sampling strategy was used to select 200 agents,
starting from a high-degree root node.

The sampled networks were represented using adjacency matrices A.

Each A matrix has dimensions 200 x 200.

Email-Eu-core and CollegeMsg are directed networks.

The sampled ca-GrQc graph is stored as a directed graph,
but all its edges have reciprocal counterparts.

## 3. Synthetic Agent-Tool Network

A synthetic binary agent-tool matrix B was constructed
for each dataset.

Each B matrix has dimensions 200 x 30.

The tool assignment patterns were:

- Email-Eu-core: Degree-proportional
- CollegeMsg: Community-based
- ca-GrQc: Hub-spoke

These are operational interpretations of the patterns
described in the research paper.

## 4. Shared-Tool Coupling

The shared-tool coupling matrix was constructed as:

C = B B^T

The diagonal was set to zero.

Each C matrix has dimensions 200 x 200.

The entries represent the number of tools shared
between each pair of agents.

## 5. Structural Validation

All matrices passed the following checks:

- Correct dimensions
- No self-loops in A
- Binary values in B
- Symmetry of C
- Zero diagonal in C
- Every agent has at least one tool
- All 30 tools are used

Saved matrices were successfully reloaded and
matched their in-memory versions.

## 6. Methodological Limitations

The synthetic tool assignment algorithms are
operational interpretations of the patterns described
in the paper, not verified reproductions of the
authors' exact generation algorithms.

The ca-GrQc sampled graph is directed and fully reciprocal.

The tool layer for ca-GrQc is highly concentrated:
one tool is accessed by all 200 agents.

These assumptions should be considered when interpreting
future simulation results.

## 7. Implementation Status

Network construction, coupling matrix generation,
visualization, structural validation, and artifact
saving have been completed.

MMCA implementation has not yet started.
