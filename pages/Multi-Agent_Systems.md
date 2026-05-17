# Multi-Agent Systems

Multi-Agent Systems (MAS) orchestrate multiple AI agents to collaboratively solve complex tasks. As the scope of a task expands, single agents suffer from context degradation and noise; MAS solve this by delegating specific domains to specialized agents.

## Design Patterns

### Role Specialization
Agents perform best when given narrow, clearly defined roles (e.g., PM, Architect, Lead Dev, QA, Security). The value in MAS comes more from the orchestration of these roles than from any single agent's raw capability.

### Orchestration and Parallelism
- **Parallel Execution**: While tools like [[CrewAI]] natively support sequential pipelines (where one agent finishes before the next begins), more complex workflows benefit from parallel execution. 
- **The PM Agent**: In complex parallel workflows, a "Project Manager" agent becomes crucial to handle task breakdown and sequencing, eliminating blocking dependencies between other agents.

### Test-Driven Development (TDD)
When using MAS for software development (e.g., game dev), TDD is mandatory. 
- AI-generated code often looks correct but fails on edge cases. 
- A workflow where a QA agent writes tests first, and the Developer agent writes code until tests pass, guarantees systemic integrity.
- With agents, the volume of tests can be radically higher than in human-only projects.

## Frameworks
- [[CrewAI]]: Popular Python framework for building Crews and Flows.

## Sources
- [I Built a Full Game in One Day Using AI Agents — Here's What Happened](../raw/I%20Built%20a%20Full%20Game%20in%20One%20Day%20Using%20AI%20Agents%20%E2%80%94%20Here's%20What%20Happened.md)
- [How to Build Your Own Agentic AI System Using CrewAI](../raw/How%20to%20Build%20Your%20Own%20Agentic%20AI%20System%20Using%20CrewAI.md)
