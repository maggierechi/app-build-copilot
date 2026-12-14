---
name: review-code-for-overengineering
description: >-
  Audits code for overengineering, unnecessary complexity, or premature
  abstractions. Use when the user asks to review for overengineering, simplify
  architecture, find unnecessary wrappers/factories/interfaces, speculative
  generality, redundant layers, or wants an audit before refactoring — without
  editing until approved.
disable-model-invocation: true
---

Review this code for overengineering, unnecessary complexity, or premature abstractions, but DO NOT edit, modify, or create any files. I only want an audit so I can decide what to change.

Look specifically for:
1. Unnecessary abstractions (e.g., wrappers, factories, interfaces, or base classes with only one implementation).
2. Overly complex patterns or state management used where simple functions, primitives, or direct logic would work.
3. Speculative generality (config options, hooks, or edge-case handlers built for hypothetical future use cases that aren't currently used).
4. Redundant layers or indirection that make the control flow harder to trace.

For each item you find, provide:
- **Location:** File path and function/class name.
- **Why it’s overengineered:** A brief explanation of the unnecessary complexity.
- **Simpler alternative:** How it could be simplified while preserving 100% of the current functionality, public APIs, and edge-case behavior.
- **Risk level:** Low / Medium / High risk of breaking existing behavior if refactored.

Wait for my approval before applying any changes.
