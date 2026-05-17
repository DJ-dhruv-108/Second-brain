# CrewAI

CrewAI is an open-source Python framework designed for building collaborative, role-based AI agent teams. It is built to orchestrate multiple [[Agentic AI]] instances to tackle complex tasks.

## Core Architecture
- **Agents**: Autonomous entities with specific roles, goals, and backstories. Think of them as cross-functional team members.
- **Tasks**: Specific objectives assigned to agents, defining what needs to be done and the expected output.
- **Tools**: Capabilities given to agents to interact with the world (e.g., web search, file reading, custom APIs).
- **Crews**: The collection of agents and tasks working together.

## Execution Patterns
CrewAI supports different orchestration patterns for [[Multi-Agent Systems]]:
1. **Crews (Sequential)**: Agents work in a defined sequence, passing their outputs to the next agent. Well-suited for predictable pipelines (e.g., Code -> Review -> Validate).
2. **Flows**: Event-driven workflows offering more granular control, conditional branching, and task-level state management.

## Examples
- **Social Media Marketing Crew**: Uses researchers, content creators, and marketing specialists to generate SEO-optimized content.
- **Game Builder Crew**: Uses Senior Engineers and QA Engineers in a sequential process to write, review, and validate code.

## Sources
- [How to Build Your Own Agentic AI System Using CrewAI](../raw/How%20to%20Build%20Your%20Own%20Agentic%20AI%20System%20Using%20CrewAI.md)
- [How to build a game-building agent system with CrewAI](../raw/How%20to%20build%20a%20game-building%20agent%20system%20with%20CrewAI.md)
