---
layout: single
title: "Privacy Risk Assessment and Data Protection Worksheet"
excerpt: "A worksheet for assessing privacy risk and data protection."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/privacy-risk-assessment-and-data-protection-worksheet/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a woman presenting a data flow map to colleagues while a machine funnels personal data icons into it." />


# 1. Instructions

## 1.1 When to complete this worksheet

- Complete one worksheet per processing purpose before launch or a material change.

- Copy the scenario and evidence fields for every material harm.

- Use the label “unknown” where reasonable steps have not resolved a fact.

## 1.2 Roles

| **Role**               | **Responsibility**                                                |
|------------------------|-------------------------------------------------------------------|
| **Business owner**     | Documents the proposal.                                           |
| **Privacy**            | Evaluates effects on people.                                      |
| **Legal**              | Determines which formal assessment and consultation duties apply. |
| **Decision authority** | Accepts, restricts, returns, or declines the proposal.            |

# Part A. Purpose, people, and necessity

## A.1 Assessment details

| **Field**                | **Entry** |
|--------------------------|-----------|
| **Activity and version** |           |
| **Owner**                |           |
| **Technical custodian**  |           |
| **Processor contact**    |           |
| **Reviewers**            |           |
| **Jurisdictions**        |           |
| **Launch decision date** |           |

## A.2 Purpose and people

| **Field**                                                 | **Entry** |
|-----------------------------------------------------------|-----------|
| **Purpose and expected benefit**                          |           |
| **People directly and indirectly affected**               |           |
| **Relevant vulnerable groups or strong power imbalances** |           |
| **Reasonable expectations**                               |           |
| **Proposed alternative**                                  |           |
| **Why a narrower use would or would not work**            |           |

## A.3 Authority and notice

| **Field**                                                   | **Entry** |
|-------------------------------------------------------------|-----------|
| **Authority for collection and use**                        |           |
| **Required notice**                                         |           |
| **Effect of exercising a right or declining participation** |           |
| **Assessment trigger and authorizing instrument**           |           |

# Part B. Data and inference register

Repeat this form for each source and destination.

| **Field**                           | **Entry** |
|-------------------------------------|-----------|
| **Data or inference**               |           |
| **Observed, supplied, or derived**  |           |
| **Collection point**                |           |
| **Affected group**                  |           |
| **Purpose**                         |           |
| **Who may use it**                  |           |
| **Vendor or subprocessor**          |           |
| **Location and transfer**           |           |
| **Retention and expiry**            |           |
| **How deletion propagates**         |           |
| **Tested exclusion or restriction** |           |

### Completing the register

- Include prompts, outputs, backups, logs, indexes, training use, and recipients where relevant.

- Attach a data flow and identify the systems that can change access, retention, or onward disclosure.

- State why any connected component is excluded and attach supporting isolation evidence.

- Label unknowns explicitly.<sup>1</sup>

# Part C. Harm assessment

Repeat this form for each credible harm.

| **Field**                        | **Entry** |
|----------------------------------|-----------|
| **Problematic action**           |           |
| **Affected individual or group** |           |
| **Effect**                       |           |
| **Duration and reversibility**   |           |
| **Likelihood**                   |           |
| **Severity**                     |           |
| **Current safeguard**            |           |
| **Evidence and confidence**      |           |
| **Remaining uncertainty**        |           |
| **Treatment and owner**          |           |

### Rating scales

| **Measure**    | **Levels**                 | **Basis**                                                           |
|----------------|----------------------------|---------------------------------------------------------------------|
| **Impact**     | Minor, significant, severe | Consequence, duration, difficulty of remediation, and vulnerability |
| **Likelihood** | Remote, plausible, likely  | Exposure and control evidence                                       |

### Escalation and legal assessment

- Escalate plausible severe effects or unresolved legal duties.

- Explain the result rather than multiplying ordinal judgments.

- Where GDPR Article 35 applies, complete the required DPIA elements and assess applicable Article 36 consultation requirements.

- Other regimes may require distinct timing and content.<sup>2</sup>

# Part D. Test and decision record

## D.1 Safeguard test record

Complete one record for each safeguard tested.

| **Field**                            | **Entry** |
|--------------------------------------|-----------|
| **Safeguard and linked requirement** |           |
| **Expected observable result**       |           |
| **Method and sample**                |           |
| **Actual result**                    |           |
| **Independent verifier**             |           |
| **Date and evidence**                |           |
| **Corrective action**                |           |

## D.2 Release decision

| **Field**                           | **Entry** |
|-------------------------------------|-----------|
| **Release decision**                |           |
| **Authorizing person**              |           |
| **Approved population and purpose** |           |
| **Conditions and due dates**        |           |
| **Monitoring**                      |           |
| **Basis to stop use**               |           |
| **Reassessment date and triggers**  |           |

# Part E. Alternatives and approvable scope

## E.1 Alternative considered

State the underlying business objective, the proposed design, and at least one lower exposure way to meet the objective.

| **Field**                           | **Entry** |
|-------------------------------------|-----------|
| **Business objective**              |           |
| **Proposed design**                 |           |
| **Lower exposure alternative**      |           |
| **Information each option needs**   |           |
| **People who could be affected**    |           |
| **Exposure removed**                |           |
| **Remaining exposure**              |           |
| **Business tradeoff**               |           |
| **Person who accepts the tradeoff** |           |
| **Reason the option was selected**  |           |

## E.2 Boundary decision

| **Field**                                            | **Entry** |
|------------------------------------------------------|-----------|
| **Allowed tenants**                                  |           |
| **Allowed populations**                              |           |
| **Allowed jurisdictions**                            |           |
| **Allowed processing purposes**                      |           |
| **Allowed fields**                                   |           |
| **Allowed recipients**                               |           |
| **Allowed retention**                                |           |
| **Future features that require a fresh review**      |           |
| **Configuration settings that must remain disabled** |           |

### Conditions

For each condition, record:

- the evidence needed

- the accountable person

- the date

- who verifies completion

If the condition is a release blocker, state when the decision must be revisited and which scope remains eligible in the interim.

# Part F. Assessment disposition

## F.1 Evidence completeness

| **Field**                         | **Entry** |
|-----------------------------------|-----------|
| **Sources inspected**             |           |
| **Production settings observed**  |           |
| **Tests executed**                |           |
| **Provider statements relied on** |           |
| **Unresolved questions**          |           |

- Record whether an unknown could change a legal applicability decision, a risk rating, or the scope.

- If it could, route it to the corresponding owner before approving the affected activity.

## F.2 Individual outcomes

| **Field**                                                                                               | **Entry** |
|---------------------------------------------------------------------------------------------------------|-----------|
| **Route for access, deletion, or correction**                                                           |           |
| **How an operator will locate a record, verify authority, trace downstream copies, and review effects** |           |
| **Closure condition, with named evidence and approval owner**                                           |           |
| **Records that require restricted access**                                                              |           |
| **How a person whose data appeared in another user’s account can exercise a right**                     |           |
| **Exceptional handling for legal holds**                                                                |           |

## F.3 Final decision

Select one outcome:

- [ ] Approve

- [ ] Approve with enforceable conditions

- [ ] Require redesign

- [ ] Decline

| **Field**                                                           | **Entry** |
|---------------------------------------------------------------------|-----------|
| **Date**                                                            |           |
| **Version**                                                         |           |
| **Decision authority**                                              |           |
| **Approved scope**                                                  |           |
| **Residual risks**                                                  |           |
| **Open issues**                                                     |           |
| **Verification date**                                               |           |
| **Trigger that would end approval**                                 |           |
| **Links to test and decision artifacts**                            |           |
| **Actual release state when implemented**                           |           |
| **Person who verified that the release state matches the approval** |           |

Link the test and decision artifacts. Record the actual release state when the decision is implemented and note who verified that this state matches what the approver authorized.<sup>3</sup>

# Part G. Reassessment and retirement

## G.1 Reassessment

| **Field**                            | **Entry** |
|--------------------------------------|-----------|
| **Change proposed**                  |           |
| **People and systems affected**      |           |
| **Prior assessment decision**        |           |
| **What evidence remains applicable** |           |
| **What must be retested**            |           |
| **Authority and decision date**      |           |

## G.2 Denied use or retirement

| **Field**                                                 | **Entry** |
|-----------------------------------------------------------|-----------|
| **Access removed**                                        |           |
| **Operational records deleted or restricted**             |           |
| **Exports and supplier copies reconciled**                |           |
| **Applicable exceptions and their expiry**                |           |
| **Individual notification or consultation as applicable** |           |
| **Final evidence owner**                                  |           |

Add a decision note if a high residual risk calls for further action under the applicable regime.<sup>4</sup>

# Part H. Reviewer guidance

## H.1 Assessing harms

- Distinguish the severity of a harmful event, the likelihood of its occurrence, and the uncertainty in either judgment.

- Mark a low likelihood estimate based on no operational evidence as unverified.

- If mitigation changes the effect on one group but shifts it to another, create a separate scenario rather than averaging the two.

- Record the effect on people and alternatives considered as well as the organization’s exposure.

- If a formal DPIA is required, include the processing description and purposes, necessity and proportionality, risks to rights and freedoms, and measures addressing those risks.

- Record legal review of applicable requirements and applicable consultation.<sup>5</sup>

## H.2 Example acceptance criteria

For the call summary example in Appendix C, use synthetic transcripts assigned to two teams.

- Demonstrate that a coach can access a record assigned to their team and cannot access the other team’s record.

- Verify that the service produces no sentiment score and that a scheduled export does not recreate it.

- Submit a synthetic deletion through the approved intake path, checking active storage and identified derivative records.

- Record the evidence date, supplier limitation if any, who exercised each test, and accepted follow up.

- A screenshot of one correct page can supplement the test and does not reconcile downstream copies.<sup>6</sup>

## H.3 Decision log

| **Field**                          | **Entry** |
|------------------------------------|-----------|
| **Condition blocked or permitted** |           |
| **Person who can pause use**       |           |
| **Observable trigger**             |           |
| **Remediation deadline**           |           |
| **Independent confirmation**       |           |

## H.4 Post launch review

- Sample whether actual supervisors, recipients, and purposes match the approved pilot.

- If management proposes using the outputs in disciplinary decisions, stop that expansion pending fresh legal, privacy, and operational review.

- Record why the earlier evaluation cannot support the new purpose, which alternatives would reduce harm, and whether existing users and contractors need additional protection or notice.

# Part I. Agent and tool connection register

Complete this part when the proposal includes an agent, an assistant with tool access, or a connector to a system that holds personal data. Repeat the connection form for each connector.<sup>19</sup>

## I.1 Agent

| **Field**                                            | **Entry** |
|------------------------------------------------------|-----------|
| **Agent name and version**                           |           |
| **Accountable owner**                                |           |
| **Purpose and approved population**                  |           |
| **Identity and credentials used**                    |           |
| **Approval tier for each action**                    |           |
| **Personal data classes reachable**                  |           |
| **Memory kept across sessions and retention period** |           |
| **Person who can suspend the agent**                 |           |

## I.2 Tool connection

| **Field**                                       | **Entry** |
|-------------------------------------------------|-----------|
| **Connector name, publisher, and version**      |           |
| **Source of the code and who reviewed it**      |           |
| **Local or remote**                             |           |
| **Permissions and data requested**              |           |
| **Authentication method**                       |           |
| **Where data is sent**                          |           |
| **Logging of calls**                            |           |
| **Date of last review and next review trigger** |           |

## I.3 Untrusted content and egress

| **Field**                                                              | **Entry** |
|------------------------------------------------------------------------|-----------|
| **Content sources the agent reads**                                    |           |
| **Injection test performed and result**                                |           |
| **Can the agent read sensitive data and send data externally at once** |           |
| **Compensating control if so**                                         |           |
| **Evidence that deletion and correction reach memory and logs**        |           |

## I.4 Review prompts

- Treat any statement that a person approves each action as a claim to verify. Observe what the approver sees.

- If the connector can reach more data than the invoking user can, record the difference as a harm scenario in Part C.

- If any destination or memory store cannot be reconciled, record it as unresolved in Part F.1.

# Appendix A. Completed evidence rows for a recruitment assessment

The ICO’s consensual audits found examples of tools inferring gender or ethnicity from names, filters exposing protected characteristics, and collection or retention beyond what some advertised purposes required. Providers accepted or partially accepted recommendations, according to the regulator.

- These official observations describe selected providers and several processing stages.

- They do not determine whether the next application is covered by particular employment or privacy rules.

- Use the findings to design independent evidence rows for collection, use, rights, and correction.<sup>7</sup>

## A.1 Purpose row

| **Element**        | **Entry**                                                                                                                    |
|--------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Purpose**        | Drafting interview notes for the authorized hiring panel (illustrative).                                                     |
| **Disabled**       | Ranking and protected trait inference.                                                                                       |
| **Evidence**       | One approved candidate notice from the People Operations owner, and a synthetic workflow recording what an interviewer sees. |
| **Privacy review** | Purpose, necessity, and retention.                                                                                           |
| **Exclusion**      | Any use of the notes to build a reusable candidate database.                                                                 |

## A.2 Risk row

| **Element**      | **Entry**                                                                                                                                          |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Risk**         | A speech recognition error attributes a health related statement to the wrong person.                                                              |
| **Consequence**  | A corrected transcript might not update a summary already sent to the panel.                                                                       |
| **Control**      | The technical owner deploys correction propagation and preserves only permitted audit evidence.                                                    |
| **Test**         | The reviewer initiates a correction on a synthetic case after export, checks which copies change, and assigns an owner for any uncorrectable copy. |
| **Outcome rule** | Unresolved downstream copies block expansion and trigger a handling decision under the applicable rules.                                           |

## A.3 Disposition row

| **Element**               | **Entry**                                                                                                                                 |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Scope**                 | Notes only for the named pilot group and a defined period, after the service confirms both authorized visibility and applicable deletion. |
| **Required observations** | One positive and one negative observation using synthetic candidate records.                                                              |
| **Legal**                 | Unresolved legal questions go to counsel before activation.                                                                               |
| **Record**                | The owner records dates, configuration, the verified outcomes, whether the decision is conditional, and what change reopens the review.   |
| **Correction route**      | Attach the worker or candidate correction route in the same approved record so it can be found without navigating the project archive.    |

<sup>8</sup>

# Appendix B. Case based assessment: procurement of an AI recruitment tool

## B.1 Source and limits

- The ICO’s 2024 outcomes report from consensual recruitment tool audits addresses data minimization, transparency and fairness, and the allocation of responsibilities between recruiters and suppliers.

- Its recommendations are observations from selected engagements rather than an estimate of the prevalence of bad practice.

- Use the report as a source of assessment questions when a supplier screen is proposed.

- Determine applicable law for the actual employer, geography, task, and candidate population.

- Do not assume that following one regulator’s recommendations decides another jurisdiction’s obligations.<sup>9</sup>

## B.2 Complete the processing description

| **Field**                  | **Sample entry**                               |
|----------------------------|------------------------------------------------|
| **Purpose**                | Screen applications for defined job categories |
| **Input**                  | Applications collected for the vacancy         |
| **Derivative**             | Competency summaries or recommendation scores  |
| **Proposed recipients**    | Named recruiters and contracted provider       |
| **Consequential decision** | Advance to interview or close the application  |

- Describe whether scores are used to order a list, exclude applications automatically, or guide a person who can examine original materials.

- Identify where an inference is visible, how long it persists, whether it is reused for model improvement, and whether people can challenge it.

- Attach system configuration and the supplier description.

- Treat a supplier statement that a human remains involved as a starting point. The assessor should observe what the human sees and can change.

## B.3 Write one risk as a chain of events

| **Element**              | **Sample entry**                                                                                   |
|--------------------------|----------------------------------------------------------------------------------------------------|
| **Example risk**         | An opaque score suppresses a qualified application                                                 |
| **Cause**                | A proxy feature has weak connection to job requirements                                            |
| **Consequence**          | Candidate is excluded without meaningful consideration                                             |
| **Existing restriction** | No automatic rejection                                                                             |
| **Test**                 | Trace a representative authorized sample to the actual reviewer workflow                           |
| **Residual concern**     | An administrator can activate automatic filtering, or an unverified group remains outside the test |

- Assess the plausibility and severity separately.

- Record the evidence that a restriction is enforced, including who can change it and whether change requires a fresh review.

- Examine supplier evidence for performance and limitations, and evaluate whether it describes the intended jobs and populations.

- Where the test cannot support a sensitive claim, restrict rollout or withhold approval for that feature.

- Use minimal information appropriate to the assessment and agree how results are retained.<sup>10</sup>

## B.4 Decide whether necessity was demonstrated

- Compare the proposed ranking to a narrower summary or manual triage process.

- Explain why each field is needed.

- Identify what benefit remains if sensitive data or a poorly justified inference is excluded.

- Confirm the lawful basis and applicable rights with counsel.

- If the required impact assessment identifies high residual risk, determine whether prior consultation or other action is required before processing.

- Record both the decision and the exact new information that would reopen it. The reusable record should support independent review even if the original project team changes.<sup>11</sup>

## B.5 Evidence fields for one assessed scenario

| **Field**                              | **Entry** |
|----------------------------------------|-----------|
| **Assessment item**                    |           |
| **Observed initial state**             |           |
| **Applicable objective or obligation** |           |
| **Test account and approved data**     |           |
| **Time and version**                   |           |
| **Observation**                        |           |
| **Sample limits**                      |           |
| **Result and rationale**               |           |
| **Remediation owner**                  |           |
| **Retest date**                        |           |

- Use one line of evidence for each distinct conclusion.

- An interview can demonstrate who knows how to escalate a complaint. A retention setting can show the intended configuration. A controlled test can show what happened to one test record over a defined sequence.

- Identify which evidence the reviewer needs for approval and how the system will be tested after a material change.

- If the technical environment cannot support a conclusion, document that uncertainty and the effect on scope rather than assigning a default pass.<sup>12</sup>

## B.6 Approval outcome examples

| **Outcome**                 | **Use when**                                                                                                |
|-----------------------------|-------------------------------------------------------------------------------------------------------------|
| **Approve**                 | A narrowly described scope where duties and material safeguards are supported.                              |
| **Approve with conditions** | A defined restriction or future action is set with an owner, independent verifier, and expiry.              |
| **Withhold**                | The risk for an affected feature cannot be bounded, or evidence is incomplete for an essential requirement. |

- Record who can restrict the use, what person or group will handle complaints, and whether an updated assessment is needed after changes to the dataset, supplier, use, affected population, or degree of automation.<sup>3</sup>

# Appendix C. Completed example: call summaries and worker evaluation

## C.1 Assessment summary

- **Proposal.** The service proposes to summarize customer calls for quality coaches. A vendor feature also infers employee sentiment.

- **Plausible significant harm.** Supervisors treat a poorly supported sentiment label as evidence of performance.

- **Options compared.** Human sampled review and a tool restricted to summaries.

- **Decision.** Allow summaries only after testing access by supervisor role and team. Disable sentiment and prohibit evaluation reuse under this approval.

- **Verification.** Verify that a synthetic deletion removes the recording, transcript, and summary from ordinary access and reconciles permitted exceptions. If the supplier only confirms the UI record disappeared, record downstream deletion as unresolved.

- **Approval.** The approver authorizes a bounded pilot after required controls pass and reopens the assessment for new decisions, data, retention, or recipients.<sup>13</sup>

## C.2 Decision record: why the pilot is narrower than the proposal

Case status is illustrative. Customer service initially proposes using call summaries to reduce documentation time and score employee performance. The owner authorizes analysis of the two purposes separately.

- Customer documentation needs a corrected service record.

- Worker scoring would make the same transcript act as evidence about an individual. A mislabeled speaker or a call that never passed through the assistant could materially change a score.

- Privacy records no approval for worker scoring while the employer investigates necessity, authority, notice, access, and correction.

### Pilot terms

- Summary drafting for one service queue.

- Review by the handler before the customer record changes.

- Deletion under the controlled pilot schedule.

- Raw transcript access limited to named categories of operators.

- No sending of recordings to an additional service and no use for provider training.

### Evidence and ownership

- Evidence includes the supplier agreement, actual tenant settings, test documentation, and confirmation that a disallowed analytics destination received no test record.

- Procurement owns agreement issues. Security owns destination verification.

- The product owner must stop ingestion if a supplier change permits a destination outside the approved boundary.

### Correction exercise

- A synthetic transcript assigns a customer’s sensitive statement to the employee. The product operator corrects the summary before submission.

- A second exercise starts after submission, checks who can correct the system of record, and observes whether downstream readers see the correction.

- The assessor records what remains in the source, integration logs, and backups.

- If one destination cannot be reconciled, identify the risk and responsible owner before deciding whether pilot approval can continue.

- Privacy separately documents who is entitled to the details of the correction.

# Appendix D. Evidence prompt from the UK recruitment audits

- The ICO’s 2024 recruitment work was based on consensual audits of providers of AI recruitment tools. It offers documented findings about those tools and areas the regulator asked organizations to improve.

- It does not provide a universal measure of recruiter compliance.

- For a new assessment, trace whether an input such as a recording or inferred attribute is needed for the purpose the user sees, then trace what a recruiter receives in the actual tenant.

- Use the difference between the represented and observed data flow to decide whether release may proceed.<sup>14</sup>

# Appendix E. Fillable privacy disposition record

| **Decision point**           | **Owner and evidence**                                                               | **Operating response**                                      |
|------------------------------|--------------------------------------------------------------------------------------|-------------------------------------------------------------|
| **Purpose and scope**        | Owner enters named population, field list, version and allowed destination.          | Record competing lower exposure alternative.                |
| **Signoff and verification** | Reviewer enters blocker, evidence, approver, review date and observed release state. | Require an owner and deadline for each remaining condition. |

# Appendix F. Real world cases mapped to the worksheet

Each case below shows which part of this worksheet would have surfaced the problem. Use them as prompts when completing the parts named. Descriptions summarize the cited sources.

| **Case**                                               | **What happened**                                                                                                                                                                                                                                                                                                                                                           | **Where the worksheet applies**                                                                                                                                                          |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Samsung, generative AI source code exposure (2023)** | Engineers at one Samsung division reportedly pasted internal source code and meeting content into ChatGPT. Samsung then banned generative AI tools on company devices and networks. Samsung reportedly found that about 4 percent of surveyed employees had pasted sensitive data into the tool at least once.<sup>15</sup>                                                 | Part B. A data register that lists employee prompts and uploads as a data source, with the destination and retention terms, would have shown the flow to an external service.            |
| **Rite Aid facial recognition order (2023)**           | The FTC alleged that Rite Aid used facial recognition in hundreds of stores from 2012 to 2020 without reasonable accuracy testing, and that false matches were more likely in plurality Black and Asian communities. The order bans the technology for five years and requires deletion of the images. Rite Aid stated that it disagreed with the allegations.<sup>16</sup> | Part C. A harm entry for false matches, with severity, affected group, and the accuracy evidence behind the likelihood rating, would have required testing by population before release. |
| **iTutorGroup age screening settlement (2023)**        | The EEOC alleged that recruiting software was set to reject women aged 55 or older and men aged 60 or older, affecting more than 200 applicants. One applicant noticed after resubmitting an identical application with a later birth date. The company paid \$365,000 and denied wrongdoing.<sup>17</sup>                                                                  | Parts C and D. A harm entry for automated rejection by age or sex, plus a test with synthetic applicants that differ only in birth date, would have exposed the rule.                    |
| **Air Canada chatbot ruling (2024)**                   | A website chatbot told a customer he could claim a bereavement fare retroactively, which the airline policy did not allow. The British Columbia tribunal rejected the argument that the chatbot was a separate entity, held the airline responsible for all information on its website, and ordered it to pay the fare difference of \$812.02.<sup>18</sup>                 | Part F.2. The individual outcomes section asks for a route to correction and who is accountable when the system gives a person wrong information.                                        |

*This is a model worksheet. Adapt it to your organization and have counsel review it before adoption.*

# Sources

1\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [NIST Privacy Framework](https://www.nist.gov/privacy-framework); [ISO/IEC 27701](https://www.iso.org/standard/27701)

2\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [California Privacy Protection Agency final regulations](https://cppa.ca.gov/regulations/ccpa_updates); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/)

3\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

4\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

5\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/)

6\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

7\. [ICO, AI tools used in recruitment, 2024 audit outcomes](https://ico.org.uk/action-weve-taken/audits-and-overview-reports/2024/11/ai-tools-used-in-recruitment/); [UK ICO, 2024 audit findings on recruitment AI](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/11/ico-intervention-into-ai-recruitment-tools-leads-to-better-data-protection-for-job-seekers)

8\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

9\. [ICO, AI tools used in recruitment, 2024 audit outcomes](https://ico.org.uk/action-weve-taken/audits-and-overview-reports/2024/11/ai-tools-used-in-recruitment/); [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [NYC Local Law 144 and implementing rules](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page)

10\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

11\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

12\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

13\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

14\. [ICO, AI tools used in recruitment, 2024 audit outcomes](https://ico.org.uk/action-weve-taken/audits-and-overview-reports/2024/11/ai-tools-used-in-recruitment/)

15\. [<u>Bloomberg, Samsung Bans Staff’s AI Use After Spotting ChatGPT Data Leak, May 2, 2023 (subscription required)</u>](https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak); [<u>TechCrunch, Samsung bans use of generative AI tools like ChatGPT after April internal data leak, May 2, 2023</u>](https://techcrunch.com/2023/05/02/samsung-bans-use-of-generative-ai-tools-like-chatgpt-after-april-internal-data-leak)

16\. [<u>Federal Trade Commission, Rite Aid facial recognition complaint and order, December 19, 2023</u>](https://www.ftc.gov/node/82185), FTC v. Rite Aid Corp., No. 2:23-cv-5023 (E.D. Pa.)

17\. [<u>U.S. Equal Employment Opportunity Commission, iTutorGroup to Pay \$365,000 to Settle EEOC Discriminatory Hiring Suit, press release, September 11, 2023</u>](https://eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit); EEOC v. iTutorGroup, Inc., No. 1:22-cv-02565 (E.D.N.Y.)

18\. [<u>Moffatt v. Air Canada, 2024 BCCRT 149, British Columbia Civil Resolution Tribunal, February 14, 2024</u>](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do); [<u>American Bar Association, Business Law Today, BC tribunal confirms companies remain liable for information provided by AI chatbot, February 2024</u>](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)

19\. [<u>OWASP GenAI Security Project, Top 10 for Agentic Applications 2026, December 9, 2025</u>](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-for-2026/); [<u>Help Net Security, Prompt injection still drives most agentic AI security failures in production, June 11, 2026</u>](https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/)
{% endraw %}
