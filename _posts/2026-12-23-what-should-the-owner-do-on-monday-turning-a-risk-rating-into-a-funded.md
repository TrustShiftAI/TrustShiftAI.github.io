---
layout: single
title: "What Should the Owner Do on Monday? Turning a Risk Rating Into a Funded Decision"
excerpt: "Turning a risk rating into a funded decision."
date: 2026-12-23
categories:
  - project-program-management
---

{% raw %}
<img src="/images/posts/what-should-the-owner-do-on-monday-turning-a-risk-rating-into-a-funded/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a presenter unveiling a risk heat map from behind a stage curtain while executives at a table review decision flowcharts." />


The enterprise register says “vendor risk is high.” On Monday, a unit leader must choose between renewing her scheduling provider, buying a backup, and training staff to operate manually. The register cannot tell her which decision changes exposure. It names a category and leaves out the causal story.

I prefer a one page decision memo to another scoring workshop, because it forces a choice.

# Start with the objective that can fail

Rewrite the entry as a scenario. If the only scheduling provider becomes unavailable for two business days, dispatch cannot assign work at normal volume. Unassigned work creates missed commitments, call volume, and manual recovery. Identify peak periods, organizations dependent on the service, restoration assumptions, and promises made to customers. Measure how much work staff can handle without the service. Ask which business objective fails first as an interruption lengthens. COSO, ISO 31000, and NIST IR 8286 give structure to this connection between risk and objectives.<sup>1</sup>

# Investigate assumptions that could change the choice

Suppose the fallback can handle 60 of 100 hourly jobs. After eight hours, 320 jobs wait. That result is conditional on demand and staffing. If the most time sensitive jobs total only 30 per hour, prioritization may buy hours before a second provider is needed. If the manual fallback relies on the same data source as the primary system, the apparent alternative could fail with it. A test or dependency review may be worth more than another round of debating risk colors.

Use quantitative ranges where the uncertainty and the cost of each option make them useful. Keep ordinal severity and confidence separate from estimates in time or money. An ordinal maturity value is not a frequency estimate. Open FAIR provides a way to reason about loss frequency and magnitude when the available data can bear that analysis.<sup>2</sup>

# Compare controls against the same scenario

The supplier may offer stronger contractual service targets. Staff may prefer a local manual process. Engineering may propose duplication. A contractual commitment can improve leverage and response responsibilities, but it does not create spare capacity for the first day of disruption. A manual process buys time only if it has the data and staffing necessary to run. Duplication introduces maintenance work and may preserve the same upstream dependency. Plot their effect on the timeline of lost service and recovery. Compare solutions over the same demand, duration, and impact assumptions. Then identify which assumptions require evidence before investment and which residual exposure the objective owner can accept.

# Give management evidence proportionate to the decision

For a reversible operating change, documented observations and a bounded pilot may suffice. For a costly multi year investment, test the common dependency, quantify the likely scale of losses, and show assumptions and sensitivity. Inherent exposure and residual exposure should be described consistently so the change can be traced to named, verified controls. An unimplemented option can be a promising treatment. It still belongs outside the evidence for residual risk until it operates and its expected effect is substantiated. Use IR 8286 to communicate the scenario, owner, decision and treatment through the enterprise portfolio.<sup>3</sup>

Make the escalation useful to the objective owner. State the decision date, choices that remain open, which one closes if a renewal is signed, and the missing evidence most likely to affect the decision. Record challenges raised by independent Risk and how management considered them. When the exercise or an actual incident invalidates an assumption, refresh both the estimate and the authorized decision. The value of the register is the link back to an action somebody has time and power to take.

# Outsourced detection and internal decision authority can fail at the handoff

The SEC said R.R. Donnelley received alerts from a third party monitoring service in late 2021 and failed to assess and respond to relevant alerts in a timely manner. The Commission also said its disclosure controls were inadequate to route material cybersecurity information to the management responsible for disclosures. The company consented to an order and agreed to a penalty above \$2.1 million without admitting or denying the findings. The evidence concerns specified controls at that issuer. An enterprise risk reader should trace three independent outcomes in their operation: what the supplier detected, what an internal owner could decide, and what was escalated to the designated corporate authority.<sup>4</sup>

Start with a fictional payroll service that has a twelve minute intervention objective for a narrow class of events. Exercise evidence shows the monitoring supplier notified the needed queue after three minutes. The internal owner took eleven additional minutes to gain access and confirm the action. Send the decision to the executive who can change workforce coverage or delegate operating authority. Redrawing the risk matrix leaves the elapsed fourteen minutes intact. A short term restriction on the affected class may be preferable while the access and escalation gap is resolved.

Record objective, observed failure, supported scenario, alternatives, evidence gaps, decision authority, effect on service and date of reconsideration. Use timestamped evidence to compare treatment options. Change one variable in the retest: provide a designated alternate with approved access while keeping provider notification unchanged. If measured results improve, verify the difference under reduced staffing. If the alternate cannot act under the organization’s order of authority, the remaining issue belongs to delegation, regardless of the favorable report from the provider.<sup>5</sup>

# Delta: a fallback that shared the failure

On July 19, 2024, a faulty CrowdStrike update crashed about 8.5 million Windows computers worldwide.<sup>6</sup> Delta said the outage forced it to cancel about 7,000 flights over five days and disrupted travel for 1.3 million customers.<sup>7</sup> In a regulatory filing, Delta put the cost at about \$550 million.<sup>8</sup> CrowdStrike rejects Delta's account, and the litigation is unresolved, so this section draws no conclusion about fault.<sup>6</sup>

The operating detail is what a register entry usually omits. Many airlines rely on Microsoft Office 365 for scheduling crews, passengers and baggage, and the outage crashed those systems and forced manual scheduling.<sup>9</sup> Passengers who sued Delta alleged that no other U.S. airline had canceled one tenth as many flights.<sup>9</sup> Delta's own complaint says the faulty update could not be removed remotely, so restoring each machine required hands on work.<sup>7</sup> The reported facts do not establish why Delta's recovery took longer than its peers. They do show three questions a Monday decision has to answer before anyone accepts that a fallback exists.

| **Question**                                 | **Evidence to attach to the register entry**                                                                                     |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **What does the manual fallback depend on?** | A dependency review showing whether it uses the same endpoints, identity service or vendor update channel as the primary system. |
| **What volume does it carry at peak?**       | A timed exercise at peak demand that records jobs completed per hour, compared with the demand in the scenario.                  |
| **How is the primary system restored?**      | Whether restoration can run remotely or needs hands on work at each device, and how many devices that covers.                    |
| **Who decides on a backup or a renewal?**    | A named owner and a date, with the choice that closes if the renewal is signed.                                                  |

# Close the loop with a dated decision

Record the selected treatment, executive authority, resources, test evidence, residual exposure, and next review. If management accepts a bounded risk pending procurement, identify what ends the acceptance. Reopen the case after a real outage, supplier change, or failed exercise. Bring portfolio dependencies to oversight rather than relying on local owners to resolve shared risk separately. The next Monday, the register should tell the unit leader which work to fund and why.<sup>10</sup>

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [COSO Enterprise Risk Management](https://www.coso.org/enterprise-risk-management); [ISO 31000:2018](https://www.iso.org/standard/65694.html); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final)

2\. [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm); [The Open Group Open FAIR](https://www.opengroup.org/open-fair)

3\. [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final); [The Open Group Open FAIR](https://www.opengroup.org/open-fair); [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm)

4\. [SEC R.R. Donnelley cybersecurity controls proceeding, 2024](https://www.sec.gov/newsroom/press-releases/2024-75)

5\. [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final); [SCF Council, SCR Risk Management Model, release 2026.3](https://securecontrolsframework.com/free-content/risk-management-model-scr-rmm); [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29)

6\. [ITPro, Delta sues CrowdStrike for \$500 million in damages over the July 2024 outage](https://www.itpro.com/infrastructure/delta-sues-crowdstrike-for-usd500-million-in-damages-claims-cutting-corners-caused-infamous-july-outage)

7\. [CNN, Delta sues CrowdStrike after July outage, October 25, 2024](https://amp.cnn.com/cnn/2024/10/25/business/delta-sues-crowdstrike)

8\. [Axios, Delta to seek at least \$500 million from CrowdStrike and Microsoft, August 8, 2024](https://www.axios.com/2024/08/08/delta-crowdstrike-outage-cost-550-million)

9\. [CBS News, Delta passengers file class action lawsuit against airline over CrowdStrike tech outage](https://www.cbsnews.com/news/delta-class-action-lawsuit-crowdstrike-tech-outage)

10\. [IIA Three Lines Model](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/)
{% endraw %}
