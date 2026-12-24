---
layout: single
title: "GRC Frameworks: How a Perfect Dashboard Hid Eleven Accounts"
excerpt: "How a passing access review missed eleven administrator accounts."
date: 2026-12-23
categories:
  - risk-compliance
---

{% raw %}
<img src="/images/posts/grc-frameworks-how-a-perfect-dashboard-hid-eleven-accounts/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a smiling executive holding a checklist binder while intruders slip through an open door behind him, and colleagues study a binder labeled evidence, tests and remediation." />


On Friday, every privileged account in the company passed its quarterly access review. On Monday, the security team found eleven administrator accounts that nobody had reviewed. Both statements were true. The dashboard counted only accounts in the central directory. The eleven accounts lived in the applications themselves. This is an illustrative scenario, and its accounting problem is the one worth examining.

The company had evidence that managers reviewed the list they were given. It had never established that the list was complete. That distinction matters when leaders use the dashboard to decide whether to fund identity cleanup. An accurate 100 percent can still send money to the wrong place.

I ask for the independent inventory before I look at a coverage percentage.

# A catalog describes coverage the organization must still establish

The framework can identify the privilege review objective. The board dashboard measures a process. Neither can supply missing inventories. Establish the protected population from assets and identity sources, including local accounts, emergency access, and machine identities where in scope. Use the unified scoping guide to identify connected and externally owned services that can influence the boundary. Decide and document exclusions. Compare the reconciled population to what the reviewers received. Until then, the coverage percentage is conditional on a list with unknown completeness.<sup>1</sup>

# Run three separate tests

First test scope against independent inventories. Then test operation by sampling reviewer decisions, authorization, cadence, and exception handling. Finally test effect by confirming that selected inappropriate privileges were removed and stayed removed. Defined assessment objectives and evidence requests keep the claim distinct from the artifact, and a maturity assessment separately describes how consistently the process operates. An organization can have a mature central review and an untested application population simultaneously. An assessor should report both.<sup>2</sup>

# What changes when the denominator changes

Suppose the directory listed 100 privileged identities and application inventory reveals eleven additional ones. Before assessing them, the observed coverage is 100 out of 111 documented identities, about 90 percent, even assuming the revised inventory is complete. The original 100 percent remains a reasonable completion figure for the supplied list. Compare what each result authorizes. High completion may warrant retaining the reviewer workflow; incomplete coverage warrants building independent reconciliation. If the eleven identities have broad access, prioritize them according to actual privilege and exposure. Log any uncertainty about complete discovery, and test whether all sources feed the next review. This makes the dashboard an aid to investigation and funding instead of a proxy for either.

# The audit needs a population independent of the control

If the control derives its denominator from the same directory that supplied the review list, rerunning the report cannot uncover missing application accounts. Obtain an independent inventory and reconcile identity types across the applications in scope. For high consequence systems, test common blind spots explicitly, including local admin, break glass, and machine identities. Use examination to check inventory and design, interviews to understand exceptions, and tests to verify actual access at the service. NIST SP 800-53A makes these methods distinct and relates depth and coverage to assurance. The costlier test belongs where a false positive conclusion could materially affect the decision.<sup>3</sup>

Suppose the assessment finds the eleven accounts but three are legitimate emergency accounts and two have already been disabled in the native service. Those facts refine the risk decision without erasing the coverage finding. Check why the review missed all eleven and whether emergency accounts have an authorized review. Confirm actual status and privilege before deciding what to remove. Split the remediation into near term review of live accounts and longer term discovery and reconciliation. A single overdue ticket representing both can obscure when the immediate risk was contained.

# The devices absent from the disposal record were the material question

The SEC’s 2022 Morgan Stanley Smith Barney order described years of inadequate supervision of a contractor used to dispose of equipment. The Commission found that equipment containing unencrypted customer data entered resale channels. It separately described 42 servers unaccounted for during another hardware retirement and the discovery that some equipment with encryption capability had not had the software activated for years. The company settled without admitting or denying the findings and paid \$35 million. The independent checks implied by the case concern different facts: whether the complete inventory was accounted for, whether data was in fact protected and whether the disposal recipient did what the certificate implied.<sup>4</sup>

Apply that distinction to a control dashboard. Start with a population the control owner does not generate, such as target service devices or identities. Compare it to the items with evidence of completion. Investigate differences by stable identifier, and route missing privileged or data bearing items immediately to an owner. Do not treat a certificate, a management attestation and independent verification as interchangeable evidence. Document what the source can establish for each row and what would settle a discrepancy.

For a decommissioning control, compare assets that were authorized for disposal, assets transferred, the status of data protection before transfer, vendor disposition records, and exceptions confirmed through reconciliation. For a privilege review, compare the application and identity populations, actual effective privilege, review decisions, and verified changes. An asset that never enters a worksheet should remain an explicit unknown rather than be counted as a pass by absence. A management committee can then decide whether the immediate priority is exposure reduction, data discovery, or stronger vendor and inventory controls.<sup>5</sup>

# Repair the decision the dashboard was meant to support

Report coverage, review completion, and verified removal as separate measures. Put uncertain population sizes and recurring exceptions in view. If the eleven omissions cluster in a platform, fund discovery or manage local identities there. If they span platforms, examine tooling and ownership across business units. Verify the treatment on a fresh population. When mapping results to external obligations, use explicit relationships and direction so partial coverage remains visible. Internal Audit can challenge scope independently while management owns remediation. Green should mean a specified claim is supported by evidence that the next spending decision can withstand.<sup>6</sup>

# Fix the incentives as well as the dashboard

Change governance incentives so the owner can report a real discrepancy without automatically appearing to fail. Give the executive three distinct measures: coverage, control execution among covered items, and unresolved high impact exceptions. Add independent scope checks when applications migrate, direct accounts become permitted, or an acquisition closes. Record who can accept untested coverage and under what scope and expiration. Review the underlying records at least once using a case with no discrepancy and one with a serious difference. A successful dashboard lets a reader select either example and reconstruct why the reported status follows from the evidence.

A mature program also records decisions where more evidence would cost more than its value. The approver may accept sampling for ordinary access and require full reconciliation for powerful accounts. The rationale matters more than a uniform green display. Assurance becomes a way of allocating attention to the places an unobserved failure would change a real business decision.

# Assurance discrepancy record

| **Decision point** | **Owner and evidence**                                                           | **Operating response**                                      |
|--------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------|
| Coverage           | Assessor reconciles certification inventory with independent target populations. | Direct powerful or data bearing omissions to urgent review. |
| Effect             | Technical verifier checks the control in place for selected included items.      | Report coverage, execution and severity independently.      |

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29); [ISO/IEC 27001:2022](https://www.iso.org/standard/27001); [ISACA COBIT](https://www.isaca.org/resources/cobit)

2\. [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download); [SCF Council, SCF Overview and Practitioner Guidebook, release 2026.3](https://content.securecontrolsframework.com/pdf/scf-recommended-practices.pdf); [SCF Council, SCR Capability Maturity Model, release 2026.1](https://securecontrolsframework.com/free-content/capability-maturity-model-scr-cmm)

3\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg)

4\. [SEC, Morgan Stanley Smith Barney administrative order, 2022](https://www.sec.gov/litigation/admin/2022/34-95832.pdf); [SEC, Morgan Stanley Smith Barney device disposal findings](https://www.sec.gov/newsroom/press-releases/2022-168)

5\. [NIST SP 800-53A Revision 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final); [ComplianceForge and SCF Council, SCR Unified Scoping Guide, release 2026.3](https://securecontrolsframework.com/free-content/unified-scoping-guide-usg); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

6\. [NIST IR 8477, Set Theory Relationship Mapping](https://doi.org/10.6028/NIST.IR.8477); [IIA Three Lines Model](https://www.theiia.org/en/content/standards-and-guidance/recommended-guidance/three-lines-model/); [CIS Critical Security Controls](https://www.cisecurity.org/controls); [NIST IR 8286 Revision 1 and companion documents](https://csrc.nist.gov/pubs/ir/8286/r1/final)
{% endraw %}
