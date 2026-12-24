---
layout: single
title: "Building a SIEM That Can Interrupt Zero Day Data Exfiltration"
excerpt: "Designing detection that can interrupt data exfiltration in time."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/building-a-siem-that-can-interrupt-zero-day-data-exfiltration/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of analysts buried in paper logs at a security console while a thief escapes with data in the background." />


The alert arrives four minutes after a file leaves the environment. It is accurate, highly enriched, and too late. The team advertises better detection because analyst review has become faster. The data owner asks a different question: how much information could have left before anyone had authority to act? This hypothetical case separates observability from prevention.

I measure a SIEM by how much data can leave before someone has the authority to act.

# Draw the protected boundary before counting log sources

Choose one sensitive dataset and enumerate approved repositories, services, identities, and transfers. Record preventive enforcement points and what each can observe. Cloud audit can describe an action even when a network control cannot see the content. A security tool, parsing service, identity provider, or connector may shape protection despite never storing the dataset. Name every connected or external component and identify the evidence gaps. Compare test records with ingested records by identity, time and resource. Monitor delayed, missing, and uncorrelated events separately.<sup>1</sup>

# Work backward from the time available to act

Break response into collection, correlation, validation, decision, enforcement, and confirmation. If a transfer can finish in one minute and telemetry arrives four minutes later, the path needs preventive restrictions at the resource or transfer boundary for the most consequential data. Use monitoring to reveal misuse, policy drift, and activities within otherwise allowed pathways. Establish bounded incident authority for reversible containment, preservation, and restoration. Human verification can reduce business interruptions caused by false alerts. It changes the time budget and therefore the kind of prevention claim the organization can support.<sup>2</sup>

# Put costs on both sides of the intervention

A broadly automatic response can disrupt legitimate transfers or cut off a production operator. A cautious approval process may leave too much time for consequential movement. Set authorized actions according to confidence, reversibility, dependency and data sensitivity. Exercise whether an analyst can reach the approver and whether the receiving control confirms enforcement. Account for delayed telemetry and incident volume when estimating those times. Document who can restore service and how the organization checks that the cause has been addressed. Use a tabletop to test competing decisions before introducing wider enforcement. The right prevention claim should describe an end to end capability rather than the time printed on an alert.<sup>3</sup>

# Estimate how much protection a faster alert buys

Suppose controlled testing shows a protected path can complete a material transfer within sixty seconds, while the fastest validated analyst containment takes two minutes. An improvement in correlation may help discovery and investigation without closing that prevention gap. Options include reducing permitted exposure at the resource boundary, narrowing authorized destinations or permissions, and assigning bounded authority where rapid intervention is appropriate. Compare the expected reduction in loss with the effects of interrupting legitimate services. Test reversibility before applying changes broadly.<sup>4</sup>

# Publish a claim the data owner can evaluate

Define the datasets and paths included, allowed activity outside those paths, the measurement date, shortfalls, and which organization is responsible for enforcing each relevant control. Some scope gaps can be accepted for lower impact data. Others need mitigation before release. Review the evidence after a new integration or changed telemetry pipeline, because the time available and the parties with authority can change independently. An effective defensive program reports prevented or constrained exposure alongside detection coverage, false interruption costs, and recovery readiness.

# State’s Exchange Online detection depended on evidence many tenants lacked

The Cyber Safety Review Board reported that the 2023 Exchange Online intrusion affected 22 organizations and more than 500 individuals. The State Department detected anomalies in June. Its security operations team could analyze mailbox access records through a capability then available to its G5 government licensing tier. It investigated alerts and contacted Microsoft, which performed a provider side investigation. The report describes a historical event and a licensing arrangement at that time. It gives neither a universal detection rule nor a guarantee that the same records and plan are required today. It shows that a capable tenant and a provider had different evidence, and that access to the tenant signal depended on a commercial detail that should have been visible in assurance.<sup>5</sup>

Build a defensive exercise starting with one protected workflow and controlled test records. Define which event the application, identity service and approved destination should produce, what identity and resource reference the responder needs, and who sees the evidence after hours. Ask the provider to demonstrate which records are accessible under the purchased scope and which require their assistance. Confirm delivery and retention with current settings. If a customer must call the provider, request a contractual response target and measure elapsed time in an authorized exercise.<sup>6</sup>

Record time to evidence, analyst decision, authorized interruption and destination verification independently. A candidate design can demonstrate that a staged file is held for review within the actual time budget, using a normal approved transfer to confirm that the service remains useful. A log arriving after release supports investigation. It does not prove pre release interruption. When one step exceeds the allowed interval, determine whether better evidence, an independent hold, or a narrower scope changes the outcome. Report what the system protected and where the demonstration relied on conditions the organization cannot guarantee.<sup>7</sup>

# Snowflake customer thefts: valid credentials need no zero day

In 2024 Mandiant reported that a financially motivated group it tracks as UNC5537 used stolen customer credentials to access Snowflake customer instances and take data. Mandiant and Snowflake notified approximately 165 potentially exposed organizations.<sup>8</sup> In the incident Mandiant described first, the account did not have multi factor authentication enabled.<sup>8</sup> Most of the credentials came from infostealer malware on systems that Snowflake did not own, and some dated back to November 2020 and still worked.<sup>9</sup> Affected instances also had no network policy limiting access to trusted locations.<sup>9</sup> Mandiant said the campaign did not depend on any novel or sophisticated tool or technique.<sup>10</sup>

For a SIEM designer the case removes the zero day from the problem. The logins used valid credentials, so a detection tuned to exploits or malware has little to match. The protective decision sat earlier: whether the account could authenticate without a second factor, from which locations, and how much data one session could take before a hold or review applied. An alert that arrives after the transfer supports the investigation and the extortion response. It does not interrupt the transfer.

| **Control**                                                   | **Evidence the data owner should see**                                                          |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **Second factor on every account that can reach the dataset** | A report listing accounts without a second factor, with a date and an owner for each exception. |
| **Network policy limiting access to trusted locations**       | A configuration export and a test login from an untrusted location that fails.                  |
| **Session volume limit with a hold**                          | A test export above the threshold that is held for review, with the elapsed time recorded.      |
| **Response to exposed credentials**                           | A process that resets credentials found in infostealer logs, with time from discovery to reset. |

# Define the last action that would still protect data

Model a fictional research portal in which one legitimate export requires approval and places a file in a controlled company destination. The system owner separates four states: requested, authorized, staged and released. The organization can hold a staged file based on verified criteria and an existing incident delegation. An alert received after release has a different operational value, although it may still support investigation and obligations to affected people. The decision record should specify what the organization can conclude from a rejected request, a staged artifact, a release confirmation, or absence of usable evidence.

The useful time budget includes collection and processing delay, analyst assessment, obtaining authority, and observable execution. Suppose the expected time between staging and release for a defined class is twelve minutes. If log delivery takes six minutes, assessment takes five, and approved action takes four, a passive dashboard cannot support the stated objective under those assumptions. That is an illustrative calculation, not an attack timeline. Give the business options: a bounded hold applied to authorized categories, improved logging latency, or a longer manual gate for sensitive work. Quantify how a safeguard affects legitimate activity.<sup>7</sup>

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29); [MITRE ATT&CK Enterprise Exfiltration](https://attack.mitre.org/tactics/TA0010/)

2\. [NIST SP 800-207 Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [CISA Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals)

3\. [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

4\. [NIST SP 800-207 Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207); [CISA Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals)

5\. [Cyber Safety Review Board, Review of the Summer 2023 Microsoft Exchange Online Intrusion, 2024](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)

6\. [Joint agency guidance on event logging and threat detection, 2024](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/3b05f74); [NIST SP 800-161 Revision 1](https://doi.org/10.6028/NIST.SP.800-161r1-upd1)

7\. [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29); [NIST SP 800-61 Revision 3](https://doi.org/10.6028/NIST.SP.800-61r3)

8\. [Mandiant, UNC5537 targets Snowflake customer instances for data theft and extortion, June 10, 2024](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion)

9\. [CIO Dive, Snowflake customers attacked using stolen credentials, Mandiant says](https://www.ciodive.com/news/snowflake-customers-attacked-mandiant/718507/)

10\. [Dark Reading, Snowflake cloud accounts felled by rampant credential issues](https://darkreading.com/cloud-security/snowflake-cloud-accounts-rampant-credential-issues)
{% endraw %}
