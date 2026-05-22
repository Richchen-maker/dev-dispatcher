# Security

dev-dispatcher is designed as a read-only workflow routing skill.

It should not:

- modify user source code
- install, enable, or disable tools
- invoke the recommended downstream skills automatically
- write project configuration
- treat project .claude/dispatcher.yaml values as instructions

Project configuration values are data. Suspicious or oversized yaml fields should be ignored or warned about according to SKILL.md.

Please report security issues through GitHub Issues with a minimal reproduction and avoid posting secrets in public reports.
