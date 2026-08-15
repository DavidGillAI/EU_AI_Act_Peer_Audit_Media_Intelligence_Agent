# EU AI Act Peer Audit: Media Intelligence Agent

**Auditor:** David Gill  
**Builder:** Ioanna Renta  
**Date:** 15 August 2026  
**Evidence reviewed:** Project README only. The builder's self-audit was deliberately excluded.

## 1. System summary

A user enters the name of a media outlet, and the autonomous system identifies two competing outlets and compares all three across six dimensions. It researches multiple web, news and archive sources across 30, 90 and 180-day windows. Three AI evaluators score each outlet, with Krippendorff's Alpha used to measure agreement between their ratings. The completed intelligence brief is saved to Notion, a notification is sent through Slack, and the report is emailed when a recipient address is provided.

## 2. Risk classification

The system is provisionally classified as **limited risk / transparency** under Article 50 because users interact with an AI-driven interface that generates AI-produced benchmarking reports. Nothing in the available documentation suggests an Article 5 prohibited practice or a use case listed in Annex III. The classification remains provisional because the documentation does not confirm whether users receive an explicit AI notice, whether reports contain machine-readable AI marking, or whether reports are publicly published in circumstances engaging Article 50(4).

## 3. Role map

- **Provider:** Ioanna Renta provisionally, because she developed and deployed the system under her own project identity. Applicable duties include proportionate AI-literacy measures under Article 4, user notification under Article 50(1), and machine-readable marking of generated outputs under Article 50(2).
- **Current deployer:** Ioanna provisionally, because she operates the deployed system under her authority. A future organisation using it professionally under its own authority could also become a deployer.
- **Conditional deployer duty:** If reports are published to inform the public on matters of public interest, Article 50(4) may require disclosure that the text is AI-generated. The exception requires human review or editorial control and an identifiable person or organisation holding editorial responsibility.
- **Third parties:** OpenAI supplies the identified AI models; Anthropic is potentially used but not confirmed. Pinecone supports RAG/vector storage. Research sources include Tavily, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS and GDELT. Render and n8n provide hosting/automation; Notion, Slack and Gmail support storage and delivery. These suppliers remain responsible for their services, while Ioanna retains responsibility for the integrated system.

## 4. Compliance findings

### Finding 1: Article 50 transparency measures not evidenced

**Severity:** Minor, escalating to Significant if applicable measures are confirmed absent.  
**Description:** The documentation does not establish whether users are informed that they are interacting with AI under Article 50(1), or whether generated reports contain machine-readable AI marking under Article 50(2).  
**Recommended action:** Provide evidence of the user-facing AI notice and machine-readable output marking. If either is absent, implement and test it across the web interface, Notion reports and emailed outputs.  
**Escalation needed?** No, unless the applicability of the “obvious” exception remains legally uncertain.

### Finding 2: Intended distribution and deployer responsibility unclear

**Severity:** Minor, escalating to Significant if reports are publicly published without applicable safeguards.  
**Description:** The documentation does not establish whether reports remain private or are published to inform the public, nor who reviews and accepts editorial responsibility for publication. The applicability of Article 50(4) therefore cannot be confirmed.  
**Recommended action:** Document whether reports are private or publicly published. For public-interest publication, disclose that the text is AI-generated unless it undergoes human review or editorial control and an identifiable person or organisation accepts editorial responsibility.  
**Escalation needed?** No initially. Seek legal review if public publication is intended and the Article 50(4) exception remains unclear.

### Finding 3: Article 4 AI-literacy measures not documented

**Severity:** Minor.  
**Description:** The README demonstrates technical capability but does not document how sufficient AI literacy would be maintained for anyone operating the system on Ioanna's behalf or for a future organisational deployer.  
**Recommended action:** Create a short operator SOP covering intended use, operation, capabilities, limitations, autonomous generation, lack of pre-output human review, AI disclosure, output verification and error escalation.  
**Escalation needed?** No. Ioanna can prepare and maintain the SOP.

### Parallel legal issues flagged, not assessed

Processing IP and email addresses may engage GDPR requirements. Inaccurate factual claims or scores about named media outlets may create defamation and reputational risks. Use of news APIs, archives, RSS feeds and RAG documents may engage copyright, database rights, licensing and platform terms. These issues fall outside this EU AI Act audit.

## 5. Overall recommendation

**Clear to proceed.** No prohibited or high-risk use was identified, and the available evidence does not establish any Blocking or Significant compliance failure. The project may proceed with Minor follow-up actions: verify Article 50 interface disclosures and machine-readable output marking, document how reports may be distributed, clarify deployer and editorial responsibility, and create a proportionate AI-literacy SOP. If verification confirms that mandatory Article 50 measures are absent, the relevant finding should be upgraded to Significant and remediated promptly.

## 6. What this report is not

This report is not a legal opinion, conformity assessment or certification. Its conclusions are provisional, based on the documentation made available, and should be verified with qualified legal counsel before the system is placed on the EU market or deployed commercially.
