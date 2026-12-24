---
layout: single
title: "The True Cost of a Security Incident: Count What the Outage Changed"
excerpt: "Estimating what an outage actually changed."
date: 2026-12-23
categories:
  - strategic-communication
---

{% raw %}
<img src="/images/posts/the-true-cost-of-a-security-incident-count-what-the-outage/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of an executive pulling back a curtain to reveal the underwater bulk of an iceberg labeled with hidden costs, with a ship below." />


A web store loses two hours of trading. The dashboard projects two thousand missed orders. The next morning, thirteen hundred customers place them anyway. Multiplying the missing orders by the price overstates the business loss and obscures the costs that are real. The question Finance needs to answer is what the incident changed relative to a defensible baseline.

When Finance asks me for an incident number, I give a range with a stated baseline and the evidence behind each line.

# Separate cash, economic impact, and exposure

Create a ledger from invoices, payroll, service data, contractual credits, refunds, and response records. Identify each number as paid, accrued, or modeled, with a source and decision date. Keep gross and net of recoveries separate. Incremental overtime is an expense. Redeployment can create opportunity cost even when the salaries would have been paid anyway. Use contribution margin for permanently lost sales where appropriate. Show customer remediation and legal outcomes separately and make uncertainty visible. Regulatory disclosure analysis, where applicable, considers materiality using relevant qualitative and quantitative factors.<sup>1</sup>

# A worked loss range

Assume 700 of the expected orders are permanently lost and contribution margin is \$28 per order. Lost contribution is \$19,600. Add \$18,000 in response invoices, \$8,000 in incremental overtime, and \$7,500 in credits, giving \$53,100 before recoveries if credits are excluded from the margin calculation. If late recovery puts the true order loss between 500 and 900, the same approach gives \$47,500 to \$58,700. The range is illustrative and reflects uncertainty in one driver only. Labor displacement, future churn, and litigation would require separate evidence. The ledger should reveal where the estimate changes rather than burying uncertainty in one precise total.

# Evidence from other cases has a selection problem

Romanosky’s empirical study draws on a large recorded sample of cyber incidents. Its relevance lies partly in the distribution and the data limitations. Public incidents, insurance claims, and internal losses come from populations with different reporting incentives. A firm should make its inclusion criteria explicit and use relevant comparisons to challenge its severity assumptions. Treat observed incident loss as one input to scenario frequency and magnitude. It cannot price a rare event with conditions absent from the sample.<sup>2</sup>

# Revenue can move without changing the number of lost orders

Work with Finance to choose baseline periods matched for day of week, promotion, season, and channel. Buyers may switch to a mobile app or complete the transaction later. Some customers may return with a smaller order. A comparison based only on transaction count will miss mix and margin. A model based on checkout attempts should account for people who would have abandoned even without the disruption. Keep one view of verified orders and one view of the counterfactual. Explain assumptions in words that a business owner can challenge. If the event changes channel mix or fulfillment cost, include the attributable difference only once.

# Use uncertainty without hiding behind it

For a board decision, identify the few inputs that change the answer. In the original example, unrecovered demand and customer credits affect direct loss. For a longer event, service backlog, renewal attrition, or a contract obligation may dominate. Prepare a low and high supported scenario and say how evidence could narrow each. Tie the numbers to dated observations and retain previous versions. Estimating loss for investment differs from projecting a reserve or making a materiality determination. Counsel and Finance have separate duties, and the same evidence can serve both when its date and limitations are visible.<sup>3</sup>

# Clorox: response cost and lost sales are different numbers

Clorox disclosed in August 2023 that a cyberattack had disrupted its operations, including order processing delays and significant product outages.<sup>4</sup> For its first quarter of fiscal 2024 it reported net sales down 20 percent, a decline of \$356 million, most of which it attributed to the attack.<sup>5</sup> By the end of 2023 the company had recorded \$49 million in costs related to the attack, and it expected about \$50 million to \$60 million of such costs in fiscal 2024.<sup>6</sup> The company resumed normal order processing in late September and factory operations later, after weeks of production delays.<sup>7</sup>

A ledger limited to response spending would have shown \$49 million against a sales decline of \$356 million in one quarter. The two figures measure different things. Response cost is money paid or accrued. The sales decline is revenue against the prior year, which is not margin, and some of the demand may have been recovered later. Clorox's own preliminary estimate of the decline, issued in October, was worse than the result it reported a month later.<sup>5</sup> Each of these belongs in a separate row with its own status.

| **Figure from the Clorox record**                                 | **What it measures**                                                           | **Treatment in the ledger**                                         |
|-------------------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------|
| **Net sales down \$356 million in one quarter**                   | Revenue against the prior year, mostly attributed to the attack by the company | Convert to contribution margin and test for demand recovered later. |
| **Costs of \$49 million by the end of 2023**                      | Costs the company recorded as related to the attack                            | Record as paid or accrued with invoices, net of recoveries.         |
| **Costs of \$50 million to \$60 million expected in fiscal 2024** | A company forecast of costs for the year                                       | Keep as modeled and separate from paid amounts.                     |

# Respect the costs that do not fit the ledger

A backlog can affect vulnerable customers, staff workload, and trust even where there is a weak basis for a dollar value. Provide indicators such as time to correction, people unable to complete an essential activity, and obligations left open. Assign an owner and decision to the remaining impacts. When management compares resilience options, describe which consequence each option reduces. The cleanest monetary estimate is still incomplete if it excludes the reason the service matters.

## Put the ledger to work in a 48 hour decision

Open the first version with known dates, direct commitments, and labeled unknowns. Have Finance and Operations agree on a preincident comparison group and maintain a separate estimate of recoverable versus permanently lost transactions. When response costs arrive, reconcile them to the incident and remove overlaps. Separately record facts that could alter qualitative importance, such as disruption to an essential service or a contractual commitment. Name when leadership must decide, what it can decide with imperfect information, and who will revise the model. This is an illustrative workflow, not a statutory reporting deadline.<sup>8</sup>

For longer disruptions, measure service at several points rather than timing only the moment systems power on. Estimate both restored capacity and the clearing of queues. Compare the avoided exposure under two treatments that leave different recovery profiles. A company can improve time to technical restart and leave customers waiting nearly as long if the binding constraint is manual reconciliation. The loss model should make that bottleneck visible before money is assigned to the wrong remedy.<sup>9</sup>

Use the resulting estimate to compare treatments. If a tested recovery change prevents permanent order loss by restoring checkout before customers abandon it, quantify that benefit and show the uncertainty. If the project only shortens infrastructure restart while order reconciliation still takes hours, revise the estimate. Financial impact still needs a separate causal model and evidence.<sup>10</sup>

# Loss ledger decision record

| **Decision point**  | **Owner and evidence**                                                         | **Operating response**                                          |
|---------------------|--------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Observed cost       | Finance attaches invoices, payroll, credits and category overlap checks.       | Record booked, forecast and recovery states independently.      |
| Missed contribution | Operations reconciles canceled, delayed and diverted orders to source records. | Test assumptions before attributing costs or funding treatment. |

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [SEC cybersecurity disclosure final rule](https://www.sec.gov/files/rules/final/2023/33-11216.pdf); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3)

2\. [Romanosky, Examining the Costs and Causes of Cyber Incidents (2016)](https://doi.org/10.1093/cybsec/tyw001); [The Open Group Open FAIR](https://www.opengroup.org/open-fair); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final)

3\. [Romanosky, Examining the Costs and Causes of Cyber Incidents (2016)](https://doi.org/10.1093/cybsec/tyw001); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final); [SEC cybersecurity disclosure final rule](https://www.sec.gov/files/rules/final/2023/33-11216.pdf)

4\. [Clorox, Provides preliminary Q1 financial information and operations update, October 2023](https://investors.thecloroxcompany.com/news/news-details/2023/Clorox-Provides-Preliminary-Q1-Financial-Information-and-Operations-Update/default.aspx)

5\. [IndustryWeek, Updated: Clorox cyberattack cost \$356 million](https://www.industryweek.com/home/article/21274431/the-clorox-co-recovers-from-severe-cyberattack)

6\. [SecurityWeek, Clorox says cyberattack costs exceed \$49 million](https://www.securityweek.com/clorox-says-cyberattack-costs-exceed-49-million/amp/)

7\. [Cybersecurity Dive, Clorox warns of quarterly loss after cyberattack](https://www.cybersecuritydive.com/news/clorox-warns-quarterly-loss-cyberattack/695706/)

8\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [SEC cybersecurity disclosure final rule](https://www.sec.gov/files/rules/final/2023/33-11216.pdf)

9\. [A.P. Moller Maersk, Annual Report 2017](https://investor.maersk.com/static-files/5d68faa5-f869-4c08-8a1d-9660fe889360); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final)

10\. [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)
{% endraw %}
