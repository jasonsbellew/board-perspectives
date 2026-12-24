# Contributing to Board Perspectives

Thanks for helping improve Board Perspectives.

This repository preserves the public reference materials from the retired Board Perspectives release. The [current Board Perspectives plugin](https://servicebusinesscommand.com/gpts/board-perspectives) is private.

## Contribution rules

Contributions should improve one of these areas:

- Public reference material clarity
- Decision-review quality
- Lens taxonomy consistency
- Proof discipline
- Economics Confidence Score handling
- No-roleplay / no-impersonation safety
- Public/private boundary protection
- Prompt starters, examples, or templates
- Documentation and release history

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

The original public runtime files are in:

`/public-runtime/`

Historical Custom GPT instructions are in:

`/paste-only/`

Retired deployment notes and upload-order records are in:

`/admin/`

Historical QA summaries are in:

`/test-lab/`

## File naming

Keep existing reference filenames stable. Track versions through Git history.

Good:

`SAB_KB_04_Public_Decision_Playbooks.md`

Avoid:

`SAB_KB_04_Public_Decision_Playbooks_v1_1.md`

Version history should be tracked through release tags, commits, issues, and pull requests.

## Pull request standard

Before opening a pull request, confirm:

- The change is public-safe.
- The file is in the correct folder.
- Reference files keep stable filenames.
- No private data is included.
- No internal source-control files are added to `/public-runtime/`.
- Economics Confidence Score remains qualitative only: Very Low / Low / Medium / High.
- Acquisition assumptions remain scenario placeholders only.
- Advisor names are used as functional lenses only, not roleplay.

## Testing

Verify that changed references resolve and that historical records remain clearly labeled. The following smoke tests are preserved from the July 2026 public release:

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

## Release history

The original public release used the tag `public-sab-v1.0`. Preserve the tag and test results as part of the release record.

## License and conduct

By contributing, you agree to follow the project’s code of conduct and keep all contributions public-safe.
