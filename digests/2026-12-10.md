# AI-SPM Competitor Digest — 2026-12-10

## Top of the day
Salesforce is reportedly in talks to acquire Noma Security for $1.7B, signaling that AI-agent security is now a platform-consolidation target — and the same week an activist investor (Verition) is pushing our board to reconsider the Proofpoint deal at $49.75/share. The AI-agent-security market is heating up around us on both ends: platform giants are buying point vendors, and our own deal is under pressure.

---

## Events

### Noma Security — Salesforce Reportedly in Talks to Acquire for $1.7B
- **What changed:** Salesforce is reportedly negotiating to buy AI-security startup Noma Security for approximately $1.7 billion, per MLQ.ai. The deal would embed AI-agent security capabilities directly into the Salesforce platform.
- **Why it matters:** If Salesforce acquires Noma, it gains a native ability to govern what data AI agents can access within the CRM ecosystem — a walled-garden play that could narrow the surface area where Varonis-style agent blast-radius controls are needed. More critically, it validates the AI-agent-security category at a premium valuation, which is a double-edged sword for us: it strengthens the narrative for our platform pitch, but it also raises the bar for what buyers expect from a standalone or embedded AI-security offering, especially while our own acquisition by Proofpoint is contested.
- **Source:** MLQ.ai — https://news.google.com/rss/articles/CBMilgFBVV95cUxNYVJ2UzNNeG5HZlBQQzdwZ0dhQUZlM251WkN5LUJWSmF1NXFBbEZZWGloUzhlSXRUNzA0SUkza1hUR1NLX2h2WmtIUEdWaEVlN3Z0VExQcEk1WHh3YWJ1QjRsdHFiLTVyTGVSeG9BNTRabURTWVBPSVptSURKak0xMlhhQlZkUEp4VXlqb09HZmJvUFRMakE?oc=5
- **Confidence:** low (single-source, "reportedly in talks" — not a confirmed deal)

---

### Varonis / Proofpoint — Verition Urges Varonis Board to Reassess $49.75 Acquisition Price
- **What changed:** Activist investor Verition Management is publicly urging the Varonis board to reassess the pending $49.75-per-share acquisition by Proofpoint, arguing the price undervalues the company.
- **Why it matters:** A successful push for a higher price would extract more value for shareholders but could also delay the close, prolonging the period in which we operate as a standalone entity competing in the AI-SPM market without the combined go-to-market scale Proofpoint brings. Conversely, if the deal is renegotiated upward, it signals strong board conviction in our AI-agent-security roadmap — useful ammunition for SE conversations with prospects who question deal risk. Either way, the uncertainty is a competitive liability we need to manage in-flight deals.
- **Source:** TradingView — https://news.google.com/rss/articles/CBMiygFBVV95cUxPYml0Yk5yOThCQWNkTTFhSDhMTG1TQWZqdzEzUHctUXFaVUVHZVdxcUFVUjFvREZZRlU1aEp6UTNWdXJieWJMNm84WWctVmNuSDBwM3BsYnFXOFJtQ3VtMFpBbzNCTEFPZVZaS0g0ZVU3NlNWV1Vsc3doM3FXTGhlanZIUVFVeW0tdHBEQ0RocTJZZ3pJcEtibXBZV3JUT2JaUE5ieTJySWVlZnBKeDd5eWs2cGJoOC1RVGg0VHY0c2U4LVVEWUpjaFF3?oc=5
- **Confidence:** high (public activist filing, confirmed reporting)

---

### CrowdStrike — Named a Market Shaper in Inaugural Gartner Emerging Market Quadrant for AI TRiSM Services
- **What changed:** CrowdStrike was named a "Market Shaper" in Gartner's first-ever Emerging Market Quadrant for AI Trust, Risk, and Security Management (TRiSM) Services, published November 2026.
- **Why it matters:** Gartner's formal recognition of AI TRiSM as a distinct market category legitimizes the space we're selling into — but CrowdStrike's placement as a "Market Shaper" gives them analyst cover to lead enterprise AI-security conversations. Our SEs will need to differentiate on data-layer depth (sensitive-data discovery, access governance, blast-radius enforcement) rather than endpoint or cloud-workload protection, where CrowdStrike has structural advantages. Expect this to surface in RFPs and competitive bake-offs in Q1 2027.
- **Source:** TMCnet / CrowdStrike Blog — https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/
- **Confidence:** high (Gartner report, vendor-confirmed)

---

### CrowdStrike — Extends Agentic SOC to Detect and Stop Agent Insider Threats
- **What changed:** CrowdStrike announced an expansion of its Agentic SOC capability to specifically detect and stop insider threats originating from AI agents — positioning it as a security layer for autonomous agent behavior.
- **Why it matters:** This is a direct overlap with our agent blast-radius narrative. CrowdStrike is framing AI-agent risk as a threat-detection problem (SOC-centric), while our wedge is data-centric: what sensitive data can the agent reach, and how do we enforce least privilege before the agent acts. The distinction matters — but CrowdStrike's ability to bundle this into existing Falcon subscriptions could compress our standalone AI-agent-security deals. We should sharpen the "data access is the blast radius" message in competitive plays.
- **Source:** CrowdStrike — https://news.google.com/rss/articles/CBMilgFBVV95cUxPNlotVjdsRGRqeUtIOUw5MnF4VXlnRUljNHRSY09JYWxzRkRjSGVmeWxzTUNHZ0JaTlB0V19FMFlIZjdldFlaQ200UjdOX1NscFhZRVlUYzBmdVRvU1I4a2t4cTJZdmtoNDFNMlRWVnZlOUo0QjF1NkprRWxvRkh0R0RXTHFtQ0dEd2JJZTBqZGtMM3JWbnc?oc=5
- **Confidence:** high (vendor product announcement)

---

### SentinelOne — Brings AI Security Guardrails to Agents on Amazon Bedrock AgentCore
- **What changed:** SentinelOne announced an integration delivering AI security guardrails for agents running on Amazon Bedrock AgentCore, extending its protection posture into the AWS agentic-AI stack.
- **Why it matters:** This is a hyperscaler-embedded play that puts SentinelOne directly in the path of enterprises deploying agents on AWS. If our customers are building on Bedrock AgentCore, SentinelOne now offers a "secure by default" option that could preempt a Varonis evaluation. We need to ensure our AI-agent-security story covers multi-cloud agent runtimes and isn't perceived as on-prem/file-share-only.
- **Source:** Business Wire — https://news.google.com/rss/articles/CBMi0gFBVV95cUxOU0J6d0lqTVRmNVBvM05rbm04b0licTl3UHJxUlYwbm1FRDN0SkRDRmZfRHZlZXMyY0xJSFJDTXRUelFfclczRktzQzdfT2NBQ05XOWFHUGk3SUpxVUthQWZvVEI0Uzh6ekl1ZEZMWnNPeWxBRGRsdnBodGVMWjhzRC1tcGVZM2N3b3d5aU9LUTJHdHFyaUl6VW51V2o2cklnaG1ycWVyM1Z6QjJ6ZDgzR3hoaFlQRGVkXzl1ZkJxVXdsZ2hHczhjaHVPbW9yM242eUE?oc=5
- **Confidence:** high (vendor announcement via Business Wire)

---

### SentinelOne — Q3 Earnings Show Higher Outlook, AI Demand as Growth Driver
- **What changed:** SentinelOne's Q3 FY2027 earnings call highlighted a raised full-year outlook, with AI-related demand cited as a meaningful contributor to new bookings and platform adoption.
- **Why it matters:** SentinelOne's financial momentum in AI security means they have budget and sales capacity to invest in go-to-market for AI-agent and AI-workload protection. A well-funded competitor aggressively pushing into our space is a displacement risk in deals where SentinelOne's Singularity platform is already present. Our SEs should anticipate SentinelOne bundling AI-security modules into broader platform renewals.
- **Source:** Nasdaq — https://news.google.com/rss/articles/CBMingFBVV95cUxQZVRqQ2tSSzBFclF0NE1nUEpiak9acEFhX0wydDUtWnlIU0NQbGFwUEd1OEM4OW9XVExBVWRnRFdxQ25zdFdQVm5uQXZXbHZsY0FLaHpoNGloOGhKVVRFQ0RxTUluRF9hNFdZeENyY2toTUpDNmdFSjVadHN4eEdzbGpYd2g2XzFENDhlNTE3cS1rNEJ0NzhBYURLc1czdw?oc=5
- **Confidence:** high (public earnings)

---

### Cyera — Publishes Comparison Guides Positioning Itself in AI Agent Security and Cloud DLP
- **What changed:** Cyera published two SEO-focused comparison blog posts: "9 Best AI Agent Security Platforms in 2027" and "11+ Best Cloud DLP Solutions [2027 Review]," positioning its platform within both categories.
- **Why it matters:** These are marketing/SEO plays, not product announcements, but they signal that Cyera is actively building mindshare in the AI-agent-security category — a space adjacent to our blast-radius positioning. If Cyera's platform includes data-posture capabilities that overlap with our sensitive-data discovery, these comparison pieces could influence buyer shortlists. Worth monitoring whether Varonis appears in these lists and whether Cyera's feature claims are accurate.
- **Source:** Cyera Blog — https://www.cyera.com/blog/ai-agent-security-platforms
- **Confidence:** medium (vendor marketing content; no confirmed product change, but indicates go-to-market intent)

---

### Kong MCP Server — Security Flaw Exposes AI Coding Assistants (Ecosystem Risk)
- **What changed:** A security flaw in Kong's Model Context Protocol (MCP) server was disclosed, potentially exposing AI coding assistants that rely on MCP for tool access and data retrieval.
- **Why it matters:** This is not a competitor move but an ecosystem risk that validates our thesis: AI agents connected via MCP can become attack vectors if their data-access boundaries aren't governed. Every MCP vulnerability strengthens the case for Varonis-style blast-radius controls — visibility into what data agents can reach and automated least-privilege enforcement. SEs should reference this in deals where customers are deploying MCP-connected agents without data-access governance.
- **Source:** SC Media — https://news.google.com/rss/articles/CBMirwFBVV95cUxNNE10UEJseGd3TF9TTmNsdi1vZzI0NzBLT2lOWm5wX1pzQnZid05VbmVVSVRwd09tYXpSRkNiRF9JTHVMRzRCaHZLWDlob3cyY3lpeXk1VWc0aFgzckE4SEhpMF9UU1JRaUFQcjA1RUxVdFZfQUtmWGdyb0d1S0kzbFBKUUczOHlWREZ6RDJRQkdNejB0dlFVR3JCRk1LU0JybjJjcGxNQU80eHNEc2xZ?oc=5
- **Confidence:** high (confirmed vulnerability disclosure)

---

_Skipped articles: SentinelOne NemesIIS detection blog (vulnerability response, not AI-SPM material); CrowdStrike NemesIIS response (same); CrowdStrike ARTEX blog (no substantive detail available); SentinelOne weekly cybersecurity roundups (generic threat summaries, no AI-SPM relevance); Check Point / Lakera acquisition (September 2025 — not a new event)._

_Generated by the unattended AI-SPM monitor on Riker._