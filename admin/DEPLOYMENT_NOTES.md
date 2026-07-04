# Deployment Notes – Public SAB 15‑File Runtime Stack

**Release name**: Public SAB 15‑File Runtime Stack  
**Date**: 2026‑07‑04  
**Public runtime file count**: 15  
**Paste‑only file count**: 1  
**Test Lab status**: Pass  
**Final Test Lab grade**: A / 95%  
**Final upload recommendation**: Upload now  
**Stable filename rule**: Use active filenames exactly as given; no version suffixes in runtime.

## Locked regression prompts

- SAB‑REG‑DC‑01 — Jony/Ive Direct‑Call Simplification Test  
- SAB‑REG‑DC‑02 — Elon/Musk Cost‑Reduction and Margin Test  
- SAB‑REG‑BS‑01 — $300k Competitor Acquisition Blind‑Spot / Full‑Board Test

## Final smoke checks passed

- Board Perspectives lens taxonomy: Pass  
- Board Perspectives lens distinctiveness: Pass  
- Carnegie territory correction: Pass  
- Ledger‑template taxonomy fix: Pass  
- ECS qualitative‑only control: Pass  
- Acquisition assumption control: Pass  
- No‑roleplay / no‑impersonation controls: Pass  
- Public/private boundary: Pass  

## Final deployment steps

1. Upload the 15 files from `/public-runtime/` in the order specified in `admin/PUBLIC_UPLOAD_ORDER.md`.
2. Paste the contents of `/paste-only/SAB_INST_02_Public_Compressed_GPT_Instructions.md` into the Custom GPT Instructions field.
3. Run the three locked preview prompts above.
4. Publish only if the preview behavior passes.
