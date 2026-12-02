# AI-SPM Competitor Digest — 2026-12-02

## Top of the day
CrowdStrike is aggressively locking down the "agent identity" and "agent runtime" layers through deep integrations with Nvidia and AWS, directly challenging our wedge of agent blast-radius visibility. Simultaneously, SentinelOne is embedding its guardrails directly into Amazon Bedrock AgentCore, signaling a shift toward platform-native security that could bypass standalone AI-SPM tools in AWS-centric deals.

## Events

### CrowdStrike — Expands Nvidia collaboration and launches Agentic IdP
- **What changed:** CrowdStrike announced an expanded collaboration with Nvidia to enhance AI agent security and launched an "Agentic IdP" (Identity Provider) specifically to secure AI agent identities.
- **Why it matters:** By controlling the identity layer for agents, CrowdStrike is attempting to define the "who" in agent security, potentially displacing our visibility into *what* those agents access. If they can enforce identity-based least privilege natively, they reduce the need for our external data-access mapping and blast-radius analysis.
- **Source:** Crypto Briefing / scanx.trade — [URL](https://news.google.com/rss/articles/CBMieEFVX3lxTE1HZUJ5OWx5bWh6OTYteWxnaGZUN2ZCWWFHVVNQNXczNTloLVlHNEhpZnBsQnVzaHlSYkZnM1gxTUhSUFNqNlNyRFhmTktPLXFJek1lMzdhYU9CR3RkM3VUSFhFUi1HY0xJVmtKR29Kd0ZYZ1IwT0M2cQ?oc=5)
- **Confidence:** high

### CrowdStrike — Expands security pact with AWS
- **What changed:** CrowdStrike and AWS expanded their security partnership, specifically citing the need to protect AI agents and workloads as AI adoption grows.
- **Why it matters:** This deepens CrowdStrike's integration into the AWS ecosystem, making it a default choice for AWS-native AI deployments. This creates a "bundling" risk where customers may assume agent security is covered by their CrowdStrike/AWS stack, reducing the perceived need for specialized data-security controls like ours.
- **Source:** PYMNTS.com — [URL](https://news.google.com/rss/articles/CBMinAFBVV95cUxNU0xYbUYtdEFvWUhhTnJlSTlYdk5DOTRzcHU0N1FvNzRlbUhTanlEWFF5UGtES183QmdFaGY1N29lRDlNSktVUmh2dE1UcUxZY2dUMV9raEpyZVI1S2p2a0tCYlY3bV9hQ0dDQzk3QWt5Q2JJVzA2RWlJMUxFdXQzdThEeGNfblo2cmZtRjFNTS03R0h5TVhmWnh2b1Y?oc=5)
- **Confidence:** high

### SentinelOne — Integrates Prompt Security with Amazon Bedrock AgentCore
- **What changed:** SentinelOne announced that its AI Security Guardrails (Prompt Security) are now integrated directly into Amazon Bedrock AgentCore.
- **Why it matters:** By embedding guardrails directly into the agent runtime infrastructure (Bedrock), SentinelOne is moving upstream from post-hoc monitoring to real-time prevention. This threatens our positioning if customers believe that runtime guardrails are sufficient to prevent data exfiltration, ignoring the need for continuous visibility into the *sensitive data* agents are actually touching.
- **Source:** Yahoo Finance — [URL](https://news.google.com/rss/articles/CBMiqAFBVV95cUxORkhPN3JrS2pYR0FsOWd5SmdydWYtSVEyTGlBcWoyMXZodjZKVHljb3dlMkNtd2NMbTMxUjJuN18zcnVkU1F5T2hwWDZWTnQ5eWhzWUNJRUhIUVUxc3ZFNWZKQ0h1dTk2WWxpaExHUnJQejd5Z0xxVHB0RC1FZnZMeUdhNUg5N0xHVzlfdk5zcVJxZWd3eUNycWVNQVdGRy1fUm1maXpxLWY?oc=5)
- **Confidence:** high

### Proofpoint — Warns autonomous AI agents pose insider threat
- **What changed:** Proofpoint published a warning stating that autonomous AI agents pose a significant insider threat risk.
- **Why it matters:** As our pending acquirer, Proofpoint is actively shaping the narrative around AI agent risk. Their focus on "insider threat" aligns with our data-security wedge but may frame the solution as email/data loss prevention (DLP) rather than the granular agent-to-data access mapping we provide. We must ensure our internal messaging distinguishes between general insider threat and specific agent blast-radius exposure.
- **Source:** SecurityBrief Australia — [URL](https://news.google.com/rss/articles/CBMilwFBVV95cUxQdGJwNlI5NzJoVU1pc2FWMGVPdlB1QTFaYy0tZmozUllHcG9MS2J0Y21VZlJmRzhEcGZ2UWt4WGk0LWwxNDA3SUJpWjhTTFN4eVhneUJkMkU1Q0pzODhtSW1ZbWNfTnhmOER4SVZ6ZDJTSmxXczc0M2RkOGtKN2NRSGwtemduN0lVQ21KelhRbS1fNUZraW40?oc=5)
- **Confidence:** high

### HiddenLayer — Adds Skills Governance and Project Access Controls
- **What changed:** HiddenLayer added features for "Skills Governance" and project-level access controls to its agent security platform.
- **Why it matters:** HiddenLayer is moving from pure model security into the realm of agent capability management. By governing "skills" (actions), they are encroaching on the least-privilege enforcement space. We need to emphasize that governing *skills* is not the same as governing *data access*; an agent can have the "right" skill but still access sensitive data via that skill if the data layer isn't secured.
- **Source:** Trend Hunter — [URL](https://news.google.com/rss/articles/CBMic0FVX3lxTFBNZkhJRVM3Ym9aZE1ybTZzMEtCdjZqWnJrQ3MzYWF6d0JUVnJybklpZ043bGlWZ0RjcnZfS0dHRmJhdEVtMF9PUE5rMDQtVmRKc21BbVZKRWg0NXJQRkVJOHBnWHBNeDFHVGtYbjFNVXBwcWM?oc=5)
- **Confidence:** medium

_Generated by the unattended AI-SPM monitor on Riker._