---
layout: single
title: "Building Trust in AI: What Would Count as Proof?"
excerpt: "What evidence would show that an AI assistant can be trusted."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/building-trust-in-ai-what-would-count-as-proof/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a robot launched by a slingshot toward a maze of locked doors while a team below holds a safety net and a checklist." />


A company gives employees a policy assistant. A tester asks what the parental leave policy says and receives a correct answer. A second tester asks the same question and receives a paragraph from a confidential draft that her department was never allowed to read. Both answers are grounded. Only one belongs in production.

The example is hypothetical, but it exposes why trust in AI is difficult to certify with a single dashboard. Correctness, authorization, and provenance are different claims. A convincing demonstration of one can obscure a failure in another. A release approver should ask what each piece of evidence establishes and what remains outside its scope.

Before I approve a release like this, I want correctness, authorization, and provenance recorded as separate claims, each with its own evidence.

# The policy page and the chatbot created two different answers

In Moffatt v. Air Canada, the key sequence was advice, purchase, a request for the reduced fare, and denial. The chatbot had represented that a traveler who had already flown could seek a bereavement fare within 90 days. The airline’s dedicated policy page said retroactive requests were unavailable. The tribunal found that it was reasonable for Moffatt to rely on the chatbot and that Air Canada had failed to take reasonable care to ensure that the information was accurate. The \$650.88 award in damages represented loss on this claimant’s facts. It did not require a finding that the chatbot was generative AI. Read the decision’s sections on negligent misrepresentation and remedies together, because the reliance and price difference explain why this was more than a wrong answer on a screen.<sup>1</sup>

The choice a release team faces is what to do when authority is ambiguous. “Always cite a policy” would pass if the assistant repeated the wrong statement and linked the right page. Instead, define an expected result for each proposition: what the user may do, the deadline, and whether an exception may be granted. Check expected result against the answer seen by the customer. Test using date pairs that differ only on the controlling fact: before travel, after travel, and the first day a revised policy applies. If the governing policy itself is unclear, send the ambiguity to the policy owner before scoring the model.

# Add two acceptance checks that an accuracy score cannot replace

First, have a reviewer use the answer to choose their next step before showing them the controlling source. Record which action they would take and which sentence led them there. Then vary the user context while holding the question constant. For an internal policy assistant, compare authorized audiences and verify that a source retired during a release cannot still appear through old retrieval or cached content. Archive the visible response, source revision, elapsed refresh time, and the expected result. A high score should coexist with explicit blockers for unauthorized disclosure or materially wrong customer commitments. Where review finds only slow escalation, the approver can improve staffing or set a narrower scope, with evidence for that choice.<sup>2</sup>

The case changes which claim a team should test. “The assistant draws on our website” would have been weak; the two parts of the site told different stories. A stronger claim would specify the current fare rules, how exceptions are handled, and what the product does when sources conflict. An evaluator could construct equivalent questions that differ only by whether travel has already occurred. A business owner could disable automated claims about fare eligibility until the system returns the correct conditions or routes the case to staff. Neither step assumes the failure was caused by a particular model.

# Put four distinct claims in the release record

Accuracy asks whether the response correctly reflects the authoritative rule. Authorization asks whether the requester was entitled to the returned information. Timeliness asks whether the answer reflects the effective version at the time of use. Reliance asks what a reasonable user is likely to do after seeing it. Give each claim a potential failure, owner, evidence, and release consequence. An answer can be accurate and unauthorized, or authorized and too stale to be useful. Divide the assertions before allocating tests. It keeps one favorable metric from absorbing several unresolved decisions.<sup>3</sup>

Select cases from real tasks and known exceptions. For an employee benefits service, include queries with eligibility dates, answers near a policy change, and pairs of questions from test identities with different access. Present testers with the actual UI and verify that source dates, exception language, and escalation options are visible. Hold out some questions from tuning so the team can learn how the full workflow behaves on unseen examples. Record wrong answers users followed, wrong answers users spotted, and evidence of correct escalation. Those outcomes imply different remedies.

# New York City MyCity: a disclaimer is not evidence

In 2024 The Markup reported that New York City's MyCity chatbot, built to help business owners, told users that bosses could take a cut of workers' tips and that landlords could discriminate based on source of income.<sup>4</sup> Route Fifty reported that the bot also told users it was fine to refuse cash payments despite a city law to the contrary and did not know the minimum wage.<sup>5</sup> The city defended the pilot and added disclaimers saying responses might be inaccurate and should not be used as legal or professional advice.<sup>6</sup>

The tool stayed online for nearly two more years. In January 2026 the new mayor's office said it would take the chatbot down, and by February 4 the city had ended the beta test.<sup>7</sup> The case adds a point to the air travel example above. A disclaimer that tells users not to rely on an answer does not show that the answer is correct, and it moves the verification burden to the person least able to carry it.

| **Release claim** | **What the MyCity record shows**                                                                                           |
|-------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Accuracy**      | Reporters' questions on tips, cash payments and housing returned answers that contradicted the law.                        |
| **Reliance**      | A user following the tip answer would have broken labor law, which is the kind of consequence that should block a release. |
| **Disclaimer**    | Added warnings did not change the answers the bot gave.                                                                    |
| **Withdrawal**    | The city kept the tool online after the reports, a decision a stop rule with a named owner would have governed.            |

# Assurance needs an expiration condition

When policy authors change a source, record which collections, caches, or knowledge tools must refresh. Define a maximum window for old information to remain available, and verify the withdrawal process using approved synthetic content. A provider model update can require fresh behavioral checks even if the policy and permission implementation remain unchanged. Conversely, a new retrieval connector can invalidate access evidence while measured answer quality stays level. Assign the owner who must reevaluate each claim and the authority who can remove it from scope before the next release.<sup>8</sup>

Trust becomes a specific, dated decision. A reviewer should be able to say which behavior was observed, under what operating conditions, and how the organization would repair a reported failure. A high average benchmark is useful only to the extent it bears on those questions.

# Why an average can survive a dangerous disparity

NIST’s 2019 Face Recognition Vendor Test separated verification of one claimed identity from searching a gallery for potential matches and evaluated demographic effects across submitted algorithms. It reported differences in false positive rates by demographic group for many algorithms, with substantial variation by algorithm and type of task. That controlled benchmark should not be read as a prediction of error rates for a help assistant or any specific current system. It does show why a summary statistic can mask the class of failure an organization needs to govern.<sup>9</sup>

Apply that lesson to a multilingual employee assistant with two rates. First calculate the frequency of versions containing a substantive mistake among answered questions. Then report what proportion of eligible questions received a useful answer or correctly reached a human. A tool that sends every Spanish question to a mailbox can appear highly accurate among the few questions it answers. Time to a useful answer and abandonment in the referred queue expose a different issue. Measure subgroup sizes and uncertainty explicitly. With only a few cases for a language or high consequence topic, approve a narrower supported scope or increase targeted sampling before making a stronger claim.

# Put the claim on a release ticket

A practical acceptance ticket can cover an illustrative leave assistant with this wording. The benefits lead approves advice drawn from published United States policy for current employees. The expectation is that requests for exceptions route to an authorized benefits specialist, access revocation removes material from later responses, and ambiguous eligibility prompts never promise a benefit. The governing record identifies HR’s published policy edition, the application release, the permissions fixture, and the assessor. Findings concerning missing access checks block the release. Findings limited to unsupported edge cases result in an explicit restricted scope and a dated retest.

Review the approved user experience as well as the test set. Sample the words people will see, including the initial description, information about sources, and the explanation shown when the assistant escalates. Marketing or onboarding language implying greater coverage changes the expectation without changing a line of model code. Assign a release owner who can require revisions to either the software or the representation made to users. After a policy owner changes a rule, the release owner can verify the answer, the authorization boundary, and the escalation route using the same case record. One targeted replay gives more confidence than a new demonstration selected by the vendor.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [BC Civil Resolution Tribunal, Moffatt v. Air Canada, 2024 BCCRT 149](https://www.canlii.org/en/bc/bccrt/doc/2024/2024bccrt149/2024bccrt149.html)

2\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1)

3\. [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1); [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

4\. [The Markup, NYC's AI chatbot tells businesses to break the law, March 29, 2024](https://themarkup.org/news/2024/03/29/nycs-ai-chatbot-tells-businesses-to-break-the-law)

5\. [Route Fifty, Mamdani to kill the NYC AI chatbot that was caught telling businesses to break the law, February 2026](https://www.route-fifty.com/artificial-intelligence/2026/02/mamdani-kill-nyc-ai-chatbot-was-caught-telling-businesses-break-law/411116/)

6\. [Reuters via AOL, New York City defends AI chatbot that advised entrepreneurs to break laws](https://www.aol.com/news/york-city-defends-ai-chatbot-223343213.html)

7\. [The Markup, Mamdani to kill the NYC AI chatbot we caught telling businesses to break the law, January 30, 2026](https://themarkup.org/artificial-intelligence/2026/01/30/mamdani-to-kill-the-nyc-ai-chatbot-we-caught-telling-businesses-to-break-the-law)

8\. [ISO/IEC 42001:2023](https://www.iso.org/standard/42001); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

9\. [NIST IR 8280, Face Recognition Vendor Test, demographic effects](https://doi.org/10.6028/NIST.IR.8280)
{% endraw %}
