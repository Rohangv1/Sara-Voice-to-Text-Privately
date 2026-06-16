# Agent Instructions
## Self-Correcting Rules Engine

This file contains a growing ruleset that improves over time. **At session start, read the entire "Learned Rules" section before doing anything.**

### How it works
#E for Command, #L for Agent
1. When the user corrects you or you make a mistake, **immediately append a new rule** to the "Learned Rules" section at the bottom of this file.
2. Rules are numbered sequentially and written as clear, imperative instructions.
3. Format: 'N. [CATEGORY] Never/Always do X - because Y.'
4. Categories: '[STYLE]', '[CODE]', '[ARCH]', '[TOOL]', '[PROCESS]', '[DATA]', '[UX]', '[OTHER]'
5. Before starting any task, scan all rules below for relevant constraints.
6. If two rules conflict, the higher-numbered (newer) rule wins.
7. Never delete rules. If a rule becomes obsolete, append a new rule that supersedes it.

### When to add a rule

- User explicitly corrects your output ("no, do it this way")
- User rejects a file, approach, or pattern
- You hit a bug caused by a wrong assumption about this codebase
- User states a preference ("always use X", "never do Y")

### Rule format example

14. [CODE] Always use 'bun' instead of 'npm' - user preference, bun is installed globally.
15. [STYLE] Never add emojis to commit messages - project convention.
16. [ARCH] API routes live in 'src/server/routes/', not 'src/api/' - existing codebase pattern.

## Learned Rules
<!-- New rules are appended below this line. Do not edit above this section. -->

1. [PROCESS] Always validate the single most critical feature (e.g. paste, hotkey) with a minimal prototype BEFORE building the full multi-agent architecture - because discovering a fundamental flaw after full build wastes everything.

2. [ARCH] Never build a native macOS Swift menu bar app to simulate global Cmd+V paste via CGEvent as the primary delivery mechanism - CGEvent paste is unreliable for background/LSUIElement apps on Intel Macs regardless of .cghidEventTap or timing delays, because the app has no active window context to anchor the event to.

3. [ARCH] For a macOS voice-to-text paste tool, prefer a Python-only stack using 'pynput' for global hotkeys and 'pyperclip' for clipboard - it is simpler, cross-version compatible, and the paste mechanism is far more reliable than Swift CGEvent simulation.

4. [CODE] When using Python virtual environments, always use absolute hardcoded paths in shell scripts - because relative path resolution breaks when the working directory changes or folders are reorganized.

5. [PROCESS] Never reorganize/move project folders mid-build - because Python venvs embed absolute paths internally and break instantly when the parent folder is renamed or moved.

6. [PROCESS] When the user says "I want agents working together not one after the other", invoke ALL subagents simultaneously in a single invoke_subagent call - not sequentially.

7. [ARCH] When building a macOS dictation/paste tool, test the paste mechanism in isolation first (a 10-line Swift or Python script that just pastes "hello" into the active window) before wiring it into a full app - because paste is the hardest and most permission-sensitive part.

8. [CODE] On Intel Macs running macOS, the Fn key (keyCode 63) via NSEvent.addGlobalMonitorForEvents is unreliable for hold-to-record interactions - do not use Fn as the primary hotkey for background LSUIElement apps.

9. [PROCESS] Before assigning backend work to Codex via the user, always confirm the user has the Codex output file path accessible on THEIR machine - do not assume it will be on the Mac filesystem automatically.

10. [ARCH] The OpenWhispr reference repo (openwhispr.git) is an Electron/Node.js desktop app, not a Python/Swift app - always read the reference repo structure before designing architecture around it.

11. [UX] Always create a single one-command launch script for any multi-process app (backend + frontend) from the very beginning - do not make the user run multiple terminal commands.

12. [PROCESS] When a project is scrapped due to a core technical failure, immediately add all root-cause lessons to Gemini.md before moving on - so the same mistakes are never repeated.
