---
layout: single
title: "Approved Is Not Operating: How to Find Where a Policy Stopped Reaching the Operator"
excerpt: "How to find where an approved policy stopped reaching the people who run the control."
date: 2026-12-23
categories:
  - project-program-management
---

{% raw %}
<img src="/images/posts/approved-is-not-operating-how-to-find-where-a-policy-stopped-reaching/media/image1.png" style="width:5.85in;height:2.99604in" alt="Illustration of a worker overwhelmed by an overflowing filing cabinet beside a team building an orderly stack of labeled document layers." />


This post explains how an approved policy can stop reaching the people who run the control, and gives a method for finding the layer where it stopped. A restore test is the running example, and Equifax is the real case.

# Short answers

- A policy can be approved, current, and unused. The operator follows the procedure, and the procedure may describe a tool or system that no longer matches the environment.

- Each document layer answers a different question. The policy authorizes, the standard defines what counts, the procedure tells an operator what to do, and the evidence record shows what happened. A failed assessment usually points to one layer.<sup>1,2,3</sup>

- Equifax had a patch policy that required critical fixes within 48 hours. One internet facing system stayed unpatched, and a monitoring device was inactive for 19 months.<sup>4,5</sup> The rule existed, and it did not reach the operation.

- A requirement ID, an authoritative asset inventory, and an evidence trail let an assessor trace one rule from approval to a sampled result.<sup>6</sup>

- The remedy depends on the layer. Rewriting the policy for an operational omission wastes effort, and repeating a procedure that follows a weak standard repeats the defect.

# A restore test that tested the wrong systems

The board approves a policy requiring quarterly restore tests for critical systems. Two years later the company moves its databases to a new cloud platform. An administrator follows the old procedure, restores a file server from the backup console, and sends the signed result to the auditor. The managed databases are protected by a different tool that the procedure never mentions. Everyone can point to the document they followed. None can show that the right systems were tested. This scenario is hypothetical.

The first question is which document an operator opens when the work is done, and whether it is the one the board approved.

# What each document layer answers

| **Layer**           | **Question it answers**                                    | **Typical owner**          | **How fast it should change**           | **Restore test example**                                                       |
|---------------------|------------------------------------------------------------|----------------------------|-----------------------------------------|--------------------------------------------------------------------------------|
| **Policy**          | What does the organization require, and who authorized it? | Board or executive sponsor | Rarely, and through formal approval     | Critical systems must have restore tests each quarter.                         |
| **Standard**        | What counts as compliant?                                  | Control owner              | When scope, risk, or technology changes | Covered systems, cadence, evidence, and consequences of failure.               |
| **Procedure**       | How does an operator do it here, today?                    | Operating team             | Whenever tools or environments change   | Steps to restore from the current backup tools and confirm the data is usable. |
| **Guideline**       | Which methods are discretionary?                           | Subject matter experts     | As practice improves                    | Suggested sampling of restored data.                                           |
| **Evidence record** | What happened?                                             | Operator and reviewer      | At each execution                       | Restore log, data owner validation, and exceptions.                            |

When a tool changes, the procedure should move faster than the policy. When leadership changes the permitted risk, the policy or standard should change through its approval route.<sup>7</sup>

# Give each requirement an identity

Assign a durable requirement ID to the restore test standard and reference it in procedures, exceptions, assessments, and remediation tickets. Publish the effective date, owner, approver, applicability, and superseded version. On the new platform, the operator combines the backup console report with an inventory of managed databases and object storage. An assessor samples that combined list against the authoritative asset inventory, checks that each restore ran on the intended system, and confirms that the data owner validated the recovered data. A signature can support one assessment objective while failing to establish completeness or recoverability.<sup>6,8</sup>

# Equifax: a rule that existed and an operation that diverged

In March 2017 Equifax's vulnerability management team emailed an alert to more than 400 people, telling anyone running the affected Apache Struts software to apply the patch within 48 hours. The House Oversight Committee reported that Equifax did not patch the Struts software in its consumer dispute portal. Attackers began on May 13, 2017 and stayed for 76 days.<sup>4</sup> The committee also found that the device monitoring the portal's traffic had been inactive for 19 months because of an expired security certificate, so Equifax did not see the data leaving.<sup>4</sup>

The Senate subcommittee's staff report describes a scan process that was global while patch management was regional, and a scan for vulnerable Struts versions that found none. It concludes that Equifax did not follow its patch management policy in responding to the vulnerability.<sup>5</sup> SecurityWeek's summary adds that the company could not locate the vulnerable assets in its inventory.<sup>9</sup> Equifax said the House report contained significant inaccuracies.<sup>10</sup>

| **Layer**                  | **What the reports describe**                                                                                 | **Where the rule stopped reaching the operation**         |
|----------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| **Policy**                 | Critical vulnerabilities were to be patched within 48 hours.<sup>5</sup>                                      | The policy existed.                                       |
| **Standard and inventory** | The company could not locate the vulnerable assets in its inventory.<sup>9</sup>                              | The affected systems were not all identified.             |
| **Procedure**              | An alert went by email to more than 400 people, scanning was global, and patching was regional.<sup>4,5</sup> | The patch was not applied to the consumer dispute portal. |
| **Evidence**               | A scan for vulnerable versions found none.<sup>5</sup>                                                        | The record said compliant while the system was exposed.   |
| **Monitoring**             | The traffic monitor was inactive for 19 months.<sup>4</sup>                                                   | A detection control failed without anyone noticing.       |

The pattern matches the restore scenario. In both, a document could be produced, and the gap lay between the document and the system.

A second case concerns the match between what a company says about its program and what operates. In 2023 the SEC alleged that statements by SolarWinds describing its password policies, access controls, and secure development practices were false or misleading.<sup>11</sup> A federal judge dismissed most of the SEC's claims in July 2024, and the SEC agreed to dismiss the remainder with prejudice on November 20, 2025.<sup>12,13</sup> The outcome means there was no finding that the statements were false. The case still shows that a public description of a security program is a claim that others will test against operations.

# Diagnose a failed assessment by layer

Suppose an auditor finds that the managed databases were never restored in the test. Three different defects could explain it, and each one leads to a different owner and remedy.

| **Finding**                                                                                             | **Where the expectation and the operation diverged** | **Owner**                      | **Remedy**                                                                                              |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------|--------------------------------|---------------------------------------------------------------------------------------------------------|
| **The standard defines covered systems narrowly and omits managed databases.**                          | Standard                                             | Control owner                  | Revise the scope definition through the approval route and tie it to the asset inventory.               |
| **The standard is clear, and the procedure tests only systems listed in the old backup console.**       | Procedure                                            | Operating manager              | Rewrite the procedure against the current environment and require an inventory reconciliation step.     |
| **The procedure is correct, and the operator skipped the documented inventory check during an outage.** | Operation                                            | Operating manager and reviewer | Record the exception, repeat the test, and add a check that blocks sign off without the inventory step. |

Revising the policy for an operational omission wastes time. Repeating the procedure for a weak standard can reproduce the same defect indefinitely. The method is to map the observed failure to the first point where the authorized expectation and the operation diverge.<sup>6</sup>

# Show proof across the assessment period

A design review asks whether the rule could work. An operating review asks whether it worked across a defined period and population. If the company changes from manual quarterly restores to continuous automated restore testing, identify the transition date and show coverage on both sides of it. Preserve the evidence for the earlier method, including known exceptions. Where a new data source is missing from the first month of the new process, record the limitation and adjust the assurance conclusion. A document marked current in an online system cannot show which method applied before it took effect.<sup>6,7</sup>

A completed trace for the restore test includes the policy approval, the standard requirement and version, the authoritative system inventory, the restore log, the data owner's validation, a remediation ticket for any failure, and confirmation from the platform. Each step carries a date and the systems covered.

# A worked exception that closed too early

Suppose a patch standard allows a short delay for a high consequence system when the owner demonstrates a temporary safeguard. A team documents the reason, obtains scoped approval, and closes the exception after a change ticket is marked complete. The assurance reviewer examines the deployed systems and finds one instance still running the earlier configuration. The closure ticket described an event and did not prove coverage. The exception is reopened for that instance, the owner explains why normal verification failed, and evidence is produced for every affected asset or the practical limits are recorded. The governing standard may be sound, and the procedure and closure evidence are the places to repair. This scenario is hypothetical.

Each exception entry should answer four questions: what remains exposed, why the authority permits it, what will be observed while it lasts, and what shows that it ended.

# Capital One: the assurance layer failed with the controls

In August 2020 the OCC assessed an \$80 million penalty against Capital One. It cited the bank's failure to establish effective risk assessment processes before migrating significant information technology operations to the public cloud, and its failure to correct the deficiencies in a timely manner.<sup>14</sup> The consent order also found that the bank failed to establish appropriate risk management for the cloud environment, including the design and implementation of certain network security controls, data loss prevention controls and the handling of alerts.<sup>15</sup>

Two findings concern layers beyond the technical controls. The OCC found that internal audit failed to identify numerous control weaknesses and gaps and did not report them effectively to the Audit Committee.<sup>15</sup> It also found that the board failed to take effective action to hold management accountable for concerns about internal control gaps.<sup>16</sup> The bank consented to the order without admitting or denying the findings, and the OCC took the bank's customer notification and remediation efforts into account.<sup>1416</sup>

| **OCC finding**                                                    | **Layer that failed**    | **What a diagnosis should ask**                                           |
|--------------------------------------------------------------------|--------------------------|---------------------------------------------------------------------------|
| **No effective risk assessment before the migration**              | Standard and procedure   | Was the migration gated on a completed assessment, and who could stop it? |
| **Weak network security, data loss prevention and alert handling** | Operation and monitoring | Did the controls run as designed, and who dispositioned alerts?           |
| **Internal audit did not find or report the gaps**                 | Independent assurance    | What did audit test, and what reached the committee?                      |
| **Board did not hold management accountable**                      | Governance               | What did the board do with the concerns that were raised?                 |

# Roles and independence

The author maintains the rule. The operator reports difficult steps and produces evidence. The approver resolves the effect of changing scope or cost. The assessor samples outcomes without owning the activity.<sup>17</sup> In a small team these roles can be combined if someone with independent authority checks the work. A modest hierarchy works without an elaborate publishing system when the current rule, the authority, the operating record, and the exceptions are all findable.

# Questions to ask before accepting that a policy is operating

- Which document does the operator open, and is it the one that was approved?

- Which requirement ID and version does the procedure cite?

- Which inventory defines the population, and who owns it?

- When did someone independent of the operator last trace the whole chain for one sampled item?

- When a tool or system is replaced, who finds out that a procedure is now wrong?

# Limits of this analysis

The Equifax findings come from congressional staff reports, and Equifax disputed parts of the House report. The SolarWinds statements were allegations, and the court dismissed most of them. The restore and exception scenarios are fictional. ISO 27001, COBIT, and NIST SP 800-53 call for documented controls and evidence, and they do not prescribe this particular layering of documents, which is a practitioner method.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>ISO, ISO/IEC 27001:2022 Information security management systems</u>](https://www.iso.org/standard/27001)

2\. [<u>ISACA, COBIT governance framework</u>](https://www.isaca.org/resources/cobit)

3\. [<u>NIST, SP 800-53 Revision 5, Security and Privacy Controls for Information Systems and Organizations</u>](https://doi.org/10.6028/NIST.SP.800-53r5)

4\. [<u>U.S. House Committee on Oversight and Government Reform, The Equifax Data Breach, Majority Staff Report, December 2018</u>](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)

5\. [<u>U.S. Senate Permanent Subcommittee on Investigations, Equifax staff report</u>](https://www.hsgac.senate.gov/imo/media/doc/FINAL%20Equifax%20Report.pdf)

6\. [<u>NIST, SP 800-53A Revision 5, Assessing Security and Privacy Controls</u>](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

7\. [<u>SCF Council, SCF Overview and Practitioner Guidebook, release 2026.3</u>](https://content.securecontrolsframework.com/pdf/scf-recommended-practices.pdf)

8\. [<u>SCF Council, Secure Controls Framework workbook, release 2026.4</u>](https://securecontrolsframework.com/free-content/scf-download)

9\. [<u>SecurityWeek, Equifax was aware of cybersecurity weaknesses for years, Senate report says</u>](https://www.securityweek.com/equifax-was-aware-cybersecurity-weaknesses-years-senate-report-says/)

10\. [<u>Fortune, Equifax hack lasted for 76 days and compromised 148 million people, government report says, December 10, 2018</u>](https://fortune.com/2018/12/10/equifax-hack-lasted-for-76-days-compromised-148-million-people-government-report-says)

11\. [<u>Harvard Law School Forum on Corporate Governance, SolarWinds Dismissed: What the SEC U turn Signals for Cyber Enforcement, December 7, 2025</u>](https://corpgov.law.harvard.edu/2025/12/07/solarwinds-dismissed-what-the-secs-u-turn-signals-for-cyber-enforcement/)

12\. [<u>The Register, SEC drops SolarWinds lawsuit that painted a target on CISOs everywhere, November 20, 2025</u>](https://www.theregister.com/2025/11/20/sec_bails_on_solarwinds_lawsuit/)

13\. [<u>Bloomberg Law, SEC to Drop Controversial SolarWinds Cyberattack Lawsuit, November 20, 2025</u>](https://news.bloomberglaw.com/securities-law/sec-to-drop-controversial-solarwinds-cyberattack-lawsuit)

14\. [OCC, News release 2020-101: OCC assesses \$80 million civil money penalty against Capital One, August 6, 2020](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html)

15\. [OCC, Enforcement action 2020-037, Capital One consent order](https://www.occ.gov/static/enforcement-actions/ea2020-037.pdf)

16\. [Willkie, OCC fines Capital One \$80 million for cloud security violations related to cyber breach, August 7, 2020](https://complianceconcourse.willkie.com/articles/news-alerts-2020-08-august-20200807-occ-fines-capital-one-80-million/)

17\. [<u>Institute of Internal Auditors, The IIA Three Lines Model</u>](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/)
{% endraw %}
