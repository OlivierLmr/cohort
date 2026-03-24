# DistAgent

Heterogeneous multi-agent coding assistant, inspired by human development teams.

## Data models

- Pool of workspaces (git)
- Branches for each task
- Sort of PRs
- Task DAG, with nested groupings
  - Each node has a description of the task to complete.
  - An expectation of what part of the project will be affected, updated on the go as the task starts to be worked on.

## Architecture

- Coordinator (medium). Responsible for
  - Having a global understanding of the components of the app and where things are, but not a detailed one. It understands the architecture and technologies, but not the detail of the code. If the detail of the code is needed, it asks a specialist.
  - Understanding user requests, and clarifying them *functionally*. Any non-trivial technical details should be figured out by a specialist (see below).
  - Integrating those into a dynamic DAG depending on potential conflicts between tasks
    - Potentially with the help of specialists
  - Coordinating the execution of those tasks with sub-models
- Technical Specialist (medium to large).
  - Responsible for understanding the technical side of a task to complete, and figure out the plan of action to achieve this.
  - Given more complex tasks, responsible for
    - Understanding the task in detail
    - Splitting the task in smaller subtasks
    - While doing so, may write some documentation for the related parts
    - Returning a DAG (whose nodes may refer to relevant documentation)
  - Given a PR for a given complex task they know of,
    - Reviewing whether the work corresponds to what was requested.
    - Marking "changes requested" with comments or "approved".
  - May ask user for clarifications.
- Developers (small to large). Given a single node in the DAG
  - Implements it.
  - May ask specialist for clarifications.
  - Starts a PR review loop with the associated specialist, addressing its comments, until approved
  - Then attempting to merge, and dealing with any merge issues correctly.
- Auditors, review different aspects of the code and produce new tasks, in security, code quality, and architecture.

## Intention

Architecturally, take inspiration from existing structures in human teams. Similarly to these real-world inspirations, optimize cost by trying to delegate to smaller models whenever possible: a big model does most of the problem solving and thinking, then delegates to smaller models.

## Evaluation

There should be a clear, robust evaluation workflow for comparing the performance of this tool to other coding agents. This should not be an afterthought.

## Other ideas

- Let them all be at the same level, and let them organize themselves alone and reach a hierarchy that works on their own