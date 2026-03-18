# Vulnerability Research Pipeline

Multi-agent vulnerability research pipeline using Claude Code agent teams.

## Architecture

- **master** (`.claude/agents/master.md`): Orchestrates the pipeline — recon, hunt, verify, report
- **vuln-hunter** (`.claude/agents/vuln-hunter.md`): Hunts for vulnerabilities by class, writes PoCs
- **verifier** (`.claude/agents/verifier.md`): Independently reproduces and validates findings

All agents use Opus.

## Usage

Start Claude Code and provide a target repository:

```
Clone and research https://github.com/org/repo for security vulnerabilities.
```

The master agent will:
1. Clone the repo and run reconnaissance
2. Spawn parallel vuln hunters by vulnerability class
3. Spawn parallel verifiers to reproduce findings
4. Produce a consolidated VULN-REPORT.md

## Output

- `/tmp/pocs/{hunter-name}/` — PoC code from each hunter
- `/tmp/verified/{verifier-name}/` — Verification artifacts
- `./VULN-REPORT.md` — Final consolidated report

## Configuration

Requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` environment variable.
