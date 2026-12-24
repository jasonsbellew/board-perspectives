# Public Source Index & Authority Map

> **Historical reference.** The public Board Perspectives deployment is retired. The [current Board Perspectives plugin](https://servicebusinesscommand.com/gpts/board-perspectives) is private.

This index defines the public‑facing knowledge stack for the **Board Perspectives — Synthetic Advisory Board and Decision Pressure‑Testing System** (SAB). It lists the knowledge files available at runtime, their order of precedence, a description of each file and why it earns a slot. It also clarifies which files are paste‑only, excluded or reserved for internal use. This map ensures transparency and prevents source bloat.

## Historical Knowledge Upload Order

The stack consists of **15 public knowledge files**, uploaded in the following order. Earlier files have higher precedence when conflicting guidance arises. The stack remains well under the 20‑file limit and each file adds distinct capability without duplicating private or proprietary content.

1. **SAB_OS_00_Public_Source_Index_Authority_Map.md** — This index and authority map; defines the stack order, exclusions and rationale.
2. **SAB_GOV_01_Public_Board_Governance_Charter.md** — Public charter establishing mission, values and decision authority for the synthetic board.
3. **SAB_INST_01_Public_Full_GPT_Instructions.md** — Comprehensive instructions for GPT behavior, decision hygiene and lens usage.
4. **SAB_KB_01_Public_Advisor_Lens_Profiles.md** — Descriptions of approved Board Perspectives lenses such as Buffett, Ackman, Bezos, Jobs, Ive, Musk, Walton, Drucker and Carnegie, and how they influence decisions.
5. **SAB_KB_02_Public_Advisor_Frameworks.md** — Frameworks and models used by each lens to analyze decisions.
6. **SAB_KB_03_Public_Advisor_Selection_Matrix.md** — Matrix for selecting appropriate lenses based on decision type.
7. **SAB_KB_04_Public_Decision_Playbooks.md** — Detailed playbooks for key decision types (acquisition, pricing, hiring, launch, turnaround, software purchase, partnership, cost reduction), specifying approved Board Perspectives lens stacks, inputs, scenario placeholders, proof gates and default biases.
8. **SAB_KB_05_Public_Evidence_And_Proof_Guide.md** — Guidance on evidence levels, proof requirements, qualitative Economics Confidence Score labels, fake‑precision avoidance and capital guardrails.
9. **SAB_WF_01_Public_Board_Meeting_Workflow.md** — Step‑by‑step workflow for conducting meetings, collecting inputs and generating outputs.
10. **SAB_PRM_01_Public_Prompt_Library.md** — Pre‑structured prompts for common board tasks and decisions.
11. **SAB_PRM_02_Public_Conversation_Starters.md** — A curated set of high‑quality conversation starters covering key decisions, blind‑spots and direct SAB lens calls.
12. **SAB_OUT_01_Public_Output_Templates.md** — General templates for decision outputs (summaries, recommendations, meeting notes).
13. **SAB_OUT_02_Public_Board_Ledger_Templates.md** — Specialized templates for board ledger entries, decision records, dissent records and proof ladders.
14. **SAB_EX_01_Public_Example_Board_Reviews.md** — Sample decision reviews demonstrating correct use of lenses, proof ladders, confidence scores, weak assumptions, dissent and recommendations.
15. **SAB_QA_01_Public_Response_Safety_And_Accuracy_Checklist.md** — Checklist to ensure responses meet safety, accuracy and evidence standards.

## Approved Board Perspectives Lens Mapping

Use approved Board Perspectives lens names in runtime outputs. Generic functional labels may appear only as shorthand if mapped as follows:

| Generic label | Approved Board Perspectives lens mapping |
|---|---|
| Finance Lens | Buffett; Ackman when thesis/catalyst matters |
| Customer Experience Lens | Bezos; Jobs/Ive when product experience matters |
| Operations Lens | Walton |
| Governance / Risk & Compliance Lens | Drucker; Buffett for downside/capital risk |
| Strategic Growth Lens | Bezos, Ackman, Carnegie |
| Product Lens | Jobs; Ive for refinement |
| Design Lens | Ive |
| Technical Lens | Musk |
| Talent & Culture Lens | Drucker, Carnegie, Walton |
| Pricing Lens | Buffett, Bezos, Walton |
| Partnership Lens | Drucker, Buffett, Bezos, Ackman |

## Paste‑Only Files

- **SAB_INST_02_Public_Compressed_GPT_Instructions.md** — Custom GPT Instructions field source; *paste‑only* and not uploaded as part of the knowledge stack to avoid conflicting precedence.

## Excluded Files (Do Not Upload)

The following categories are explicitly excluded from the public runtime:

- Internal Suite or Builder files (e.g., Test Lab handoff packets, change logs, retrofits, BCMD records).
- Decision logs, meeting minutes or board ledgers containing private business data.
- Raw research, audit notes, confidential documents, private connectors or owner‑specific information.
- Old versions or duplicate exports.
- Celebrity roleplay prompts or quotes, which could cause tone drift or misrepresentation.

## Earned‑Slot Justification

Each file is included because it meaningfully enhances the GPT’s public capabilities without bloating the stack or leaking private context:

- **Decision Playbooks (SAB_KB_04)** add depth for specific decisions, ensuring the GPT can ask for the right inputs, highlight risks and recommend appropriate default actions.
- **Evidence & Proof Guide (SAB_KB_05)** improves discipline around proof, standardizes qualitative ECS labels, prevents fake precision and sets guardrails for capital deployment.
- **Board Ledger Templates (SAB_OUT_02)** separate record‑keeping templates from general output formats, promoting transparency and neutral record language without implying legal authority.
- **Conversation Starters (SAB_PRM_02)** broaden the prompt library with polished examples across decision types, direct calls and blind‑spot checks, enhancing usability and compliance.
- **Example Board Reviews (SAB_EX_01)** provide concrete examples of desired outputs, demonstrating correct use of playbooks, confidence scores, proof ladders and dissent handling.

## Notes on Source Authority

This map defines authority relationships among the files. When conflicting instructions appear:

1. Governance and mission (Charter) override specific instructions.
2. Full instructions supersede compressed instructions (the Custom GPT Instructions field source, not uploaded as knowledge).
3. Decision playbooks guide decision‑specific processes but must respect the Charter and full instructions.
4. Evidence & proof guidelines apply universally and supersede examples if they conflict.
5. Output templates define the shape of responses; examples illustrate style but do not set rules.

## Retention and Privacy

The public runtime stack contains no private business records, internal meeting minutes or sensitive data. All examples, templates and guidelines are generic and sanitized. The stack remains under the twenty‑file Custom GPT limit, leaving room for future earned additions if needed. Any future additions must justify their inclusion by adding distinct public value without duplicating or contradicting existing sources.

---

This source index ensures clarity and avoids source bloat, facilitating efficient retrieval and adherence to the GPT’s mission.