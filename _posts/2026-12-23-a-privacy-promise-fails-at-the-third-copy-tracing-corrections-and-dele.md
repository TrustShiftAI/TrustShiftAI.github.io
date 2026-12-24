---
layout: single
title: "A Privacy Promise Fails at the Third Copy: Tracing Corrections and Deletions Across Teams and Vendors"
excerpt: "Where correction and deletion requests break across teams and vendors."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/a-privacy-promise-fails-at-the-third-copy-tracing-corrections-and-dele/media/image1.png" style="width:5.85in;height:2.99604in" alt="Illustration of a diverse group holding a large umbrella with a shield emblem over a crowd, protecting them from surveillance clouds." />


This post follows one correction or deletion request through every team and vendor that holds a copy of the data, and shows where promises break. Two real cases, Amazon Alexa and BetterHelp, supply the evidence.

# Short answers

- A privacy promise is a claim about every system that holds the data, including copies in analytics, marketing files, archives, and vendors.

- The FTC alleged in 2023 that Amazon deleted Alexa voice recordings on request but kept the transcripts, and did not apply location deletions to data in secondary storage. Amazon agreed to a \$25 million civil penalty.<sup>1,2</sup>

- GDPR requires a controller to pass rectification and erasure on to each recipient of the data, unless that is impossible or involves disproportionate effort.<sup>3,4</sup> California data brokers must process deletion requests from a state platform at least every 45 days, starting August 1, 2026.<sup>5</sup>

- BetterHelp shows the same pattern in advertising. The FTC alleged a strong privacy promise at intake and data flows to third parties that did not match it.<sup>6</sup>

- The fix is an owner for the whole path, a test with a synthetic identity, and release criteria that count the cost of handling requests.

# A corrected address that stayed wrong

A customer points out that the company has the wrong address. Support corrects it. Marketing continues to classify the customer under the old neighborhood because its audience file updates once a month. The external processor has a third copy. Each team can show a completed task, and the customer still experiences the result of the original mistake. This scenario is hypothetical.

# What the law expects of the whole path

Under GDPR the data subject can obtain rectification of inaccurate data and erasure on defined grounds. The controller must also communicate a rectification or erasure to each recipient to whom the data was disclosed, unless that proves impossible or involves disproportionate effort, and must tell the data subject about those recipients on request.<sup>3,4</sup> A controller that made the data public must take reasonable steps to inform other controllers processing it.<sup>4</sup>

California has made the path operational for one industry. Residents can submit a single deletion request to all registered data brokers through the state's platform, known as DROP, which opened on January 1, 2026. Brokers must retrieve and process the requests at least every 45 days from August 1, 2026, and a data broker that fails to delete faces a fine of \$200 per request for each day of delay.<sup>5,7,8</sup> The frequency is scheduled to rise to every 30 days on January 1, 2027.<sup>7</sup> These duties apply to registered data brokers and not to every company. They show where regulators expect deletion to go: a repeatable operation with a measured cycle time.

# Amazon Alexa: deletion that stopped at the first store

The FTC and the Department of Justice alleged that Amazon kept children's voice recordings indefinitely, ignored some parents' deletion requests, and told users they could delete recordings while keeping the written transcripts. Amazon also allegedly failed to apply deletion requests for location data held in secondary storage.<sup>1,2</sup> According to the complaint as summarized by HIPAA Journal, location data in secondary locations was not deleted between January 2018 and early 2022.<sup>9</sup> WilmerHale reports that the proposed order required Amazon to delete certain voice recordings and location information and barred it from using such data to train its algorithms.<sup>10</sup>

The case is about children's data and the Children's Online Privacy Protection Act, so its legal basis is narrower than a general deletion duty. The operational lesson applies generally. A request was honored in the system the customer could see and did not reach the derived copy, which was the transcript, or the secondary store, which was the location archive.

# BetterHelp: a promise at intake

Users gave BetterHelp information while looking for mental health services. The FTC alleged that the company gave strong privacy assurances at intake while sharing identifiers and health related information with third parties for advertising. In 2023 the Commission finalized an order restricting those disclosures, requiring privacy measures, and providing \$7.8 million for partial refunds, and it later announced notices for eligible customers.<sup>6,11</sup> The case concerns representations, downstream transfers, and the remedies in the order. It does not establish that all measurement on sensitive services is unlawful. It gives a product team a reason to check what is sent against what was promised.

# Trace one request through every copy

| **Step**                      | **Where the data sits**                                            | **Owner**       | **Evidence of completion**                                  | **Where the Alexa case broke**                     |
|-------------------------------|--------------------------------------------------------------------|-----------------|-------------------------------------------------------------|----------------------------------------------------|
| **1. Intake**                 | Support system, identity check                                     | Support lead    | Request record with verified identity                       | Not alleged                                        |
| **2. Source record**          | Customer database                                                  | System owner    | Change log showing the corrected or deleted record          | Not alleged                                        |
| **3. Derived data**           | Analytics labels, audience files, transcripts, model training sets | Analytics owner | Recalculation or deletion confirmation for each derived set | Transcripts remained after the audio was deleted   |
| **4. Secondary storage**      | Archives, logs, backups                                            | Platform owner  | Retention job result and the date of the next purge         | Location data in secondary storage was not deleted |
| **5. Vendors and processors** | Processors, advertising platforms, data brokers                    | Vendor owner    | Written confirmation from each recipient                    | Recipients must be told under GDPR Article 19      |
| **6. Customer facing effect** | Decision services, product features                                | Product owner   | A test showing that behavior changed                        | Not alleged                                        |
| **7. Closure**                | All of the above                                                   | Privacy lead    | Evidence pack for a sample of requests                      | Not alleged                                        |

A service owner should be accountable for the whole path and have a route to escalate where teams disagree about deletion or timing. The scope of the path should be reviewed whenever a new system begins consuming a derivative of the original record.<sup>12,13</sup>

# Test the path with a synthetic identity

- Create a test customer with a distinctive address and email and feed it into every source system the company supports.

- Submit a correction and then a deletion through the normal request channel, and record the time.

- Search every store from the table above, including derived sets, archives, and vendor copies, for the test values.

- Record which recipients acknowledged the request, which changed state, and which still hold the old data.

- Repeat the test after any processor change, any new downstream purpose, and any new feature that reuses the data.

- Report the time to reach the last copy, and not only the average time to respond.

# Why teams do not cooperate by default

Product gains an immediate benefit when it reuses a data feed, while the cost of handling requests may fall later on Support or a supplier administrator. That mismatch produces designs that leave no one funded to carry out a correction. Making rights handling and data disposition release criteria changes the incentive. A pilot should run a representative request and estimate the recurring effort and supplier dependencies. If the benefit of the reuse does not justify that burden, the scope should be challenged before launch.<sup>14,13</sup>

| **Measure**                               | **Definition**                                                 | **How to read it**                                 |
|-------------------------------------------|----------------------------------------------------------------|----------------------------------------------------|
| **Unconfirmed recipients**                | Vendors and internal systems that have not confirmed a request | A growing list means the path is not owned.        |
| **Time to last copy**                     | Time from request to the last confirmed change                 | An average can hide a vendor that takes months.    |
| **Reopened requests**                     | Requests reopened because a decision did not change            | Shows where the customer facing effect was missed. |
| **Requests without an accountable owner** | Requests that crossed teams with no named lead                 | These are the cases most likely to stall.          |
| **Overdue vendor confirmations**          | Confirmations past the contractual period                      | Drives contract and vendor review.                 |

# What management decides

If the old address still drives a customer classification, management may need to stop using the stale feed, fund near real time reconciliation, or retire the segment. Each choice should record the audience, the purpose, the alternative, the residual harm, and the executive with authority. Support needs a route to surface repeated complaints, especially from people who cannot see why a decision changed. Where evidence shows the company cannot meet its commitments at scale, management should compare reducing the use, strengthening the controls, and withdrawing the feature. That is a product decision with measurable costs.

# Limits of this analysis

The Alexa and BetterHelp matters were settled through orders, and the allegations are the agencies' descriptions of conduct. The DROP rules apply to registered data brokers in California, and the fine and cycle figures come from agency pages and a law firm summary that may change. GDPR Article 19 contains an exception for impossible or disproportionate effort, and its application to a given case is a legal question. The address scenario is fictional.

# Related posts

These four posts answer different questions about personal data and AI. Each one stands alone, and the questions below show which one to read for the problem in front of you.

- **AI and Privacy: What Survives When You Delete Your Data.** Asks whether a deletion request stopped the decision, not only whether a record disappeared.

- **A Risk Score Is a Policy Decision: What Happens to the Person Who Gets Flagged.** Asks what happens to a person after a model flags them, and whether the label measures what the business means.

- **Your Consent Banner Is Not the Test: How to Prove What Your Ad Tags Actually Send.** Asks which events leave a publisher's pages and apps for advertising partners, and how to verify it with test accounts.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>FTC Business Blog, Out of the mouths of babes: FTC says Amazon kept kids Alexa voice data forever, even after parents ordered deletion, May 31, 2023</u>](https://www.ftc.gov/business-guidance/blog/2023/05/out-mouths-babes-ftc-says-amazon-kept-kids-alexa-voice-data-forever-even-after-parents-ordered)

2\. [<u>U.S. Department of Justice, Amazon Agrees to Injunctive Relief and \$25 Million Civil Penalty for Alleged Violations of Childrens Privacy Law Relating to Alexa</u>](https://www.justice.gov/opa/pr/amazon-agrees-injunctive-relief-and-25-million-civil-penalty-alleged-violations-childrens)

3\. [<u>European Union, General Data Protection Regulation (EU) 2016/679, Articles 16, 17 and 19</u>](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

4\. [<u>Irish Data Protection Commission, The right to erasure (Articles 17 and 19 of the GDPR)</u>](https://dataprotection.ie/individuals/know-your-rights/right-erasure-articles-17-19-gdpr)

5\. [<u>California Privacy Protection Agency, Processing DROP requests</u>](https://privacy.ca.gov/drop-for-data-brokers/process-drop-requests/)

6\. [<u>FTC, FTC gives final approval to order banning BetterHelp from sharing sensitive health data for advertising, July 2023</u>](https://www.ftc.gov/news-events/news/press-releases/2023/07/ftc-gives-final-approval-order-banning-betterhelp-sharing-sensitive-health-data-advertising)

7\. [<u>California Privacy Protection Agency, DROP for data brokers</u>](https://privacy.ca.gov/drop-for-data-brokers/)

8\. [<u>Fenwick, Dont DROP the Ball on Upcoming Changes to the California Delete Act: 5 Key Steps Companies Should Take Before the August 1 Effective Date</u>](https://www.fenwick.com/insights/publications/dont-drop-ball-upcoming-changes-california-delete-act-five-key-steps-companies)

9\. [<u>HIPAA Journal, Amazon and FTC agree \$25 million settlement to resolve alleged FTC Act and COPPA violations</u>](https://www.hipaajournal.com/amazon-ftc-settlementalexa-ftc-act-coppa/)

10\. [<u>WilmerHale, FTC Announces Enforcement Actions Against Amazons Alexa and Ring Divisions for Violations of User Privacy, June 6, 2023</u>](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20230606-ftc-announces-enforcement-actions-against-amazons-alexa-and-ring-divisions-for-violations-of-user-privacy)

11\. [<u>FTC, BetterHelp customers will begin receiving notices about refunds related to 2023 privacy settlement, May 2024</u>](https://www.ftc.gov/news-events/news/press-releases/2024/05/betterhelp-customers-will-begin-receiving-notices-about-refunds-related-2023-privacy-settlement-ftc)

12\. [<u>ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3</u>](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

13\. [<u>ISO, ISO/IEC 27701 Privacy information management</u>](https://www.iso.org/standard/27701)

14\. [<u>NIST, Privacy Framework</u>](https://www.nist.gov/privacy-framework)
{% endraw %}
