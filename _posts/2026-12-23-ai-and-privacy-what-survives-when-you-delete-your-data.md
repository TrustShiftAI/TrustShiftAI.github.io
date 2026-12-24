---
layout: single
title: "AI and Privacy: What Survives When You Delete Your Data"
excerpt: "Why deleting data may not stop the decisions built on it."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/ai-and-privacy-what-survives-when-you-delete-your-data/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a man deleting files on a laptop while a large machine behind him still holds his shopping and travel profile." />


A customer deletes a support conversation about financial hardship. The transcript disappears. Two weeks later, the customer is still offered a different payment plan because the company’s analytics system retained a hardship segment derived from that conversation. In this hypothetical case, the deletion worked in one database. It failed to change how the company treated the person.

My view is that a deletion request should be judged by whether the decision stopped, and not only by whether a record disappeared.

# Follow the information after it leaves the original record

A transcript, a search index entry, a profile label, and a trained model are different artifacts. The transcript can often be found by customer or conversation ID. An index entry may use a generated key and may contain text fragments or a vector representation. A segment can depend on several inputs and may be sent to other teams or suppliers. A trained model may retain general patterns and can sometimes reproduce information about particular training inputs. Each object requires separate analysis of identifiability, purpose, retention, technical feasibility, and applicable rights. The fact that a model learned from a dataset does not establish that every parameter contains personal data.<sup>1</sup>

# Design for the decision that must stop

If the reason to erase is to prevent continued targeting, suppress the customer from the relevant segment at the point of use while storage and recipients are reconciled. Identify the systems that received the segment and determine whether the record must be erased, restricted, or retained under a valid exception. Keep a minimal, access restricted deletion record when needed to prevent revival or prove fulfillment. If a backup is restored, apply outstanding deletion instructions before ordinary access resumes. When a copy is isolated rather than erased immediately, document the reason, expiry, and boundary that prevents ordinary use.<sup>2</sup>

Testing should follow the harm. A synthetic identity can verify that a portal and retrieval system no longer return the transcript. A recipient reconciliation establishes whether exported profiles were updated. A recovery exercise checks whether a backup resurrects the record. Supplier confirmation should identify relevant stores, time windows, and applicable exceptions. Capture request acceptance, cessation of ordinary use, disposal in active systems, and completion at downstream recipients as distinct milestones.

# What evidence a person should receive

A meaningful response distinguishes the data that was erased from records retained under a defined exception and describes the relevant consequences in ordinary language. For example, a company can explain that the live transcript and audience membership were removed, that an isolated recovery copy expires on a stated schedule, and that old exports are being reconciled. Avoid disclosing other people’s records or internal identifiers the person does not need. When the firm cannot substantiate a statement about a processor, record the uncertainty, assign follow up, and handle communications under the applicable requirements. A rights process deserves the same testing as a release control because its adequacy depends on real systems and handoffs.<sup>3</sup>

# Build the deletion plan where data first branches

At intake, assign each processing purpose an owner and record what leaves the original workflow. For one support transcript, draw separate flows for the customer portal, investigator access, analytics, recommendation services, vendor support, backups, and model training if applicable. Mark the identity used in each store and identify any key that links a derivative to the original request. A deletion service cannot reconcile objects it cannot locate. Conversely, adding a persistent identifier purely for convenience can increase linkage risk. Evaluate the minimum matching evidence needed to implement rights and preserve operational accountability. Document how each destination decides when retention expires.<sup>2</sup>

Create a control record for one synthetic test case. Establish the starting state by retrieving the transcript and confirming its profile tag at the relevant decision service. Submit a deletion request. Record when access ends at each store and when data physically expires where those timings differ. Retest after a routine sync and controlled restoration. A passing portal check with a failing later sync suggests the downstream pipeline needs repair. If policy requires deletion and the intended target is unavailable, the system should preserve the pending task for reconciliation rather than treating the request as complete.

# Decide what to do with a surviving aggregate or model

An aggregate may be valuable and pose limited risk when the organization cannot use it to identify a person and the applicable legal conditions are satisfied. A group label attached to a customer account still drives individualized treatment. A trained model raises different questions again. Document what the organization knows about linkage, possible reproduction, training membership, and purpose. Obtain proportionate specialist evidence and a legal position before representing a model artifact as anonymous or outside scope. Alternatives can include excluding the information from future training, restricting use, rethinking a feature, or retraining when needed. The benefit of retaining an artifact should be evaluated against the real use, including effects on people who no longer expect the organization to process it.<sup>4</sup>

The strongest result may be redesign. If the payment decision only needs a temporary indication that the customer requested assistance, keep a short lived operational flag with a defined purpose and expiry instead of indefinitely preserving a hardship audience. Test that ordinary expiry works before relying on individual deletion requests to resolve the entire problem.

# The Everalbum order follows the data after the account disappears

The FTC alleged two failures against the photo service. First, it alleged Everalbum made misleading representations about whether people had to choose facial recognition before it was used on their photos. Second, it alleged the service retained photos and videos after users deactivated accounts despite promises about deletion. The final order addressed both the retained source material and models or algorithms developed with users’ photographs or videos, as specified by the order. Treat its provisions as a remedy for the conduct alleged in that case. In another service, investigate whether the derived output came from one person’s record, a training dataset or an independent source before deciding what any deletion obligation covers.<sup>5</sup>

The scenario a rights team should rehearse has two dates. A customer submits a deletion request on June 3. The current retrieval index removes the item by June 4. A provider’s evaluation snapshot from May 20 still contains a copy, and an older backup can restore the item. Record the snapshot and backup as separate disposition entries. The controller identifies the applicable legal deadlines and exceptions. Engineering disables ordinary access and tests a restore replay before opening the environment. Procurement obtains the processor’s confirmation for the specific evaluation snapshot and tenant. A responsible privacy reviewer records what remains pending before approving the final response.

Use case identifier, destination, source version, disposition method, responsible owner, expected completion, independent observation and exception basis as required fields. In the example a completed deletion job is evidence of what ran. A later authorized test using the removed synthetic account establishes whether the service still returns its data. A missing processor response leaves the processor entry open even if retrieval passes. This is the difference between proving one local operation and demonstrating the company’s disposition across the actual processing chain.<sup>6</sup>

The practical gap appears when a company manages deletion through the visible account record while a data team manages training through separately versioned datasets. Imagine an account identifier that links a transcript to stored outputs but does not appear in a snapshot exported for training. A rights service can truthfully report that its API deleted the transcript and still leave the snapshot intact. The organization must establish which team can identify that source and which records can be used to prove lineage without exposing more data. Where the origin cannot be established, record the uncertainty and whether continued processing can be justified.<sup>7</sup>

# Weight Watchers and Kurbo: a second order that reached the model

In 2022 the FTC and the Justice Department settled with WW International, formerly Weight Watchers, and its subsidiary Kurbo over a weight loss app marketed for use by children. The order requires deletion of personal information collected illegally from children under 13, destruction of any algorithms derived from the data, and a \$1.5 million penalty.<sup>8</sup> The agencies alleged that Kurbo retained children's data indefinitely and deleted it only when a parent asked.<sup>9</sup>

A law firm review noted that the complaint did not allege that Kurbo had trained or used algorithms improperly or that any outcome was biased, so the reach to models was a remedy for how the data was collected.<sup>10</sup> For a deletion process the lesson is practical. Obligations can attach to derived artifacts even when the artifact is not the alleged harm, so a rights team needs to know which models and segments were built from which population before a regulator or a parent asks.

| **Question**                             | **What the Kurbo order shows**                                                                                               |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **What was alleged?**                    | Collection of children's data without verified parental consent, and indefinite retention until a parent requested deletion. |
| **What did the order reach?**            | The data, and any models or algorithms derived from it.                                                                      |
| **What follows for a deletion process?** | An inventory of derived artifacts by source population, kept current enough to answer an order within its deadline.          |

# Related posts

These four posts answer different questions about personal data and AI. Each one stands alone, and the questions below show which one to read for the problem in front of you.

- **A Risk Score Is a Policy Decision: What Happens to the Person Who Gets Flagged.** Asks what happens to a person after a model flags them, and whether the label measures what the business means.

- **A Privacy Promise Fails at the Third Copy: Tracing Corrections and Deletions Across Teams and Vendors.** Asks where a correction or deletion stops once data has moved between teams and vendors, and how to trace it.

- **Your Consent Banner Is Not the Test: How to Prove What Your Ad Tags Actually Send.** Asks which events leave a publisher's pages and apps for advertising partners, and how to verify it with test accounts.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

2\. [NIST Privacy Framework](https://www.nist.gov/privacy-framework); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

3\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

4\. [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1); [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

5\. [FTC, Everalbum final settlement, 2021](https://www.ftc.gov/news-events/news/press-releases/2021/05/ftc-finalizes-settlement-photo-app-developer-related-misuse-facial-recognition-technology); [European Data Protection Board, Opinion 28/2024, paragraphs 38 to 43](https://www.edpb.europa.eu/system/files/documents/2024-12/edpb_opinion_202428_ai-models_en.pdf)

6\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

7\. [ICO guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/); [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

8\. [FTC, FTC takes action against company formerly known as Weight Watchers for illegally collecting kids sensitive health data, March 2022](https://www.ftc.gov/news-events/news/press-releases/2022/03/ftc-takes-action-against-company-formerly-known-weight-watchers-illegally-collecting-kids-sensitive)

9\. [Future of Privacy Forum, FTC requires algorithmic disgorgement as a COPPA remedy for first time](https://fpf.org/?p=151833)

10\. [Davis Wright Tremaine, FTC COPPA settlement requires deletion of children's personal information and affected work product, March 2022](https://www.dwt.com/blogs/privacy--security-law-blog/2022/03/ftc-coppa-disgorgement)
{% endraw %}
