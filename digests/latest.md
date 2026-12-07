# AI-SPM Competitor Digest — 2026-12-07

## Top of the day
CrowdStrike has aggressively expanded its AI-agent security footprint by launching an "AI Kill Switch" and securing integrations with Anthropic's Claude Cowork, directly challenging Varonis’s wedge of agent blast-radius visibility and control. Simultaneously, Palo Alto Networks is leveraging the "90% of AI apps are unsecured" narrative to position its Cortex XDR for desktop agent security, signaling a race to define the standard for agent containment before our acquisition by Proofpoint closes.

## Events

### CrowdStrike — Launches "AI Kill Switch" and Claude Cowork Integration
- **What changed:** CrowdStrike announced an "AI Kill Switch" feature to take control when AI agents go rogue and confirmed a security integration with Anthropic's Claude Cowork to secure AI agents operating within that environment.
- **Why it matters:** This is a direct displacement risk to our core value proposition. By offering a "kill switch" (reactive containment) and embedding into a major agent platform (Claude Cowork), CrowdStrike is positioning itself as the primary runtime control layer for agents. We must emphasize that a kill switch is insufficient without prior visibility into *what data* the agent can access (blast radius) and proactive least-privilege enforcement, which is our differentiator.
- **Source:** CrowdStrike.com — https://news.google.com/rss/articles/CBMigwFBVV95cUxPZm9zXzc2UzdhNUF6blpncFJJYy1KNndNdlpLSEhzb2dCT1ZGYlBnZ29scGlnaU10SzhyN2JFM2l5VXRvYjJXQjRfYmNfamhWZ0RJWG40TFRLOGlKSlVvUkxPNDlmRGJ1OEQ3V0dRNm9ScmFfd2Z0VXZmSEtGVnNNUmE1NA
- **Confidence:** high

### Palo Alto Networks — Cortex XDR Integration with Claude Cowork
- **What changed:** Palo Alto Networks announced a new Cortex XDR integration with Claude Cowork to secure desktop AI agents, citing that these agents operate outside traditional endpoint controls.
- **Why it matters:** PANW is moving to own the "desktop agent" security narrative. Their focus on endpoint controls (XDR) contrasts with our data-centric approach. In deals where customers are deploying desktop agents, PANW will pitch endpoint visibility. We must counter by highlighting that endpoint visibility does not equal data visibility; we need to show that an agent on the endpoint can still access sensitive data across the enterprise if data permissions are not strictly enforced.
- **Source:** Palo Alto Networks Blog — https://www.paloaltonetworks.com/blog/2026/11/new-cortex-xdr-integration-with-claude-cowork-secures-desktop-ai-agents/
- **Confidence:** high

### Proofpoint — Publishes Content on "Semantic Privilege Escalation" and Agent Attack Surfaces
- **What changed:** Proofpoint published two articles: one defining "Semantic Privilege Escalation" as an AI security threat invisible to traditional access controls, and another contrasting AI agent behavior/attack surfaces with traditional applications.
- **Why it matters:** As our pending acquirer, Proofpoint is actively shaping the market narrative around AI agent risks. Their framing of "semantic privilege escalation" aligns closely with our blast-radius concept. This is a positive signal for our integration story, as it validates the problem space we solve. However, we must ensure our SE team is aligned with this new terminology to avoid messaging conflicts during the transition period.
- **Source:** Proofpoint — https://news.google.com/rss/articles/CBMiwwFBVV95cUxOeXRZa1VoZU8tejlyTUgyeExzbGtnamZyNnpKUmZzQUhKNUFHZ0RIYms4VmNuczNraGNKaXZiNl9adFRnLUVwQV9OTWJYWUk1MmVETUxsUm9mRXlQRENNa1RVVl85clJwdk1DbDd6bjdELXJQNXpPM0xxUHFlaHRqbFQtLW9QQURSbVZsN256dXFpeXVsNEljLTM5T0VJY0xSYXJHZmx6R3BLcFlxN2E3MldaS1lHRDBPbFhsTF9pOEliUmM
- **Confidence:** high

### HiddenLayer — Raises $100M Series B for AI Agent Security Platform
- **What changed:** HiddenLayer raised a $100M Series B to expand its AI Agent Security Platform.
- **Why it matters:** Significant capital injection into a direct competitor in the AI-SPM space. HiddenLayer is likely to accelerate product development and sales motion. We need to monitor their specific focus on agent data access vs. model security, as they may be pivoting toward the data-centric wedge we own.
- **Source:** Unite.AI — https://news.google.com/rss/articles/CBMilgFBVV95cUxOUEVHaV9IUXQ1RHZlaElzUENWeC0wMGJSNXBuXzNxTDJhY21DSGRMSWx4Q182czFUUmVpUWw3VGhlaUI0d0gzMTdEMXlpc3Q1TVBuSDBqRnJQZWU5M2xnMFp5TkZwREFmbzh4REJ4dF9BcUpHX3FBSl80bDVQRnQ0VTAyUVdlWlN3LURyeFBqbE5jd04xUmc
- **Confidence:** high

### Zscaler — Case Study: Inter Bank Uses Zscaler DSPM, DLP & AI-SPM
- **What changed:** Zscaler published a case study detailing how Inter Bank secured 33PB of data using Zscaler DSPM, DLP, and AI-SPM.
- **Why it matters:** Zscaler is bundling AI-SPM into its broader data security suite for enterprise customers. This is a displacement risk in deals where customers are already invested in Zscaler’s data stack. We must highlight the depth of our agent-specific visibility and least-privilege enforcement compared to Zscaler’s broader, potentially less granular, AI-SPM offering.
- **Source:** Zscaler — https://news.google.com/rss/articles/CBMisAFBVV95cUxNcFVWUTF1MklmZzJ3YWstckJzV2hfdmJtbVBydTMya3VLOGhhZ0pZOXEwSHVobDVWYkxZNlFuMnJuQmZHVVktY1JUOXZyZk43UHZjUUpDS0Nac0M1ZEd0LXJ2Y3E2WGtVZk1CeWFCWVRWVmxTUFdxNU9XMnpKTVcwSEc2clFndzBZY1BlOGh1aUFlcS02V2IxdDRxa1VWQjZSMjlPcXN3Ullrc3E5Y3Z4aQ
- **Confidence:** high

### SentinelOne — Debuts Lifecycle Platform for AI Security
- **What changed:** SentinelOne debuted a lifecycle platform for AI security, positioning it as a comprehensive solution for AI risks.
- **Why it matters:** SentinelOne is attempting to bundle AI security into its existing platform. While they have strong endpoint visibility, their "lifecycle" approach may lack the specific data-access granularity we provide. We should position our solution as the specialized layer for data protection that complements (or replaces) generic platform features.
- **Source:** SecurityBrief Australia — https://news.google.com/rss/articles/CBMikgFBVV95cUxNZHI2UEY2a2FGdW1xMWdENFdsTWpKVEVNTHRwb21oSC0wM0xPOGZnM0pLb1BldURnNzMyM05GT3FsYnB5eGJWbnRFQVFtU3l1TkVoeGQwOGtCbHdKWVFzLXBENUxua0FaZkw3a0ZZX1pMXzNlTEQxYm55MTBFam5TdnF3OG9wY0xQQldfTG9JTlpIdw
- **Confidence:** medium

_Generated by the unattended AI-SPM monitor on Riker._