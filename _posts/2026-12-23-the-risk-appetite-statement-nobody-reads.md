---
layout: single
title: "The Risk Appetite Statement Nobody Reads"
excerpt: "Writing a risk appetite statement that helps executives decide."
date: 2026-12-23
categories:
  - leadership
---

{% raw %}
<img src="/images/posts/the-risk-appetite-statement-nobody-reads/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a dusty framed policy statement ignored by a team, while a woman guides colleagues along a clear path toward a dashboard of limits." />


The board says it has little appetite for operational disruption. A month later someone asks whether to renew the critical application whose last recovery exercise took five hours. One executive argues that the risk is low because a failure is unlikely. Another calls any five hour recovery unacceptable. The statement that sounded decisive in the boardroom gives neither executive a decision rule.

I would not sign a risk appetite statement that cannot tell two executives how to decide the same question.

# Put appetite, tolerance, and escalation on different lines

Appetite describes the risk the enterprise is willing to take in pursuit of value. A tolerance sets a defined operating boundary for an objective. A threshold signals an action or escalation. For a critical service, the board might support frequent releases while requiring recovery within four hours. A three hour test result can be an early warning that gives the service owner time to intervene.<sup>1</sup>

# Define the clock before measuring it

Start at service loss and stop when the agreed minimum business operation has resumed. Include identity restoration, data reconciliation, and customer restart where required. A backup platform that comes up in 90 minutes does not demonstrate recovery if all orders still require manual reconciliation. Threat scenarios, workload, measurement owner, and evidence period belong beside the number. Test the peak case and dependencies shared with other services before treating capacity as available.

# Test for correlated limits

A portfolio of services can each satisfy a tolerance under a solo exercise and breach it when a shared recovery team is required. Before consolidating risk reports, exercise the dependencies that affect multiple services at once. Record services waiting for a scarce specialist and the authority to rank their restoration. A tolerance intended for one critical objective can compete with another objective of equal priority. If the board’s position does not permit both to fail together, fund additional capacity or revisit the pattern of dependence. The point of an appetite statement is to guide that resource decision while there is still time to make it.<sup>2</sup>

# Write the rule in a form someone can implement

An illustrative executive decision could permit service owners to renew a contract under ordinary authority when the latest supported recovery test demonstrates the minimum viable workflow within four hours and no material dependency has changed. Require a corrective decision if the exercise exceeds the warning point or evidence becomes stale. If the operating team estimates a five hour recovery, name who can authorize temporary continuation, the time for retesting, and the terms of the exception. Mandatory duties still apply. A waiver that lacks effective expiration or treatment perpetuates a standing risk outside the stated position.

# Check the metric for incentives to move the boundary

People tend to optimize the reported measure. A service team can improve recovery time by declaring the infrastructure healthy before operators can reconcile orders. A supplier can report availability for one region while the company’s users depend on a separate identity service. Give the measure an explicit population, minimum service state, start and stop event, retained evidence, and independent verifier. If teams argue about the definition after a breach, exercise the rule on real examples before using it to guide funding.<sup>3</sup>

During the annual review, compare the stated position with exceptions the board accepted. If management repeatedly approves short term deviation, examine whether operational capacity, business objectives, or the original threshold assumptions are wrong. Set a path for either restoring conformance or changing appetite through governing authority. Escalation becomes credible when it can change a purchasing decision before the next test turns red.

# Give each breach a consequence

The service owner handles changes within delegation and records warnings. A credible forecast of exceeding tolerance should trigger a discussion and a dated decision before renewal. Defined authority may accept a temporary condition with a funded treatment, owner, review date, and expiration. Repeated exceptions should go back to management as evidence that one of the assumptions is wrong or the enterprise is routinely operating outside its stated boundary. Changes to permanent appetite require the proper governing decision.<sup>4</sup>

Before adopting the statement, give executives the five hour renewal example and ask each for a decision. Resolve differences about what the clock measures and who can accept the case. Incorporate the answer into procurement and change review. That exercise gives the board evidence that its language can direct a real choice.

# TSB: no tolerance stood between the migration and its customers

TSB migrated its customers to a new platform in 2018, and clients were shut out of the bank's services for a period of months. Up to 5.2 million customers were affected.<sup>5</sup> In December 2022 the FCA and PRA fined TSB 48.65 million pounds, made up of 29.75 million from the FCA and 18.9 million from the PRA after a 30 percent settlement discount. Without the discount the combined penalty would have been 69.5 million pounds.<sup>6</sup> The regulators found that TSB failed to organize and control the migration adequately and failed to manage the operational risks of its IT outsourcing.<sup>6</sup> TSB has paid 32.7 million pounds in redress to affected customers.<sup>5</sup>

The PRA also fined the former chief information officer in April 2023, finding he failed to take reasonable steps over the outsourcing relationship for which he was responsible.<sup>7</sup> That finding places the failure in a named role with a named duty. It is the opposite of a statement that discourages disruption in general terms. The PRA's operational resilience policy followed in March 2021, and its supervisory statement on impact tolerances for important business services followed in March 2022.<sup>8</sup>

For a board reading this post, the lesson concerns the cutover decision. A migration that can interrupt an important service needs a stated tolerance for that service, a test result against it, and one person who can say stop before go live. Without them the appetite statement is silent at the moment it matters.

| **Question before a major migration**                | **Evidence the board should see**                                                                |
|------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **What is the tolerance for the important service?** | A stated maximum disruption, with the clock defined as in the recovery example above.            |
| **Has the plan been tested against it?**             | Rehearsal results at production volume, including rollback and the shared dependencies.          |
| **Who can stop the cutover?**                        | A named executive with authority to delay, and the date by which the stop decision must be made. |
| **Who owns the supplier relationship?**              | One accountable role, with oversight evidence the board can inspect.                             |

# A limit belongs where the exposure is created

The Knight Capital order illustrates why a threshold has to be enforceable along the path where an operation occurs. The SEC described incidents arising from software changes, inconsistent deployment, and insufficient controls to prevent unauthorized market orders. The event concerns a broker dealer and particular regulatory requirements. Other organizations need to establish tolerances and authority. They can borrow the analysis of a threshold that exists on paper while the operating system still permits the disallowed action.<sup>9</sup>

A risk appetite statement should distinguish three kinds of commitment. Appetite expresses what the organization is willing to pursue and expose in achieving a business objective. Tolerance defines a permitted deviation or boundary for a specific operation. A trigger prompts review or action before the tolerance is exceeded. Setting a trigger exactly where a failure becomes unacceptable may leave no time to intervene. Establish the margin using observed delay and capacity, with enough room to act under the conditions that produce the problem.<sup>2</sup>

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [COSO Enterprise Risk Management](https://www.coso.org/enterprise-risk-management); [ISO 31000:2018](https://www.iso.org/standard/65694.html); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm)

2\. [COSO Enterprise Risk Management](https://www.coso.org/enterprise-risk-management); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final)

3\. [COSO Enterprise Risk Management](https://www.coso.org/enterprise-risk-management); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

4\. [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final); [IIA Three Lines Model](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/)

5\. [WealthBriefing, UK regulators fine TSB Bank for IT failings, December 21, 2022](https://www.wealthbriefing.com/html/article.php?id=196545)

6\. [FCA and PRA, TSB fined 48.65 million pounds for operational resilience failings, December 20, 2022](https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings)

7\. [Bank of England, PRA fines former CIO of TSB Bank for breach of senior manager conduct rules, April 2023](https://www.bankofengland.co.uk/news/2023/april/pra-fines-former-cio-of-tsb-bank-plc-for-breach-of-pra-senior-manager-conduct-rules)

8\. [Bank of England, TSB fined for operational resilience failings, December 2022](https://www.bankofengland.co.uk/news/2022/december/tsb-fined-for-operational-resilience-failings)

9\. [SEC, Knight Capital administrative order, 2013](https://www.sec.gov/litigation/admin/2013/34-70694.pdf)
{% endraw %}
