# Manus

## Product
- **Website:** https://manus.im
- **Category:** General-purpose autonomous agent
- **Primary use case:** Run multi-step research and task work, including recurring and Project-scoped work.
- **Agent relevance:** Highly agentic — tasks run asynchronously, may wait for clarification or confirmation, and can recur through schedules.
- **Last researched:** 2026-12-24

## Interaction model and lifecycle
**Mixed conversational, workspace-based, and background-asynchronous.** A user configures a task and context; Manus runs it, may wait for clarification/confirmation, returns a result or error, and retains history for retry or investigation. Schedules can be attached to tasks, Projects, and Manus-built web apps.

## Agent UX observations
- **Schedule control plane:** Scheduled Tasks 2.0 provides side-panel, schedule, and calendar views for upcoming and past runs, with prompt, timing, and advanced settings in one place.
- **Project-scoped reusable context:** Projects retain instructions, files, skills, connectors, and output standards. New connectors attach a preset tool list to that workspace so recurring work starts with the intended context.
- **Team project governance:** Project admins define shared SOPs and instructions for team members.
- **Artifact handoff:** Generated artifacts can be edited and returned to the agent loop for further iteration.

## Long-running work
**Extensive.** Schedules, upcoming/past run views, project context, recurring web-app actions, and task history provide a durable asynchronous work model.

## Refresh result
Material update: Projects gained connector-backed reusable tool context on 2026-12-19, extending the existing Project context model from files/instructions to connected apps and preset tools. This supports repeated tasks without reconstructing their working setup.

## Public evidence checked (2026-12-24)
- https://manus.im/blog/manus-schedules
- https://manus.im/blog/projects-connectors
- https://open.manus.im/docs/v2/task-lifecycle

## Screenshot candidates
1. **Schedule side panel or calendar** — next run, past runs, status, and tuning controls.
2. **Project connector configuration** — shared instructions, files, skills, and the selected tool list.
3. **Task waiting for input** — visible clarification/confirmation boundary.

## Verification boundary
The sources document schedules and Project-scoped context. They do not establish a general in-flight pause/resume control for every task.