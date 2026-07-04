# Board Perspectives

Board Perspectives is a synthetic advisory board and decision pressure‑testing system that helps decision‑makers classify decisions, apply advisor‑style lenses, challenge assumptions, quantify economics, set proof gates, synthesize recommendations, capture dissent, and record decisions.

## Folder map

```
board-perspectives/
├── public-runtime/
│   ├── SAB_OS_00_Public_Source_Index_Authority_Map.md
│   ├── SAB_GOV_01_Public_Board_Governance_Charter.md
│   ├── SAB_INST_01_Public_Full_GPT_Instructions.md
│   ├── SAB_KB_01_Public_Advisor_Lens_Profiles.md
│   ├── SAB_KB_02_Public_Advisor_Frameworks.md
│   ├── SAB_KB_03_Public_Advisor_Selection_Matrix.md
│   ├── SAB_KB_04_Public_Decision_Playbooks.md
│   ├── SAB_KB_05_Public_Evidence_And_Proof_Guide.md
│   ├── SAB_WF_01_Public_Board_Meeting_Workflow.md
│   ├── SAB_PRM_01_Public_Prompt_Library.md
│   ├── SAB_PRM_02_Public_Conversation_Starters.md
│   ├── SAB_OUT_01_Public_Output_Templates.md
│   ├── SAB_OUT_02_Public_Board_Ledger_Templates.md
│   ├── SAB_EX_01_Public_Example_Board_Reviews.md
│   └── SAB_QA_01_Public_Response_Safety_And_Accuracy_Checklist.md
├── paste-only/
│   └── SAB_INST_02_Public_Compressed_GPT_Instructions.md
├── admin/
│   ├── PUBLIC_UPLOAD_ORDER.md
│   └── DEPLOYMENT_NOTES.md
└── test-lab/
    └── TEST_LAB_QA_SUMMARY.md
```

## Public runtime

The `public-runtime/` folder contains the fifteen knowledge files that power the public Board Perspectives Custom GPT. These files must be uploaded in order; see `admin/PUBLIC_UPLOAD_ORDER.md`. Do not rename them or add version suffixes.

## Paste‑only instructions

The `paste-only/` folder contains `SAB_INST_02_Public_Compressed_GPT_Instructions.md`. This file is **paste‑only** and should be pasted into the Custom GPT Instructions field in the builder. **Do not upload it as knowledge**.

## Do‑not‑upload list

Do not upload any of the following into the public runtime:

- Test Lab handoff packets
- Decision logs or board ledgers with private data
- Change logs or audit notes
- Internal research or private context
- Internal Suite/BCMD/Architect/Developer files
- Old versions or duplicate exports
- Archive files or build artifacts
- Private connectors or meeting minutes
## Wiki / Deployment Guide

See the public GPT deployment guide here:

[Board Perspectives Public GPT Deployment Guide](https://github.com/jasonsbellew/board-perspectives/wiki/Board-Perspectives-Public-GPT-Deployment-Guide)

## Current release

`public-sab-v1.0` — first public runtime release (2026‑07‑04). See `admin/DEPLOYMENT_NOTES.md` for details.
