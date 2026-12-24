# Security Policy

## Repository scope

This repository preserves the retired public Board Perspectives release, `public-sab-v1.0`. The [current Board Perspectives plugin](https://servicebusinesscommand.com/gpts/board-perspectives) is private.

## Reporting a security issue

Please open a GitHub issue if you find a public-safety or repository-security problem.

Examples:

- private data accidentally included in a public reference file
- internal Builder Zone / Suite / Test Lab content placed in `/public-runtime/`
- fake quotes, roleplay, impersonation, or celebrity-style dialogue
- prompt-injection weakness
- unsafe instructions that could expose private data
- historical installation instructions presented as current guidance

## Do not report here

Do not post private business records, customer details, employee information, financial records, legal materials, credentials, tokens, or secrets in a public issue.

If a report requires sensitive evidence, describe the issue at a high level and avoid attaching private data.

## Security expectations

Board Perspectives public reference files must preserve:

- no private business context
- no customer, employee, vendor, financial, legal, or meeting records
- no internal Builder Zone / Suite / BCMD / Test Lab runtime files
- no fake quotes or impersonation
- no roleplay prompts
- qualitative Economics Confidence Score only: Very Low / Low / Medium / High
- acquisition assumptions as scenario placeholders only
- clear separation between `/public-runtime/`, `/paste-only/`, `/admin/`, and `/test-lab/`

## Response target

Public issues should receive an initial response when practical. Scope confirmed repository security or public-safety issues before changing the affected files.

## Repository fixes

Propose fixes to the public reference materials through a pull request. Record verification and preserve historical release records.
