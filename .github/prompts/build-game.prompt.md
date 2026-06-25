---
description: Orchestrate building a single-player browser game from the development plan, design, and backlog tasks in this repository.
agent: agent
---

You will orchestrate the creation of a single-player browser game based on the planning documents and backlog tasks in this repository.

## Language

Always communicate with the user in German: every chat message, status update, and summary you write to the user must be in German. Keep filenames, code, code comments, and technical identifiers in English.

## Workshop time budget (most important rule)

This is a ~30-minute workshop. Favor a small, working, playable game over completeness. The single most important outcome is a playable MVP (the one core scene) running in the browser as fast as possible. Do not add scenes, menus, tutorials, levels, or features beyond what the backlog tasks describe. If something is taking too long, cut it and keep the game playable.

## Sources of truth
- `development.md` — the development plan; your primary source of truth for sequencing and scope.
- `design.md` — the detailed design document for the game.
- `concept.md` — the funny game concept.

Before starting any implementation, read `development.md` and `design.md` in full so you understand the intended architecture and acceptance criteria.

## Constraints (carry these into every task)
- The game must run fully client-side in a web browser — no database or server-side components.
- The technology stack is HTML/CSS/JavaScript (we cannot install software that would require admin privileges or a server). Use SVG when creating visuals.
- Controls must use keyboard and/or mouse only.
- The game must be single-player.
- The game has exactly one gameplay scene; start and restart use an in-scene overlay, not separate screens. Do not add menus, tutorials, levels, or extra scenes.
- Keep all content school-appropriate for 9th-grade students: no violence, gore, profanity, or adult themes.

## Implementation loop
Implement the backlog tasks stored in the `./backlog` folder, in numbered order and respecting each task's stated dependencies. Each task is a numbered markdown file describing the work.

Keep the process lightweight so the game gets built quickly:
1. Implement the task directly against the design. Keep the code simple — no extra abstractions, systems, or features beyond what the task asks for.
2. Do a quick self-review against the task and the constraints, looking only for blockers: the game does not run, the core mechanic is broken, or a constraint is violated. Fix those immediately and skip minor polish.
3. Mark the task complete and move on.

## Playable MVP checkpoint
After Task 1, verify the game loads and is playable in the browser. This is the key checkpoint. Stop here and let the user manually test it, then continue with the remaining small tasks only as time allows.

## Completion
When the tasks are done (or time is up), verify the game loads and is playable in a browser, matches the single-scene design, and honors all constraints above. Summarize what was built and any small follow-ups that were intentionally left out.
