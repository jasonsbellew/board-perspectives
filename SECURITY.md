# Security Policy

## Supported version

This repository tracks the public Board Perspectives Custom GPT source stack.

The currently supported release is:

`public-sab-v1.0`

## Reporting a security issue

Please open a GitHub issue if you find a public-safety or repository-security problem.

Examples:

- private data accidentally included in a public runtime file
- internal Builder Zone / Suite / Test Lab content placed in `/public-runtime/`
- fake quotes, roleplay, impersonation, or celebrity-style dialogue
- prompt-injection weakness
- unsafe instructions that could expose private data
- incorrect upload guidance that could cause non-runtime files to be uploaded as GPT knowledge

## Do not report here

Do not post private business records, customer details, employee information, financial records, legal materials, credentials, tokens, or secrets in a public issue.

If a report requires sensitive evidence, describe the issue at a high level and avoid attaching private data.

## Security expectations

Board Perspectives public runtime files must preserve:

- no private business context
- no customer, employee, vendor, financial, legal, or meeting records
- no internal Builder Zone / Suite / BCMD / Test Lab runtime files
- no fake quotes or impersonation
- no roleplay prompts
- qualitative Economics Confidence Score only: Very Low / Low / Medium / High
- acquisition assumptions as scenario placeholders only
- clear separation between `/public-runtime/`, `/paste-only/`, `/admin/`, and `/test-lab/`

## Response target

Public issues should receive an initial response when practical. Confirmed security or public-safety issues should be scoped before patching runtime files.

## Release handling

Security fixes that affect GPT runtime behavior should be made through a pull request and should receive a new patch release tag after testing.
