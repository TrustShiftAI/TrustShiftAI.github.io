---
layout: single
title: "2026 AI Regulations and Frameworks: One Product, Several Legal Questions"
excerpt: "How one AI product can raise several distinct legal questions."
date: 2026-12-23
categories:
  - policy
---

{% raw %}
<img src="/images/posts/2026-ai-regulations-and-frameworks-one-product-several-legal/media/image1.png" style="width:5.85in;height:2.99512in" alt="Illustration of a worker at a conveyor belt of compliance calendars and regional maps, with small robots and a world map on the table." />


Imagine a company buying a tool that summarizes candidate interviews, ranks applicants, and sends rejection emails. Procurement sees one contract. An employment lawyer sees distinct decisions about ranking, notice, and agency. Privacy sees recordings, inferences, and retention. The vendor may be a provider for one purpose while the customer is a deployer for another. A useful regulatory register begins with each actual use.

I recommend starting a regulatory register from the product’s uses and letting the statutes follow, because the same tool can raise a different legal question in each market.

# The European timetable is only the first question

The Digital Omnibus on AI, adopted in mid 2026, amended the EU AI Act timetable. The prohibition and AI literacy milestones began in February 2025 and general purpose model obligations began in August 2025, subject to transition provisions. Article 50 generally applied from August 2, 2026, with limited transition for certain previously marketed systems under Article 50(2). Annex III high risk systems have a December 2, 2027 milestone and Annex I regulated product systems an August 2, 2028 milestone under the amended timetable. The operative provision and its specific transition rule belong in the record.<sup>1</sup>

For a recruitment workflow, determine separately whether the actual activity falls into a high risk category, which entity performs each role, and what human judgment remains. If the product also runs a candidate chatbot or generates public content, analyze the applicable transparency provisions by interaction and output. Privacy analysis proceeds in parallel. GDPR Article 35 concerns high risk processing, while Article 22 has a distinct test for decisions based solely on automated processing with legal or similarly significant effects. A screen that says “human reviewed” cannot settle what happened in practice.<sup>2</sup>

# The United States question depends on the use and the entity

NYC Local Law 144 requires employers or employment agencies using covered tools to arrange a bias audit within the prescribed period, make certain audit information publicly available, and provide notice. California’s CCPA rule package took effect in January 2026 with separate milestones and scope tests for automated decisionmaking, risk assessments, and audits. California also has distinct developer obligations for training data disclosure and covered frontier models. Colorado’s replacement automated decision law and chatbot safety law have a January 2027 effective date according to the Attorney General. A vendor questionnaire that asks only whether “AI laws apply” provides little basis for any of these decisions.<sup>3</sup>

# Compare regimes by who owes the duty

Canada’s federal automated decision directive applies to covered public administration. Singapore’s agentic governance framework offers guidance on systems that can act, including practical questions about oversight. Japan’s legislation and basic plan should be read alongside applicable guidance. South Korea’s AI Basic Act requires attention to system type and implementing instruments. The Council of Europe convention calls for review of treaty status and domestic implementation. Treating these instruments as one common checklist loses the distinction between legal duties and useful practice.<sup>4</sup>

# A release decision worked through two obligations

Suppose a candidate ranking pilot uses the vendor’s default workflow. The employer can turn off automatic rejection but has no record of whether recruiters ever reconsider a ranking. Counsel needs workflow evidence before concluding what duties attach. Product should capture the role of the score, who can override it, the evidence reviewers see, the location of the candidates, and the actual notices. If a local audit duty applies, store the auditor’s scope, population, time window, public summary and evidence of notice separately. If a European deployment requires a different assessment, carry over common system evidence and document where the roles and legal tests differ. A crosswalk provides reuse at the level of evidence. It does not license importing one jurisdiction’s applicability finding into another.<sup>5</sup>

# A deadline belongs to a provision, not to a product

The same candidate assistant can have recording, scoring, automatic scheduling, and notification enabled in different markets. Start by drawing each workflow as operated. Identify who places the system on the market, who controls deployment, who can change intended purpose, and when an output affects a person. These may be different entities. Then identify the relevant provision, transition, exceptions, statutory definitions, and whether obligations turn on a particular type of person, product, or processing. A product inventory can identify the vendor. It cannot show who did what to whom.

For example, the EU transparency duties differ by the particular paragraph and type of system or output. The 2026 amendment gave a specific transition through December 2, 2026 to certain providers of synthetic content systems already placed on the market before August 2, 2026 under Article 50(2). This is a distinct question from the later high risk application milestones. A launch record should capture the role, relevant feature, date placed on the market, applicable paragraph, and observed evidence. Where a notice is required, inspect what the person encounters and whether they see it at the required point. Where marking is applicable, obtain evidence for the delivered output rather than only a statement about a product option.<sup>6</sup>

# Mobley v. Workday: the vendor as the defendant

Derek Mobley sued Workday alleging that its AI based applicant recommendation system discriminated against applicants by age, race and disability.<sup>7</sup> The court let the disparate impact theory go forward, dismissed the intentional discrimination claims, and in May 2025 granted preliminary certification of a nationwide collective action under the Age Discrimination in Employment Act for applicants aged 40 and over.<sup>87</sup> A later ruling held that job applicants may bring disparate impact age claims under that law, rejecting an argument Workday had advanced.<sup>9</sup> Workday contests the suit, and the allegations are unproven.

The case matters to a regulatory register because of who is named. The defendant is the vendor of the screening software, and the register entry that treats the vendor as a provider and the employer as a deployer has to account for the possibility that a court treats the vendor as directly liable. The case is about United States employment law and says nothing about the EU duties earlier in this post.

| **Question**               | **What the Mobley record shows**                                                                                                              |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Who is the defendant?**  | The software vendor, in a case about how employers use its tools.                                                                             |
| **Which theory survived?** | Disparate impact, with intentional discrimination claims dismissed.                                                                           |
| **What is the status?**    | A nationwide collective certified at a preliminary stage and, in the sources reviewed, moving through discovery with no ruling on the merits. |

# The Robodebt lesson for counsel and operators

Australia’s Royal Commission examined a government debt recovery scheme that used income averaging in estimating debts. Its 2023 report recommended stronger scrutiny of automated decision making in government services, including avenues for review and transparency, and separate improvements to how legal questions are surfaced in the budget process. The report concerns public administration and a specific scheme. It does not establish the duties applying to a private recruiting platform in Europe or the United States. It illustrates the operational cost of treating doubt about authority as background advice while a program continues to generate decisions.<sup>10</sup>

Build a path that can stop the affected activity while counsel evaluates a new fact. If a model update begins presenting a score beside the interview summary, recruiting can disable the display, preserve affected decisions, and identify already processed applications while counsel determines what changed. Preserve selectable statuses for fact unresolved, legal applicability unresolved, verified compliant, restricted, and blocked. The states should have consequences. A case that has no verified mechanism for routing an affected applicant to authorized review warrants a different release outcome from a case with documented coverage and a tested review route.

An applicability register earns its place when it answers a question from a product owner halfway through a release. Suppose the supplier enables a new feature by default tomorrow. Someone should be able to name the person who will discover it, the deployments it affects, which obligation might be triggered, and the person who can disable it. If these answers require a fresh organizational search, the register is a research file. An operating register connects the legal answer to the system and authority that can still change the outcome.

# Recruitment applicability register

| **Decision point** | **Owner and evidence**                                                                                             | **Operating response**                                                    |
|--------------------|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Ranking feature    | Legal records market, actual role and triggering provision. Recruiting shows the output used to screen candidates. | Restrict the feature if applicability or required evidence is unresolved. |
| Retention scope    | Privacy traces recordings and derived outputs, including the supplier’s onward use.                                | Disallow any destination or reuse outside approved purpose.               |

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj); [European Commission AI Act timeline and amendments](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [European Parliament, Digital Omnibus on AI (legislative train)](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai)

2\. [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

3\. [NYC Local Law 144 and implementing rules](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page); [California Privacy Protection Agency final regulations](https://cppa.ca.gov/regulations/ccpa_updates); [California AB 2013, Training Data Transparency](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202320240AB2013); [California SB 53, Transparency in Frontier Artificial Intelligence Act](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53); [Colorado Attorney General ADMT and chatbot rulemaking](https://coag.gov/ai/)

4\. [Canada’s scope guide for federal automated decisions](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/automated-decision-making/guide-scope-directive-automated-decision-making.html); [Singapore Model AI Governance Framework for Agentic AI](https://www.mddi.gov.sg/newsroom/singapore-launches-new-model-ai-governance-framework-for-agentic-ai--/); [Japan Government AI governance standards and statutory background](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/b033337d-dad1-4493-9316-d929597e4667/720e35f4/20261106_policies_genai_guideline_01.pdf); [Republic of Korea Ministry of Science and ICT on the AI Basic Act](https://www.korea.net/Government/Briefing-Room/Press-Releases/view?articleId=8554&type=O); [Council of Europe Framework Convention on AI](https://www.coe.int/en/web/artificial-intelligence/the-framework-convention-on-artificial-intelligence); [UNESCO Recommendation on the Ethics of AI](https://www.unesco.org/en/legal-affairs/recommendation-ethics-artificial-intelligence)

5\. [NYC Local Law 144 and implementing rules](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page); [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj); [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj); [SCF Council, Secure Controls Framework workbook, release 2026.4 (publisher downloads)](https://securecontrolsframework.com/free-content/scf-download)

6\. [Regulation (EU) 2026/1744 amending the AI Act](https://eur-lex.europa.eu/eli/reg/2026/1744/oj); [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj); [European Commission AI Act timeline and amendments](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

7\. [Bloomberg Law, Workday AI bias suit to go forward as age claim class action, May 16, 2025](https://news.bloomberglaw.com/business-and-practice/workday-ai-bias-suit-to-go-forward-as-age-claim-class-action)

8\. [Holland and Knight, Federal court allows collective action lawsuit over alleged AI hiring bias, May 27, 2025](https://www.hklaw.com/en/insights/publications/2025/05/federal-court-allows-collective-action-lawsuit-over-alleged)

9\. [HR Dive, Workday plaintiffs may bring disparate impact age claims under the ADEA](https://www.hrdive.com/news/workday-plaintiffs-submit-amended-complaint-reupping-physical-disability-and-state-law-bias-claims/814227/)

10\. [Royal Commission into the Robodebt Scheme, 2023 report](https://robodebt.royalcommission.gov.au/publications/report)
{% endraw %}
