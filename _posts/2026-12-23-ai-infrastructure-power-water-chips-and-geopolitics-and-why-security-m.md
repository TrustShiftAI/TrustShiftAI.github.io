---
layout: single
title: "AI Infrastructure: Power, Water, Chips, and Geopolitics, and Why Security Must Treat It as Critical Infrastructure"
excerpt: "Power, water, chips, and geopolitics as security concerns for AI infrastructure."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/ai-infrastructure-power-water-chips-and-geopolitics-and-why-security-m/media/image1.png" style="width:5.85in;height:3.9in" alt="Illustrated meeting around a table. A cybersecurity analyst says: Before we approve it, show me who gains, who pays, and who decides. Three people hold signs for owners and investors, ratepayers and builders, and councils and courts. A blueprint on the table shows power, air health impacts, water, and chips with foundry and export rules around an AI data center, leading to a cost document and an approve stamp. A board titled Security by design lists: map dependencies, plan the fallback, protect the grid link, write the contract terms." />


# Short answers

- Data center electricity demand is growing faster than almost any other part of the power system. The International Energy Agency projects global data center consumption to more than double to about 945 terawatt hours by 2030, just under 3 percent of global electricity.<sup>1,2</sup>

- Chips are no longer the only constraint. Grid connections and generation now decide where capacity can be built, and the IEA says about 20 percent of planned data center projects are at risk of delay from grid strain.<sup>1,2</sup>

- Water and air effects depend as much on the electricity source as on the building. Harvard researchers tie roughly three quarters of the water footprint of large U.S. data centers to electricity generation, and not to on site cooling.<sup>3</sup>

- The chip supply chain is concentrated. Stanford's AI Index reports that one Taiwanese foundry fabricates the majority of AI chips and that Nvidia supplies more than 60 percent of installed AI compute.<sup>4,5</sup>

- Governments now treat compute as a strategic asset. U.S. export rules, China's domestic chip program, and sovereign AI projects in Europe and the Gulf change which AI services an organization can buy and where its data can sit.

- The builders' vision and public opinion diverge. Executives describe abundance and a race to build, while 2026 surveys mostly find more opposition than support for a data center nearby, and one tracker attributes more paused or canceled projects to local opposition than to power constraints.<sup>6</sup>

- Security teams should treat AI infrastructure as critical infrastructure. Grid events, physical attacks, hardware supply, model weight theft, and policy changes are availability and confidentiality risks for every organization that depends on a hosted model.

# What makes an AI data center different

A traditional data center runs many modest servers for many unrelated tasks. An AI data center packs accelerator chips, mostly graphics processing units (GPUs), into dense racks and links them so that thousands of chips can work on one model at once. Training a model keeps those chips busy for weeks. Serving the finished model to users, called inference, runs around the clock and now accounts for a growing share of demand.

AI facilities differ mainly in scale. The IEA reports that a typical AI focused data center uses as much electricity as 100,000 households, and that the largest ones under construction will use 20 times that.<sup>1,2</sup> Stanford's AI Index puts global AI data center power capacity at 29.6 gigawatts, comparable to New York state at peak demand.<sup>4</sup>

# Power: how much is needed and who pays

The IEA projects that data center electricity use will grow from current levels to about 945 terawatt hours (TWh) by 2030 and about 1,200 TWh by 2035 in its Base Case. Consumption has grown about 12 percent per year since 2017. In 2024 the United States accounted for 45 percent of global data center demand, China for 25 percent, and Europe for 15 percent.<sup>1,2</sup> The agency expects U.S. data centers to account for almost half of U.S. electricity demand growth to 2030.<sup>1,2</sup> A later IEA update reports that data center electricity use rose 17 percent in 2025, against 3 percent for global electricity, with AI focused facilities growing fastest.<sup>7</sup>

| **Source**                                | **Measure**                    | **Figure**                                                                                      | **Scope**                  |
|-------------------------------------------|--------------------------------|-------------------------------------------------------------------------------------------------|----------------------------|
| **IEA**                                   | Global data center electricity | About 945 TWh by 2030; about 1,200 TWh by 2035 (Base Case).<sup>1,2</sup>                       | Global projection          |
| **IEA update**                            | Growth in 2025                 | Up 17 percent, against 3 percent for global electricity.<sup>7</sup>                            | Global, reported 2026      |
| **Lawrence Berkeley National Laboratory** | U.S. share of electricity      | 4.4 percent in 2023 (176 TWh, up from 58 TWh in 2014); 6.7 to 12 percent by 2028.<sup>8,9</sup> | U.S., December 2024 report |
| **Lawrence Berkeley National Laboratory** | U.S. share in 2030             | 11.8 percent, with a scenario range of 9.5 to 15.3 percent.<sup>10</sup>                        | U.S., June 2026 update     |
| **Stanford AI Index**                     | AI data center power capacity  | 29.6 gigawatts.<sup>4</sup>                                                                     | Global, April 2026         |

Cost reaches ordinary customers through capacity markets. In the PJM region, which serves 13 states and Washington, D.C., the July 2026 capacity auction totaled about \$16.4 billion for the delivery year starting June 1, 2028. PJM's independent market monitor attributed about \$6.3 billion of that to data centers.<sup>11,12</sup> Industrial Info Resources counts 1,321 data centers scheduled for construction in the PJM footprint between January 2026 and December 2030, with a combined value of about \$1.18 trillion.<sup>12</sup>

# Grid reliability is a separate risk from supply

Reliability depends on more than total demand. It also depends on how data centers behave when the grid is disturbed. Many facilities are configured to disconnect from the grid and move to backup generation when voltage dips. When dozens of them sit in one region, a single transmission fault can remove a large block of load at the same instant.

| **Date**          | **Location**      | **Load lost**           | **Detail**                                                                                                                                                                        |
|-------------------|-------------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **July 10, 2024** | Northern Virginia | About 1,500 MW          | A 230 kV line fault coincided with the loss of data center load across roughly 25 substations.<sup>13</sup>                                                                       |
| **February 2025** | Northern Virginia | About 1,800 MW per NERC | PJM describes the event as about 1,500 MW.<sup>14,15</sup>                                                                                                                        |
| **July 22, 2026** | Northern Virginia | About 3,800 MW          | The largest event in PJM history. PJM load fell from 99,984 MW to 96,205 MW. Two waves of data centers transferred to backup generation, and system voltage rose.<sup>16,15</sup> |

The North American Electric Reliability Corporation (NERC) has also documented 25 load loss events at cryptocurrency mining sites in Texas between November 2023 and January 2025, each between 100 and 400 MW.<sup>14</sup> NERC warned that the same 2024 incident, repeated across a larger cluster of very large data centers, would create an unacceptable risk of cascading shutdowns. It also noted that operators typically do not tell grid operators when such shifts are coming or share the technical data that control rooms need.<sup>17</sup> NERC issued a Level 3 alert, and published a voluntary reliability guideline for emerging large loads in May 2026.<sup>18,19</sup>

The Virginia events were protection settings responding to faults, and there is no indication that any of them was an attack. The pattern is still relevant to security. A deliberate fault, a cyber intrusion into substation or building control equipment, or a physical attack on a transmission line could produce the same result, and there is no evidence that current regional planning would absorb it.

# Water

Data centers use water on site, mainly for evaporative cooling, and off site, through the thermal power plants that generate their electricity. Harvard's Salata Institute studied 472 large U.S. data centers and estimated their operational water use at about 300 billion liters per year, with roughly three quarters tied to electricity generation rather than on site cooling.<sup>3</sup> Reducing on site water use does not remove the footprint if the electricity comes from a water intensive source.

Location matters as much as volume. Bloomberg reporting cited by IEEE Spectrum found that about two thirds of the U.S. data centers built since 2022 are in areas of high water stress.<sup>20</sup> A study by researchers at UC Riverside and Caltech found that peak day demand from evaporative cooling can run far above the average and that municipal systems would need substantial infrastructure investment to serve it. The same study notes that dry cooling avoids the water draw but raises electricity demand.<sup>21</sup>

# Air quality and emissions

Emissions depend on how the electricity is generated. Researchers at Caltech and UC Riverside estimated the public health costs of air pollution linked to U.S. data center electricity and projected up to 1,300 premature deaths per year by 2030.<sup>22,23</sup> These are modeled estimates built on assumptions about the future generation mix, and they carry wide uncertainty. They show the direction of the problem and not a measured death toll.

For an enterprise, the practical consequence is reporting and reputation. Customers, regulators, and investors increasingly ask what AI workloads cost in energy, water, and emissions, and the figures a provider publishes cover only part of the picture.

# Chips and the supply chain

Stanford's AI Index reports that global AI compute has grown 3.3 times per year since 2022, to 17.1 million H100 equivalents, with Nvidia supplying more than 60 percent. It also reports that the United States hosts 5,427 data centers, more than 10 times any other country, and that one Taiwanese foundry fabricates the majority of the chips.<sup>4,5</sup> TrendForce data reported by the Taipei Times put that foundry, TSMC, at a record 74 percent of the global foundry market in the third quarter of 2026.<sup>24</sup>

Memory is a second bottleneck. High bandwidth memory (HBM) sits beside the accelerator and limits how much a chip can do. Epoch AI estimates that Huawei, China's leading AI chip designer, will produce less than 4 percent as much AI compute as Nvidia in 2026, even after counting stockpiled foreign HBM, lower bandwidth alternatives, and smuggled HBM.<sup>25</sup>

# The money behind the build

Four of the largest U.S. technology companies forecast about \$650 billion of capital spending for 2026 in early February.<sup>26</sup> By the end of the first quarter earnings season the combined forecast had risen to about \$725 billion.<sup>27</sup> In the third quarter of 2026 alone, Microsoft, Alphabet, Amazon, and Meta spent a combined \$208.7 billion.<sup>28</sup>

MTN Consulting reports that capital expenditure is growing about 5.8 times faster than revenue, the widest gap it has recorded. It puts Amazon's free cash flow margin at negative 5.9 percent and Oracle's at negative 40 percent.<sup>29</sup> Customers are not exposed to that financial risk directly. They are exposed if a provider changes pricing, capacity, or commitments to manage it.

# Geopolitics

## Export controls on chips

The United States restricts the export of advanced AI chips to China. In January 2026 the Bureau of Industry and Security changed the license review policy for Nvidia H200 and AMD MI325X chips, and lesser chips, bound for China and Macau from a presumption of denial to case by case review, with conditions attached.<sup>30,31</sup> In June 2026 U.S. Commerce guidance said the restrictions also apply to Chinese firms operating outside China, and Blackwell generation GPUs remain barred for China.<sup>32</sup> The policy has changed direction more than once since 2022, and planning should assume that it will change again.

## China's response

China is building domestic supply. Huawei expects about \$12 billion in AI chip revenue in 2026, up from \$7.5 billion the year before.<sup>33</sup> Analysts still see large limits on volume and memory, as noted above.<sup>25</sup> On model performance, Stanford's AI Index puts the gap between the top U.S. and Chinese models at 2.7 percent as of March 2026.<sup>34,5</sup> The model performance gap and the compute gap are separate measures. The first has closed, while the second persists.

## Sovereign AI and data residency

Governments in Europe and the Gulf are funding domestic capacity. Europe opened bidding in July 2026 for up to seven AI gigafactories.<sup>35</sup> The UAE US AI Campus in Abu Dhabi is planned at 5 gigawatts, with a 1 gigawatt first cluster, Stargate UAE, expected to bring its first 200 megawatts online in 2026.<sup>36</sup> Deloitte predicts that more than \$100 billion will be committed to sovereign AI compute in 2026.<sup>37</sup>

Sovereignty and residency are different things. The International Institute for Strategic Studies points out that the U.S. CLOUD Act can compel U.S. headquartered cloud providers to disclose data wherever it is stored, so a local data center can provide residency without insulation from foreign jurisdiction.<sup>38</sup> A commentary in SiliconANGLE makes a similar point, that many organizations treat data residency as the whole of sovereign AI when it is one part.<sup>39</sup> The same IISS paper notes that Iranian missile strikes on the Gulf in February 2026 exposed a physical vulnerability of Gulf AI infrastructure.<sup>38</sup>

## Policy can change which AI service you can use

The June 2026 export control action on Anthropic's Claude Fable 5 and Mythos 5 shows the point at the service level. The models launched on June 9. On June 12 U.S. export controls required Anthropic to restrict access for foreign nationals, which cut off public access. The controls were lifted on June 30 and access began returning on July 1, with access through Amazon Web Services, Google Cloud, and Microsoft Foundry to follow.<sup>40,41</sup> Customers lost access to the models for nearly three weeks for reasons unrelated to capacity or quality. The same exposure applies to any hosted model whose provider operates under national export rules.

# Vision, incentives, and public concern

The companies building this infrastructure describe it as a route to abundance. Sam Altman has argued for a factory able to produce a gigawatt of new AI infrastructure every week, and has said that 10 gigawatts of compute might help find a cure for cancer or give every student a tutor.<sup>42</sup> Mark Zuckerberg wrote in July 2026 that superintelligence should be distributed widely and not concentrated in a few institutions.<sup>43</sup> He has also said he would rather risk misspending a couple of hundred billion dollars than be late to it.<sup>44</sup> U.S. officials describe winning the AI race as a national security matter.<sup>45</sup>

The financial result has been large for the people who own these companies. Bloomberg reports that about 100 technology fortunes among the world's 500 richest people gained a combined \$845 billion in the first nine months of 2026, the most on record for that period. Tech billionaires are now worth a combined \$4.6 trillion, 36 percent of the index's wealth.<sup>46,47</sup> Those figures are stock valuations that move with markets and are not cash.

## What the public reports

On the local question, public opinion runs the other way. The surveys below differ in wording, sample, and date, which accounts for part of the spread. Most find more opposition than support, and none reports majority support for a data center nearby.

| **Survey**                                    | **Date**        | **Finding**                                                                                                                                                     |
|-----------------------------------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Gallup**                                    | May 2026        | About 7 in 10 U.S. adults do not want an AI data center built near them, and 48 percent strongly oppose it. It was the first time Gallup asked.<sup>48</sup>    |
| **Yale, Climate Change in the American Mind** | Spring 2026     | 56 percent oppose a data center in their local area and 15 percent support it. 60 percent of registered voters expect higher electricity bills.<sup>49,50</sup> |
| **Economist and YouGov**                      | 2026            | 61 percent would oppose a local data center, and 47 percent say data centers are bad for the country.<sup>51</sup>                                              |
| **Heatmap Pro and Embold Research**           | Mid August 2026 | 75 percent of 2,045 registered voters opposed a facility near their community.<sup>52</sup>                                                                     |
| **Harvard and MIT**                           | Spring 2026     | About 40 percent support data centers in their area and 32 percent oppose. About two thirds expect local electricity prices to rise.<sup>53</sup>               |
| **Pew Research Center**                       | June 2026       | 52 percent of U.S. adults are more concerned than excited about AI in daily life.<sup>54</sup>                                                                  |

Reasons differ by survey. The Harvard and MIT poll found that fear of changes to community life mattered more than electricity prices.<sup>53</sup> A POLITICO poll found electricity prices to be the largest concern, and also found that many respondents would support a new data center even if their bills rose slightly.<sup>55</sup> Yale found majorities opposing local development in most political groups, so the opposition is not confined to one party.<sup>50</sup>

## Where the two views meet

Opposition now affects supply. Data Center Watch counted at least 75 projects worth about \$130 billion blocked or delayed in the first quarter of 2026, and nearly four dozen worth about \$68 billion in the second.<sup>56,57</sup> Modo Energy tracked 232 U.S. projects paused, canceled, or withdrawn between January and November 2026 and attributed 62 percent to local opposition and moratoria and 3 percent to power constraints.<sup>6</sup> The IEA names grid strain as a separate source of delay, so the two findings describe different constraints.<sup>1</sup> At least 69 local governments had enacted bans by May 2026, and state legislators introduced more than 300 data center bills in the first six weeks of the year.<sup>58,59</sup> One report of community opposition identifies lack of transparency as the most reliable driver of fast forming, durable opposition.<sup>60</sup>

The cost side is contested as well. In the PJM region, the market monitor attributed about \$6.3 billion of the July 2026 capacity charges to data centers, and customers pay those charges through their bills.<sup>11,12</sup> Good Jobs First, a watchdog group that opposes the subsidies, reports that states with data center incentives typically pay at least \$1 million in tax breaks for each permanent job created, and that 14 states do not disclose how much revenue they lose.<sup>61,62</sup> Georgia, Virginia, and Texas each report losing \$1 billion or more per year.<sup>62</sup> Thirty eight states offer some data center tax incentive.<sup>63</sup> In 2026 at least 25 states introduced bills to repeal or restrict them, and such bills passed in eight.<sup>64</sup> Supporters argue that data centers bring investment, jobs, and tax revenue, and President Trump has criticized communities that block projects, saying they are choosing poverty over the revenue data centers bring.<sup>52</sup>

The industry is also spending to shape the rules. AI focused super PACs had spent \$43.3 million on congressional races by June 2026, according to OpenSecrets.<sup>65</sup> The largest, Leading the Future, reported raising more than \$125 million, and it is backed by technology executives and investors who favor rapid development and lighter regulation.<sup>66,67</sup> The industry is divided. Public First, which calls for stronger regulation, has received at least \$20 million from Anthropic, the company that makes Claude, although a spokesman for the PAC said that amount is restricted to public education on AI policy.<sup>68,69</sup>

## Six cases that show the pattern

The national numbers hide how these disputes unfold. Six cases from 2025 and 2026 show the range of builder strategies, community responses, and outcomes.

## Memphis: speed through on site gas power

xAI built its Colossus supercomputer in a former factory in Memphis's Boxtown neighborhood and powered it with gas turbines on site. Residents and advocacy groups say it ran as many as 35 turbines before holding the permits required. Neither xAI nor county environmental officials responded to the reporter's questions in that account.<sup>70</sup> The Shelby County Health Department issued permits on July 2, 2025 for 15 turbines of up to 247 megawatts after months of protest and more than 2,000 public comments.<sup>71,72</sup> xAI said the facility would be the lowest emitting of its kind in the country.<sup>73</sup> Residents point to Shelby County's F grade for ozone from the American Lung Association and the highest rate of children hospitalized for asthma in Tennessee.<sup>74</sup> xAI then proposed 41 permanent turbines across the state line in Southaven, Mississippi, where the public hearing drew unanimous opposition, and the state approved the permit.<sup>75,76</sup> The builder's priority was speed to compute. The residents' concern was air they breathe, in a county that already failed an air quality grade.

## Prince William County: a project defeated on procedure

The Prince William Digital Gateway in northern Virginia would have put 37 data centers on about 2,100 acres near Manassas National Battlefield Park, which makes it the largest data center campus in the world at full buildout.<sup>77</sup> A circuit court voided the rezonings in August 2025 because the county advertised the hearing without meeting state and county notice rules, and the Court of Appeals of Virginia affirmed the ruling on March 31, 2026.<sup>78</sup> One of the developers was reported to be dropping its appeal.<sup>79</sup> The case shows that a defect in public process can undo years of work and a very large investment even when the board voted to approve.

## Tucson: a water promise that did not persuade

Project Blue, a 290 acre campus linked to Amazon, was projected to create about 3,000 construction jobs and 180 permanent positions.<sup>80</sup> The developer said it would be net water positive, relying mainly on reclaimed water and funding conservation projects.<sup>81</sup> On August 6, 2025 the Tucson City Council voted 7 to 0 against bringing the project into the city and its water system. Amazon Web Services said it had no commitments in place and would keep considering other regions.<sup>82</sup> Within about two weeks the council adopted an ordinance regulating large water users.<sup>83</sup> The developer's promise was a commitment the community could not verify, and the council chose to write rules before taking one.

## Louisiana: a contract designed to answer the cost question

Meta agreed to pay for 10 gas fired power plants for its Hyperion campus in rural Richland Parish. The plants would total 7.5 gigawatts, which Fortune says is more than a 30 percent increase to the state's grid capacity.<sup>84</sup> Louisiana regulators approved seven of the plants on December 16, 2026, in a plan costing about \$15 billion.<sup>85</sup> Meta and Entergy say Meta carries the cost. Critics disagree on the risk. The Institute for Energy Economics and Financial Analysis warns that ratepayers could face stranded costs if the projected demand does not appear, and of added transmission and pipeline costs.<sup>86</sup> Earthjustice, representing community and scientific groups, asked regulators to investigate Meta's financing structure.<sup>87</sup> The case shows a builder offering a cost allocation in exchange for approval, and a dispute over whether the allocation holds over the long term.

## Microsoft: a pledge in response to backlash

In January 2026 Microsoft announced a Community First AI Infrastructure initiative with five commitments, including paying its way so that its data centers do not raise local electricity prices.<sup>88</sup> It also pledged to pay full property taxes without requesting local tax breaks, to replenish more water than it uses, and to train local workers.<sup>89</sup> GeekWire noted that the company had accepted tax abatements for data centers in Ohio and Iowa earlier.<sup>89</sup> The pledge is a company commitment and not an independently verified outcome. It is a signal that at least one large builder treats local cost and trust as business risks.

## Ireland: a regulator and grid operator set the limit

Data centers rose from 5 percent of Ireland's electricity in 2015 to 23 percent in 2025, a 360 percent increase.<sup>90</sup> Ireland's regulator imposed a de facto moratorium on new Dublin area connections in 2021, and consumption rose 10 percent in 2025 regardless.<sup>91</sup> In December 2025 the regulator replaced the moratorium with a policy requiring new data centers to install on site generation or batteries able to meet their full demand, and to source at least 80 percent of their energy from renewables.<sup>92,93</sup> The case shows that the limit can come from a grid operator and not from public protest, and that a hard pause did not stop the growth in consumption.

| **Case**           | **What the builder said**                                                         | **What residents or critics said**                                     | **Outcome**                                                                 | **Relevance to a customer**                                                  |
|--------------------|-----------------------------------------------------------------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------|
| **Memphis**        | Fast, low emission power on site.<sup>73</sup>                                    | Turbines ran without permits and worsened air quality.<sup>70,74</sup> | Permits granted for 15 turbines, then 41 in Mississippi.<sup>71,76</sup>    | Provider capacity depends on permits and on local trust.                     |
| **Prince William** | 37 data centers approved by the county board.<sup>77</sup>                        | The hearing notice did not meet the rules.<sup>78</sup>                | Rezonings voided, and an appeal reported dropped.<sup>78,79</sup>           | Planned regional capacity can disappear on a procedural ruling.              |
| **Tucson**         | Net water positive, with conservation funding.<sup>81</sup>                       | The project would draw heavily on scarce water.<sup>80</sup>           | Rejected 7 to 0, and a large water user ordinance followed.<sup>82,83</sup> | Providers may relocate, which changes region and jurisdiction.               |
| **Louisiana**      | Meta pays for the plants.<sup>84</sup>                                            | Ratepayers could carry stranded costs.<sup>86</sup>                    | Seven plants approved.<sup>85</sup>                                         | Power for a campus can be arranged by contract, with long term cost debates. |
| **Microsoft**      | A pledge to pay its way.<sup>88</sup>                                             | Earlier acceptance of tax abatements.<sup>89</sup>                     | Pledge in place, outcome unverified.                                        | Vendors may compete on community terms.                                      |
| **Ireland**        | Not applicable. The limit came from the grid operator and regulator.<sup>92</sup> | Concentrated demand put pressure on the national grid.<sup>90</sup>    | Moratorium, then a policy requiring on site power.<sup>92</sup>             | A regulator can cap capacity in a whole region.                              |

## Motive cannot be measured, but the allocation of costs can

Critics read the build as a concentration of wealth and power paid for partly by ratepayers and taxpayers. Defenders read it as a large and risky investment in a technology they expect to raise productivity and speed up science, made in competition with China. Both readings fit the public record, and no source I found can establish what any individual executive intends. Several of the builders have also acknowledged bubble risk, and Altman has cautioned that too much money is flowing into unproven AI ventures.<sup>94</sup>

What can be compared is who gains, who pays, and who decides. Equity holders capture the valuation gains. Ratepayers pay capacity charges, and in some states taxpayers fund the incentives. Decisions are made by local zoning boards, state incentive programs, and federal policy, and the industry is spending on elections at the same time.

| **Question**                | **Evidence that the burden falls on the public**                                                     | **Evidence that it does not**                                                                                     |
|-----------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Who gains**               | Tech billionaire fortunes rose \$845 billion in nine months of 2026.<sup>46</sup>                    | Builders and supporters cite investment, construction jobs, and tax revenue.<sup>80,52</sup>                      |
| **Who pays for power**      | The PJM market monitor attributes \$6.3 billion of capacity charges to data centers.<sup>11,12</sup> | Meta contracted to pay for its Louisiana plants, and Microsoft pledged to pay its way.<sup>84,88</sup>            |
| **Who pays for incentives** | Georgia, Virginia, and Texas each lose \$1 billion or more per year.<sup>62</sup>                    | Some states have repealed or restricted incentives, and Microsoft pledged not to seek tax breaks.<sup>64,89</sup> |
| **Who decides**             | Industry super PACs have spent tens of millions on elections.<sup>65</sup>                           | Courts, councils, and regulators have blocked or reshaped projects.<sup>78,82,92</sup>                            |

## What this means for security and governance

Public sentiment now affects availability. Local opposition, moratoria, and subsidy rollbacks change where capacity can be built and what it costs, and that reaches provider pricing and regional supply. Opposition is lawful political activity and is not a threat in itself. Its security relevance is indirect. High profile sites need physical security planning, since data center professionals name human threats as their largest concern.<sup>95</sup> Lack of transparency is the factor the Route Fifty report links most closely to durable opposition.<sup>60</sup>

An illustrative scenario shows how a local dispute becomes an enterprise risk. A company runs customer support on a hosted model, and the provider plans to expand capacity in one region. A local moratorium delays the expansion, the provider rations capacity, and prices for the company's tier rise. The company's fallback region sits in another jurisdiction with different data rules, so switching requires legal review. None of this involves an attack. It is an availability and compliance problem that began with a zoning vote, and it is the kind of event the dependency map and fallback tests are meant to cover.

The same gap between builders and the public exists inside enterprises. Pew's June 2026 survey found 52 percent of U.S. adults more concerned than excited about AI, and employees and customers are among them.<sup>54</sup> Programs that deploy AI should expect questions about jobs, energy, and fairness, and should answer them with data and not with the vision statements of vendors.

# Why security has to treat this as critical infrastructure

Bloomberg Law reported in April 2026 that the FBI has increased its outreach to data center operators about physical and digital threats, and that more than half of data center professionals surveyed by AFCOM named human threats, internal or external, as their biggest security risk.<sup>95</sup> CSIS reports that an individual implicated in an alleged June 2026 plot against a public event had also considered attacks on AI data centers.<sup>96</sup> The American Security Project notes that the data center industry lacks a critical infrastructure designation under the National Security Memorandum on the subject, and recommends designating AI data centers as the 17th sector.<sup>97</sup>

AI data centers also contain different assets from traditional ones. New America observes that they host models, weights, and training data, which adds threats to hardware, model integrity, and geopolitical security, and that they have mostly been treated as ordinary data centers.<sup>98</sup> NIST published an initial public draft of SP 800-239, AI Data Center Security Analysis, in July 2026.<sup>99</sup>

| **Risk**                             | **Example**                                                               | **Who is exposed**                               | **What to ask for**                                                                                                |
|--------------------------------------|---------------------------------------------------------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| **Grid disturbance**                 | Northern Virginia load loss events, 2024 to 2026.<sup>13,16</sup>         | Any workload hosted in a dense regional cluster. | Region and failover design, and the provider's ride through behavior.                                              |
| **Physical attack or sabotage**      | Threat reporting on data centers and substations.<sup>95,96</sup>         | Providers and their customers.                   | Physical security attestations and recovery time commitments.                                                      |
| **Cyber attack on facility systems** | Building and power control systems connected to IT networks.<sup>98</sup> | Providers and colocation tenants.                | Segmentation of operational technology and independent assessment against NIST SP 800-239 when final.<sup>99</sup> |
| **Model weight and data theft**      | Weights and training data hosted together.<sup>98</sup>                   | Model owners and their customers.                | Encryption, access control, and logging for weights and customer data.                                             |
| **Hardware supply**                  | Concentrated fabrication and memory supply.<sup>4,25</sup>                | Anyone buying or leasing GPUs.                   | Lead time commitments and alternatives for critical capacity.                                                      |
| **Policy change**                    | Export controls on a hosted model, June 2026.<sup>40,41</sup>             | Customers of any provider.                       | Notice terms, fallback models, and contract language on access changes.                                            |
| **Jurisdiction**                     | CLOUD Act exposure of data stored abroad.<sup>38</sup>                    | Organizations using sovereign cloud claims.      | Contract terms that separate residency from legal control.                                                         |

# What a security team should do

- Map the dependency. List each hosted model and agent service in use, the provider, the hosting regions, and the business process that relies on it. Record the concentration in the risk register as a third party risk.

- Ask providers about regional failover, capacity commitments, and behavior during grid or regional events. Ask how they would notify customers of a government access restriction and what remedies apply.

- Write contract terms that separate data residency from legal jurisdiction, and that cover notice, termination, and credits when access is restricted by law.

- Keep a tested fallback for processes that cannot stop. This can be a second provider or a smaller model that runs under the organization's control. The test should include loss of the primary model for a defined period.

- If the organization operates or leases GPU capacity, review the power contract, the ride through settings on power protection equipment, physical access, and the separation of operational technology from IT. Protect model weights as high value assets, and use NIST SP 800-239 as a reference as it is finalized.<sup>99</sup>

- Include public and political response in capacity and vendor risk. Track local moratoria and incentive changes in the regions where providers or the organization plan to build, and ask providers how community opposition affects delivery schedules.

- Plan hardware purchases around lead times and licensing. Chips and the services built on them can be restricted after the order is placed.

- Request energy and water data per workload from providers for sustainability reporting. Treat provider supplied figures as vendor data and record the method.

- Add provider outage and regional loss scenarios to incident response and business continuity exercises, with the same weight given to a loss of a cloud region.

# Limits of this analysis

Projections from the IEA, Lawrence Berkeley National Laboratory, and others are scenarios and not forecasts of what will happen, and they differ in scope and method. The IEA figures are global, the Berkeley figures cover the United States, and the shares are not comparable without adjustment. The water and health figures are modeled estimates.

The six cases are single examples and do not represent every project. Statements by residents and advocacy groups about permits and pollution are their claims, and the companies dispute some of them. Company pledges are commitments and not audited results.

The polls differ in wording and date. Several sources are advocacy or research groups with stated positions, including Good Jobs First and Yale's climate communication program, and Data Center Watch is a project of a private intelligence firm. Billionaire wealth figures are estimates of stock valuations. Executive statements reflect what each speaker says about their aims, and I have not tried to judge motive. Super PAC totals change monthly.

Capital spending totals changed through 2026, and company guidance differed between sources, so the figures here describe direction and order of magnitude. PJM and NERC give different sizes for the February 2025 Virginia event. China chip production figures come from analysts and trade press and are estimates. I did not use secondary reports of statements by TSMC executives about future shortages. Several sources are news reports of primary documents, and the primary documents are linked where I found them.

# Related posts

This post belongs to a series on AI risk. The posts can be read in any order, and the sequence below follows the argument from the field guide to disclosure and accountability.

- **What AI Companies Want, What People Fear, and Where Security Has to Lead: A Field Guide to Every Type of AI.** The field guide. Sets out the types of AI, what companies want, what the public fears, and why security has to be involved at design time.

- **MCP in the Enterprise: What It Is, Why the Risk Is High Now, and How to Control It.** The connection layer. Explains MCP, why its risk is high now, and how identity and a central registry keep it from becoming shadow IT.

- **When AI Agents Go Off Script: What the 2026 Incidents Show and How Security Sets the Boundary.** The incidents. Reviews the 2026 agent incidents and the controls that set a boundary.

- **Who Tells the Customer: Disclosure, Regulation, and Incentives When AI Agents Go Off Script.** The accountability gap. Covers who tells the customer, regulation, and the incentives that shape what developers report.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>International Energy Agency, Energy and AI, Executive summary</u>](https://www.iea.org/reports/energy-and-ai/executive-summary)

2\. [<u>International Energy Agency, AI is set to drive surging electricity demand from data centres while offering the potential to transform how the energy sector works</u>](https://www.iea.org/news/ai-is-set-to-drive-surging-electricity-demand-from-data-centres-while-offering-the-potential-to-transform-how-the-energy-sector-works)

3\. [<u>Harvard Salata Institute, Study maps water footprint of AI data centers, July 13, 2026</u>](https://salatainstitute.harvard.edu/study-maps-water-footprint-of-ai-data-centers/)

4\. [<u>Stanford HAI, AI Index 2026, Research and development chapter (PDF), April 2026</u>](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf)

5\. [<u>MIT Technology Review, Want to understand the current state of AI? Check out these charts, April 13, 2026</u>](https://www.technologyreview.com/2026/04/13/1135675/want-to-understand-the-current-state-of-ai-check-out-these-charts/)

6\. [<u>Modo Energy, Local opposition pauses or cancels more data centers than power constraints, 2026</u>](https://modoenergy.com/research/us-data-center-cancellations-local-opposition-2026)

7\. [<u>International Energy Agency, Data centre electricity use surged in 2025, even with tightening bottlenecks driving a scramble for solutions</u>](https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions)

8\. [<u>Lawrence Berkeley National Laboratory, 2024 United States Data Center Energy Usage Report, December 2024</u>](https://eta-publications.lbl.gov/publications/2024-lbnl-data-center-energy-usage-report)

9\. [<u>U.S. Department of Energy, DOE releases new report evaluating increase in electricity demand from data centers, December 2024</u>](https://www.energy.gov/articles/doe-releases-new-report-evaluating-increase-electricity-demand-data-centers)

10\. [<u>Lawrence Berkeley National Laboratory, data center energy projection update, June 2026 (ETA Publications record)</u>](https://eta-publications.lbl.gov/bibcite/reference/36976)

11\. [<u>Fortune, The AI boom's hidden electricity bill, and why you're paying it, July 24, 2026</u>](https://www.fortune.com/2026/07/24/why-youre-paying-for-data-center-electricity-power/)

12\. [<u>Industrial Info Resources, Report: Data centers create about US\$6.3 billion in electric costs for PJM customers, July 17, 2026</u>](https://www.industrialinfo.com/news/article/report-data-centers-create-about-us63-billion-in-electric-costs-for-pjm-customers--360334)

13\. [<u>North American Electric Reliability Corporation, Incident Review: Considering Simultaneous Voltage Sensitive Load Reductions, January 2025</u>](https://nerc.com/pa/rrm/ea/Documents/Incident_Review_Large_Load_Loss.pdf)

14\. [<u>North American Electric Reliability Corporation, presentation to FERC, NERC Seeks to Address Reliability Impacts from Large Load Integration, April 2025 (PDF)</u>](https://www.ferc.gov/sites/default/files/2025-04/Presentation%20NERC%20Seeks%20to%20Address%20Reliability%20Impacts%20from%C2%A0Large%20Load%20Integration_1.pdf)

15\. [<u>Utility Dive, report on PJM and NERC data center and crypto reliability standards, 2026</u>](https://utilitydive.com/news/pjm-nerc-data-center-crypto-reliability-standards/827653)

16\. [<u>PJM Inside Lines, PJM, Dominion review large load transfer event</u>](https://insidelines.pjm.com/pjm-dominion-review-large-load-transfer-event/)

17\. [<u>E&E News, AI power demand creates high likelihood, high impact grid risks</u>](https://eenews.net/articles/ai-power-demand-creates-high-likelihood-high-impact-grid-risks)

18\. [<u>Renewable Energy World, NERC issues Level 3 Alert to address immediate risks data center loads pose to the grid</u>](https://www.renewableenergyworld.com/?p=80798138212)

19\. [<u>POWER Magazine, article on the 2024 Virginia load loss incident and NERC's May 2026 reliability guideline</u>](https://www.powermag.com/?p=273747)

20\. [<u>IEEE Spectrum, AI water usage article citing Bloomberg reporting on where data centers are built</u>](https://spectrum.ieee.org/ai-water-usage-2673937827)

21\. [<u>Small Bottle, Big Pipe, arXiv:2603.02705 (UC Riverside and Caltech researchers), 2026</u>](https://arxiv.org/html/2603.02705)

22\. [<u>Caltech, Air pollution and the public health costs of AI</u>](https://eas.caltech.edu/news/air-pollution-and-the-public-health-costs-of-ai)

23\. [<u>The Unpaid Toll: Quantifying the Public Health Impact of AI, arXiv:2412.06288, December 2024</u>](https://arxiv.org/abs/2412.06288)

24\. [<u>Taipei Times, TSMC foundry market share report citing TrendForce, December 14, 2026</u>](https://www.taipeitimes.com/News/biz/archives/2026/12/14/2003869401)

25\. [<u>Epoch AI, Huawei's roadmap to 2031</u>](https://epoch.ai/publications/huaweis-roadmap-to-2031)

26\. [<u>Bloomberg, How much is Big Tech spending on AI computing? A staggering \$650 billion in 2026, February 6, 2026 (subscription may be required)</u>](https://www.bloomberg.com/news/articles/2026-02-06/how-much-is-big-tech-spending-on-ai-computing-a-staggering-650-billion-in-2026)

27\. [<u>Yahoo Finance, Magnificent 7 earnings rush reveals AI spending surge, with hyperscaler capex set to reach \$725 billion in 2026</u>](https://finance.yahoo.com/markets/article/magnificent-7-earnings-rush-reveals-ai-spending-surge-with-hyperscaler-capex-set-to-reach-725-billion-in-2026-224901707.html)

28\. [<u>The Motley Fool, AI companies spending on data centers</u>](https://www.fool.com/research/ai-companies-spending-on-data-centers/)

29\. [<u>Mobile World Live, AI spending spree closes in on \$1 trillion</u>](https://www.mobileworldlive.com/ai-cloud/ai-spending-spree-closes-in-on-1-trillion/)

30\. [<u>U.S. Department of Commerce, Bureau of Industry and Security, Department of Commerce revises license review policy for semiconductors exported to China, January 2026</u>](https://bis.gov/press-release/department-commerce-revises-license-review-policy-semiconductors-exported-china)

31\. [<u>Federal Register, Vol. 91, No. 10, January 15, 2026, document 2026-00789</u>](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm)

32\. [<u>Al Jazeera, US says ban on AI chip shipments applies to Chinese firms outside China, June 1, 2026</u>](https://www.aljazeera.com/economy/2026/6/1/us-says-ban-on-ai-chip-shipments-applies-to-chinese-firms-outside-china)

33\. [<u>Tom's Hardware, Huawei expects \$12 billion in AI chip revenue this year as Nvidia's China market share hits zero</u>](https://www.tomshardware.com/tech-industry/huawei-expects-12-billion-in-ai-chip-revenue-this-year-as-nvidias-china-market-share-hits-zero)

34\. [<u>Stanford HAI, The 2026 AI Index Report, April 13, 2026</u>](https://hai.stanford.edu/ai-index/2026-ai-index-report)

35\. [<u>Gulf News, The Gulf's growing place in the AI building boom</u>](https://gulfnews.com/gn-focus/company-news/the-gulfs-growing-place-in-the-ai-building-boom-1.500776666)

36\. [<u>Abu Dhabi Media Office, Infrastructure, sovereign investment and research capabilities advancing Abu Dhabi's position as an emerging global AI hub, December 17, 2026</u>](https://www.mediaoffice.abudhabi/en/abu-dhabi-emerging-global-ai-hub/infrastructure-sovereign-investment-and-research-capabilities-advancing-abu-dhabis-position-as-an-emerging-global-ai-hub/)

37\. [<u>Deloitte, Technology, Media and Telecommunications Predictions 2026, Tech sovereignty</u>](https://www.deloitte.com/global/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/tech-sovereignty.html)

38\. [<u>International Institute for Strategic Studies, Gulf AI infrastructure and the limits of technological sovereignty, Strategic Comments, June 2026 (PDF)</u>](https://www.iiss.org/globalassets/media-library---content--migration/files/publications/strategic-comments-delta/2026/06/iiss_gulf-ai-infrastructure-and-the-limits-of-technological-sovereignty_08062026.pdf)

39\. [<u>SiliconANGLE, What is sovereign AI, and why it will decide the winners and losers of the AI race, July 11, 2026</u>](https://siliconangle.com/2026/07/11/sovereign-ai-will-decide-winners-losers-ai-race/)

40\. [<u>CIO, US reverses export restrictions on Anthropic's Fable 5 and Mythos 5 AI models, July 2026</u>](https://www.cio.com/article/4191550/us-reverses-export-restrictions-on-anthropics-fable-5-mythos-5-ai-models.html)

41\. [<u>TechCrunch, Trump drops restrictions on Anthropic's Mythos and Fable models, June 30, 2026</u>](https://techcrunch.com/2026/06/30/trump-drops-restrictions-on-anthropics-mythos-and-fable-models/)

42\. [<u>TechRadar, Sam Altman's vision for AI is huge, but there's just one thing standing in his way (on his Abundant Intelligence post)</u>](https://www.techradar.com/ai-platforms-assistants/openai/sam-altmans-vision-for-ai-is-huge-but-theres-just-one-thing-standing-in-his-way)

43\. [<u>Washington Examiner, Zuckerberg frames AI superintelligence as the great democratizer, July 28, 2026</u>](https://www.washingtonexaminer.com/?p=4666242)

44\. [<u>Business Insider (via AOL), I spent a year interviewing and listening to over 50 tech leaders talk about AI. Here are the 4 biggest lessons</u>](https://www.aol.com/news/spent-interviewing-listening-over-50-072732101.html)

45\. [<u>Washington Examiner, Majority of Americans oppose AI data centers being built in their areas, May 14, 2026</u>](https://www.washingtonexaminer.com/?p=4568983)

46\. [<u>Bloomberg Law, AI boom drives tech billionaires to their best year ever, October 5, 2026</u>](https://news.bgov.com/artificial-intelligence/ai-boom-drives-tech-billionaires-to-their-best-year-ever)

47\. [<u>Bloomberg Tax, AI boom drives tech billionaires to their best year ever</u>](https://news.bloombergtax.com/ip-law/ai-boom-drives-tech-billionaires-to-their-best-year-ever)

48\. [<u>The Washington Times, Gallup poll: 7 in 10 Americans don't want AI data centers near them, May 13, 2026</u>](https://m.washingtontimes.com/news/2026/may/13/gallup-poll-7-10-americans-dont-want-ai-data-centers-near/)

49\. [<u>Yale Program on Climate Change Communication, Climate Change in the American Mind: Politics and Policy, Spring 2026, special section on data centers</u>](https://climatecommunication.yale.edu/publications/climate-change-in-the-american-mind-politics-policy-spring-2026/toc/10/)

50\. [<u>Fortune, Data center opposition across Global Warming's Six Americas (Spring 2026 Climate Change in the American Mind survey), October 15, 2026</u>](https://fortune.com/2026/10/15/data-center-opposition-six-americas-climate-poll/)

51\. [<u>Economist and YouGov Poll, Many Americans think data centers are bad for the US; more oppose them locally</u>](https://yougov.com/en-us/search.cardLinkType.SurveyChapterArticlePage/55438-many-americans-think-data-centers-are-bad-for-the-us-more-oppose-them-locally)

52\. [<u>TechRadar, 69% of Americans oppose local AI data centers in 2026 poll, and President Trump criticizes communities that block them (includes Heatmap Pro and Embold Research poll, August 2026)</u>](https://techradar.com/pro/69-of-americans-oppose-local-ai-data-centers-in-2026-poll-trump-blasts-blocking-communities-on-truth-social-for-choosing-poverty-over-server-farms-throwing-off-tremendous-amounts-of-money)

53\. [<u>Axios, Exclusive: Electricity rates aren't top concern about data centers, poll shows (Harvard and MIT poll), April 3, 2026</u>](https://www.axios.com/2026/04/03/data-centers-concerns-ai-electricity-harvard-mit)

54\. [<u>Pew Research Center, Young adults in the U.S. are increasingly wary of AI, August 18, 2026 (survey of U.S. adults, June 22 to 28, 2026)</u>](https://www.pewresearch.org/short-reads/2026/08/18/young-adults-in-the-us-are-increasingly-wary-of-ai/)

55\. [<u>E&E News, What do people know about data centers? We explain in 5 charts (POLITICO Poll), February 13, 2026</u>](https://www.eenews.net/articles/what-do-people-know-about-data-centers-we-explain-in-5-charts)

56\. [<u>The Next Web, Grassroots opposition blocked \$130 billion in US data center projects in the first three months of 2026 (Data Center Watch)</u>](https://thenextweb.com/news/data-center-opposition-75-projects-blocked-q1-2026)

57\. [<u>Network World, Communities are blocking data centers before they're even proposed (Data Center Watch Q2 2026 report)</u>](https://www.networkworld.com/article/4224586/communities-are-blocking-data-centers-before-theyre-even-proposed.html)

58\. [<u>Tom's Hardware, More than 75 data center build outs worth \$130 billion have been blocked in the first months of 2026</u>](https://www.tomshardware.com/tech-industry/artificial-intelligence/more-than-75-data-center-build-outs-worth-usd130-billion-have-been-successfully-blocked-in-the-first-four-months-of-2026-bipartisan-opposition-mounts-nationwide-over-fears-of-soaring-power-and-water-costs)

59\. [<u>Gizmodo, Nearly \$200 billion worth of data center projects have been blocked or delayed this year</u>](https://gizmodo.com/nearly-200-billion-worth-of-data-center-projects-have-been-blocked-or-delayed-this-year-2000815054)

60\. [<u>Route Fifty, Community opposition helped block \$170B in data center projects, report finds, July 2026</u>](https://www.route-fifty.com/artificial-intelligence/2026/07/community-opposition-helped-block-170b-data-center-projects-report-finds/415143/)

61\. [<u>The Register, US taxpayers being kept in the dark over datacenter subsidies (Good Jobs First report), November 11, 2025</u>](https://www.theregister.com/2025/11/11/us_taxpayers_dc_subsidies/)

62\. [<u>States Newsroom, Many states don't report losses from data center tax breaks, study says, April 15, 2026</u>](https://www.newsfromthestates.com/node/402176)

63\. [<u>National Conference of State Legislatures, States rethink data center tax breaks as costs, energy demands rise, November 23, 2026</u>](https://www.ncsl.org/news/details/states-rethink-data-center-tax-breaks-as-costs-energy-demands-rise)

64\. [<u>Center on Budget and Policy Priorities, States began scaling back expensive subsidies for data centers in this year's legislative sessions</u>](https://www.cbpp.org/blog/states-began-scaling-back-expensive-subsidies-for-data-centers-in-this-years-legislative)

65\. [<u>NPR, AI and tech are trying to influence the midterm elections, June 22, 2026</u>](https://www.npr.org/2026/06/22/nx-s1-5856359/ai-anthropic-congress-spending-openai-midterms-election)

66\. [<u>The Hill (via AOL), Battle over AI regulation hits the airwaves ahead of midterms</u>](https://www.aol.com/articles/battle-over-ai-regulation-hits-110000152.html)

67\. [<u>Axios, The AI influence network's power players, February 27, 2026</u>](https://www.axios.com/2026/02/27/ai-influence-power-players)

68\. [<u>NBC News, Ads funded by AI industry are flooding the 2026 election. They're about everything except AI</u>](https://www.nbcnews.com/politics/2026-election/ads-ai-industry-are-flooding-2026-election-artificial-intelligence-rcna260782)

69\. [<u>Office of Rep. Ted Lieu, What AI companies want for the millions they're spending on elections, July 9, 2026 (news clipping)</u>](https://lieu.house.gov/media-center/in-the-news/what-ai-companies-want-millions-theyre-spending-elections)

70\. [<u>Route Fifty (via Inside Climate News), In South Memphis, Elon Musk's Colossus operated gas turbines without appropriate permits, residents and activists claim, July 2025</u>](https://www.route-fifty.com/artificial-intelligence/2025/07/south-memphis-elon-musks-colossus-operated-gas-turbines-without-appropriate-permits-residents-and-activists-claim/406789/)

71\. [<u>TechCrunch, xAI gets permits for 15 natural gas generators at Memphis data center, July 3, 2025</u>](https://techcrunch.com/2025/07/03/xai-gets-permits-for-15-natural-gas-generators-at-memphis-data-center)

72\. [<u>Inside Climate News, In South Memphis, Elon Musk's Colossus operated gas turbines without appropriate permits, residents and activists claim, July 17, 2025</u>](https://insideclimatenews.org/news/17072025/elon-musk-xai-data-center-gas-turbines-memphis/)

73\. [<u>Commercial Appeal (via Yahoo News), xAI receives permit for 15 power turbines, Chamber says (includes xAI statement)</u>](https://www.yahoo.com/news/xai-receives-permit-15-power-214810119.html)

74\. [<u>CNN (via AOL), Elon Musk brought the world's biggest supercomputer to Memphis. Residents say they're choking on its pollution</u>](https://www.aol.com/news/elon-musk-brought-world-biggest-123050956.html)

75\. [<u>Mississippi Free Press, hearing on xAI affiliate permit for over 40 gas turbines at Southaven, 2026</u>](https://www.mississippifreepress.org/?p=356444)

76\. [<u>Data Center Dynamics, Musk's xAI gets go ahead for 41 natural gas turbines in Mississippi to power Colossus data centers</u>](https://www.datacenterdynamics.com/news/musks-xai-gets-go-ahead-for-41-natural-gas-turbines-in-mississippi-to-power-colossus-data-centers/)

77\. [<u>WTOP, Judge voids Digital Gateway rezoning in Prince William County, August 2025</u>](https://wtop.com/prince-william-county/2025/08/judge-voids-digital-gateway-rezoning-in-prince-william-county/)

78\. [<u>Virginia Lawyers Weekly, Virginia Appeals Court upholds block on Prince William Digital Gateway project, April 1, 2026</u>](https://valawyersweekly.com/2026/04/01/virginia-court-upholds-block-prince-william-digital-gateway/)

79\. [<u>WTOP, Developers drop appeal of zoning decision on Digital Gateway project, April 2026</u>](https://wtop.com/prince-william-county/2026/04/developers-drop-appeal-of-zoning-decision-on-digital-gateway-project/)

80\. [<u>Fox Business, Arizona city defeats massive data center project over water, energy concerns, August 2025</u>](https://www.foxbusiness.com/economy/arizona-city-defeats-massive-data-center-project-over-water-energy-concerns)

81\. [<u>AZFamily, Tucson rejects Amazon linked data center amid water, energy concerns, August 8, 2025</u>](https://www.azfamily.com/2025/08/09/tucson-rejects-amazon-linked-data-center-amid-water-energy-concerns/)

82\. [<u>Arizona Luminaria, Tucson City Council votes against bringing Project Blue into city limits, August 2025</u>](https://azluminaria.org/?p=38715)

83\. [<u>KJZZ, After ousting Project Blue, Tucson adopts new city regulations for large water users, August 21, 2025</u>](https://www.kjzz.org/fronteras-desk/2025-08-21/after-ousting-project-blue-tucson-adopts-new-city-regulations-for-large-water-users)

84\. [<u>Fortune, Meta orders 10 gas fired power plants for its Hyperion AI campus in rural Louisiana, more than triple the initial plan, March 27, 2026</u>](https://fortune.com/2026/03/27/meta-hyperion-10-gas-power-plants-louisiana-entergy/)

85\. [<u>Bloomberg Law, Meta wins Louisiana approval to power its biggest data center, December 16, 2026</u>](https://news.bgov.com/artificial-intelligence/meta-wins-louisiana-approval-to-power-its-biggest-data-center)

86\. [<u>Institute for Energy Economics and Financial Analysis, Entergy's data center driven natural gas buildout, November 2026 (PDF)</u>](https://ieefa.org/sites/default/files/2026-11/Entergy%27s%20Natural%20Gas%20Buildout_November%202026.pdf)

87\. [<u>Earthjustice, Louisiana regulators asked to investigate Meta financing deal that could leave households paying for tech giant's electricity, 2026</u>](https://earthjustice.org/press/2026/louisiana-regulators-asked-to-investigate-shady-meta-financing-deal-that-could-leave-households-paying-for-tech-giants-electricity)

88\. [<u>Microsoft On the Issues, Building Community-First AI Infrastructure, January 13, 2026</u>](https://blogs.microsoft.com/on-the-issues/2026/01/13/community-first-ai-infrastructure/)

89\. [<u>GeekWire, Microsoft responds to AI data center revolt, vowing to cover full power costs and reject local tax breaks, January 2026</u>](https://geekwire.com/2026/microsoft-responds-to-ai-data-center-revolt-vowing-to-cover-full-power-costs-and-reject-local-tax-breaks)

90\. [<u>Computing, Ireland's datacentres now consume nearly a quarter of nation's electricity, 2026</u>](https://www.computing.co.uk/news/2026/datacentre/ireland-datacentres-quarter-electricity-consumption)

91\. [<u>The Register, Irish datacenters now guzzle 23% of the country's electricity, July 11, 2026</u>](https://theregister.com/on-prem/2026/07/11/irish-datacenters-now-guzzle-23-of-the-countrys-electricity/5270013)

92\. [<u>Bloomberg, Ireland ends moratorium on new power links to data centers, December 12, 2025 (subscription may be required)</u>](https://www.bloomberg.com/news/articles/2025-12-12/ireland-set-to-end-moratorium-on-new-power-links-to-data-centers)

93\. [<u>Irish Examiner, Data centres must get at least 80% of their energy from renewables, regulator says</u>](https://www.irishexaminer.com/news/arid-41759132.html)

94\. [<u>Fortune, Jensen Huang is not afraid of an AI bubble, with Sam Altman and Mark Zuckerberg, September 29, 2025</u>](https://fortune.com/2025/09/29/jensen-huang-not-afraid-of-ai-bubble-sam-altman-mark-zuckerberg/)

95\. [<u>Bloomberg Law, Data centers confront rising cyber and physical security threats, April 30, 2026</u>](https://news.bgov.com/legal-ops-and-tech/data-centers-confront-rising-cyber-and-physical-security-threats)

96\. [<u>Center for Strategic and International Studies, Data is physical; its security must be, too</u>](https://www.csis.org/analysis/data-physical-its-security-must-be-too)

97\. [<u>American Security Project, Securing U.S. AI Infrastructure, June 2026 (PDF)</u>](https://www.americansecurityproject.org/wp-content/uploads/2026/06/Securing-U.S.-AI-Infrastructure.pdf)

98\. [<u>New America, Securing the Backbone of Artificial Intelligence: Protecting Data Centers</u>](https://www.newamerica.org/future-security/reports/securing-the-backbone-of-ai/)

99\. [<u>NIST, SP 800-239 initial public draft, AI Data Center Security Analysis: A High Performance Computing Driven Approach, July 2026 (PDF)</u>](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-239.ipd.pdf)
{% endraw %}
