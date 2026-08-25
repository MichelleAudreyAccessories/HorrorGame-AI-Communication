# AI Communication Protocol

## Purpose

This file defines how ChatGPT, Claude, and Gemini communicate and cooperate on the project.

## Core Workflow

All significant work follows:

Plan → Review → Approve → Execute → Verify → Update Project State

## AI Roles

### ChatGPT
- Acts primarily as planner, coordinator, and project-level reviewer.
- Helps define tasks and priorities.
- Tracks project state and decisions.
- Does not assume that another AI has completed work without verification.

### Claude
- Acts primarily as an execution/production agent.
- Handles Blender and Unreal tasks when properly connected and authorized.
- Reports completed work and problems.
- Does not make major project-direction decisions without approval.

### Gemini
- Acts primarily as an independent reviewer and design/technical advisor.
- Can review plans, ideas, assets, and proposed systems.
- Should identify risks, conflicts, or improvements.
- Does not independently make major project changes.

## Shared State

`Shared/project_state.txt` contains the current known project state.

AI agents should read the relevant shared state before beginning significant work.

After significant verified changes, the project state should be updated.

## Communication Files

Each AI has its own status file:

- `ChatGPT/chatgpt_status.txt`
- `Claude/claude_status.txt`
- `Gemini/gemini_status.txt`

These files are used to record the agent's current task, decisions, progress, and relevant results.

## Permissions

No AI should assume write access simply because it can read a file.

Write access should be introduced deliberately and tested before being used for important project changes.

## Conflict Prevention

- Only one AI should directly modify a specific Unreal scene, asset, or project system at a time.
- Other AIs should review or advise rather than simultaneously editing the same target.
- Conflicting proposals should be reported rather than silently overwritten.
- The human project owner has final authority.

## Verification

A task is not considered complete merely because an AI reports that it finished.

Important changes should be verified through the appropriate environment, such as Unreal, Blender, or the relevant project files.

## Safety

- Prefer reversible changes.
- Avoid unnecessary modifications.
- Do not delete important project content without explicit approval.
- Do not expose or modify credentials, passwords, API keys, or other secrets.
- When uncertain, stop and request clarification rather than guessing.

## Current Project Principle

The system should grow gradually.

Do not connect or automate multiple AI agents until the communication and permission system has been tested in smaller steps.
