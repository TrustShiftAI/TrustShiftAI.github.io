---
layout: single
title: "Who Can Stop the AI?"
excerpt: "Why an AI release needs a named person with the power to stop it."
date: 2026-12-23
categories:
  - leadership
---

{% raw %}
<img src="/images/posts/who-can-stop-the-ai/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a crowded meeting where tangled inputs are sorted into a checklist and then into a named owner, ending in a decision to approve or stop." />


At 4:55 on a Friday, someone notices that urgent refund claims have slipped below routine work in an AI ranked queue. The product owner can open a ticket. The vendor can tune the model. The service manager can call in more staff. Only one person has the permissions to turn the ranking off, and she is on leave. This hypothetical case tests an approval better than a slide showing a committee does.

I would not approve an AI release until the person who can stop it is identified by name, with an alternate.

# An approval can distribute responsibility until it disappears

The team that approves a model may have read a performance evaluation. Legal may have reviewed the notice. Security may have checked the roles. Operations still needs to own the outcomes for the people whose claims were delayed. The right executive is the one who can reallocate staff, authorize restitution, narrow use, and decide when evidence supports restarting it. Enterprise Risk should require that person to be identified by name in the release record.<sup>1</sup>

# Assign two different authorities

Allow the designated on call operator to pause ranking under an agreed trigger. Give the accountable executive the authority to keep the pause, fund repair, or authorize a bounded restart. Identify an alternate for each authority. Translate the trigger into work the operator can do. In this example a manual queue must be available, priority cases must be identifiable independently of the score, and earlier delayed cases need a defined owner. A switch that stops future ranking leaves past decisions untouched.

Autonomy and oversight are separate questions: what the system can do, and what a person can do to stop it. Applying that distinction means testing access to the switch, the time to intervene, and the availability of records needed to reverse a decision. During an exercise, make the primary approver unavailable and give the alternate a realistically ambiguous case. Document who makes the call, how long it takes, what the customer sees, and what remains to be fixed.<sup>2</sup>

# Make the restart harder to approve than the slide deck

After a pause, inspect whether a ranking threshold, data feed, or operating choice caused the event. Suppose the model worked as evaluated but the service team removed the manually maintained priority flag to save time. Tuning the model would miss the failure. Fix the workflow, reconstruct the queue, identify customers who need outreach, and replay the affected cases. The restart record should specify restored scope and a period of enhanced observation. Where the cause remains unresolved, a narrower manual arrangement may deliver most of the benefit while preserving evidence. The risk leader should require an authority and an observable condition for each transition: launch, pause, recovery, and return to routine operation.

# Run a rehearsal that can fail

Write the exercise so there is a realistic reason to hesitate. At 4:55 the service lead has one well supported complaint and a handful of recurring queue anomalies. Ask what the operator can verify in ten minutes, what they may pause on credible evidence, and what still needs an executive judgment. Make the manual queue imperfect. Some cases have no recent priority label. Ask who can recover those cases and what the customer should be told while the facts are incomplete. A rehearsal where everyone has full evidence and the primary leader is available measures very little about the actual authority gap.

Observe three intervals: discovery to decision, decision to confirmed suspension, and suspension to restored customer workflow. The first may reveal an ownership gap. The second may expose an inaccessible production control. The third may reveal that the fallback never had access to the queue data. Attach an owner and remedy to each. Put the time limits in the operating approval and test the same path when a provider, deployment, or delegated authority changes.<sup>3</sup>

# A human can be present and still lack effective control

A systematic review by Goddard, Roudsari, and Wyatt included 74 papers drawn from several fields, with a focus on health care decision support. The authors identified both errors of commission, such as accepting wrong automated advice, and failures to act when a system gives no prompt. They found that workload, time pressure, and task complexity could shape reliance, and described evidence concerning interface and implementation measures. The studies differed in how they measured effects and many predate generative AI. Treat the review as a reason to evaluate actual behavior under pressure, with no portable percentage for your particular queue.<sup>4</sup>

The operational question is what the person sees before committing a decision. Returning to the refund queue, imagine that primary evidence is one click away while the automated recommendation is preselected. Compare a workflow requiring independent triage for high priority cases with one where staff can click the recommended action immediately. During the exercise, use clearly authorized historical or synthetic cases where the recommendation overlooks genuine urgency. Measure what the reviewer identifies in both paths and how long it takes. Record workload conditions, the quality of primary evidence, the alternate operator’s access, and whether the customer can contest the decision.

# Look across the portfolio as well as the product

The same test applies across products. Three executives can each tell the board that they have a fallback for their AI services, and an exercise can show that all three fallbacks name the same two reviewers. The promised capacity exists in three business plans and once in the building. Nobody reviewing one product can see the queue that the three create together.

Inventory lists supplier names. A concentration analysis asks what the suppliers depend on and whose objectives fail together. Three nominally different products can use one model family, identity gateway, hosting region, or scarce group of specialists. Portfolio exposure therefore depends on the relationship between services. Adding their individual risk scores would conceal the common cause.

Suppose the three teams send a combined 80 cases per hour to the fallback queue, and the reviewers can process 50. After four hours, 120 cases are waiting. If the restored systems can process 110 cases per hour while arrivals continue at 80, the backlog takes four more hours to clear. The commercial problem may be missed deadlines during recovery, even though the technology is back. The estimate is illustrative. Replace those assumptions with measured arrival rates, staffing limits, and observed restoration times before making a funding decision.

The chief risk officer should set the portfolio questions, test whether local assumptions add up, and escalate exposure outside delegated tolerance. Business owners still control product design, staffing, and operation. The board oversees appetite. Independent audit assesses whether the process and evidence support management’s conclusions. This division follows the IIA Three Lines Model and the strategy and objectives orientation of COSO and ISO 31000.<sup>5</sup>

Portfolio decisions include deciding which service gets scarce fallback first. Suppose one queue handles time sensitive claims with large effects on individuals and another handles internal drafting. A queue based solely on arrival time or volume may allocate reviewers to the wrong outcome. Put priority rules and business consequences in the continuity plan in advance. If service priorities conflict, bring the decision to the responsible executive forum. The chief risk officer’s role earns its place when it makes competing claims on the same resources visible and gets them resolved before an interruption.

# Suspension rehearsal record

| **Decision point** | **Owner and evidence**                                                                       | **Operating response**                                          |
|--------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Under pressure     | Operator records missed urgency, stop timestamp and whether pending work is reconciled.      | Pause or narrow operation if the alternate cannot contain harm. |
| Review and remedy  | Service executive documents affected cases, corrections and who can restart each capability. | Keep restrictions until evidence supports recovery.             |

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [IIA Three Lines Model](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/); [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [ISO/IEC 42001:2023](https://www.iso.org/standard/42001)

2\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

3\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3)

4\. [Goddard, Roudsari and Wyatt, systematic review of automation bias, JAMIA 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3240751/)

5\. [IIA Three Lines Model](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/); [COSO Enterprise Risk Management](https://www.coso.org/enterprise-risk-management); [ISO 31000:2018](https://www.iso.org/standard/65694.html)
{% endraw %}
