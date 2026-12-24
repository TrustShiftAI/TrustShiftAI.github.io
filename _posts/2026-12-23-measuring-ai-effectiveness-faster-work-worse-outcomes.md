---
layout: single
title: "Measuring AI Effectiveness: Faster Work, Worse Outcomes?"
excerpt: "Why faster work with AI can hide worse outcomes."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/measuring-ai-effectiveness-faster-work-worse-outcomes/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of executives pointing at a large gauge and a row of dashboards while an analyst compares results on a laptop." />


In an illustrative trial, an AI assistant cuts median review time from twelve minutes to eight. Management is ready to expand it. Then a reviewer notices that difficult cases were routed to the manual queue and that the pilot counted time to the first draft. The headline is accurate for the measured task. It leaves the purchase decision unanswered.

I distrust any pilot result that reports time to a first draft, and I ask for time to accepted work instead.

# Measure the unit the organization wants to improve

If the purpose is to improve document review, count completed cases, elapsed time to acceptance, material defects that escape, and minutes of rework. Record the baseline before the pilot. Where practical, compare comparable cases with and without AI, assign them randomly or use a paired design, and hold out cases from tuning. Ask a qualified adjudicator to identify defects without seeing which workflow produced an answer. A model score can explain part of the outcome, but the release decision concerns the combined system and people.<sup>1</sup>

# The missing denominator can reverse the result

Suppose 50 test cases have a material defect. Manual review catches 43 and assisted review catches 45. If they both catch 43, the assisted workflow catches two additional cases while the manual workflow catches none that the assisted one missed. If the overlap is 38, manual review uniquely catches five and assisted review uniquely catches seven. The second result raises a different safety question even though the headline gain is two. Inspect the discordant cases by severity. Separately record abstentions, missing inputs, overrides, and cases diverted elsewhere. Report results for all eligible cases along with the rate among cases the system handles.

# Assign the savings to the team that receives them

Measure labor at each stage. Suppose the team saves four minutes per initial review on 100 cases. If 30 cases require ten additional minutes of correction, only 100 of the initial 400 minutes survive as net labor savings before monitoring and support. If those corrections fall on a specialist with a full queue, the workflow may become slower even as total labor declines. Estimate service time, waiting time, and staffing separately. If management’s objective is timely completion, a small loss of labor efficiency may be acceptable when errors and queue delays fall. The choice should be explicit before anyone interprets a pilot result as a productivity forecast.

# What a field study can and cannot tell you

Brynjolfsson, Li, and Raymond studied a staggered rollout of a conversational assistant among 5,172 customer support agents. The published study reports an average gain of about 15 percent in issues resolved per hour. Outcomes varied: less experienced and lower skilled workers gained more, and the highest skilled group showed small speed gains and small declines in quality. The result is a reason to estimate effects by task and operator experience. It is a weak basis for predicting the same gain in another workflow with different risks, training data, or review duties.<sup>2</sup>

Turn that distinction into a study design. Write the unit of assignment, the unit of analysis, and the endpoint before launching. If a reviewer sees both conditions, account for order and learning. If teams rather than individuals are assigned, comparisons should reflect that grouping. Define how incomplete and escalated cases enter the analysis. Build a representative production sample and separately construct a targeted set of challenging cases. A performance rate from a stress set should not be presented as its frequency in production. Report which tradeoffs those tests answer.

# Read the productivity studies at the level of their actual outcomes

Brynjolfsson, Li, and Raymond’s published Quarterly Journal of Economics article observes about three million chats by 5,172 support agents at a business software company. Access rolled out in stages. The reported average increase was 15 percent in resolved issues per hour, a measure combining handling speed, conversations handled and successful resolution. Less experienced and lower skill workers showed larger improvements in speed and quality. The experienced and highly skilled group on average saw small speed improvements and small quality declines. The authors also report evidence of learning and improved English fluency in their setting. The observation is from one firm, tool and workflow, and measures access in a staggered deployment. It does not estimate an effect for every adoption or estimate how rare a serious error is in a separate regulated workflow.<sup>2</sup>

Dell’Acqua and colleagues used a field experiment with 758 consultants. Their published Organization Science article reports that across 18 tasks inside the tested capability frontier, assisted consultants completed 12.2 percent more tasks, finished 25.1 percent faster and produced higher quality solutions. On the outside frontier task, 84.5 percent of the control group answered correctly, compared with 60.0 and 70.6 percent in the two AI conditions. The authors report a combined difference of about 19 percentage points. The comparison concerns selected tasks and the tool available for that experiment. It is useful for deciding what to measure when a locally convincing demonstration may conceal a neighboring task on which assistance is counterproductive.<sup>3</sup>

# METR: developers believed they were faster and measured slower

METR ran a randomized controlled trial with 16 experienced open source developers working on 246 real issues in repositories they had contributed to for years. Each issue was randomly assigned to allow or disallow AI tools, which were mainly Cursor Pro with Claude 3.5 and 3.7 Sonnet.<sup>4</sup> Before the tasks the developers forecast that AI would cut completion time by 24 percent. After finishing, they estimated it had cut time by 20 percent. The measured result was that tasks took 19 percent longer when AI was allowed.<sup>5</sup>

METR limits what the result supports. It does not claim that the setting represents most software engineering, that future models will be no better, or that the tools cannot be used more effectively.<sup>4</sup> The finding that matters for a pilot is the gap between belief and measurement. A team that asks users whether the assistant helped will collect the 20 percent figure, and a team that times accepted work may find the 19 percent.

| **Measure**                   | **Result in the METR trial**      |
|-------------------------------|-----------------------------------|
| **Forecast before the tasks** | 24 percent faster                 |
| **Estimate after the tasks**  | 20 percent faster                 |
| **Measured completion time**  | 19 percent longer with AI allowed |

# Write a decision before anyone sees the final graph

Define the improvement that justifies adoption, the severe error condition that blocks it, and the staff capacity required to review uncertain outcomes. Consider a bounded approval for simple cases when the classification can be verified and the unapproved cases remain separate. If workload savings depend on corrections being finished by an already busy team, estimate the queue and service level. Measure adoption and output quality after rollout and make the owner reapprove after significant changes to the model, review policy, data, or user population. A useful evaluation ends with a release boundary and conditions for revisiting it. It also produces evidence the next evaluator can use without repeating the entire study.<sup>6</sup>

## Report the numbers a budget owner can compare

Use one view that shows cases assigned, supported completions, median and tail elapsed time, material defects, reviewer labor, and cases diverted to specialist teams for each condition. Keep totals visible alongside rates. If rollout spans multiple tasks, show them separately before weighting by real production volume. If an intervention changes the composition of cases entering review, describe the change rather than treating the resulting rates as directly comparable. Explain that a sample with weak coverage of a critical population cannot justify the same decision as a finding of adequate performance. Record implementation and ongoing verification cost along with estimated labor benefit. Ask the owner to approve the observed benefit for a defined population, and specify what new evidence would narrow, expand, or end the use.<sup>7</sup>

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [Mitchell et al., Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)

2\. [Brynjolfsson, Li, and Raymond, Generative AI at Work, QJE](https://doi.org/10.1093/qje/qjae044)

3\. [Dell’Acqua et al., Navigating the Jagged Technological Frontier, field experiment](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/); [Dell’Acqua et al., Organization Science, 2026, section 5.2](https://doi.org/10.1287/orsc.2025.21838)

4\. [METR, Measuring the impact of early 2025 AI on experienced open source developer productivity, July 10, 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

5\. [Becker et al., Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity, arXiv 2507.09089](https://arxiv.org/abs/2507.09089)

6\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [Mitchell et al., Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)

7\. [Brynjolfsson, Li, and Raymond, Generative AI at Work, QJE](https://doi.org/10.1093/qje/qjae044); [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005)
{% endraw %}
