---
layout: single
title: "A Risk Score Is a Policy Decision: What Happens to the Person Who Gets Flagged"
excerpt: "What happens to people flagged by a model, and why a score is a policy choice."
date: 2026-12-23
categories:
  - policy
---

{% raw %}
<img src="/images/posts/a-risk-score-is-a-policy-decision-what-happens-to-the-person-who-gets/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of an employee watched by cameras while a woman holds up a hand to block a machine that scores risk categories." />


A payment platform reviews accounts flagged by a model. Investigators confirm more incidents in the flagged group. The confirmations become the training material for next year. The platform can now cite a growing record that the flagged group is risky, even though it inspected that group much more often. This hypothetical example illustrates how a prediction can help produce the evidence used to validate itself.

I recommend asking what a flagged person experiences next before asking how accurate the flag is.

# The label records a process as well as an outcome

Confirmed incidents depend on underlying behavior, observation, and investigative effort. If one group receives ten times the review effort, compare the number of reviews as well as confirmations. Keep the base rate estimate and the intervention rate distinct. Where lawful and proportionate, assess a representative sample beyond flagged cases, and document groups for which outcomes are unknown. If a model changes which cases get observed, future datasets can inherit that change. The technical debt literature identifies feedback loops as a system level problem.<sup>1</sup>

# A prediction can change treatment before behavior occurs

The operational consequence might be a queue delay, higher price, deeper investigation, or denial. The same score could lead to a low consequence protective reminder or an intrusive restriction. Compare interventions for benefit, duration, reversibility, and ability to contest. Identify which inferences are necessary and which proxies create unacceptable risk. Even reasonably calibrated estimates can create disproportionate effects when scrutiny or consequences differ by group.

# A threshold is a policy choice

Lowering a decision threshold may uncover more cases and can introduce review costs, delay, and unnecessary suspicion for many more people. Estimate who bears those costs. Compare a consequential intervention to a low consequence, reversible alternative. Consider a platform that asks flagged accounts to confirm recent activity instead of freezing access immediately. It might preserve some protective value while reducing disruption, but test whether the people affected can understand and complete the step. If the system relies on guessed intent or a proxy with little relevance to the stated concern, improving calibration may still leave a poor policy choice.<sup>2</sup>

# The health care study found the error in the chosen target

Obermeyer and colleagues examined a deployed health care algorithm that predicted costs. Those predictions were used to help allocate additional care. At comparable risk scores, Black patients in the data were sicker than White patients, as measured by signs of uncontrolled illness. The paper reports that remedying the measured disparity would raise the share of patients selected for additional support who were Black from 17.7 to 46.5 percent in the analysis. That comparison concerns who would receive support under the studied allocation and alternative. It is not a statement that 46.5 percent of all Black patients obtained new care. The authors identify health spending as an imperfect proxy because dollars spent can reflect access to care as well as need.<sup>3</sup>

Connect that result to the studied setting before changing a different score. Define the real outcome the business values, the label the system predicts, how that label was generated, and who can act on the resulting score. Compare eligible populations at the same score on an independent measure of need where lawful and appropriate. Ask which cases went unobserved because prior policy excluded them. Set the review criteria before a team can choose among outcomes based on a preferred result.

For an illustrative assistance program, account activity is the initial proxy for demand. An alternate assessment considers independently documented obstacles to completing applications. Review a sample of cases below and above the activity cutoff and examine who would enter the assistance queue under each rule. Record staffing capacity and the basis for any priority cutoffs. The decision owner approves only criteria people can test and challenge. When an appeal corrects the input, verify that the outcome also changes in systems that receive the score. The approval record then shows what improvement the changed label is expected to achieve and where evidence remains limited.<sup>4</sup>

# Rite Aid illustrates the distance between a prediction and a justified action

According to the FTC’s complaint, a facial recognition program produced thousands of false matches, and employees at times followed, searched, or otherwise confronted people after an alert. The FTC alleged higher rates of false positives among stores in some communities than in stores in plurality White communities. Those are regulator allegations about that deployment. The settlement’s restrictions and safeguards are particular to the case. The record supplies a reason to evaluate not only who gets flagged, but what staff are permitted and likely to do after a flag.<sup>5</sup>

The health management study described earlier makes a related point using a different mechanism. It found that an apparently useful outcome, predicted cost, did not adequately represent patient need across the populations studied. Correcting that target changed who would have been identified for help. The Rite Aid material concerns false identification and operating responses. The health study concerns inequity introduced through a proxy. The difference matters: a remedy that improves matching accuracy cannot correct a target that fails to represent the intended objective.<sup>3</sup>

# The Dutch childcare benefits case: a flag that decided who was treated as a suspect

The Dutch tax administration used an automated risk classification model to select childcare benefit applications it suspected were problematic. The model was self learning, used a few dozen indicators, and learned from examples of correct and incorrect requests. One indicator was second nationality.<sup>6</sup> The data protection authority fined the administration 2.75 million euros in 2021, finding that it should not have kept records of second nationality or used them to decide whom to investigate.<sup>7</sup> The authority also found that the nationality data would not have been necessary to assess an application, even for the purpose of fighting organized fraud.<sup>8</sup>

The administration said it had not used the data in its risk model since October 2018 and had deleted it by mid 2020.<sup>9</sup> A second fine of 3.7 million euros followed in April 2022 for a database of suspected fraudsters that the authority found was kept unlawfully.<sup>10</sup> That decision also found that the administration did not involve its data protection officer early enough in configuring the application and assessing its risks.<sup>11</sup>

The human cost sits in the same record. Reporting describes how, in the 2010s, the tax authority falsely demanded childcare benefit refunds from tens of thousands of parents.<sup>12</sup> The sources reviewed do not say how many of those demands began with a model flag, so this post does not attribute the whole scandal to the model. The case shows what the earlier sections argue in general: a flag leads to an action, and the action determines the harm.

| **Question**                                        | **What the Dutch case shows**                                                                                        |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **What does a flag trigger?**                       | Investigation of the applicant. For a family, an investigation can mean a demand to repay.                           |
| **Is each input necessary?**                        | The authority found second nationality unnecessary for assessing an application, even for fraud detection.           |
| **Does the learning loop inherit past scrutiny?**   | A model that learns from examples of correct and incorrect requests learns who was checked as well as who was wrong. |
| **Was the privacy officer involved before launch?** | The 2022 decision found the data protection officer was not involved early enough in configuring the application.    |

# Put the defense of the decision in the approval

Document the expected benefit, observed group effects, severity of mistakes, permitted intervention, evidence limits, and conditions for review or suspension. Give the approval an owner who can address the human consequences. Compare an immediate restrictive intervention with a reversible check and measure the cost imposed on people who are incorrectly flagged. The legitimate use question depends on both the prediction and the policy behind it. The more consequential the action, the stronger the justification and operational evidence should be.<sup>13</sup>

# Related posts

These four posts answer different questions about personal data and AI. Each one stands alone, and the questions below show which one to read for the problem in front of you.

- **AI and Privacy: What Survives When You Delete Your Data.** Asks whether a deletion request stopped the decision, not only whether a record disappeared.

- **A Privacy Promise Fails at the Third Copy: Tracing Corrections and Deletions Across Teams and Vendors.** Asks where a correction or deletion stops once data has moved between teams and vendors, and how to trace it.

- **Your Consent Banner Is Not the Test: How to Prove What Your Ad Tags Actually Send.** Asks which events leave a publisher's pages and apps for advertising partners, and how to verify it with test accounts.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [Sculley et al., Hidden Technical Debt in Machine Learning Systems](https://proceedings.neurips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html); [Mitchell et al., Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)

2\. [ISO/IEC 42005:2025](https://www.iso.org/standard/42005); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/)

3\. [Obermeyer et al., Dissecting racial bias in an algorithm used to manage the health of populations](https://doi.org/10.1126/science.aax2342)

4\. [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [ISO/IEC 42005:2025](https://www.iso.org/standard/42005)

5\. [FTC, Rite Aid complaint and stipulated order](https://www.ftc.gov/legal-library/browse/cases-proceedings/2023190-rite-aid-corporation-ftc-v)

6\. [IAPP, Notes from the IAPP Europe, February 5, 2021](https://iapp.org/news/a/notes-from-the-iapp-europe-5-feb-2021)

7\. [DutchNews, Tax office fined 2.7 million euros for discriminating against dual national families, December 2021](https://www.dutchnews.nl/news/2021/12/tax-office-fined-e2-7m-for-discriminating-against-dual-national-families/)

8\. [CMS Enforcement Tracker, Dutch Minister of Finance, 2,750,000 euros, November 25, 2021](https://enforcementtracker.com/ETid-946)

9\. [Pinsent Masons Out-Law, Dutch tax authority handed record fine for discriminatory data processing](https://www.pinsentmasons.com/en-gb/out-law/news/dutch-tax-authority-record-fine-discriminatory-data-processing)

10\. [DutchNews, Tax office fined 3.7 million euros for breaking privacy law with fraud suspect blacklist, April 2022](https://www.dutchnews.nl/2022/04/tax-office-fined-e3-7m-for-breaking-privacy-law-with-fraud-suspect-blacklist)

11\. [Clifford Chance, Dutch government fraud scandal leads to record breaking GDPR fine, April 26, 2022](https://cliffordchance.com/insights/resources/hubs-and-toolkits/talking-tech/en/articles/2022/04/dutch-government-fraud-scandal-leads-to-record-breaking-gdpr-fin.html)

12\. [netzpolitik.org, Childcare benefits scandal: Dutch government to pay million euro fine over racist data discrimination](https://netzpolitik.org/2022/childcare-benefits-scandal-dutch-government-to-pay-million-euro-fine-over-racist-data-discrimination/)

13\. [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
{% endraw %}
