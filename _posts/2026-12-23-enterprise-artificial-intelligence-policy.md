---
layout: single
title: "Enterprise Artificial Intelligence Policy"
excerpt: "A model policy for AI that an organization acquires, builds, or uses."
date: 2026-12-23
categories:
  - policy
---

{% raw %}
<img src="/images/posts/enterprise-artificial-intelligence-policy/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of executives around a conference table reviewing binders while a whiteboard lists an AI policy with approved uses, guardrails and risks, people and review, data and privacy, and one accountable owner." />


| **Policy status**  | Model policy for adoption       |
|--------------------|---------------------------------|
| **Policy owner**   | Enterprise Risk                 |
| **Approver**       | Executive governing body        |
| **Effective date** | Upon formal approval            |
| **Review cycle**   | Annual and upon material change |

# 1. Purpose and scope

## 1.1 Purpose

This policy governs AI acquired, developed, configured, or used on behalf of the organization.

## 1.2 Who and what is covered

This policy applies to:

- employees, contractors, service providers, and business units

- embedded features, automated decision systems, and agents connected to internal or external services

- paid services, trials, and personal accounts used for organizational work

## 1.3 Legal precedence

Legal shall determine applicable duties by jurisdiction, organization role, affected population, and intended use. Mandatory legal and contractual restrictions prevail.

# 2. Definitions

- **Approved use.** A named workflow with recorded purpose, people affected, permissions, data classes, and destinations.

- **Operational action.** A write, publication, communication, transaction, access change, deletion, or other change affecting an external state.

- **Human approval.** A recorded decision by an authorized person who can see the material action parameters and withhold authorization before execution.

- **Elevated use.** A use involving consequential decisions, sensitive data, material external communications, or the ability to take an operational action. Elevated uses require enhanced review.

# 3. Roles and responsibilities

The sections that follow assign these duties in full. This summary identifies who holds each one.

- **Business owner.** Registers new uses, documents benefits and harms, maintains the approval record, assigns authoritative sources for customer facing statements, and attests to current scope and performance.

- **Technical owner.** Documents the system, reconciles approved scope to deployed permissions, maintains the release record and evidence, and verifies that corrected operation is demonstrated before restoration.

- **Enterprise Risk.** Defines and administers approval thresholds, records findings and exceptions, maintains delegation limits, samples approvals against production inventories, and reports to the governing body.

- **Legal.** Determines applicable legal duties, advises on what may be shared, and supervises preservation where legal holds apply.

- **Privacy.** Assesses purpose, necessity, downstream inferences, individual rights, and data disposition.

- **Security.** Verifies access boundaries, revocation, recovery, and the mechanism for suspending an action.

- **Procurement.** Records supplier terms on data use, retention, subprocessors, evidence access, changes, incident notification, and exit.

- **Operations.** Designates primary and backup suspension authority for elevated uses.

- **Incident command.** Restricts a workflow under delegated emergency authority and assigns responsibility after suspension.

- **Release authority.** Approves restoration and any restricted restart.

- **Designated executive authority.** Accepts exposure outside business delegation.

- **Executive governing body.** Approves this policy, adopts the authorization schedule, and receives periodic reporting.

- **Policy owner.** Tracks findings, retains evidence of policy approval and review, and publishes the authorization schedule.

- **Internal Audit.** Provides independent assurance and retains access to the evidence it needs.

# 4. Authorized use and approval

## 4.1 Approved services

Staff may use services listed in the approved catalog within its documented purposes, accounts, data classes, actions, and recipients.

## 4.2 Registering a new use

A business owner shall register a new use before:

- organizational data is transferred

- production access is granted

- outputs affect customers, employees, or the public

Business owners shall document the intended benefit, affected populations, foreseeable harms, alternatives, and residual risk.

## 4.3 Pilots

A pilot shall specify its end date, users, permitted test data, restrictions, and exit conditions. Continuing an expired pilot requires a new decision.

## 4.4 Approval authority

- Delegated business approvers may authorize routine uses within published limits.

- Elevated uses require enhanced review.

- Enterprise Risk shall define and administer approval thresholds.

- Only the designated executive authority may accept exposure outside business delegation.

## 4.5 Approval boundaries

Approval for one use shall not authorize adjacent products, additional permissions, wider data populations, or a differently configured tenant.

## 4.6 Submissions for elevated uses

Before an elevated use is approved, the business owner shall submit:

- the expected benefits and foreseeable harms

- the alternative evaluated

- the coverage of the proposed controls

- the proposed decision threshold

Reviewers shall state their evidence gaps and any restrictions needed to close them. An unresolved mandatory legal requirement, missing authority, or failed control for a prohibited behavior shall block that portion of the release. Approval of a narrowed use shall record which capabilities remain unavailable and the evidence required to reconsider them.

## 4.7 Required approval record

The business owner shall maintain an approval record containing:

- system identifier

- business and technical owners

- approved purpose

- supplier

- operating geography

- authorized populations and data

- actual autonomy

- permitted actions

- independent review results

- acceptance limits

- reassessment date

The technical owner shall reconcile approved scope to deployed permissions. Enterprise Risk shall record outstanding findings and exceptions separately from rollout status and report material exposures to the designated governing body. Evidence shall be retrievable by authorized reviewers and shall identify the deployment and time period to which it applies.<sup>1</sup>

# 5. Prohibited activity

Personnel shall not:

- enter restricted data, credentials, or privileged material into unauthorized services

- fabricate evidence

- impersonate another person without authority

- bypass safeguards

- conduct unlawful processing

- use AI as the sole basis for adverse consequential decisions, unless Legal confirms that the use is permitted and the designated authority expressly authorizes the decision process and required safeguards

Provider training or secondary use of protected information requires explicit organizational and contractual authorization.

# 6. Technical and data safeguards

## 6.1 Technical documentation

The technical owner shall document:

- models and system versions

- operating identities and effective permissions

- tool calls

- retention

- data destinations

## 6.2 Access controls

- Access restrictions shall be enforced at the service that controls the resource.

- An interface label shall not substitute for a tested permission boundary.

## 6.3 Human approval and oversight

- Where human approval is required before an action, the person shall be shown the intended recipient, object, and material parameters and shall be able to refuse it.

- A material change after approval shall require renewed approval.

- Oversight personnel shall have the training, time, evidence, and access needed to correct or suspend the workflow.

## 6.4 Required reviews

- Procurement shall record supplier terms on data use, retention, subprocessors, evidence access, material changes, incident notification, and exit.

- Privacy shall assess the purpose and necessity of processing, downstream inferences, rights, and disposition.

- Security shall verify access boundaries, revocation, and recovery.

- Business owners shall ensure independent review of elevated uses before release and retain evidence against the configuration that will operate.

## 6.5 Supplier and data boundaries

The organization shall approve supplier processing, retention, onward transfers, and use of its information before activation.

- The supplier owner shall document enabled defaults and material negotiated terms and assign an internal owner to confirm that the effective configuration matches those terms.

- The technical owner shall review identity delegation, network and service boundaries, scheduled jobs, data exports, and any retained result stores.

- Counterparty assurance shall identify the system, control, scope, period, and applicable exclusions to which the evidence relates.

- The business owner shall seek narrower access or alternate evidence when inherited controls cannot be supported.

## 6.6 Personal information

Where a workflow uses personal information:

- Privacy shall assess purpose, data minimization, retained inputs and outputs, the treatment of derived data, and mechanisms for exercising applicable rights.

- The business owner shall assign disposition responsibilities for active copies, recipients, backups, and justified legal retention.

- Personnel shall use only approved destinations and shall report material unexplained differences between written commitments and observed behavior.

# 7. Customer facing outputs

## 7.1 Authoritative sources

The business owner shall assign authoritative sources for material customer facing representations, including:

- eligibility

- pricing

- deadlines

- safety instructions

- benefits

- other terms on which a person could reasonably rely

When the system cannot establish the source or reconcile conflicting instructions, it shall limit the response and route the matter to an authorized person where the decision is consequential. The business owner shall define the user complaint and correction process before release.

## 7.2 Response to inaccurate information

Upon learning that a customer received materially inaccurate information, the operator shall:

- preserve the information and its source context

- limit continuing dissemination where warranted

- notify the responsible owner

The responsible owner shall:

- assess affected people, timely remedy, and whether equivalent errors remain in other channels or historical records

- record when the relevant output was corrected, how the correction was verified, and whether separate notices or remedies apply

A change to a source page shall not alone establish that generated or cached responses changed.

## 7.3 Individual review and correction

For external or consequential uses, the business owner and Privacy shall document how affected people can:

- reach a responsible human

- request review or correction as applicable

- receive a response within applicable deadlines

The operator shall preserve sufficient information to reconstruct the material inputs, applicable rules, output, and final disposition where lawful. When a correction changes an operational outcome, the responsible business unit shall identify downstream recipients and make required corrections or notifications. Legal shall determine any restrictions on what may be shared and supervise preservation where legal holds apply.

# 8. Monitoring, change, suspension, and retirement

## 8.1 Before release

Before release, the business and technical owners shall define:

- monitored outcomes

- authorized scope

- stop criteria

- review dates

- response owners

## 8.2 Reassessment after change

Reassess before a material change to:

- model or provider

- purpose

- data classification

- population

- integration

- permissions

- recipients

- autonomy

Existing approval shall not cover the expanded scope until the authorized decision maker approves it.

## 8.3 Reporting and incident response

- Personnel shall report unexpected tool actions, material erroneous outcomes, suspected harm, and unauthorized use through the incident process.

- Incident command may restrict the workflow under delegated emergency authority.

- The release authority shall approve restoration after the technical owner demonstrates corrected operation and Security verifies the relevant restrictions.

## 8.4 Emergency authority

- Operations shall designate a primary and backup suspension authority for elevated uses and ensure both can exercise that authority outside normal working hours when the workflow operates then.

- Security shall verify the designated mechanism can suspend the affected action and, where applicable, revoke operating credentials and stop pending work.

- Owners shall document the manual process, affected queues, minimum recovery capacity, and means of preventing duplicate external effects.

## 8.5 After suspension

- The incident commander shall assign responsibility for completed or pending actions, affected records, correction, and required notifications.

- The business owner shall document the anticipated impact of remaining offline and the evidence required to resume.

- The release authority shall specify any restricted restart population, additional monitoring, and rollback conditions.

- The technical owner shall verify that queued transactions, retries, and downstream effects are reconciled before normal operation resumes.

The incident process shall establish the record from discovery through restoration.<sup>3</sup>

## 8.6 Unavailable safeguards

Where a safeguard essential to approval becomes unavailable:

- the operator shall stop the affected activity or use a preapproved continuity process

- where neither option can be exercised within existing authority, the operator shall escalate to the designated incident commander and the accountable business executive

- personnel shall preserve relevant evidence and record the operational state at the time of escalation

- only the delegated restoration authority may return the workflow to approved use

## 8.7 Retirement

Retirement shall include:

- disabling identities and integrations

- removing access

- arranging data disposition

- retaining required decision and incident records under approved schedules

# 9. Decisions, records, and evidence

## 9.1 Decision records

The authorizing authority shall record the specific proposition approved and the evidence supporting it. The decision shall distinguish verified operating controls from proposed treatments and describe residual uncertainty. For elevated uses, the record shall specify:

- who can pause the affected activity

- alternate coverage

- which events compel escalation

- the criteria for reauthorization

No release shall be represented as compliant with a specific external instrument solely because an internal control is cross mapped to it.

## 9.2 Required disposition fields

Each decision shall include:

- the requested capability and effective version

- permitted scope

- prohibited scope

- approving authority

- date

- evidence reviewed

- outstanding conditions

- condition owners

- review or expiry date

For elevated uses it shall also include:

- the named incident authority and alternate

- authority to correct consequential outcomes

- the evidence required for restart

The decision record shall state which conditions prevent activation and which permit activity subject to ongoing verification. An unresolved release blocker shall prevent use of the affected capability until the designated authority records an eligible disposition.

## 9.3 Keeping approvals current

The approving authority shall ensure that material claims remain supported when systems, suppliers, or legal obligations change.

- The business owner shall request review before expanding impact.

- The operator shall restrict the affected capability if an essential approval condition fails.

- Where suspension would itself create material harm, the designated authority shall document the continuity option, scope, expiration, and monitored conditions.

The authorization shall remain accessible to reviewers and responders.

## 9.4 Release and configuration records

The technical owner shall maintain a release record that identifies:

- the deployment environment

- the approved version or provider change channel

- identity configuration

- authorized data paths

- the responsible operator

Where the provider controls model version selection, the owner shall record which changes are observable, what notification commitments apply, and which checks can detect changes in behavior. The approving authority shall specify any resulting limits on eligible use. The record shall provide sufficient detail for an independent verifier to identify which production configuration was authorized.

## 9.5 Evidence maintenance

The technical owner shall maintain evidence of:

- the deployed configuration

- relevant test results

- corrective decisions

- material changes

- oversight

- suspension and restoration

When records contain personal or restricted information, access and retention shall follow approved rules for the evidence store.

## 9.6 Release evidence

Release evidence shall state:

- the scope exercised

- methods used

- decision criteria

- material exclusions

- results

- disposition of unresolved findings

Evidence shall reference the applicable records, configuration snapshots, or test outputs. The retention period shall be set under the applicable records schedule with Legal and Privacy. Access shall be limited to authorized roles. Where records include personal or confidential data, the owner shall minimize their contents and record the applicable handling and disposition requirements.

# 10. Exceptions and noncompliance

## 10.1 Exceptions

An exception shall record:

- the specific requirement and scope

- rationale

- residual risk

- compensating safeguard

- evidence

- accepting authority

- expiration

- remediation owner

Exceptions cannot waive applicable law or authorize prohibited activity. Upon expiration the owner shall correct, obtain a renewed decision, or suspend the activity.

## 10.2 Noncompliance

Noncompliance may result in:

- access restriction

- corrective action

- contract remedies

- applicable employment procedures

# 11. Delegation and conflicts of interest

Enterprise Risk shall maintain named approval roles and financial, operational, and other material limits of their delegation. An approver shall elevate a decision where:

- the proposed exposure exceeds delegation

- no qualified alternate can independently evaluate the evidence

- reasonable disagreement over a material impact remains unresolved

Development or procurement sponsorship shall confer neither verification authority nor elevated acceptance authority.

# 12. Training, attestation, and assurance

## 12.1 Training

- Personnel shall complete training appropriate to their role before elevated use.

- Managers shall ensure personnel know which uses are approved, how to recognize consequential or sensitive activity, and where to report uncertainty.

- Training for approvers, technical owners, and oversight staff shall address their actual authority and obligations.

- Training for oversight personnel shall also cover detecting a material error, reviewing source evidence, refusing or correcting an action, escalation, and the limits of their authority.

## 12.2 Attestation and sampling

- Enterprise Risk shall periodically sample approvals against production inventories, reconcile material differences, and assign remediation dates.

- Owners of elevated uses shall attest, on the cycle published by Enterprise Risk, to current scope, effective controls, and pending exceptions.

- A missed attestation shall be escalated to the responsible executive for a documented decision on continuation.

# 13. Management review and reporting

Enterprise Risk shall prepare a periodic report for the governing body on:

- approved elevated uses

- unresolved material conditions and findings

- expired and material exceptions

- suspensions

- recurring events and failures

- material dependencies shared across workflows, including concentration of exposure across business units

- Business owners shall attest to current scope and performance at the reassessment point specified in the approval record.

- The policy owner shall retain evidence of policy approval, issuance, communication, and review.

- Internal Audit may examine whether independently sampled deployments match their authorized scope and whether exceptions passed through the proper authority.

# 14. Independent review and remediation

The policy owner shall track material findings from assessments, incidents, and independent reviews. Each finding shall identify:

- the affected requirement and scope

- the accountable owner

- the due date

- required validation

- current disposition

A finding shall be closed only when the responsible verifier has reviewed supporting evidence or the designated authority has formally accepted an eligible remaining exception. Internal Audit shall retain access to evidence necessary for its independent assurance role.<sup>2</sup>

# 15. Changes in ownership and scope

- A departing business or technical owner shall transfer responsibilities and outstanding conditions to a named successor.

- The responsible executive shall suspend an elevated use when required ownership cannot be reestablished within the period set by the governing body.

- Owners consolidating, restructuring, or transferring a workflow shall review destination accounts, processing terms, retained evidence, and decision authority before transfer.

- Policy interpretations shall be recorded by Enterprise Risk with Legal participation when they affect legal applicability.

# 16. Authorization schedule

The approving body shall adopt and maintain an authorization schedule before this policy takes effect. At minimum, the schedule shall identify the responsible role and alternate for:

- routine authorization

- elevated release

- exception acceptance

- emergency suspension and restoration

It shall identify which decisions are reserved for the executive governing body and specify where approval records are kept. The policy owner shall publish the current schedule with the policy and remove or replace it when delegations change.

# 17. Framework and evidence crosswalk

Applicability of external law shall be recorded separately by Legal. The following frameworks provide reference material:<sup>4</sup>

- **SCF 2026.4 catalog:** reference controls AAT‑01 for approval and communication of policy, AAT‑05 for responsibilities, and AAT‑44 and AAT‑45 for autonomy and oversight

- **AI RMF:** organizes lifecycle risk

- **ISO/IEC 42001:** supports management system governance

- **ISO/IEC 42005:** supports impact assessment

Retain the approving decision, current published policy, communication record, and reassessment history.

# Appendix A. Real world incidents behind these requirements

The incidents below are public. Each is listed with the sections of this policy that address the failure it illustrates. Descriptions summarize the cited sources and are not findings about any other organization.

| **Incident**                                           | **What happened**                                                                                                                                                                                                                                                                                                                                                          | **Policy sections that apply**                                                                             |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **Samsung, generative AI source code exposure (2023)** | Engineers at one Samsung division reportedly pasted internal source code and meeting content into ChatGPT. Samsung then banned generative AI tools on company devices and networks. Samsung reportedly found that about 4 percent of surveyed employees had pasted sensitive data into the tool at least once.<sup>5</sup>                                                 | Sections 5, 6.5, and 6.6: prohibited activity, supplier and data boundaries, personal information.         |
| **Air Canada chatbot ruling (2024)**                   | A website chatbot told a customer he could claim a bereavement fare retroactively, which the airline policy did not allow. The British Columbia tribunal rejected the argument that the chatbot was a separate entity, held the airline responsible for all information on its website, and ordered it to pay the fare difference of \$812.02.<sup>6</sup>                 | Sections 7.1 and 7.2: authoritative sources and response to inaccurate information.                        |
| **Rite Aid facial recognition order (2023)**           | The FTC alleged that Rite Aid used facial recognition in hundreds of stores from 2012 to 2020 without reasonable accuracy testing, and that false matches were more likely in plurality Black and Asian communities. The order bans the technology for five years and requires deletion of the images. Rite Aid stated that it disagreed with the allegations.<sup>7</sup> | Sections 6.4, 8.1, and 8.4: required reviews, evidence before release, and emergency authority to suspend. |
| **iTutorGroup age screening settlement (2023)**        | The EEOC alleged that recruiting software was set to reject women aged 55 or older and men aged 60 or older, affecting more than 200 applicants. One applicant noticed after resubmitting an identical application with a later birth date. The company paid \$365,000 and denied wrongdoing.<sup>8</sup>                                                                  | Sections 4.5, 6.3, and 7.3: approval boundaries, human oversight, and individual review and correction.    |

# 18. Agents and tool connections

This section applies in addition to sections 4 to 9 to any system that acts through tools.<sup>9</sup>

## 18.1 Scope and definitions

An agent is an AI system that plans and takes actions through tools, application interfaces, browsers, code execution, or other agents, with or without a person approving each step.

A tool connection is any component that gives an agent access to a system or data source. This includes Model Context Protocol (MCP) servers, plugins, extensions, skills, and custom connectors.

These requirements apply to any connector type. MCP is named as the current common example, and the requirements do not depend on it.

## 18.2 Agent registration and ownership

No agent shall operate in a production or business system until it is registered.

The registration shall record:

- the accountable human owner and technical custodian

- the purpose and approved population

- every system, data class, and tool connection the agent can reach

- the approval tier for each action it can take

- the approver and the review date

## 18.3 Agent identity and credentials

Each agent shall have its own identity. Agents shall not use a shared account or a person’s login.<sup>10</sup>

Credentials shall be limited to the task, expire automatically, and be revoked when the agent is retired or its owner changes.

Secrets shall not be placed in prompts, instructions, or shared memory.

## 18.4 Action authority

Access shall be read only unless a write capability is approved for a named task.

A person shall approve before an agent takes any of these actions:

- an irreversible or hard to reverse change

- a payment, commitment, or contract change

- a message to a customer, regulator, or other external party

- a change in a production system

- a decision that affects employment, credit, health, or similar outcomes for an individual

The approval prompt shall show the actual action and its target, not a summary written by the agent.

## 18.5 Untrusted content

Text retrieved from web pages, email, documents, tickets, and tool outputs shall be treated as data. It shall not be treated as instruction.

An agent that reads untrusted content shall not also hold access to sensitive data and a way to send data outside the organization, unless security approves a compensating control and records it.

Testing before release shall include injected instructions in each content source the agent reads.

## 18.6 Tool connections

Only connectors on the approved list shall be installed or enabled.

Before approval, the reviewer shall record:

- the publisher and the source of the code

- the permissions and data the connector requests

- how it authenticates, and whether it runs locally or remotely

- whether it can run with more access than the user who invokes it

Versions shall be pinned. Any update that changes permissions or behavior shall be reviewed again before use.

Remote connectors shall require authentication and shall log each call with the agent identity.

The security team shall maintain an inventory of connectors in use and shall remove any that are not on the approved list.

## 18.7 Memory and retention

The owner shall record what an agent may remember across sessions, where it is stored, and how long it is kept.

Memory shall be included in deletion, correction, and legal hold processes.

## 18.8 Logging and suspension

The system shall log each tool call, the identity used, the approval given, and the result, in a form that allows reconstruction of what the agent did.

A named person shall be able to suspend any agent immediately. The suspension control shall be tested before release and at least once a year.

## 18.9 Coding agents

Coding agents shall be limited to approved repositories and shall not hold production credentials.

A person shall review changes before they are merged, including every added dependency.

*This is a model document. Adapt it to your organization and have counsel review it before adoption.*

# Sources

1\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [ISO/IEC 42001:2023](https://www.iso.org/standard/42001)

2\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

3\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3)

4\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1); [ISO/IEC 42001:2023](https://www.iso.org/standard/42001); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005)

5\. [<u>Bloomberg, Samsung Bans Staff’s AI Use After Spotting ChatGPT Data Leak, May 2, 2023 (subscription required)</u>](https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak); [<u>TechCrunch, Samsung bans use of generative AI tools like ChatGPT after April internal data leak, May 2, 2023</u>](https://techcrunch.com/2023/05/02/samsung-bans-use-of-generative-ai-tools-like-chatgpt-after-april-internal-data-leak)

6\. [<u>Moffatt v. Air Canada, 2024 BCCRT 149, British Columbia Civil Resolution Tribunal, February 14, 2024</u>](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do); [<u>American Bar Association, Business Law Today, BC tribunal confirms companies remain liable for information provided by AI chatbot, February 2024</u>](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)

7\. [<u>Federal Trade Commission, Rite Aid facial recognition complaint and order, December 19, 2023</u>](https://www.ftc.gov/node/82185), FTC v. Rite Aid Corp., No. 2:23-cv-5023 (E.D. Pa.)

8\. [<u>U.S. Equal Employment Opportunity Commission, iTutorGroup to Pay \$365,000 to Settle EEOC Discriminatory Hiring Suit, press release, September 11, 2023</u>](https://eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit); EEOC v. iTutorGroup, Inc., No. 1:22-cv-02565 (E.D.N.Y.)

9\. [<u>OWASP GenAI Security Project, Top 10 for Agentic Applications 2026, December 9, 2025</u>](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-for-2026/); [<u>Help Net Security, Prompt injection still drives most agentic AI security failures in production, June 11, 2026</u>](https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/)

10\. [<u>NIST NCCoE, Accelerating the Adoption of Software and AI Agent Identity and Authorization, concept paper, February 5, 2026</u>](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd)
{% endraw %}
