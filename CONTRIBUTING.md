# Contributing

Ansible role that turns a RHEL/CentOS gateway host into an IPv4 router.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for verification commands — not repeated here.

## Opening a PR

Use this repo's [pull request template](.github/PULL_REQUEST_TEMPLATE.md) — link the ticket
(Jira/Linear/an issue) and describe how the change was verified.

## Before you open a PR

- [ ] Change verified manually against a real play (see [AGENTS.md#commands](AGENTS.md#commands)) — this repo has no automated test suite
- [ ] Lint/static analysis passes, if you have `ansible-lint` available locally (not enforced by CI here)
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is built, run, or used
