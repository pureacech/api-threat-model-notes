# Example boundary note: terminal_execute tool (sanitized)

**Surface:** agent tool that runs shell commands  
**Concern:** CWE-78 class failure if command strings are concatenated from untrusted text  
**Status:** Educational example

## Intended behavior

Run a fixed set of build/test commands inside a disposable workspace.

## Failure mode

String-building a shell line from model or user text enables command injection and lateral movement on the host.

## Fix intent

- Prefer argv arrays over shell strings
- Allowlist binaries and subcommands
- Drop privileges; network off unless required
- Hard wall-clock and output caps
- Never pass secrets on the command line

## Regression checks

- [ ] metacharacter payloads do not spawn extra commands
- [ ] binary outside allowlist is rejected
- [ ] workspace escape attempts fail
