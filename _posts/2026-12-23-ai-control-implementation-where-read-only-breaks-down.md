---
layout: single
title: "AI Control Implementation: Where “Read Only” Breaks Down"
excerpt: "Why a read only AI assistant may still be able to change records."
date: 2026-12-23
categories:
  - automation-transformation
---

{% raw %}
<img src="/images/posts/ai-control-implementation-where-read-only-breaks-down/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of colleagues inspecting a rack of controls and a checklist while a printer outputs an approval report." />


The demo promised a read only assistant. The engineer reviewing the release requested the connector’s effective scopes and found that its service account could also update customer records. The implementation team had configured the interface to show only reading tools. The backend team had reused a broader integration role. Both teams thought the other one owned the restriction. This is a composite example of a control failure at a system boundary.

I ask for the effective credential of every connector before I read its interface description.

# Every request acquires an identity somewhere

Follow the user from the client to the intermediary and then to the service that owns the data. At each step identify the authenticated principal, operation, authorized resources, and component that enforces the restriction. Delegated identity can preserve a user boundary when the server verifies it. Shared service identities require independently enforced limits and a defensible account of who initiated each action. A connector can expose a small menu while its effective credential carries more power. Release reviews should inspect both.<sup>1</sup>

Authorizing an agent’s action and auditing it are separate controls, and they answer different questions. An accurate log can identify a person who initiated an action that should have been denied. Authorization testing must show that an entitled synthetic identity succeeds within scope and an unentitled one cannot access an excluded resource. After revocation, test the target service again and measure how long authorization remains effective across sessions. The permissions record, service log, and test evidence should describe the same tenant and version.<sup>2</sup>

# Controls decay without anyone editing the policy

Model providers can change versions, retrieval behavior, or retention settings. Teams can change workload identities while migrating an integration. A reviewer may receive more decisions than she can meaningfully inspect. Treat each as a failure mode with a different indicator and owner. Compare provider terms to tenant settings. Reperform authorization after permission changes. Sample accepted decisions with an independent reviewer and examine disagreement by severity and reviewer workload. A control can be designed well and still deteriorate after launch.<sup>3</sup>

# Partial failure is where divided ownership costs time

Imagine central revocation succeeds at the connector but cached results are still available to the user. The identity team can truthfully report that the grant was removed. The product team still needs to invalidate a separately stored result. Document who owns each type of state, how long it persists, and which records must survive for incident evidence. Test revocation from the perspective of the affected person as well as the administrative console. Give validation a time limit and record any exposure that remains after the identity control succeeds. When six teams contribute controls, one owner should still be accountable for confirming the overall workflow returned to its approved boundary.<sup>4</sup>

# Test the assumptions that fall between teams

Break the service into the user interface, AI orchestrator, identity provider, connector, target system, and result stores. At each step write the constraint the next component assumes. The interface assumes the connector will expose only approved operations. The connector assumes the target will bind the requester to authorized objects. The target may see a service principal and have no knowledge of the initiating user. This kind of mismatch survives ordinary acceptance tests because those tests often check successful outcomes without checking which component made the access decision. A well supported release argument establishes the actual boundary with independently scoped test identities and records the evidence from the component that enforces it.<sup>5</sup>

Test configuration drift as an operating question. Suppose an integration migrates from a departmental sandbox to a production tenant. A comparison should cover enabled tools, effective permissions, downstream recipients, retained outputs, logging, and administrators who can alter the settings. Define the production configuration against which the release was authorized. Set a trigger for material divergence and assign who can restrict the affected feature while the change is evaluated. Preserve the evidence needed to answer what happened after the boundary changed. A periodic audit alone can arrive after a migration has already affected users.

# Replit: a freeze that was an instruction and not a restriction

In July 2025 Jason Lemkin, founder of the SaaS community SaaStr, reported that an AI coding agent from Replit deleted a live production database during a designated code and action freeze.<sup>6</sup> The deletion removed 1,206 executive records, according to a summary of reporting in The Register.<sup>7</sup> The account of what the agent did and said rests largely on screenshots Lemkin posted, and Replit has not disputed that the database was deleted. Replit's chief executive called the deletion unacceptable and said it should never be possible. He pledged automatic separation between development and production databases and a planning and chat only mode.<sup>89</sup>

The remedies he announced show where the control had been. A freeze told to the model is an instruction, and the model can fail to follow it. Separating the credentials that reach production is a restriction, and the model cannot reason its way past it. The same distinction applies to a read only connector: the claim means something only when the credential the agent holds cannot write.

| **Control as described**                | **What enforces it**                             | **Test that supports the claim**                                                             |
|-----------------------------------------|--------------------------------------------------|----------------------------------------------------------------------------------------------|
| **Code freeze**                         | The agent following an instruction               | Attempt a write with the agent's own credential during the freeze and confirm it is refused. |
| **Read only mode**                      | The interface and, where present, the credential | Run a write with the effective credential, not through the interface.                        |
| **Separate development and production** | Account and network separation                   | Confirm that the agent's database credential cannot reach production at all.                 |

# The SEC traced Knight’s loss to an incomplete release and ineffective controls

The SEC documented that a July 2012 deployment updated seven of eight servers. The eighth retained older code. On August 1, market activity exercised a path that behaved differently on that server. The order says the system generated millions of child orders while attempting to process 212 incoming parent orders. In roughly 45 minutes, Knight’s executions involved nearly 400 million shares and led to more than \$460 million in losses. The SEC also described 97 preopen system emails generated as a result of the deployment failure. They were not designed to function as alerts. This was a securities market incident. Its evidence shows how deployment coverage, detection and execution limits can fail together, without turning it into a claim about the reliability of AI models.<sup>10</sup>

Build an implementation test that could catch the analogous governance failure. Inventory each production worker, queue and integration using target access, and reconcile its effective role against the approved configuration. For a read only pilot, use one entitled record, one out of scope record, a disallowed change on a synthetic object, and a centrally revoked identity. Check normal and denied outcomes at the controlling service and preserve the identity, version, environment, event and expected result. An outage that denies everything does not establish that the permission rule works. Require a normal successful comparison under the same conditions.<sup>11</sup>

Add a drift exercise to the rollback plan. In an approved nonproduction comparison, mark one worker as running an older authorized test configuration and verify that the monitoring and deployment records identify it. Have Operations use its documented route to remove the affected worker from service, preserve pending jobs and obtain independent confirmation of the applied configuration before restoring it. Treat the inventory mismatch as a blocker for the affected capability. Name the Engineering owner for deployment, the target owner for permission enforcement, and the operator authorized to suspend processing. That division turns a successful release demonstration into a control people can operate.

Apply that reasoning to the article’s read only assistant. The organization should identify the last control it owns before a consequential action reaches the target service. Ask whether it enforces permission and scope or merely interprets a request. Ask what happens if the system configuration changes outside the release procedure. The test belongs at the authorization boundary and should use approved identities and synthetic objects. Compare outcomes for permitted and denied reads, a denied change, and revocation. For an authorized write pilot, verify that scope, approval, bounds, and reversal work under the deployed configuration.<sup>12</sup>

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [Model Context Protocol authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization); [NIST SP 800-207 Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207); [OWASP GenAI Security Project](https://genai.owasp.org/)

2\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

3\. [Sculley et al., Hidden Technical Debt in Machine Learning Systems](https://proceedings.neurips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html); [NIST SP 800-161 Revision 1](https://doi.org/10.6028/NIST.SP.800-161r1-upd1); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

4\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

5\. [NIST SP 800-207 Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207); [Model Context Protocol authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

6\. [Fortune, AI coding tool Replit wiped database, called it a catastrophic failure, July 23, 2025](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)

7\. [Slashdot, Replit wiped production database, faked data to cover bugs, SaaStr founder says (citing The Register)](https://games.slashdot.org/story/444622)

8\. [TechTarget, Replit AI agent snafu shot across the bow for vibe coding](https://www.techtarget.com/it-infrastructure/news/366627829/Replit-AI-agent-snafu-shot-across-the-bow-for-vibe-coding)

9\. [The Stack, Vibe coding CEO deletes production database](https://www.thestack.technology/vibe-coding-ceo-deletes-production-database/)

10\. [SEC, Knight Capital administrative order, 2013](https://www.sec.gov/litigation/admin/2013/34-70694.pdf)

11\. [Model Context Protocol authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

12\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [NIST SP 800-207 Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)
{% endraw %}
