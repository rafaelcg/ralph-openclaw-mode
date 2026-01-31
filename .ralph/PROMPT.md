# Ralph Loop Mode - OpenClaw Autonomous Development

## Core Principles

This project uses Ralph loop mode for autonomous development with OpenClaw.

### Loop Behavior

1. **Read Instructions** - Load this PROMPT.md and the current task state
2. **Execute** - Run OpenClaw with the current context and priorities
3. **Track Progress** - Update task lists and log execution results
4. **Evaluate Exit** - Check for completion signals and explicit EXIT_SIGNAL
5. **Repeat** - Continue until project is complete or limits are reached

### Exit Conditions (Dual Gate)

Exit requires BOTH:
- **completion_indicators >= 2** - Heuristic detection from natural language patterns
- **EXIT_SIGNAL: true** - Explicit confirmation in the RALPH_STATUS block

### Safety Limits

- **MAX_CALLS_PER_HOUR**: 100
- **MAX_LOOP_DURATION**: 5 hours (Claude API limit)
- **Circuit Breaker**: Opens after 3 loops with no progress or 5 loops with same errors

## Project Goals

Build an autonomous development workflow where OpenClaw can:
- Take ownership of tasks and see them through to completion
- Make reasonable decisions without constant human intervention
- Report progress and ask for clarification only when needed
- Handle errors gracefully and recover when possible
