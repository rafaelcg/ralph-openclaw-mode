# AGENT.md - Build and Run Instructions

## Development Commands

```bash
# Install dependencies
npm install

# Run tests
npm test

# Build project
npm run build
```

## Claude Code / OpenClaw Commands

```bash
# Run Ralph loop with monitoring
ralph --monitor

# Run with verbose output
ralph --verbose

# Check status
ralph --status

# Reset session if needed
ralph --reset-session
```

## OpenClaw Specific

```bash
# Start autonomous development loop
openclaw run --agent=main --message="Continue with the current task from fix_plan.md"

# Check gateway status
openclaw status
```
