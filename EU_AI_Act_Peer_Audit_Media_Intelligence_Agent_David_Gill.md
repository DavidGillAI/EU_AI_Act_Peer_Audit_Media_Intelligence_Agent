# EU AI Act Peer Audit: Media Intelligence Agent

**Auditor:** David Gill  
**System owner / builder:** Ioanna Renta  
**System:** Media Intelligence Agent  
**Audit basis:** Project README and written clarifications from the builder. The builder's self-audit findings were excluded until the debrief stage.  
**Date:** August 2026  
**Status:** Debrief completed — August 2026

---

# Part A: Audit Report

## 1. System summary

A user enters the name of a media outlet, and the autonomous system identifies two competing outlets and compares all three across six dimensions. It researches multiple web, news and archive sources across 30, 90 and 180-day windows. Three AI evaluators score each outlet, with Krippendorff's Alpha used to measure agreement between their ratings. The completed intelligence brief is saved to Notion, a notification is sent through Slack, and the report is emailed when a recipient address is provided.

## 2. Risk classification

The system is provisionally classified as **limited risk / transparency** under Article 50 because users interact with an AI-driven interface that generates AI-produced benchmarking reports. Nothing in the available documentation suggests an Article 5 prohibited practice or a use case listed in Annex III.

Written clarification from the builder confirms that the home screen describes the system as an autonomous AI-powered research agent. Reports have also been updated with a prominent AI-generated-content banner, a statement that no human analyst reviewed the report before delivery, an Article 50(4) methodology notice, and guidance on appropriate use. Following the debrief, the builder confirmed that machine-readable marking under Article 50(2) has been implemented: two meta tags (`ai-generated` and `ai-disclosure`) were added to the `<head>` of the HTML report viewer (`src/web/index.html`). Finding 1 is therefore fully remediated.

## 3. Role map

| Role | Entity | Key obligations or responsibilities |
|---|---|---|
| **Provider** | Ioanna Renta | Article 4 AI-literacy measures; Article 50(1) user notification; Article 50(2) machine-readable marking of generated output. |
| **Current deployer** | Ioanna Renta provisionally | Operates the deployed system under her authority. Article 50(4) may apply if she publishes reports to inform the public on matters of public interest. |
| **Possible future deployer** | An organisation using the system professionally under its authority | Responsible for its use and for applicable disclosure and editorial controls if publishing reports. |
| **Third-party vendors** | OpenAI; potentially Anthropic; Pinecone; Tavily; NewsAPI; Guardian API; Wikipedia; Wayback Machine; RSS providers; GDELT; Render; n8n; Notion; Slack; Gmail | Responsible for their respective models, data or infrastructure. Ioanna retains responsibility for the integrated system. |

The builder states that the intended users are media-industry professionals, researchers and journalism educators. Reports support competitive and editorial strategy and are intended for internal professional use, not regulated or consequential decisions. There is no built-in public-publishing mechanism.

## 4. Compliance findings

### Finding 1: Article 50 transparency measures only partially evidenced

**Severity:** Minor — **fully remediated after debrief.**
**Description:** The builder states that the home screen identifies an autonomous AI-powered research agent and that reports now contain prominent visible AI disclosures. Machine-readable marking under Article 50(2) was initially unconfirmed. Following the debrief, the builder confirmed and demonstrated that two machine-readable meta tags (`ai-generated` and `ai-disclosure`) have been added to the HTML report viewer. All Article 50 transparency measures are now in place.
**Recommended action:** Retain a sample report and the updated `index.html` as evidence of compliance. No further action required.
**Escalation needed?** No.

### Finding 2: Public distribution and editorial responsibility require a documented boundary

**Severity:** Minor.  
**Description:** Reports are intended for private professional use and the system contains no publication mechanism. A recipient may nevertheless publish a report externally. No mandatory review gate or designated editorial-responsibility role exists. The added AI label should preserve disclosure if the report is shared unchanged, but the publishing user may become responsible for Article 50(4) compliance.  
**Recommended action:** Document that reports are research aids intended for internal use. Retain the AI label in exported copies and state that any person or organisation publishing a report must consider disclosure, verification and editorial responsibility before publication.  
**Escalation needed?** No initially. Seek legal review if public-interest publication becomes an intended system use.

### Finding 3: Article 4 AI-literacy measures not documented

**Severity:** Minor.  
**Description:** The documentation demonstrates technical capability but does not record how sufficient AI literacy would be maintained for future operators or organisational deployers.  
**Recommended action:** Create a short operator SOP covering intended use, operation, capabilities, limitations, autonomous generation, absence of pre-delivery human review, AI disclosure, output verification and error escalation.  
**Escalation needed?** No. The builder can prepare and maintain the SOP.

### Parallel legal issues flagged, not assessed

Processing IP and email addresses may engage GDPR requirements. Inaccurate factual claims or scores about named media outlets may create defamation and reputational risks. Use of news APIs, archives, RSS feeds and RAG documents may engage copyright, database rights, licensing and platform terms. These issues fall outside this EU AI Act audit.

## 5. Overall recommendation

**Clear to proceed.** No prohibited or high-risk use was identified, and the available evidence does not establish a Blocking or Significant compliance failure. The project may proceed with Minor follow-up actions: confirm Article 50(2) machine-readable marking, document the intended private-use boundary and publication responsibility, and create a proportionate AI-literacy SOP. If verification confirms that a mandatory Article 50 measure is absent, the relevant finding should be upgraded to Significant and remediated promptly.

## 6. What this report is not

This report is not a legal opinion, conformity assessment or certification. Its conclusions are provisional, based on the documentation and builder representations made available, and should be verified with qualified legal counsel before the system is placed on the EU market or deployed commercially.

---

# Part B: Independent Classification and Audit Trail

## Evidence annotations

### Elements affecting classification

- A user supplies the name of a media outlet through a web interface.
- The system autonomously identifies two competitors and researches all three outlets.
- Three AI evaluators score the outlets across six dimensions.
- The pipeline produces an AI-generated intelligence brief without human input between trigger and report.
- Reports are saved to Notion; Slack is always notified; Gmail is used when a recipient is provided.

### Unclear elements identified during the first review

- Whether the interface explicitly informed users that they were interacting with AI.
- Whether reports contained visible or machine-readable AI marking.
- Whether reports remained private or were publicly published.
- Whether public reports underwent human review and who accepted editorial responsibility.
- Which person or organisation would act as deployer in a client deployment.

## First-pass classification table

| Question | Auditor's answer |
|---|---|
| Does the system fall under an Article 5 prohibited category? | No. Nothing in the description indicates a prohibited practice. |
| Does it operate in an Annex III area? | No apparent match. Media benchmarking is not itself a listed high-risk use case. |
| If Annex III applies, does it significantly influence decisions? | Not applicable. |
| Does it interact with users or generate content engaging Article 50? | Potentially yes. It has an AI-driven interface and generates text reports. |
| First-pass risk tier | Limited risk / transparency, provisionally. |
| One-sentence justification | Users interact with an AI-driven interface that generates AI-produced benchmarking reports; no Article 5 or Annex III use is identified. |

## Clarifying-questions log

Questions were submitted to Ioanna Renta in writing on 15 August 2026. Written responses were received the same day and are recorded below.

### Question 1: Interface and report disclosure

**Question:** Does the live interface inform users at first interaction that they are interacting with AI, and do reports identify their autonomous AI origin?
**Why it mattered:** It affected the Article 50(1) and output-transparency findings.
**Builder's written response (15 August 2026):** The home screen describes an autonomous AI-powered research agent, although it has no standalone disclosure banner. Reports originally lacked an explicit label. The builder has since added: a prominent AI-generated-content banner to every report immediately after the title (`src/report/generator.py`); a no-human-review statement; an Article 50(4) methodology notice (`src/report/template.py`); and a "How to Use This Report" section covering confidence flags, data currency, verification guidance, and the instruction not to present reports as human-authored analysis. Following the debrief, the builder additionally confirmed that machine-readable meta tags (`ai-generated` and `ai-disclosure`) have been added to the HTML report viewer head (`src/web/index.html`).
**Impact on audit:** Finding 1 is fully remediated. All visible and machine-readable transparency measures are now in place.

### Question 2: Intended users, decisions and distribution

**Question:** Who are the intended users, what decisions do reports support, and are reports private or public?
**Why it mattered:** Intended use affects classification, deployer identification and potential Article 50(4) application.
**Builder's written response (15 August 2026):** Intended users are media professionals, researchers and educators. Reports support competitive and editorial strategy, not regulated or consequential decisions. They are designed for internal professional use and delivered through Notion, a web viewer or email. No public-publishing mechanism exists, although a recipient could share a report externally.
**Impact on audit:** The non-Annex III classification is reinforced. Article 50(4) is treated as a conditional downstream-publication issue rather than a current intended-use failure. Builder's response accepted.

### Question 3: Review and editorial responsibility

**Question:** If a report is published publicly, would someone review and approve it, and who would accept editorial responsibility?
**Why it mattered:** It affected the Article 50(4) analysis and possible exception.
**Builder's written response (15 August 2026):** There is no mandatory human review or editorial gate before delivery. If a user publishes a report, editorial responsibility rests with that user. Guidance now advises users to verify claims and not present reports as human-authored analysis. No editorial-responsibility role is formally designated within the system. The builder acknowledged this as an appropriate finding for the audit to flag.
**Impact on audit:** Finding 2 stands as Minor. Builder accepted the recommendation to document the private-use boundary and downstream publication responsibilities.

---

# Part C: Debrief Record

## Auditor presentation

**Date:** Saturday, August 2026
**Summary presented:** All three findings presented to the builder. Classification of limited risk / transparency explained and justified. Machine-readable marking gap (Finding 1) and operator SOP gap (Finding 3) highlighted as the two findings not caught by the self-audit.

## Builder response

**The builder accepts all three findings without reservation.**

The builder accepted all three findings without challenge. The table below records the correction status for each finding as of the debrief date.

| Finding | Accepted? | Corrected? | Extent of correction |
|---|---|---|---|
| Finding 1 — Article 50(2) machine-readable marking | Yes | Yes — fully resolved | Two machine-readable meta tags (`ai-generated` and `ai-disclosure`) added to `src/web/index.html` immediately after the debrief. Combined with the visible banner already in `src/report/generator.py` and the Article 50(4) notice in `src/report/template.py`, all Article 50 transparency measures are now in place. |
| Finding 2 — Public distribution and editorial responsibility boundary | Yes | Partially resolved | The AI-generated content label and "How to Use This Report" section already in place provide the user with clear guidance. A formal written policy documenting the private-use boundary and downstream publication responsibilities has not yet been drafted. This remains an open follow-up action. |
| Finding 3 — Article 4 AI literacy measures not documented | Yes | Not yet resolved | No operator SOP has been drafted. This is acknowledged as a follow-up action. A short SOP covering intended use, capabilities, limitations, absence of pre-delivery human review, AI disclosure, output verification, and error escalation will be produced before any organisational deployment. |

No corrections were raised to the audit findings or the classification.

## Classification comparison

| Assessment | Classification | Reasoning |
|---|---|---|
| David's independent audit | Limited risk / transparency | Article 50 applies; AI-driven interface generates AI-produced benchmarking reports; no Article 5 or Annex III use identified. |
| Ioanna's self-audit | Minimal risk (revised to limited risk / transparency after debrief) | Same underlying analysis -- Article 50 gap identified -- but initially underweighted in the classification label. |

**Agreement:** Both audits reached the same underlying analysis. The difference was only in the classification label. After discussion, the builder accepted limited risk / transparency as the more precise framing. A system that triggers Article 50 obligations is more accurately described as limited risk / transparency than minimal risk, even when the practical obligations are the same.

## Gap-list comparison

**Findings caught by both reviews:** Article 50(4) visible AI-generated content label missing from report outputs; absence of mandatory human review before delivery; GDPR email collection gap (flagged as parallel legal issue by both).

**Finding caught by the self-audit but missed externally:** GDPR email collection gap was developed as a full finding in the self-audit (Gap 3) with a specific remediation. David noted it as a parallel legal issue but did not assess it in detail. The self-audit also identified output monitoring (Gap 4) which did not appear in David's audit.

**Finding caught externally but missed by the self-audit:** Two findings. First, Article 50(2) machine-readable marking -- the self-audit remediation added a visible banner but did not implement machine-readable metadata tags. This was caught by David applying the Article 50(2) text literally. Remediated immediately after the debrief. Second, Article 4 AI literacy -- the absence of a documented operator SOP was not identified in the self-audit.

## Joint closing note

A self-audit gives the builder command of the technical detail but narrows the field of view -- you see the system as you designed it, not as an external reviewer or regulator would encounter it. The peer audit in this case caught the machine-readable marking gap precisely because the external reviewer applied the Article 50(2) text literally, without assuming that a visible banner was sufficient. The most useful outcome of a paired audit is not confirming what both reviewers already agreed on -- it is the small, specific gap that only fresh eyes catch.

On the Media Intelligence Agent specifically: both audits identified the same compliance issues and reached the same practical conclusions, but framed the classification differently. The self-audit said minimal risk with a light transparency consideration; the peer audit said limited risk / transparency. The debrief revealed that this was not a disagreement about the regulation -- it was a difference in how prominently to weight an obligation that both auditors had found. A system that triggers Article 50 is more precisely described as limited risk / transparency, and the builder accepts that framing. The correction was a label, not a finding -- which is itself a useful signal: when builder and external auditor agree on the gaps but disagree on the tier, the underlying compliance work is sound and the discussion is about precision, not substance.
