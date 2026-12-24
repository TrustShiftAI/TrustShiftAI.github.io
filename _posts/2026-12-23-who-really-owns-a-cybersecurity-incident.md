---
layout: single
title: "Who Really Owns a Cybersecurity Incident?"
excerpt: "Setting incident decision rights before the bridge call."
date: 2026-12-23
categories:
  - leadership
---

{% raw %}
<img src="/images/posts/who-really-owns-a-cybersecurity-incident/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of an incident room where an accountable owner at the center directs security, IT, legal, communications, operations and executives." />


The security team wants to disable a credential. Operations wants to keep the checkout system open. Counsel wants to preserve evidence. The product director wants a customer update before the afternoon news cycle. Each request can be legitimate. A response plan has to say who can decide when they collide.

I want the decision rights written down before the bridge call, with an alternate for each.

# Assign decisions before the bridge call

The incident commander coordinates the response and maintains a common situation record. Designated responders may isolate affected credentials or systems within emergency authority. Operations owns continuity choices and viable workarounds. A designated executive accepts enterprise tradeoffs that exceed local limits. Counsel determines legal duties and preservation requirements, and communications manages approved customer and public updates. Define alternates and confirm that they have access and contact paths during off hours.<sup>1</sup>

# Keep a decision log, not a transcript of the meeting

Record time, observed facts, uncertainty, options, authority, chosen action, scope affected, and review time. Imagine abnormal access activity alongside loss of an essential workflow. The commander documents what is verified and the technical lead proposes bounded isolation. Operations estimates service effects and manual capacity. The executive decides whether to hold the affected service offline and at what point to revisit it. Counsel keeps disclosure clocks, applicable triggers, and evidence of transmission separate from the operational timeline. Apply the underlying reporting rule itself, and not a framework summary of it.<sup>2</sup>

# Preserve the difference between execution and approval

An incident log should distinguish a decision to disable access, the operator’s actual execution, and independent verification that the access stopped. That distinction matters when several environments or processors are involved. Assign separate owners for confirming scope and closing each unverified item. If an executive authorizes reopening under a compensating control, describe which service and which time period the decision covers. The commander tracks outstanding technical work while the accountable executive owns residual consequences and treatment funding. A review can ask whether this division worked without blaming the people who followed their assigned authority.<sup>3</sup>

# Colonial Pipeline: three decisions with three owners

Colonial Pipeline's chief executive described the first hours of the May 2021 ransomware attack to a Senate committee. A company employee found a ransom note on a system in the IT network and told a supervisor, and the company decided to halt the entire pipeline. Employees began the shutdown at about 5:55 a.m., and by 6:10 a.m. they had confirmed that all 5,500 miles were stopped.<sup>4</sup> The stated concern was that the attack could spread to the operational technology network that controls the pipeline, if it had not already.<sup>5</sup> The shutdown lasted six days.<sup>6</sup>

The ransom was a different decision with a different owner. The chief executive said he made the decision to pay, and that he decided to keep the payment confidential as far as possible.<sup>7</sup> The payment was about 4.4 million dollars, and the Justice Department announced the day before the hearing that it had recovered most of it.<sup>8</sup> Restart raised a third question. Asked whether the company could fall back to manual operation, the chief executive said it would examine that capability, and noted that many older workers who could run the system manually were retiring.<sup>9</sup>

The testimony describes a containment action taken within about an hour at supervisory level, a payment decision taken by the chief executive, and a restart that depended on a manual capability that had eroded. A decision card that assigns only the first one leaves the other two to be improvised.

| **Decision**               | **Who decided, according to the testimony**            | **What the card should record**                                                                  |
|----------------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Stop operations**        | A supervisor and operating staff, within about an hour | The trigger that permits the stop, the evidence for it, and who confirms it is complete.         |
| **Pay or refuse a ransom** | The chief executive                                    | Who has the authority, which advisers must be consulted, who is told, and who is told afterward. |
| **Restart**                | Operating teams                                        | A verified manual capability, a restart test, and the date it was last exercised.                |

# Rehearse ambiguity and conflicting priorities

Give the tabletop participants a credible access incident and an essential workflow near its interruption limit. Ask who can disable one credential, who may stop the whole service, who can authorize customer advice, and what each needs to know before acting. Assign an alternate and run the first portion without the expected executive. Preserve the timeline in the records people would really use. Evaluate what participants did, whether they confirmed the technical result, and whether an operator could distinguish necessary business direction from an informal request outside approved authority. This tests delegation as an operating control rather than agreement on a slide.<sup>10</sup>

# Keep three versions of “closed” distinct

Technical containment is closed after the relevant access or activity is stopped and validated. Service recovery is closed after the agreed minimum operation and integrity checks have passed. Enterprise accountability is closed once remaining obligations and residual risks have been resolved or explicitly transferred. Customer remediation and regulatory submissions can continue after restoration. Assign an owner, due date, and evidence to each unfinished obligation.<sup>11</sup>

In the review, compare decision authority and execution to how the incident plan expected them to work. Record whether a narrow containment step was possible and whether key approvers understood the continuity tradeoff. Give the executive sponsor options for addressing the underlying dependency. Assign follow up to operations, security, legal, or product according to actual authority. A crisis bridge can close without losing the commitments that matter after the event.

# Write a decision card with an alternate

In a fictional compromise of an invoicing platform, the incident commander can suspend the affected integration under a standing delegation. The business continuity owner decides which work to divert to verified manual handling. Counsel and the designated corporate authority determine required disclosure and timing. The application owner validates invoice state and confirms legitimate activity can continue after restoration. Before an incident, record which role can delegate, which system action requires a second authorized person, and what authority is available after hours. Keep direct means of contacting the alternates available during outages.

At 09:20 in an exercise, the commander has a verified concern about one provider integration and gives it a time limited suspension. The area responsible for customers prepares an approved alternate submission path. The record cites the evidence and documents which data are known to be affected. At 10:05 new records show a wider period of uncertainty. The commander assigns investigation of the additional interval. Counsel records whether the new fact changes any obligation or prior communication. The business owner maintains the customer recovery plan. Separate work proceeds in parallel under one log with dates and owners.

# Incident decision log

| **Decision point**      | **Owner and evidence**                                                    | **Operating response**                                            |
|-------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------|
| Command and execution   | Commander records exact authority, operator, action and time.             | Identify which decision must be referred to a business executive. |
| Restoration and redress | Business owner reconciles previous work and assigns remaining correction. | Document a separate authority for each decision still open.       |

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29)

2\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SEC cybersecurity disclosure final rule](https://www.sec.gov/files/rules/final/2023/33-11216.pdf)

3\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

4\. [CNBC, Colonial Pipeline CEO testifies on first hours of ransomware attack, June 8, 2021](https://www.cnbc.com/2021/06/08/colonial-pipeline-ceo-testifies-on-first-hours-of-ransomware-attack.html)

5\. [Testimony of Joseph Blount, Colonial Pipeline, Senate Homeland Security and Governmental Affairs Committee, June 8, 2021](https://www.hsgac.senate.gov/imo/media/doc/Testimony-Blount-2021-06-08.pdf)

6\. [KTVZ, Colonial Pipeline CEO on Capitol Hill after ransomware attack crippled East Coast fuel pipeline, June 2021](https://ktvz.com/?p=580168)

7\. [Fortune, Colonial Pipeline CEO defends paying ransom amid cyberattack, June 8, 2021](https://www.fortune.com/2021/06/08/colonial-pipeline-ceo-defends-paying-ransom-cyberattack/)

8\. [KSL, Pipeline CEO: ransom payment among my toughest decisions, June 2021](https://www.ksl.com/article/news/us/pipeline-ceo-ransom-payment-among-my-toughest-decisions/50181822)

9\. [Oil and Gas Journal, Senators query Colonial Pipeline CEO about cyberattack shutdown, June 21, 2021](https://www.ogj.com/general-interest/article/14205879/senators-query-colonial-pipeline-ceo-about-cyberattack-shutdown)

10\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

11\. [GAO, Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach](https://www.gao.gov/products/gao-18-559); [SEC cybersecurity disclosure final rule](https://www.sec.gov/files/rules/final/2023/33-11216.pdf)
{% endraw %}
