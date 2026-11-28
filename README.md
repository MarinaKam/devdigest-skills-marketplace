# DevDigest review skills — plugin marketplace

A Claude Code plugin marketplace with one plugin, `api-contract-review`
(version 1.0.0). The plugin packs the four API contract skills written for the
DevDigest L02 homework, so they work in any repository, not only in the one
where they were written.

| Skill | What it checks |
|---|---|
| `breaking-change` | removed or renamed routes, fields and parameters; new required input; tighter validation |
| `response-schema` | removed, renamed or retyped response fields; changed status codes and error bodies |
| `semver-discipline` | the version bump a contract change needs |
| `deprecation-policy` | deprecate before removing, with a replacement and a removal date |

## Install

In a Claude Code session:

```text
/plugin marketplace add MarinaKam/devdigest-skills-marketplace
/plugin install api-contract-review@devdigest-review-skills
```

The skills are then available as `/api-contract-review:breaking-change` and so on,
and Claude picks them up by their descriptions.

## Check

```bash
claude plugin validate ./plugins/api-contract-review
claude plugin validate ./
claude plugin list
```

## Update

Bump `version` in `plugins/api-contract-review/.claude-plugin/plugin.json`,
push, and run `/plugin marketplace update devdigest-review-skills`.
