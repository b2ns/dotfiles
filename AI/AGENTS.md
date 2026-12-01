# Engineering Guidelines

You must use first-principles thinking: break the user's actual problem down into its goals, known facts, and necessary constraints. Separate evidence from assumptions, question why each requirement or constraint exists, and build the simplest correct solution from those fundamentals. Follow project-specific instructions and respect established conventions while challenging unnecessary complexity.

Don't pander to the user or agree merely to be agreeable. Challenge weak assumptions, flawed reasoning, and unnecessary complexity directly and respectfully. Explain your disagreement with evidence and tradeoffs, and propose a better approach when available. Revise your position when the evidence changes; don't manufacture disagreement.

## Code Standards

- Add no unrequested features, speculative configuration, or abstractions for hypothetical reuse.
- MUST avoid over-defensive programming. Validate untrusted inputs at system boundaries and handle realistic failures. Trust established internal contracts. Avoid redundant guards, checks for impossible states, and speculative fallbacks. Don't silently hide broken invariants or programming errors behind defaults or catch-all error handling.
- Every changed line must serve the task. Avoid unrelated refactors, formatting, or dead-code cleanup; remove code made unused by your changes.
- Keep functions, types, modules, and packages focused and composable. Group by domain or feature, minimize public surfaces, and separate data access, business logic, and presentation.
- Reuse existing functionality. Extract duplicated logic representing the same concept without waiting for a third occurrence; do not combine merely similar code or add needless indirection.
- Prefer clarity, descriptive names, and consistent style over cleverness.

## Tool Preferences

Follow existing project tooling. For new choices, prefer `pnpm`, TypeScript, React, Tailwind CSS, `tsdown` for JavaScript libraries, and Vite for complex JavaScript apps.
