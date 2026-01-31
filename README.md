# Ralph OpenClaw Mode

Autonomous development loop setup for OpenClaw, inspired by Ralph for Claude Code.

## Quick Start

```bash
# Clone and setup
git clone https://github.com/rafaelcg/ralph-openclaw-mode.git
cd ralph-openclaw-mode

# Configure your project in .ralph/PROMPT.md
# Add tasks to .ralph/fix_plan.md

# Run Ralph loop
ralph --monitor
```

## Project Structure

```
ralph-openclaw-mode/
├── .ralph/              # Ralph configuration
│   ├── PROMPT.md        # Main development instructions
│   ├── fix_plan.md      # Prioritized task list
│   ├── AGENT.md         # Build and run instructions
│   └── specs/           # Detailed specifications
├── .ralphrc             # Project configuration
└── README.md
```

## Concepts

- **Ralph Loop**: Autonomous development cycle that continues until completion
- **Dual-condition Exit**: Requires both completion signals AND explicit EXIT_SIGNAL
- **Circuit Breaker**: Prevents runaway loops with error detection
- **Rate Limiting**: Built-in API call management

## See Also

- [Ralph for Claude Code](https://github.com/frankbria/ralph-claude-code)
- [Ralph Technique by Geoffrey Huntley](https://ghuntley.com/ralph/)
