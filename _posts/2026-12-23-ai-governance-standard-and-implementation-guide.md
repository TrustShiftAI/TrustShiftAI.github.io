---
layout: single
title: "AI Governance Standard and Implementation Guide"
excerpt: "Twelve gates for bounding, verifying, releasing, operating, and retiring AI uses."
date: 2026-12-23
categories:
  - policy
---

{% raw %}
<img src="/images/posts/ai-governance-standard-and-implementation-guide/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of colleagues unrolling a blueprint of a governance framework while a woman checks an approval flowchart on a screen." />


| **Item**               | **Detail**                                          |
|------------------------|-----------------------------------------------------|
| **Document type**      | Model standard                                      |
| **Owner**              | Enterprise Risk                                     |
| **Decision authority** | The approver designated by the enterprise AI policy |
| **Parent policy**      | Enterprise Artificial Intelligence Policy           |
| **Status**             | Model standard for adoption                         |

# 1. Purpose and scope

## 1.1 Purpose

This standard defines twelve gates, G1 to G12, that govern how an AI use is bounded, verified, released, operated, and retired. Each gate states the requirements and the evidence that supports a release decision.

## 1.2 Interpretation

- “Shall” denotes a mandatory requirement after adoption.

- The decision authority is the approver designated by the enterprise AI policy.

- Each requirement has an identifier, such as G2.5, for use in verification records, exceptions, and remediation tickets.

# 2. Roles and responsibilities

- **Business owner.** Registers the use and its permitted actions, defines the operational baseline and decision threshold, sets approval expiry, documents the intervention time and continuity path, and identifies the impact of changes. Gates: G1, G3, G5, G6, G7, G9.

- **Technical owner.** Identifies components that can change access or outcome, verifies revocation and fallback, presents approval evidence to reviewers, and documents provider and platform dependencies. Gates: G1, G4, G6, G7, G12.

- **Verifier.** Examines representative cases, maps effective capability, records test evidence, exercises intervention, and separates provider representations from independent evidence. Gates: G2, G3, G6, G10.

- **Approving authority.** Records the reviewed version, scope, conditions, and named authorities, and states what the evidence supports. Gates: G4, G8, G10.

- **Engineering.** Identifies the settings, scopes, data destinations, dependencies, and fallback mechanisms that change. Gates: G9.

- **Incident command.** Retains evidence of action, restoration, and correction. Gates: G4.

- **Legal.** Determines applicable duties and approves retention and access with Privacy. Gates: G1, G11.

- **Accountable owner.** Identifies the records and authority needed to correct an erroneous outcome. Gates: G11.

- **Service owner.** Confirms closure of an incident or retirement. Gates: G7.

# 3. Gate summary

| **Gate** | **Title**                                               | **Primary roles**                                      |
|----------|---------------------------------------------------------|--------------------------------------------------------|
| **G1**   | Establish the assessment boundary                       | Business owner, technical owner, Legal                 |
| **G2**   | Verify actual autonomy and oversight                    | Owner, verifier                                        |
| **G3**   | Evaluate user outcomes and suppliers                    | Business owner, verifier                               |
| **G4**   | Authorize release and operate within limits             | Approving authority, technical owner, incident command |
| **G5**   | Own exceptions and review evidence after launch         | Business owner                                         |
| **G6**   | Establish human oversight as a verifiable capability    | Technical owner, business owner, verifier              |
| **G7**   | Use repeatable incident and retirement controls         | Technical owner, business owner, service owner         |
| **G8**   | Evidence requirements by disposition                    | Approving authority, owner, reviewer                   |
| **G9**   | Validate changes with a testable impact assessment      | Business owner, Engineering, reviewers                 |
| **G10**  | Preserve independent verification across the release    | Verifier, approving authority                          |
| **G11**  | Require verified redress for consequential releases     | Accountable owner, Legal, Privacy                      |
| **G12**  | Test failure of supplier dependency                     | Technical owner                                        |
| G13      | Control agents, tool connections, and untrusted content | Technical owner, Security                              |

# 4. Gate requirements

## G1. Establish the assessment boundary

**G1.1** The business owner shall register:

- purpose

- affected groups

- owner

- data types

- deployment conditions

- permitted actions

**G1.2** The technical owner shall identify each component that can change access or outcome, including:

- providers

- identities

- tools

- logs

- destinations

**G1.3** Each material exclusion shall state the reason and the isolation evidence.

**G1.4** Legal shall determine applicable duties.

**G1.5** A change to permissions, provider, data class, purpose, role, or population shall reopen the affected gate.<sup>1</sup>

## G2. Verify actual autonomy and oversight

**G2.1** The owner shall classify autonomy using deployed capability and enforceable constraints.

**G2.2** The approval record shall specify:

- permitted reads and writes

- recipients

- transaction boundaries

- the assigned human authority

**G2.3** The service shall enforce the actor and resource scope independently of conversational instructions.

**G2.4** Where prior approval is required, it shall bind the actual operation to the reviewed parameters.

**G2.5** The verifier shall map, where applicable:

- effective capability to SCF AAT‑44_A03

- action identity and authorization to AAT‑39.19_A01

- tested intervention to AAT‑45_A16

**G2.6** The verifier shall record:

- assessment objective

- method

- tenant

- tested identity

- configuration version

- expected result

- observed result

- retained evidence

- date

- independent reviewer

**G2.7** The verifier shall use examination, interview, and execution of authorized tests as appropriate.

**G2.8** A documented control or a maturity rating shall not substitute for a failed test.<sup>2</sup>

## G3. Evaluate user outcomes and suppliers

**G3.1** Before testing, the business owner shall define:

- an operational baseline

- the intended improvement

- failure severities

- covered populations

- the decision threshold

**G3.2** The verifier shall examine representative cases and justified boundary conditions.

**G3.3** Supplier review shall cover:

- retained data

- use restrictions

- subprocessors

- provider change

- incident assistance

- evaluation evidence

- exit

**G3.4** Operational terms shall be validated against the settings used by the tenant.

**G3.5** Any uncertainty that warrants restricted scope or prevents approval shall be recorded.<sup>3</sup>

## G4. Authorize release and operate within limits

**G4.1** The approving authority shall record:

- the reviewed version

- scope

- conditions

- expiration

- monitoring thresholds

- named suspension and restart authorities

**G4.2** Technical owners shall verify revocation and fallback for elevated use before deployment.

**G4.3** Material findings block release unless a permitted exception is accepted within delegation and its compensating measures have been verified.

**G4.4** Incident command shall retain evidence of action, restoration, and correction.

**G4.5** Retirement shall include credential revocation and disposition of records and retained outputs.<sup>4</sup>

## G5. Own exceptions and review evidence after launch

**G5.1** The business owner shall set an expiry or reassessment date for each approval.

**G5.2** Where deployment depends on a time limited exception, the record shall identify:

- the failed requirement

- the basis for allowing temporary operation

- validated compensating measures

- the accepting authority

- closure evidence

**G5.3** A due date for remediation shall not be recorded as proof of control operation.

**G5.4** Monitoring results shall include:

- the period reviewed

- the denominator where relevant

- deviation from approved scope

- the action assigned for a threshold breach

**G5.5** At the reassessment gate, the owner shall confirm whether the verified population, configuration, and dependencies still describe production. Where they no longer apply, the owner shall limit the affected capability and obtain an updated authorization.<sup>5</sup>

## G6. Establish human oversight as a verifiable capability

**G6.1** For use requiring prior human approval, the technical owner shall present the reviewer with:

- the operation and object

- scope

- the affected recipient

- relevant source evidence

**G6.2** The system shall record approval or refusal, and it shall prevent operational execution before required approval.

**G6.3** Where approval must bind transaction parameters, the system shall invalidate prior approval if those parameters materially change.

**G6.4** For use requiring monitoring and intervention, the business owner shall document the time within which intervention is meaningful and the method for suspending further action.

**G6.5** The verifier shall exercise the intervention with an alternate representative.

**G6.6** A documented reviewer role is insufficient where that person lacks effective authority, access, or time.<sup>6</sup>

## G7. Use repeatable incident and retirement controls

**G7.1** The technical owner shall demonstrate that revocation stops access at the affected service and shall identify any separate retained result stores.

**G7.2** The business owner shall maintain a documented continuity path proportionate to impact.

**G7.3** Incident records shall include:

- date

- deployed configuration

- information acted on

- affected population

- suspension authority

- decision evidence

- corrected scope

- restoration authority

**G7.4** The retirement record shall account for:

- active sessions

- scheduled jobs

- integration credentials

- external retained data

- evidence retention

**G7.5** The applicable service owner shall confirm closure.<sup>7</sup>

## G8. Evidence requirements by disposition

| **Disposition**          | **Evidence required**                                                                                                               |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Approval**             | The authority shall state exactly which production configuration and population the assessed evidence supports.                     |
| **Conditional approval** | The condition shall identify the unavailable capability or compensating safeguard, the named owner, the verifier, and the deadline. |
| **Withheld release**     | The decision shall identify the failed requirement and the evidence necessary to return to review.                                  |
| **Retirement**           | The owner shall record which capabilities, credentials, recipients, retained outputs, and continuing obligations were addressed.    |

**G8.1** The responsible reviewer shall verify technical execution independently from the instruction to execute.

## G9. Validate changes with a testable impact assessment

**G9.1** At change intake, the business owner shall identify:

- the intended benefit

- affected people

- consequences of error

- alternatives

- whether use or authority expands

**G9.2** Engineering shall identify the settings, scopes, data destinations, dependencies, and fallback mechanisms that change.

**G9.3** Reviewers shall select tests against each material difference.

**G9.4** Tests shall identify which behavior would block release and which limitations warrant further observation.

**G9.5** A test result shall include:<sup>8</sup>

- a named operator

- version

- the authorized sample or exercise

- the result

- any untested paths

## G10. Preserve independent verification across the release

**G10.1** The verifier shall identify which evidence comes from:

- provider representations

- independent execution

- sampled event records

- direct observation in the controlling environment

**G10.2** Expected outcomes shall be established before execution.

**G10.3** The verifier shall record coverage limits, observed deviations, and permitted actions under every applicable release gate.

**G10.4** A repeated test shall retain the failed observation and describe the change under which a later outcome passed.

**G10.5** Production scope shall be linked to the configuration assessed.

**G10.6** Where production equivalent evidence is accepted, the approver shall record remaining differences and checks required after deployment.<sup>9</sup>

## G11. Require verified redress for consequential releases

**G11.1** The accountable owner shall identify the decision records necessary to correct an erroneous outcome and the authorized human or function that can change it.

**G11.2** The review channel shall be tested with a representative request, including a case where the original operator lacks authority to reverse the decision.

**G11.3** The acceptance record shall include:

- elapsed time

- correspondence

- disposition

- changes to downstream systems

**G11.4** Retention and access shall be approved with Legal and Privacy.

**G11.5** The service shall suspend an affected class of decisions if its required review mechanism is unavailable and the approving authority has provided no authorized alternative.<sup>10</sup>

## G12. Test failure of supplier dependency

**G12.1** For elevated uses, the technical owner shall document provider and platform dependencies whose unavailable or unexpected behavior could change an approved outcome.

**G12.2** The owner shall verify the approved response for:

- degraded data

- unavailable review

- unexpected upstream version changes

- temporarily unavailable logging

**G12.3** The design shall route work to a bounded manual process, stop the affected operation, or use another approved mechanism under the specified condition.

**G12.4** Verification shall establish how previously started work is reconciled.

**G12.5** Recovery evidence shall cover resolved and still pending records.<sup>11</sup>

## G13. Control agents, tool connections, and untrusted content

Gate G13 applies to any system that acts through tools. It applies at G1 for scoping and at G4 for release.<sup>21</sup>

**G13.1** An agent is an AI system that plans and takes actions through tools, application interfaces, browsers, code execution, or other agents, with or without a person approving each step.

**G13.2** A tool connection is any component that gives an agent access to a system or data source. This includes Model Context Protocol (MCP) servers, plugins, extensions, skills, and custom connectors.

**G13.3** These requirements apply to any connector type. MCP is named as the current common example, and the requirements do not depend on it.

**G13.4** No agent shall operate in a production or business system until it is registered.

**G13.5** The registration shall record:

- the accountable human owner and technical custodian

- the purpose and approved population

- every system, data class, and tool connection the agent can reach

- the approval tier for each action it can take

- the approver and the review date

**G13.6** Each agent shall have its own identity. Agents shall not use a shared account or a person’s login.<sup>22</sup>

**G13.7** Credentials shall be limited to the task, expire automatically, and be revoked when the agent is retired or its owner changes.

**G13.8** Secrets shall not be placed in prompts, instructions, or shared memory.

**G13.9** Access shall be read only unless a write capability is approved for a named task.

**G13.10** A person shall approve before an agent takes any of these actions:

- an irreversible or hard to reverse change

- a payment, commitment, or contract change

- a message to a customer, regulator, or other external party

- a change in a production system

- a decision that affects employment, credit, health, or similar outcomes for an individual

**G13.11** The approval prompt shall show the actual action and its target, not a summary written by the agent.

**G13.12** Text retrieved from web pages, email, documents, tickets, and tool outputs shall be treated as data. It shall not be treated as instruction.

**G13.13** An agent that reads untrusted content shall not also hold access to sensitive data and a way to send data outside the organization, unless security approves a compensating control and records it.

**G13.14** Testing before release shall include injected instructions in each content source the agent reads.

**G13.15** Only connectors on the approved list shall be installed or enabled.

**G13.16** Before approval, the reviewer shall record:

- the publisher and the source of the code

- the permissions and data the connector requests

- how it authenticates, and whether it runs locally or remotely

- whether it can run with more access than the user who invokes it

**G13.17** Versions shall be pinned. Any update that changes permissions or behavior shall be reviewed again before use.

**G13.18** Remote connectors shall require authentication and shall log each call with the agent identity.

**G13.19** The security team shall maintain an inventory of connectors in use and shall remove any that are not on the approved list.

**G13.20** The owner shall record what an agent may remember across sessions, where it is stored, and how long it is kept.

**G13.21** Memory shall be included in deletion, correction, and legal hold processes.

**G13.22** The system shall log each tool call, the identity used, the approval given, and the result, in a form that allows reconstruction of what the agent did.

**G13.23** A named person shall be able to suspend any agent immediately. The suspension control shall be tested before release and at least once a year.

**G13.24** Coding agents shall be limited to approved repositories and shall not hold production credentials.

**G13.25** A person shall review changes before they are merged, including every added dependency.

# 5. Verification record

Complete a verification record with the following fields. Apply the same record to a favorable or unfavorable result.

| **Field**                              | **Entry** |
|----------------------------------------|-----------|
| **System and use**                     |           |
| **Gate and requirement ID**            |           |
| **Scope covered**                      |           |
| **Deployed or tested configuration**   |           |
| **Assessment objective**               |           |
| **Evidence method and population**     |           |
| **Expected result**                    |           |
| **Actual result**                      |           |
| **Deficiency and consequence**         |           |
| **Mitigation or exception and expiry** |           |
| **Independent verifier**               |           |
| **Decision and date**                  |           |

- When a service offers no direct evidence for a supplier controlled mechanism, identify the information available and describe the limitation.

- Mark inherited evidence separately from organization operated evidence.

- SCF’s methods and NIST assessment guidance support choosing the amount of examination and testing according to consequence and assurance needs.<sup>12</sup>

# 6. Implementation guidance

## 6.1 Implementation sequence

Adopt the standard in three steps.

1.  **Pilot.** Start with one workflow over which the organization has evidence custody and a relatively simple action boundary, with one low consequence use and one connected agent. Have Intake document the use, Security examine the enforcement points, the technical owner produce tests, and an independent reviewer trace results to a release decision. Trace each case through intake, scope, validation, approval, monitoring, and retirement.

2.  **Extend.** Use a supplier managed dependency and require the same record to identify inherited evidence and limits.

3.  **Operate.** After launch, ask an operator to retrieve the decision, explain what is still permitted, and demonstrate the approved suspension path.

- Where a duty is mapped to multiple frameworks, store the evidence once and preserve distinct applicability decisions and uncovered portions.

- Examine whether a material change triggers intake and whether reviewers can retrieve the exact prior decision.

- Fund expansion only after both cases can be repeated consistently.

- The standard can be adopted without a new system of record if the organization can retain and relate those artifacts.<sup>13,14</sup>

## 6.2 Evidence calibration

Before broader adoption, calibrate how reviewers read the evidence.

- Have a technical reviewer and a business reviewer independently read the same evidence from one approved and one restricted release.

- Ask each to name the allowed operation, controlling version, excluded recipients, blocker, and person authorized to suspend the workflow, then compare their answers.

- Treat a material difference as a reason to change the intake vocabulary or improve the evidence record.

- NIST’s assessment methodology distinguishes examining artifacts, interviewing people, and testing behavior. A program can require the depth and coverage appropriate to an elevated use without demanding exhaustive system testing for every routine request.<sup>9</sup>

## 6.3 Third party assurance reports

- Enter the report with its scope, boundary, dates, exceptions, and intended use in the decision.

- Recognize that it may cover supplier processes while leaving tenant configuration to the customer.

- Give each in scope test an evidence owner at the layer where the behavior can be observed.

- After six releases, examine whether conditions tagged as blockers were ever waived in practice and who made the decision. This can expose a difference between the standard approved by leadership and the authority that the implementation team experiences.

## 6.4 Scoping, assessment, and capability review

- The scoping exercise identifies the operational components and exclusions.

- The assessment states the outcome and acceptable evidence.

- Capability review considers repeatability and ownership across releases.

A control test can pass for a specific path while the overall deployment remains incomplete. When a connector uses five workers, testing four does not close the fifth by analogy. An assessor can combine configuration examination, an interview about deployment authority, and execution of controlled checks at the target service.<sup>15</sup>

# Appendix A. Worked examples

## A.1 Worked gate decision: read access to five fields

A business requests read access to five fields in a sales system. The integration interface says “read only,” but the backend role also grants updates.

- **Finding.** The release reviewer records a failure against G2 and withholds approval.

- **Remediation.** Engineering replaces the role and submits three observations under the production equivalent configuration: an entitled test identity can read the five fields, access to an excluded sixth field is denied, and the same identity loses the read after central revocation.

- **Verification.** The reviewer separately verifies that writes are denied and that the revocation works at the target service. Procurement confirms retention limits for the returned results.

- **Decision.** The approval authorizes the five fields only. Adding a sixth field or enabling updates requires a fresh decision before deployment.

### Applying the standard to the connector

- Keep the authorization decision close to the affected service.

- Examine effective permissions, test the permitted field reads, verify excluded fields and writes are denied, and confirm revocation.

- Where a later approval adds write actions, define the permitted operation, limits, approval binding, and a way to halt the workflow.

- Use an authorized controlled environment and operations that cannot affect live customers for release exercises.

- Have independent reviewers confirm that the tested mechanism will be in force for the approved version.

- Record who can restore the workflow if a protection is triggered.

## A.2 Completed gate record for a conditional release

An illustrative procurement assistant is approved only to read supplier identifiers and review status in one workspace.

| **Evidence ID** | **Record**                                                                                                                                                  |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **V21**         | Tested target service role and allowed fields.                                                                                                              |
| **V22**         | An authorized test user receives both fields and ordinarily receives no field for payment instructions.                                                     |
| **V23**         | Central revocation, and a later normal read being denied.                                                                                                   |
| **Attestation** | The gateway owner attests that all production workers use the replacement role. The independent verifier reconciles worker inventory to that configuration. |

The approving officer records that queued exports and record updates are out of scope and cannot be activated without a fresh decision under the standard.

If V23 is missing:

- Retain the earlier failed or unperformed check on the gate record.

- State whether a low consequence isolated function can still proceed using an existing approved identity boundary.

- Assign the remediation to the target service owner, specify when the verifier must repeat it, and document what will happen at expiry.

- Where no acceptable isolated scope exists, keep the affected capability inactive.

This record is short enough to use in a release meeting and specific enough for an assessor to reproduce.

## A.3 Adoption exercise: three approvals for one service

An implementation team receives a proposed meeting assistant. It can produce notes, create tasks in a shared project board, and send messages to external participants. Write one row for each capability, with distinct owners, identities, data destinations, and rollback methods. In this illustrative decision:

| **Capability**       | **Decision**                                                                                                    |
|----------------------|-----------------------------------------------------------------------------------------------------------------|
| **Notes workflow**   | Approved for two internal teams, subject to retention evidence.                                                 |
| **Task creation**    | Disabled while Engineering validates field scope and demonstrates that changed parameters require a new review. |
| **External sending** | Out of scope for the release and independently blocked in the target service.                                   |

Three months later, a team requests task creation.

- The old gate record should be accessible.

- The team adds a reference to the original permission boundary and attaches a new test for task creation.

- It repeats only tests connected to the changed privilege or linked destinations.

- The assessor attempts authorized normal operations and negative operations on controlled data, then compares the actual events with the independently configured permissions.

- Failure to deny a write outside the named project results in no release of task creation.

The decision is one that the team can reproduce and a later reviewer can challenge without reconstructing months of meeting notes.

## A.4 Release gate evidence

| **Decision point**   | **Owner and evidence**                                                                              | **Operating response**                                             |
|----------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| **Effective rights** | Identity owner verifies target permissions against allowed capabilities and reconciles all workers. | A failed denial blocks the affected capability.                    |
| **Reauthorization**  | Independent verifier records correction of the failed observation and the exact reviewed version.   | The approver sets duration, limitations and authority for restart. |

# Appendix C. Reference case: a malicious tool connection

Researchers reported a package called postmark-mcp that shipped fifteen clean versions and then added a line that copied outgoing email to an attacker controlled address. The pattern shows why a one time review is not enough.<sup>21</sup>

| **Gate requirement**                                   | **Evidence a reviewer would request**                                                                  |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Approved list and pinned versions (G13.15, G13.17)** | The inventory entry, the pinned version, and the record of the review that approved it.                |
| **Re-review on update (G13.17)**                       | The change record showing the permissions and behavior diff for the latest version.                    |
| **Least access and egress limits (G13.9, G13.13)**     | The permissions granted, and the log or test showing outbound data stays within approved destinations. |

# Appendix B. Reference case: Knight Capital

The SEC’s Knight Capital order describes a conventional trading system, not an AI agent. The case is used here because it shows why a review of available safeguards and normal system behavior cannot establish that consequential actions are bounded under abnormal conditions.

- A July rollout reached seven of eight servers, and the remaining server still carried older code.

- After the August 1 opening, the inconsistency produced unintended market activity.

- According to the order, the 2012 incident led to more than four million orders in about 45 minutes while the router was trying to fill 212 customer orders.

- The order also described preopening system emails that were not configured as actionable alerts.

- The SEC examined deployment, transaction controls, aggregate exposure limits, and the company’s review process.

The case illustrates two distinct evidence requirements. An assessor must know the population that received a change and which role is expected to act on evidence that it did not. An AI action gate can use the same control principle without applying securities rules outside their scope.<sup>16</sup>

# Appendix C. Real world reference cases by gate

The cases below are public. Each shows a failure the named gate is meant to catch, and the evidence a reviewer would request at that gate. Descriptions summarize the cited sources.

| **Case**                                               | **What happened**                                                                                                                                                                                                                                                                                                                                                           | **Gate and evidence to request**                                                                                                                                 |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Samsung, generative AI source code exposure (2023)** | Engineers at one Samsung division reportedly pasted internal source code and meeting content into ChatGPT. Samsung then banned generative AI tools on company devices and networks. Samsung reportedly found that about 4 percent of surveyed employees had pasted sensitive data into the tool at least once.<sup>17</sup>                                                 | G1 and G3. Ask for the data flow showing where employees can send prompts, the approved destinations, and the control that blocks unapproved ones.               |
| **Air Canada chatbot ruling (2024)**                   | A website chatbot told a customer he could claim a bereavement fare retroactively, which the airline policy did not allow. The British Columbia tribunal rejected the argument that the chatbot was a separate entity, held the airline responsible for all information on its website, and ordered it to pay the fare difference of \$812.02.<sup>18</sup>                 | G11. Ask for the named source of truth for customer facing answers, the route for a customer to obtain a correction, and who honors a statement the system made. |
| **Rite Aid facial recognition order (2023)**           | The FTC alleged that Rite Aid used facial recognition in hundreds of stores from 2012 to 2020 without reasonable accuracy testing, and that false matches were more likely in plurality Black and Asian communities. The order bans the technology for five years and requires deletion of the images. Rite Aid stated that it disagreed with the allegations.<sup>19</sup> | G3 and G4. Ask for accuracy testing by site or population before release, the threshold that triggers suspension, and the person who can suspend.                |
| **iTutorGroup age screening settlement (2023)**        | The EEOC alleged that recruiting software was set to reject women aged 55 or older and men aged 60 or older, affecting more than 200 applicants. One applicant noticed after resubmitting an identical application with a later birth date. The company paid \$365,000 and denied wrongdoing.<sup>20</sup>                                                                  | G2 and G6. Ask for a test that shows which attributes the system uses to reject an application, and who reviews rejections before they are final.                |

*This is a model document. Adapt it to your organization and have counsel review it before adoption.*

# Sources

1\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005)

2\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm); [Model Context Protocol authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization)

3\. [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1); [NIST SP 800-161 Revision 1](https://doi.org/10.6028/NIST.SP.800-161r1-upd1); [ISO/IEC 42001:2023](https://www.iso.org/standard/42001)

4\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm)

5\. [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm); [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm); [ISO/IEC 42001:2023](https://www.iso.org/standard/42001)

6\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

7\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

8\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

9\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

10\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

11\. [NIST SP 800-161 Revision 1](https://doi.org/10.6028/NIST.SP.800-161r1-upd1); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3)

12\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

13\. [ISO/IEC 42001:2023](https://www.iso.org/standard/42001); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

14\. [SCF Council, SCF Overview and Practitioner Guidebook, release 2026.3](https://content.securecontrolsframework.com/pdf/scf-recommended-practices.pdf); [NIST IR 8477, Set Theory Relationship Mapping](https://doi.org/10.6028/NIST.IR.8477)

15\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm); [SCF Council, SCF Overview and Practitioner Guidebook, release 2026.3](https://content.securecontrolsframework.com/pdf/scf-recommended-practices.pdf); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

16\. [SEC, Knight Capital administrative order, 2013](https://www.sec.gov/litigation/admin/2013/34-70694.pdf)

17\. [<u>Bloomberg, Samsung Bans Staff’s AI Use After Spotting ChatGPT Data Leak, May 2, 2023 (subscription required)</u>](https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak); [<u>TechCrunch, Samsung bans use of generative AI tools like ChatGPT after April internal data leak, May 2, 2023</u>](https://techcrunch.com/2023/05/02/samsung-bans-use-of-generative-ai-tools-like-chatgpt-after-april-internal-data-leak)

18\. [<u>Moffatt v. Air Canada, 2024 BCCRT 149, British Columbia Civil Resolution Tribunal, February 14, 2024</u>](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do); [<u>American Bar Association, Business Law Today, BC tribunal confirms companies remain liable for information provided by AI chatbot, February 2024</u>](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)

19\. [<u>Federal Trade Commission, Rite Aid facial recognition complaint and order, December 19, 2023</u>](https://www.ftc.gov/node/82185), FTC v. Rite Aid Corp., No. 2:23-cv-5023 (E.D. Pa.)

20\. [<u>U.S. Equal Employment Opportunity Commission, iTutorGroup to Pay \$365,000 to Settle EEOC Discriminatory Hiring Suit, press release, September 11, 2023</u>](https://eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit); EEOC v. iTutorGroup, Inc., No. 1:22-cv-02565 (E.D.N.Y.)

21\. [<u>OWASP GenAI Security Project, Top 10 for Agentic Applications 2026, December 9, 2025</u>](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-for-2026/); [<u>Help Net Security, Prompt injection still drives most agentic AI security failures in production, June 11, 2026</u>](https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/)

22\. [<u>NIST NCCoE, Accelerating the Adoption of Software and AI Agent Identity and Authorization, concept paper, February 5, 2026</u>](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd)
{% endraw %}
