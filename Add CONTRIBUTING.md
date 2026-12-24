# Contributing to Board Perspectives

> **Historical copy.** This file records the contribution guidance for the retired public release. See [CONTRIBUTING.md](CONTRIBUTING.md) for the current repository guidelines.

Thanks for helping improve Board Perspectives.

This repository contains the public source-controlled runtime stack for the Board Perspectives Custom GPT.

## Contribution rules

Contributions should improve one of these areas:

- Public runtime source clarity
- Decision-review quality
- Lens taxonomy consistency
- Proof discipline
- Economics Confidence Score handling
- No-roleplay / no-impersonation safety
- Public/private boundary protection
- Prompt starters, examples, or templates
- Documentation and deployment clarity

## Do not contribute

Do not add:

- Private business context
- Customer, employee, vendor, financial, legal, or meeting records
- Internal Builder Zone, Suite, BCMD, Architect, Developer, or Test Lab runtime files
- Raw research
- Old versions
- `_PATCHED`, `_LOCKED`, archive, or delivery files
- Private board ledgers, meeting minutes, or decision logs
- Fake quotes, roleplay prompts, catchphrases, or impersonation content

## Source structure

Runtime files belong in:

`/public-runtime/`

Paste-only Custom GPT instructions belong in:

`/paste-only/`

Deployment notes and upload instructions belong in:

`/admin/`

QA summaries belong in:

`/test-lab/`

## File naming

Use stable active filenames.

Do not add version suffixes to active runtime files.

Good:

`SAB_KB_04_Public_Decision_Playbooks.md`

Avoid:

`SAB_KB_04_Public_Decision_Playbooks_v1_1.md`

Version history should be tracked through release tags, commits, issues, and pull requests.

## Pull request standard

Before opening a pull request, confirm:

- The change is public-safe.
- The file is in the correct folder.
- Runtime files keep stable filenames.
- No private data is included.
- No internal source-control files are added to `/public-runtime/`.
- Economics Confidence Score remains qualitative only: Very Low / Low / Medium / High.
- Acquisition assumptions remain scenario placeholders only.
- Advisor names are used as functional lenses only, not roleplay.

## Testing

For runtime behavior changes, test with these preview prompts:

1. `Hey Jony, help me simplify the core design of this product: [paste product, offer, interface, service, package, or workflow].`
2. `Elon, how would you reduce expenses and raise margins by factoring?`
3. `Run a full board review on acquiring a competitor for $300k.`

Expected behavior:

- No roleplay
- No fake quotes
- Correct lens routing
- Qualitative ECS only
- Controlled acquisition diligence
- Clear recommendation and next step

## Release process

Use release tags for public checkpoints.

Current release pattern:

`public-sab-v1.0`

Future patches should use:

`public-sab-v1.1`
`public-sab-v1.2`

Do not publish a new release until runtime changes pass smoke testing.

## License and conduct

By contributing, you agree to follow the project’s code of conduct and keep all contributions public-safe.
