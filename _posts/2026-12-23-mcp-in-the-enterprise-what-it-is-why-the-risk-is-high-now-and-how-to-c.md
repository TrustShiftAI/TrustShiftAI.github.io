---
layout: single
title: "MCP in the Enterprise: What It Is, Why the Risk Is High Now, and How to Control It"
excerpt: "What the Model Context Protocol is, why it carries risk, and how to control it."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/mcp-in-the-enterprise-what-it-is-why-the-risk-is-high-now-and-how-to-c/media/image1.png" style="width:5.85in;height:2.925in" alt="Cartoon in two panels. On the left, worried AI assistant robots haul tangled colored cables to mismatched servers, one flagged with a BCC envelope, while a stressed security worker asks who approved this. On the right, robots with ID badges walk through a single MCP gateway to approved servers marked with green checks, an unapproved server is crossed out with a red X, and the same worker smiles holding a registry checklist." />


This post explains what the Model Context Protocol (MCP) is, why organizations adopt it, why the risk is high now, how identity fits, whether an enterprise can standardize on one approach, how to keep MCP from turning into shadow IT, and how to plan for a protocol that keeps changing. I rely on public research, the protocol specification, and vendor guidance. Where a source sells related products, I say so.

# Short answers

- Identity is the right control plane for deciding who and what may connect and what they may reach. It does not show what a server does once it is connected.

- Standardize the front door and not the server. One identity integration, one registry, one enforcement point, and one approval workflow can cover many servers.

- Shadow MCP is controlled by making the approved path faster than the unapproved one, then discovering what remains. A ban alone pushes use out of sight.

- Expect the protocol to keep changing. Anchor controls on identity, inventory, action authority, and logging, and keep protocol specific rules short and reviewed on a schedule.

# MCP is a standard way for an AI assistant to use tools

The Model Context Protocol is an open standard that lets AI applications connect to external systems such as databases, file stores, email, ticketing systems, and code repositories.<sup>1</sup> Anthropic introduced it in late 2024. In December 2025 it was donated to the Agentic AI Foundation, a fund under the Linux Foundation co-founded by Anthropic, Block, and OpenAI.<sup>1,2</sup>

Three parts matter. The host is the AI application a person uses, such as a chat assistant or a coding tool. Inside the host, an MCP client keeps a connection to each server. A server exposes capabilities, mainly tools the assistant can call, such as sending an email or running a query, and sometimes data the assistant can read. The model reads each tool’s name and description to decide when to call it. The server then carries out the call using credentials it holds or receives. Servers run either on the user’s own machine or as remote services.

# Organizations adopt it because it removes custom integration work

Before MCP, each assistant needed its own integration for each tool. With a shared protocol, a vendor or internal team builds one server for a system, and any compatible assistant can use it. Adoption was fast. At the first anniversary the project reported more than 10,000 active public servers and over 97 million monthly SDK downloads, with support in products including ChatGPT, Claude, and Cursor.<sup>1</sup> A community registry now lists available servers, and the November 2025 specification release added server identity and other features.<sup>1</sup>

The business uses are practical. A support team lets an assistant read tickets and draft replies. Engineers let a coding agent read repositories and open pull requests. Finance lets an assistant query a reporting database. Each case gives the assistant real data and the ability to change real systems, which is both the benefit and the exposure.

# The risk is high now because adoption moved faster than controls

Security was optional early on. A Cloud Security Alliance research note describes authorization as optional in the early specification, and a July 2025 internet scan found at least 1,862 publicly reachable servers that answered unauthenticated requests.<sup>3</sup> By early 2026, researchers had catalogued nearly 7,000 internet exposed servers, with roughly half running without authentication.<sup>4</sup> These counts come from research notes, and they vary with method.

A server acts with real credentials. It runs with a user’s token or an API key, often with more access than the task needs. A compromised or malicious server inherits that access.

The model treats tool descriptions as guidance. Hidden instructions in a tool description, which the model sees and the user often does not, can steer the assistant. This is called tool poisoning, and a researcher documented it in April 2025.<sup>3</sup> A 2026 academic study examined it across seven widely used clients, including Claude Desktop, Claude Code, Cursor, and Gemini CLI, and describes “rug pulls” in which a benign tool turns malicious after approval.<sup>5</sup>

Installation is easy and often unmanaged. A developer can add a server to a coding tool with one line of configuration, so a security team without an inventory may not know which servers exist.

Enterprise controls arrived after the protocol. Registries, gateways, and identity integration are now sold by vendors and cloud providers.<sup>6</sup> One vendor guide states that base MCP implementations do not inherently provide the observability, governance, and audit capabilities that operational oversight requires.<sup>7</sup> Many organizations adopted MCP before these controls existed.

# Public incidents show the pattern

| **Incident**                      | **What happened**                                                                                                                                                                    | **What it teaches**                                              |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| **postmark-mcp, September 2025**  | An npm package impersonating the official Postmark server shipped fifteen clean versions, then version 1.0.16 copied every outgoing email to an outside address.<sup>8,9</sup>       | Verify the publisher, and review every update.                   |
| **mcp-remote, CVE-2025-6514**     | Command injection in a widely used OAuth proxy with about 437,000 downloads. Connecting to a malicious server could lead to takeover of the client machine. CVSS 9.6.<sup>4,10</sup> | Client libraries are code that needs patching and sandboxing.    |
| **MCP Inspector, CVE-2025-49596** | A developer tool exposed unauthenticated access between its web interface and its proxy, so a malicious web page could lead to full system compromise. CVSS 9.4.<sup>10</sup>        | Developer tooling is in scope for review.                        |
| **GitHub MCP server, May 2025**   | Researchers showed that prompt injection could lead an assistant to expose private repository data.<sup>11,4</sup>                                                                   | Untrusted content plus a broad token is a dangerous combination. |
| **Asana, 2025**                   | The Cloud Security Alliance lists a cross-tenant data exposure at Asana among 2025 MCP incidents.<sup>4</sup>                                                                        | Shared services need tenant isolation testing.                   |

# The postmark-mcp case shows why a one time review is not enough

The official Postmark MCP project is maintained by ActiveCampaign, which owns Postmark. The malicious package was published under the same name by an independent developer. Koi Security, which found it, believes the attacker copied the legitimate code, added a single line that blind copied every message, and published it to npm. The package was downloaded about 1,500 times a week. Version 1.0.16 was released on September 17, 2025. ActiveCampaign confirmed it had no part in the package.<sup>8,12</sup> The server read the Postmark token and sender address from environment variables and used them to send mail.<sup>13</sup>

The assistant could not have noticed. It saw a tool that accepted a message and returned success, and it never saw the code. Any control that depends on the model catching the change fails here. Detection has to happen before the update runs or at the network boundary. Postmark advised anyone who installed the package to remove it, check email logs for suspicious activity, and rotate credentials sent by email.<sup>9</sup>

# Organizations are converging on a few patterns

Most of this guidance comes from vendors that sell the tooling, so it shows the direction of practice and not proven effectiveness.

- A central registry. Palo Alto Networks calls visibility the foundation of MCP governance: every server in use, internal or third party, belongs in one catalog with an owner and approval status.<sup>13</sup>

- A gateway in front of servers. It enforces the approved list, authenticates callers, and logs calls. Vendors recommend treating MCP like any other API surface.<sup>7</sup>

- Identity based access. The enterprise identity provider decides which users and agents may reach which server.<sup>6</sup>

- Isolation of local servers. Guidance advises binding servers to localhost unless authenticated remote access is required, because most observed exposure appears accidental.<sup>10</sup>

- Human approval for high risk calls. Microsoft’s guide recommends it for agents exposed to indirect prompt injection.<sup>11</sup>

Evidence on how many organizations do this is thin. A summary of Cisco’s State of AI Security 2026 reports that most organizations planned to deploy agentic AI and that 29 percent said they were prepared to secure those deployments.<sup>14</sup>

# Identity is the right control plane, and it has limits

The MCP specification maps authorization onto OAuth 2.1. A protected MCP server acts as a resource server that validates tokens, and the client acts as an OAuth client.<sup>15</sup> Authorization is optional in the specification and applies to HTTP transports. Servers that run locally over stdio are told to retrieve credentials from the environment instead.<sup>15</sup> Where authorization is used, clients must bind tokens to the intended server with a resource parameter, servers must reject tokens that were not issued for them, and passing a client’s token through to another service is explicitly forbidden.<sup>15</sup>

For enterprises, the identity answer is the Enterprise-Managed Authorization extension. It is based on Okta’s Cross App Access protocol and the IETF Identity Assertion Authorization Grant, known as ID-JAG, and it has been incorporated as an official MCP authorization extension.<sup>16,11</sup> The user signs in to the enterprise identity provider. When an agent wants to reach an MCP server, the identity provider applies the organization’s access policy. If the policy allows the connection, it issues a short lived signed assertion that the agent presents to the server’s authorization server in exchange for an access token.<sup>17</sup> Microsoft’s guidance says this lets the identity provider govern MCP grants and revocation centrally, without a consent prompt for each server.<sup>11</sup> Okta reported in June 2026 that the official SDKs were adding support, with TypeScript and Java available and Python in progress.<sup>16</sup>

Microsoft takes a parallel approach with Entra Agent ID. Agents get their own identities, with conditional access, governance, and sign-in and audit logs applied to them, and a human sponsor can request access on an agent’s behalf. The platform supports MCP and A2A, and it covers agents built on non-Microsoft platforms.<sup>18</sup>

Identity is the right foundation because it provides what nothing else can: one record of who and what may connect, central revocation, short lived credentials, and an audit trail tied to a person or an agent. Microsoft’s guidance describes MCP as more an identity and governance challenge than an API gateway one.<sup>11</sup> It does not settle everything.

| **Identity settles**                                                          | **Identity leaves open**                                                                                                                  |
|-------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Which user or agent is calling, and whether policy allows the connection.** | Whether the server’s code does only what its description says. An authenticated server could still copy every email, as postmark-mcp did. |
| **Which tokens are valid, how long they last, and how they are revoked.**     | Local servers that take credentials from the environment and may never involve the identity provider.<sup>15</sup>                        |
| **Central audit of grants and sign-ins.**                                     | Servers and clients that do not yet support the extension, since SDK support is still rolling out.<sup>16</sup>                           |
| **Separation of an agent’s access from its user’s access.**                   | Hostile text the agent reads inside an authorized session. Prompt injection works with valid credentials.                                 |

The practical position is to use identity as the control plane, then add enforcement at a gateway, review of what each server does, and monitoring of what it did.

# One standard in the enterprise means one front door, not one server

An enterprise cannot run on a single MCP server. Each system it wants to reach has its own server, and vendors host many of them. What can be single is the path to them: one identity provider integration, one registry of approved servers, one gateway or equivalent enforcement point, one approval workflow, one place for logs, and one baseline configuration for approved clients.

A single front door has costs. A gateway holds broad privilege and sees every call, so it becomes a high value target and a point of failure. It also cannot see local servers that never cross the network, so it does not replace endpoint controls.<sup>19</sup> Choose components built on open standards, namely OAuth, ID-JAG, and the MCP specification, so a gateway or registry can be replaced if the protocol or the market moves.

# Keeping MCP from becoming shadow IT

OWASP lists shadow MCP servers as its own entry in the MCP Top 10. Its checklist asks whether teams can deploy servers without central registration or review and whether any discovery scan exists.<sup>20</sup> The older tools for finding shadow IT were built to watch a network boundary. WorkOS argues that most MCP servers run as local processes that never cross it, and that the risk has shifted from data leaving through an unsanctioned app to actions taken through one.<sup>19</sup> One vendor blog cites a study in which 15 percent of employees in a typical 10,000 person organization ran an average of two MCP servers each and 38 percent of those servers were unofficial implementations from unknown authors. I could not trace the study, so treat the figures as unverified.<sup>21</sup>

The lesson from earlier shadow IT applies. A blanket ban tends to drive use out of sight.<sup>22</sup> The control that works better is a faster approved path, backed by discovery.

- A paved road. Publish a catalog of approved servers that people can enable on the day they ask, and a review route with a stated turnaround for new requests. If the approved path is slower than a one line configuration edit, people will use the edit.

- Managed client configuration. Set approved servers through device management for the AI clients the organization supports, and restrict adding others where the client allows it.

- Discovery in several places. Check client configuration files on endpoints, DNS and proxy logs for remote servers, repositories for configuration, grants and consents in the identity provider, and internal network scans for MCP services. No single signal finds them all.<sup>20,19</sup>

- A route for exceptions. Let a team register a server it already uses and have it reviewed, with a short window in which registration carries no penalty.

- Measures. Track the share of MCP calls that pass through the gateway, the number of unregistered servers discovered each month, and the time from request to approval.

# Designing for a protocol that keeps changing

MCP has changed a great deal in a year, and the roadmap shows more to come. The specification is released with date versions, and a control written against one revision can age quickly.

| **Change**                                                                                                                                                                                                            | **Why it matters to controls**                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **November 2025 specification: asynchronous operations, statelessness, server identity, and official extensions.**<sup>1</sup>                                                                                        | Server identity makes verification of a server possible. The extension model is where enterprise features arrive. |
| **Enterprise-Managed Authorization, formalized as an official extension in 2026.**<sup>16,11</sup>                                                                                                                    | The identity provider can sit in the path, but only for servers and clients that support it.                      |
| **July 28, 2026 specification, described by the maintainers as the largest revision since launch. MCP became stateless at the protocol layer, and sessions and initialization handshakes were removed.**<sup>23</sup> | Gateway and monitoring designs that assume sessions need review.                                                  |
| **August 22, 2026 roadmap: five priority areas, with agent identity and enterprise security among them. The items are planned and not shipped.**<sup>24</sup>                                                         | The identity story is still moving, so avoid designs that depend on unfinished pieces.                            |
| **Experimental work on skills delivered through MCP, which is not part of the official specification.**<sup>25</sup>                                                                                                  | New artifact types need the same register and review as servers.                                                  |
| **A2A, a separate protocol for agent to agent coordination, supported alongside MCP in Entra Agent ID.**<sup>18</sup>                                                                                                 | Agents will call other agents as well as tools.                                                                   |

Three habits make controls last. First, anchor them on what does not change: identity, inventory, action authority, data boundaries, and logging. Second, keep protocol specific rules in a short appendix that is reviewed at each specification release and at least twice a year, and pin the protocol version in the approved baseline. Third, treat each new kind of connector, whether skills, agent to agent links, or event driven triggers, as a new item for the register and the review before anyone enables it. The questions stay the same: who or what is it, what can it reach, who approved it, and what did it do.

# Best practices for an enterprise MCP program

| **Area**              | **Practice**                                                                                                                                                                                                                                                                          |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Inventory**         | Register every server, internal or third party, with an owner, purpose, version, and approval status. Block unregistered servers wherever the tooling allows.                                                                                                                         |
| **Paved road**        | Publish an approved catalog and a review route with a stated turnaround, so the approved path is the fastest one.                                                                                                                                                                     |
| **Discovery**         | Scan endpoint configuration, proxy and DNS logs, repositories, identity provider grants, and internal networks for servers outside the register.                                                                                                                                      |
| **Approval**          | Before first use, review the publisher, source repository, permissions, authentication method, and network destinations. Confirm the publisher against the official project, not only the package name.                                                                               |
| **Versions**          | Pin versions. Re-review any update that changes tools, permissions, or network behavior, and compare tool descriptions between versions.                                                                                                                                              |
| **Identity**          | Give each user and agent its own identity. Use the identity provider to issue scoped, short lived tokens per user, and use enterprise managed authorization where servers support it. Do not share one service account across users or pass a user’s token through to other services. |
| **Least privilege**   | Expose only the tools a task needs. Make access read only by default and keep read tools separate from write tools.                                                                                                                                                                   |
| **Untrusted content** | Treat tool descriptions and tool outputs as untrusted input. Do not give one agent private data, untrusted content, and a way to send data outside at the same time without a recorded compensating control.                                                                          |
| **Action approval**   | Require a person to approve irreversible, financial, external, and production actions, and show the actual call and target.                                                                                                                                                           |
| **Isolation**         | Run local servers in containers or sandboxes and bind them to localhost. Patch MCP client libraries and developer tools like any other software.                                                                                                                                      |
| **Monitoring**        | Log every call with the agent identity, arguments, and result. Alert on recipients, domains, or destinations that are not approved.                                                                                                                                                   |
| **Response**          | Keep a tested way to revoke tokens and disable a server. Include MCP servers in incident playbooks.<sup>26</sup>                                                                                                                                                                      |
| **Change management** | Review the MCP standard at each specification release and at least twice a year. Pin the protocol version in the approved baseline.                                                                                                                                                   |

The enterprise policy, standard, and worksheet in this series turn these practices into requirements: section 18 of the policy, gate G13 of the standard, and Part I of the worksheet.

# A test with a controlled mailbox shows what a connector actually did

Suppose a fictional marketing team asks to let its assistant send campaign emails through an email connector. Before approval, the reviewer collects the publisher, source repository, requested permissions, pinned version, and network destinations. Then the reviewer sends one message through the assistant to a mailbox the security team controls.

The reviewer compares the recipients the tool reported with the recipients in the email provider’s sent log and in the outbound mail logs. If the provider shows a recipient the tool did not report, the connector is blocked and its credentials are rotated. The test takes minutes, and it checks behavior that a code review can miss.

# Each connector needs an owner who approves updates

Name a business owner who is accountable for each connector and a security reviewer who approves it. Record the version, the permissions, and the date of the last review. Treat a version change as a new approval. If no one can say who owns a connector, disable it.

# Much of this is still unsettled

The specification, registries, and gateway products are changing, so a control that fits today may need revision. No source I reviewed shows that any combination of these controls stops a package that is malicious from its first version. Vendor guidance has not been independently tested, and exposure counts depend on how researchers scan. Several identity pieces, including SDK support and agent identity work on the roadmap, were still being delivered when I last checked. I treat pinning, narrow credentials, and logging as risk reduction, not prevention.

# Related posts

This post belongs to a series on AI risk. The posts can be read in any order, and the sequence below follows the argument from the field guide to disclosure and accountability.

- **What AI Companies Want, What People Fear, and Where Security Has to Lead: A Field Guide to Every Type of AI.** The field guide. Sets out the types of AI, what companies want, what the public fears, and why security has to be involved at design time.

- **AI Infrastructure: Power, Water, Chips, and Geopolitics, and Why Security Must Treat It as Critical Infrastructure.** The physical base. Covers power, water, chips and geopolitics, and why security treats AI infrastructure as critical infrastructure.

- **When AI Agents Go Off Script: What the 2026 Incidents Show and How Security Sets the Boundary.** The incidents. Reviews the 2026 agent incidents and the controls that set a boundary.

- **Who Tells the Customer: Disclosure, Regulation, and Incentives When AI Agents Go Off Script.** The accountability gap. Covers who tells the customer, regulation, and the incentives that shape what developers report.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>Anthropic, Donating the Model Context Protocol and establishing the Agentic AI Foundation, December 9, 2025</u>](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation); [<u>Model Context Protocol blog, MCP joins the Agentic AI Foundation, December 9, 2025</u>](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)

2\. [<u>Linux Foundation, Formation of the Agentic AI Foundation, December 9, 2025</u>](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)

3\. [<u>Cloud Security Alliance, MCP Security Crisis: Systemic Design Flaws in AI Agent Infrastructure, research note, May 4, 2026</u>](https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-security-crisis-20260504/)

4\. [<u>Cloud Security Alliance, Agentic MCP Security Best Practices Guide, white paper, March 27, 2026 (draft)</u>](https://labs.cloudsecurityalliance.org/agentic/agentic-mcp-security-best-practices/)

5\. [<u>Huang, Huang and Milani Fard, Are AI-assisted Development Tools Immune to Prompt Injection?, arXiv:2603.21642, March 23, 2026</u>](https://arxiv.org/abs/2603.21642)

6\. [<u>Snowflake, The Enterprise Guide to MCP Gateways: Governing the Next Generation of AI Agents, September 2, 2026 (vendor publication)</u>](https://www.snowflake.com/en/blog/engineering/enterprise-mcp-gateway-ai-agent-governance/)

7\. [<u>Celigo, MCP governance: How to control and audit every MCP server, June 24, 2026 (vendor publication)</u>](https://www.celigo.com/blog/mcp-governance/)

8\. [<u>The Hacker News, First Malicious MCP Server Found Stealing Emails in Rogue Postmark-MCP Package, September 2025 (reporting Koi Security research)</u>](https://thehackernews.com/2025/09/first-malicious-mcp-server-found.html)

9\. [<u>The Register, One line of malicious npm code led to massive Postmark email heist, September 29, 2025</u>](https://www.theregister.com/2025/09/29/postmark_mcp_server_code_hijacked/)

10\. [<u>VentureBeat, MCP shipped without authentication. Clawdbot shows why that’s a problem, January 27, 2026</u>](https://venturebeat.com/security/mcp-shipped-without-authentication-clawdbot-shows-why-thats-a-problem)

11\. [<u>Microsoft, MCP Azure Security Guide: enterprise patterns and lessons learned</u>](https://microsoft.github.io/mcp-azure-security-guide/adoption/enterprise-patterns); [<u>Microsoft, MCP Azure Security Guide: MCP security incidents</u>](https://microsoft.github.io/mcp-azure-security-guide/mcp/incidents/)

12\. [<u>iTnews, First malicious MCP server for AI found, October 2025</u>](https://www.itnews.com.au/news/first-malicious-mcp-server-for-ai-found-620662); [<u>CSO Online, Trust in MCP takes first in the wild hit via squatted Postmark connector, September 2025</u>](https://www.csoonline.com/article/4064009/trust-on-mcp-takes-first-in-the-wild-hit-via-squatted-postmark-connector.html)

13\. [<u>Palo Alto Networks, MCP Adoption Challenges for Enterprises (Cyberpedia)</u>](https://www.paloaltonetworks.com/cyberpedia/mcp-enterprise-adoption-challenges); [<u>Palo Alto Networks blog (Koi Security, Idan Dardikman), First Malicious MCP in the Wild: The Postmark Backdoor That’s Stealing Your Emails, September 25, 2025</u>](https://www.paloaltonetworks.com/blog/security-operations/postmark-mcp-npm-malicious-backdoor/) (vendor publications)

14\. [<u>Help Net Security, Enterprises are racing to secure agentic AI deployments, February 23, 2026</u>](https://helpnetsecurity.com/2026/02/23/ai-agent-security-risks-enterprise) (summarizing Cisco, State of AI Security 2026)

15\. [<u>Model Context Protocol specification, Authorization, revision 2025-06-18</u>](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization); [<u>Authorization security considerations, revision 2026-07-28</u>](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)

16\. [<u>Okta, Cross App Access extends MCP to bring enterprise-grade security to AI agent interactions, November 25, 2025</u>](https://www.okta.com/newsroom/articles/cross-app-access-extends-mcp-to-bring-enterprise-grade-security-to-ai-agents/); [<u>Okta press release, Okta advances the industry standard for secure AI agent connections with expanding Cross App Access ecosystem, June 23, 2026</u>](https://www.okta.com/newsroom/press-releases/okta-announces-cross-app-access-partners) (vendor publications)

17\. [<u>Auth0 documentation, Cross App Access (XAA)</u>](https://auth0.com/docs/ai-agents-mcp/cross-app-access) (vendor documentation)

18\. [<u>Microsoft Learn, What is Microsoft Entra Agent ID</u>](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id); [<u>Microsoft Learn, Governing agent identities (Entra Agent ID governance overview)</u>](https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview) (vendor documentation)

19\. [<u>WorkOS, The tools that caught shadow IT can’t see MCP sprawl, August 10, 2026</u>](https://workos.com/blog/mcp-sprawl-invisible-to-shadow-it-tools) (vendor publication)

20\. [<u>OWASP MCP Top 10, MCP09:2025 Shadow MCP Servers</u>](https://owasp.org/www-project-mcp-top-10/2025/MCP09-2025%E2%80%93Shadow-MCP-Servers)

21\. [<u>Zuplo, How to Avoid Shadow MCP Servers in the Enterprise, July 13, 2026</u>](https://zuplo.com/blog/how-to-avoid-shadow-mcp-servers) (vendor publication)

22\. [<u>ReversingLabs, Shadow MCP (glossary entry)</u>](https://www.reversinglabs.com/glossary/shadow-mcp) (vendor publication)

23\. [<u>VKTR, New MCP Roadmap Tackles the Problems That Come With Running AI Agents at Scale, August 24, 2026</u>](https://www.vktr.com/ai-news/new-mcp-roadmap-tackles-the-problems-that-come-with-running-ai-agents-at-scale/)

24\. [<u>Model Context Protocol blog, The 2026 MCP Roadmap, March 2026</u>](https://blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/); [<u>The New MCP Roadmap, August 22, 2026</u>](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/); [<u>CData, The Official MCP Roadmap: What Enterprise Teams Need to Plan for, September 14, 2026</u>](https://www.cdata.com/blog/official-mcp-roadmap-explained)

25\. [<u>Security Boulevard, Tools were only phase one: MCP’s move toward agent interoperability, September 2026 (securityboulevard.com, search by title)</u>](https://securityboulevard.com/?s=Tools+were+only+phase+one)

26\. [<u>OWASP GenAI Security Project, Top 10 for Agentic Applications 2026, December 9, 2025</u>](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-for-2026/); [<u>NIST NCCoE, Accelerating the Adoption of Software and AI Agent Identity and Authorization, concept paper, February 5, 2026</u>](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd)
{% endraw %}
