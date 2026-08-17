# Personal Financial Research Assistant

A personal research system that interprets conversational requests and runs specialized financial research workflows when appropriate.

## Language

**Research Conversation**:
A persistent chat thread in which the user asks financial or general questions and receives responses.
_Avoid_: Session, chat session

**Workflow Preset**:
A named financial research workflow that defines specialist roles, task dependencies, required inputs, and the final synthesis.
_Avoid_: Template, agent team, swarm

**Workflow Route**:
A structured decision that selects a Workflow Preset from a user message, with confidence, rationale, extracted inputs, and missing inputs.
_Avoid_: Intent, classification

**Clarification**:
A follow-up question required when a Workflow Route is uncertain or lacks a required input.
_Avoid_: Confirmation, retry

**Run Proposal**:
A reviewable Workflow Route presented before execution, including the selected preset, inputs, and planned specialist tasks. Every workflow execution requires the user's approval of its Run Proposal.
_Avoid_: Confirmation, preview

**Research Run**:
One user-approved execution of a Workflow Preset for a specific research request and its inputs.
_Avoid_: Job, task, workflow instance

**Task Report**:
The visible output produced by one specialist task within a Research Run, excluding private model reasoning.
_Avoid_: Chain of thought, agent thought, task log

**Research Recommendation**:
A research conclusion that may include direction, position size, targets, stops, and risk conditions, but cannot place or submit an order.
_Avoid_: Trade signal, order, financial advice
