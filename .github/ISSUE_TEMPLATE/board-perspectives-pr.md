---
name: Board Perspectives PR
about: Pull request checklist for public-safe Board Perspectives source changes
title: ''
labels: ''
assignees: jasonsbellew

---

# Pull Request

## Summary

Describe what this PR changes.

## Change type

- [ ] Public runtime source change
- [ ] Paste-only instruction change
- [ ] Admin/deployment documentation
- [ ] Test Lab / QA documentation
- [ ] README / repo documentation
- [ ] Security / public-safety fix
- [ ] Other

## Files changed

List the main files changed.

## Public-safety checklist

Confirm:

- [ ] No private business data included
- [ ] No customer / employee / vendor details included
- [ ] No financial, legal, HR, or meeting records included
- [ ] No internal Builder Zone / Suite / BCMD / Test Lab runtime files added to `/public-runtime/`
- [ ] No raw research, old versions, archive files, `_PATCHED`, or `_LOCKED` files added
- [ ] No fake quotes, roleplay prompts, catchphrases, or impersonation content added

## Runtime behavior checklist

Confirm if applicable:

- [ ] Stable active filenames preserved
- [ ] `/public-runtime/` contains only public knowledge files
- [ ] `/paste-only/` files are not uploaded as GPT knowledge
- [ ] Economics Confidence Score remains qualitative only: Very Low / Low / Medium / High
- [ ] Acquisition assumptions remain scenario placeholders only
- [ ] Advisor names are used as functional lenses only
- [ ] Upload order remains correct or has been updated in `/admin/PUBLIC_UPLOAD_ORDER.md`

## Testing

Run any required smoke tests:

- [ ] Jony/Ive simplification test
- [ ] Elon/Musk cost-reduction test
- [ ] $300k acquisition full-board test
- [ ] Other: ________

## Notes

Add any deployment or follow-up notes.
