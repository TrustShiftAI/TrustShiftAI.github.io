---
layout: single
title: "Hiding the Button Is Not Access Control: What a Mobile Security Review Misses"
excerpt: "What mobile security reviews miss about server side access control."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/hiding-the-button-is-not-access-control-what-a-mobile-security-review/media/image1.png" style="width:5.85in;height:2.99604in" alt="Illustration of a phone in a suit of armor beside a messy app interior with hidden figures, while a developer reacts in alarm." />


This post separates three claims that mobile security reviews often merge: the device is managed, the app protects data while it runs, and the server enforces who may do what. It uses an Australian telecom case for the server side and the FTC's Premom case for the app package.

# Short answers

- A mobile review can prove that a phone is managed and still say nothing about whether the server refuses a request it should refuse.<sup>1,2</sup>

- Three claims need three tests, run by different people with different evidence. Device management evidence covers the device, client testing covers the app, and API testing covers the server.<sup>2,3,4</sup>

- Optus shows the server side failure. Australian regulators allege that an unused API, reachable from the internet and affected by a coding error in its access controls, exposed records of about 9.5 million customers in September 2022.<sup>5,6,7,8</sup>

- Premom shows the package side failure. The FTC alleged that software development kits in the app received sensitive health and location information.<sup>9</sup>

- Older app versions keep reaching the same APIs after a fix ships, so a control that lives only in the newest client protects fewer users than the release notes suggest.

# The managed phone and the customer phone

An employee on a managed phone cannot see the export button. A customer on a personal phone uses the same application, but the backend has a different permission path for customer records. The security team presents its device policy as evidence. The product owner asks what verifies the server's decision. A secure handset and a securely designed service have different boundaries. This scenario is hypothetical.

# Three claims, three tests

| **Claim**                                   | **What proves it**                                                                                                | **Evidence owner**                      | **What it cannot show**                                                                     |
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------------------------------------------------------------------|
| **The company manages its devices**         | Compliance report for the covered device population                                                               | IT or endpoint team                     | Whether the server rejects a forbidden request, or anything about unmanaged personal phones |
| **The app protects data while it operates** | Tests on the release build covering storage, network traffic, logging, and third party SDK behavior               | Mobile engineering and security testers | Server side authorization                                                                   |
| **The backend enforces authorization**      | API tests using accounts with different roles and synthetic records, covering expected access and expected denial | API owner                               | Behavior of the device or the app package                                                   |

Device posture is a supporting signal. Short lived credentials and narrow permissions reduce exposure only where the server and the identity system enforce them.<sup>1,10</sup>

# Optus: when the server answered anyone

In September 2022 Optus disclosed that customer data had been accessed.<sup>6</sup> The Australian Communications and Media Authority filed court proceedings alleging that Optus failed to protect customers' personal information during a breach between September 17 and 20, 2022.<sup>5</sup> The authority alleges that a coding error undermined the access controls of an unused API, and that the API became internet facing in 2020.<sup>8</sup> The Australian Information Commissioner filed separate civil penalty proceedings over the breach, which Infosecurity Magazine reports exposed the details of 9.5 million people, and noted that whether a penalty is ordered and its amount are matters for the court.<sup>6,7</sup>

These are allegations and not findings, and the case concerns an API and not a mobile app as such. It matters here because mobile apps depend on exactly this kind of API. A hidden button, a managed device, and a signed app would not have changed what an unauthenticated request received from the server. The control that mattered was the server's check of who was asking and which record they could reach.

# The two account test

- Create two accounts with synthetic data and no real customer records.

- As account A, capture the request that retrieves A's record. Replay it with B's credentials and with no credentials. The server should refuse both.

- Change the record identifier in the request to one that belongs to B. The server should refuse.

- Repeat the tests with the role downgraded, the session expired, and an older client version.

- Record which server component enforced each denial, the API version, and the date.

OWASP's API Security Project ranks broken authorization at the object level among the most common API weaknesses, and this test is a direct check for it.<sup>4</sup>

# Premom: the app package changes the recipient list

The FTC complaint concerning Premom described the integration of software development kits from AppsFlyer and Google and alleged that sensitive health information was disclosed through those integrations. It separately alleged that SDKs from Umeng and Jiguang received sensitive or identifying information, including precise location and network identifiers. The stipulated order of June 2023 imposed requirements on advertising disclosures, consent, and other practices.<sup>9,11</sup> The complaint describes alleged conduct, and the order sets the operative obligations in the settlement. Neither proves that another app using an SDK from the same company sends the same information.

A release can change the data flow without changing any visible feature. Inventory the SDKs, notification services, and dependencies in each build, and agree with privacy which fields each may receive and what happens when a provider changes its defaults. Test logging and consent on the distributed build, including regional behavior, and compare staging and production endpoints before release.<sup>10,2</sup>

# Release evidence record

| **Field**                 | **What to record**                                             | **Why it matters**                                    |
|---------------------------|----------------------------------------------------------------|-------------------------------------------------------|
| **Build**                 | Identifier and version of the distributed binary               | Ties the evidence to what users receive               |
| **Service configuration** | Endpoints, feature flags, SDK settings, identity provider      | The production release can differ from the test build |
| **Recipients**            | Each SDK and third party, with the fields it may receive       | Catches new recipients after dependency changes       |
| **Authorization tests**   | Accounts used, results for expected access and expected denial | Shows the server decision, not the device state       |
| **Versions covered**      | Client versions and API versions each test applies to          | Prevents one test from standing in for all versions   |
| **Pause authority**       | Named owner who can pause the release                          | Gives the release manager a decision they can apply   |

# Older clients after a fix

A mobile update installs gradually. An older release may keep reaching the same API, and configuration changes may apply sooner than a new binary. A server side resource check protects both client versions once deployed, while a fix contained in the newest release has a slower and less certain effect. Track adoption and authorization coverage separately, and set criteria for restricting obsolete versions after assessing customer impact and the available fallback.<sup>2,1</sup>

Management decides what tradeoff to accept while older clients remain in circulation. Blocking a version may protect data and exclude users from an essential service. A supported fallback, a targeted service restriction, or a server side protection can change that decision.

# A stop decision a release manager can apply

If a build transfers an excluded field or meaningful contextual detail to a recipient, stop distributing the affected build or keep the feature unavailable under authorized release controls. Decide what to do about earlier versions and data already delivered. Reopen the decision when an independent reviewer repeats the controlled test, observes authorized use still working, and confirms that the unexpected communication is absent in the corrected build. Treat backend authorization and device restrictions as separate gates, and record the versions each gate covers. A stable mobile posture score cannot substitute for proving the recipient boundary.<sup>12</sup>

# Limits of this analysis

The Optus matters are allegations before the Federal Court, and this post does not treat them as findings. Optus concerns an API and illustrates the server side boundary that mobile apps rely on. The Premom complaint and order describe conduct and obligations for one company. The managed device scenario is fictional, and the test steps are a sketch to adapt to each environment and not a complete test plan.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>NIST, SP 800 124 Revision 2, Guidelines for Managing the Security of Mobile Devices in the Enterprise</u>](https://doi.org/10.6028/NIST.SP.800-124r2)

2\. [<u>OWASP, Mobile Application Security Verification Standard (MASVS)</u>](https://mas.owasp.org/MASVS/)

3\. [<u>OWASP, Mobile Application Security Testing Guide (MASTG)</u>](https://mas.owasp.org/MASTG/)

4\. [<u>OWASP, API Security Project</u>](https://owasp.org/www-project-api-security/)

5\. [<u>Australian Communications and Media Authority, ACMA statement on 2022 Optus data breach</u>](https://www.acma.gov.au/acma-statement-2022-optus-data-breach)

6\. [<u>Office of the Australian Information Commissioner, Australian Information Commissioner takes civil penalty action against Optus</u>](https://www.oaic.gov.au/news/media-centre/australian-information-commissioner-takes-civil-penalty-action-against-optus)

7\. [<u>Infosecurity Magazine, Australian Regulator Sues Optus Over 2022 Data Breach</u>](https://www.infosecurity-magazine.com/news/australian-regulatory-sues-optus/)

8\. [<u>TechRepublic, Optus and Medibank Data Breach Cases Allege Cyber Security Failures, August 2, 2024</u>](https://www.techrepublic.com/article/optus-medibank-data-breaches-australia/)

9\. [<u>FTC, United States v. Easy Healthcare Corporation (Premom), complaint, 2023</u>](https://www.ftc.gov/system/files/ftc_gov/pdf/2023186easyhealthcarecomplaint.pdf)

10\. [<u>NIST, Secure Software Development Framework (SP 800 218)</u>](https://csrc.nist.gov/projects/ssdf)

11\. [<u>FTC, Easy Healthcare stipulated order, June 22, 2023</u>](https://www.ftc.gov/system/files/ftc_gov/pdf/2023.06.22_easy_healthcare_signed_order_2023.pdf)

12\. [<u>ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3</u>](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)
{% endraw %}
