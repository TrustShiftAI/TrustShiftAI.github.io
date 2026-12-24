---
layout: single
title: "Your Consent Banner Is Not the Test: How to Prove What Your Ad Tags Actually Send"
excerpt: "How to prove what your advertising tags actually send."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/your-consent-banner-is-not-the-test-how-to-prove-what-your-ad-tags-act/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a shopper’s browsing trail passing through cookies and data brokers into ad screens that show targeted shoe ads." />


You read about hiking boots on a publisher’s website. Later a connected device shows you an ad for that brand. The ad alone cannot tell you what happened. It might be contextual placement, a shared login, a household match, or a coincidence. Several disclosure and identity decisions sit between those two observations. The publisher can inspect them even when the reader cannot.

I think a publisher should be able to say which event left which page, and for whom, before it defends its consent banner.

# Follow an event rather than a cookie

A page tag can send the event and its context to a partner. An SDK can send app events and device information. A logged in service can associate interactions with an account. A broker may combine observations with other data and assign a person or household to a segment. Advertising systems then use the segment for delivery, bidding, measurement, or exclusion. Identifiers can remain linkable within matching systems even when recipients do not receive a name. Different linkage methods support different inferences. Similar ads are weak evidence that any one method was used.<sup>1</sup>

# What a publisher can verify

Use synthetic accounts and compare events before a user choice, after it, after withdrawal, and after account deletion. Inventory browser tags, app SDKs, and server side exchanges. Examine outgoing fields, purposes, destinations, and triggers. A preference control can suppress a browser pixel while a server continues to send conversions. Follow that event through queued delivery and check which recipients stop receiving it. Confirm whether events with sensitive context reach parties outside the approved boundary. Use an authorized test environment for sensitive cases.<sup>2</sup>

# Separate the commercial benefit from the disclosure

Test whether contextual placement produces a comparable result without linking sessions or accounts. Distinguish observed conversions from additional conversions caused by the ad. Where measurement needs are legitimate, compare smaller event payloads, controlled retention, contractual use limits, and independent verification across recipients. Each design has a different cost in reach, measurement quality, or operational complexity. Decide which benefit justifies which field and recipient, and assign an owner before enabling the flow.

# A real consent test has a downstream condition

Suppose a site sets its required consent preference correctly and a browser trace shows the advertising tag is inactive. Compare conversion records passed by the publisher’s backend for the same test interaction. If a server forwards an identifier and purchase to a partner anyway, the interface test alone cannot substantiate the underlying data rule. Define a controlled test in which opt out, withdrawal, and account deletion produce distinct expected outcomes, according to policy and applicable law. Check both delivery and measurement channels at each transition. Label the observed behavior, time period, and version so a later SDK upgrade cannot silently invalidate the conclusion.

# What GoodRx’s advertising case reveals about an individual event

The regulator alleged that GoodRx sent health related information and identifiers to advertising and technology companies despite its privacy representations and failed to provide the required notice under the FTC’s Health Breach Notification Rule. The resulting federal order required a \$1.5 million civil penalty and limits on data use and disclosure, among other relief. The case makes the difference between an internal account event and a transfer with downstream use visible. It does not show that every pixel transmits the same fields or that a particular implementation gives a recipient access to an entire account. Trace the actual event.<sup>3</sup>

Englehardt and Narayanan’s 2016 study crawled the top one million websites with an instrumented browser. It collected multiple kinds of measurements, including cookie based tracking, fingerprinting, and identity sharing across sites. The researchers observed concentration among widely present trackers and a long tail of trackers seen on relatively few sites. Browser instrumentation could show observable interactions under specified test conditions, but the crawl cannot show every server side transfer or establish present use on the same sites. Use the method to test coverage, and distinguish an observed request from the purposes documented for the recipient.<sup>4</sup>

Build a release record for an illustrative subscription funnel. Check a first visit without a preference, a declined advertising choice, a changed preference and a signed in subscription conversion. For each row retain navigation state, expected destinations, permitted field names, observed transfer and approved disposition. Trace server forwarding as well as client requests. Approval requires that suppression persists after a later page load and that the analytics team can count eligible subscriptions without the excluded details. If a third party receives an unexpected context field, hold the change, identify already delivered events and ask the recipient and Privacy to evaluate disposition while Engineering corrects the approved path.<sup>5</sup>

This strengthens the original article’s lesson about seeing the same ad on two devices. The visual coincidence does not prove the mechanism. A controlled observation can establish what a particular implementation sends. The content of an event, the identifier available to the recipient, and the recipient’s permitted uses are crucial. Suppose a publisher calls an event “conversion” and sends a URL that reveals the condition a person searched for. Removing an explicit topic field might change nothing if the remaining context conveys it. To assess disclosure, examine the full authorized payload and what the destination can infer from it.

# Kaiser Permanente: the payload was the disclosure

In April 2024 Kaiser Permanente said that online technologies previously installed on its websites and mobile apps may have transmitted personal information to Google, Microsoft Bing and X.<sup>6</sup> It notified about 13.4 million current and former members and patients.<sup>7</sup> Kaiser said the information was limited to IP addresses and names, information that could indicate a member was signed in to an account or service, how members navigated the sites and apps, and search terms used in its health encyclopedia. It said no usernames, passwords, Social Security numbers or financial account information were included.<sup>7</sup> Kaiser removed the tracking code after an internal investigation.<sup>6</sup>

The list of fields shows why a payload review has to look at combinations. A search term in a health encyclopedia is ordinary analytics data on most sites. Sent with a name and a signed in indicator, it describes one person's health interest. Bloomberg reported that a U.S. government site for health data breaches described the incident as an unauthorized disclosure.<sup>8</sup> The sources reviewed do not show what the recipients did with the data, so the case establishes the transfer and not any later use.

| **Check**                              | **What to take from the Kaiser case**                                                                                               |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Which fields travel together?**      | Name, IP address, signed in state, navigation and search terms were reported together, and the set reveals more than any one field. |
| **What does the page context reveal?** | Search terms in a health encyclopedia reveal a topic even when no condition field exists.                                           |
| **Where does each tag run?**           | A tag approved for public pages needs a separate decision before it runs in signed in areas.                                        |
| **Who finds a bad flow?**              | Kaiser's own investigation found the transmission, so a tag inventory is a control a publisher can run itself.                      |

# Compare the commercial alternatives

Bring management estimates for contextual placement, minimized measurement, and more extensive audience matching. Separate real incremental outcomes from attributed conversions, and state whether the organization has measured the difference. Review which data fields and recipients contribute to a demonstrated business benefit and what limits people can exercise. If broad tracking serves mainly reporting convenience, a narrower measurement design may provide most of the needed information without the same linkage. A reader who understands the pipeline can ask a more precise question than whether they have removed a cookie: what happened to the information already sent and the decisions it can still influence?

# What a browser study can see and what it cannot

Englehardt and Narayanan’s 2016 ACM study used an automated browser and a crawl of the top one million sites to measure several forms of tracking. Its observations included cookie based and other techniques, exchanges of tracking information across services, and a long tail in which many trackers appeared on relatively few sites. This is a dated measurement of the reachable web under the researchers’ conditions. It cannot set the present prevalence of a particular technique or establish all uses of a received event. The enduring finding for a publisher is methodological. Observing one popular vendor or checking only cookies leaves other ways of transmitting or linking events outside the test.<sup>4</sup>

A tracking pixel is often described by its size or format, which obscures the operational concern. A browser or app initiates a request. The destination can receive explicit fields and contextual data. Several events might be associated using a platform identity or other identifier, depending on the design. A recipient may preserve or combine the information with data it already has. The service that sent it may have limited visibility into those downstream decisions. Testing should identify what passed across the organization’s boundary and what external claims require contract review, access to independent assurance, or direct provider confirmation.<sup>9</sup>

# Related posts

These four posts answer different questions about personal data and AI. Each one stands alone, and the questions below show which one to read for the problem in front of you.

- **AI and Privacy: What Survives When You Delete Your Data.** Asks whether a deletion request stopped the decision, not only whether a record disappeared.

- **A Risk Score Is a Policy Decision: What Happens to the Person Who Gets Flagged.** Asks what happens to a person after a model flags them, and whether the label measures what the business means.

- **A Privacy Promise Fails at the Third Copy: Tracing Corrections and Deletions Across Teams and Vendors.** Asks where a correction or deletion stops once data has moved between teams and vendors, and how to trace it.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [FTC guide to web and app tracking](https://consumer.ftc.gov/articles/how-websites-and-apps-collect-and-use-your-information); [FTC Data Brokers study](https://www.ftc.gov/reports/data-brokers-call-transparency-accountability-report-federal-trade-commission-may-2014)

2\. [NIST Privacy Framework](https://www.nist.gov/privacy-framework); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

3\. [FTC, GoodRx complaint and entered stipulated order](https://www.ftc.gov/legal-library/browse/cases-proceedings/2023090-goodrx-holdings-inc); [U.S. DOJ, GoodRx court ordered civil penalty and corrective action](https://www.justice.gov/archives/opa/pr/digital-healthcare-platform-ordered-pay-civil-penalties-and-take-corrective-action)

4\. [Englehardt and Narayanan, Online Tracking, ACM CCS 2016](https://senglehardt.com/papers/ccs16_online_tracking.pdf)

5\. [FTC, Lurking Beneath the Surface, Hidden Impacts of Pixel Tracking](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2023/03/lurking-beneath-surface-hidden-impacts-pixel-tracking); [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

6\. [TechCrunch, Kaiser will notify millions of a data breach after sharing patients data with advertisers, April 25, 2024](https://techcrunch.com/2024/04/25/kaiser-permanente-health-plan-millions-data-breach/)

7\. [SC Media, Kaiser Permanente notifies 13.4M patients of potential data exposure](https://www.scworld.com/news/kaiser-permanente-notifies-134m-patients-of-potential-data-exposure)

8\. [Bloomberg, Kaiser Health System sent private patient data to tech giants, April 26, 2024](https://www.bloomberg.com/news/articles/2024-04-26/kaiser-permanente-websites-may-have-sent-data-on-millions-to-tech-giants)

9\. [FTC, Lurking Beneath the Surface, Hidden Impacts of Pixel Tracking](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2023/03/lurking-beneath-surface-hidden-impacts-pixel-tracking); [FTC, GoodRx complaint and entered stipulated order](https://www.ftc.gov/legal-library/browse/cases-proceedings/2023090-goodrx-holdings-inc)
{% endraw %}
