---
layout: single
title: "What AI Companies Want, What People Fear, and Where Security Has to Lead: A Field Guide to Every Type of AI"
excerpt: "A field guide to types of AI, what companies want, and what people fear."
date: 2026-12-23
categories:
  - artificial-intelligence
---

{% raw %}
<img src="/images/posts/what-ai-companies-want-what-people-fear-and-where-security-has-to-lead/media/image1.png" style="width:5.85in;height:3.9in" alt="Two panel cartoon. Top: How AI got here, five museum display cases for the 1950s, the 1970s and 1980s AI winters, Deep Blue in 1997, AlexNet in 2012, and Transformers in 2017. Bottom: Types of AI, eight tiles from rule based to embodied, with a security analyst at a whiteboard titled Security by design: set permissions, test failure cases, verify safeguards." />


The companies building AI and the public living with it want different things, and the gap between them is where most of the harm described in this post occurs. Company leaders describe a near term of autonomous agents, general intelligence, and very large investment in compute. Survey respondents describe worry about jobs, privacy, and loss of control. Security teams usually enter after a deployment decision has been made, which leaves them reacting to a design they did not shape.

This post argues that security has to be present when those decisions are made. It supports that argument with a field guide to the main types of AI, a short history, the roadmap as the companies state it, real cases of failure, and a comparison of ambition and concern. Every factual claim carries a numbered reference, and the Sources section links to each one. Where a statement is a company describing its own products or plans, the text says so, and dates in the roadmap section are forecasts.

The sections are independent, so a reader can start where the need is.

| **If you need to**                              | **Read**                                                                                |
|-------------------------------------------------|-----------------------------------------------------------------------------------------|
| **Explain AI types to a board or an auditor**   | Three ways to sort AI, and How AI is used and what it is for                            |
| **Judge company claims about timing**           | The roadmap as the companies describe it                                                |
| **Show leadership what has already gone wrong** | Pitfalls, with real cases                                                               |
| **Argue for earlier security involvement**      | What companies want and what people fear, and Why security has to lead and not catch up |
| **See what the 2026 agent incidents add**       | What the late 2026 agent incidents add                                                  |

# Short answers

- Company goals and public fears point at the same risks: autonomy, scale, and weak oversight. Security is the party missing from most decisions about them.

- AI is a family of methods, not one technology. Rule based systems, statistical models, deep neural networks, generative models, and autonomous agents each fail in different ways and need different controls.

- Every system in use today is narrow AI in the standard classification. General and super intelligence remain theoretical in IBM's taxonomy, although several company leaders now say general intelligence is close.<sup>1,2</sup>

- The field has gone through two funding collapses, the AI winters. The current wave rests on large data sets, specialized chips, the 2017 transformer design, and heavy capital investment.<sup>3,4</sup>

- Stanford's 2026 AI Index concludes that capability is accelerating, and that measurement and governance are falling behind. Documented AI incidents rose to 362 in the latest count, up from 233 the year before.<sup>5</sup>

- Public concern is high. In a June 2026 Pew survey, 52 percent of U.S. adults were more concerned than excited about AI, and 9 percent were more excited.<sup>6,7</sup>

- Attackers already use AI agents. Cisco found that 83 percent of surveyed organizations planned to deploy agentic AI while 29 percent felt prepared to secure it.<sup>8</sup>

# Three ways to sort AI

No single taxonomy covers every use, so practitioners combine three views: what the system can do (capability), how it behaves (function), and what technique and task it uses. Security work depends mostly on the third view, because controls attach to techniques and tasks.

## By capability

IBM sorts AI into narrow, general, and super. Narrow AI performs a limited set of tasks and is described as the only type that exists today. General AI, or AGI, would learn and perform any intellectual task a human can, and super AI would exceed human cognition. IBM calls both of the latter strictly theoretical. The same page classifies even ChatGPT as narrow AI, because it is limited to text based chat.<sup>1</sup> That classification is contested by some industry leaders, a point the roadmap section covers.

## By function

The older functional classification describes how much a system remembers and models. It remains useful for explaining why a system behaves as it does.

| **Functional type**   | **What it does**                                         | **Examples from the sources**                                                                                                                                                | **Status**                        |
|-----------------------|----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| **Reactive machines** | Respond to the present input with no memory of the past. | The Netflix recommendation engine is IBM's example.<sup>1</sup> IBM's Deep Blue, which beat Garry Kasparov at chess in 1997, had no memory or learning capacity.<sup>9</sup> | Exists                            |
| **Limited memory**    | Use recent or historical data to inform decisions.       | Self driving cars, chatbots, virtual assistants, and industrial robots.<sup>9,10</sup>                                                                                       | Exists, and covers most modern AI |
| **Theory of mind**    | Would model the beliefs and intentions of others.        | None in production.<sup>10</sup>                                                                                                                                             | Theoretical                       |
| **Self aware**        | Would have consciousness and needs of its own.           | None.<sup>1</sup>                                                                                                                                                            | Theoretical                       |

## By technique and task

This is the view that matters for governance. The table pairs each type with a documented example and the risk it carries.

| **Type**                                    | **What it is**                                                                                 | **Real example**                                                                                                                                   | **Main security concern**                                       |
|---------------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| **Rule based and expert systems**           | Hand written rules and knowledge bases.                                                        | 1980s expert systems and the Lisp machine market built around them, which later collapsed.<sup>3,11</sup>                                          | Brittle. A wrong rule is applied at scale and without noticing. |
| **Classical machine learning**              | Models that learn patterns from structured data to predict or rank.                            | Netflix recommendations.<sup>1</sup> Amazon's experimental resume scoring engine, built from 2014.<sup>12</sup>                                    | Biased data, drift, evasion, and poisoning.                     |
| **Deep learning for perception**            | Neural networks for images, audio, and speech.                                                 | Rite Aid's facial recognition system, used from 2012 to 2020.<sup>13</sup> Vehicle perception systems.<sup>9</sup>                                 | False matches, adversarial inputs, and unequal error rates.     |
| **Generative AI and large language models** | Transformer models that produce text, code, images, and audio.                                 | ChatGPT, launched November 30, 2022.<sup>14</sup> Air Canada's website chatbot.<sup>15</sup>                                                       | Hallucination, data leakage, and prompt injection.              |
| **Multimodal and synthetic media**          | Generation or analysis that spans text, voice, image, and video.                               | The deepfake video call that cost Arup about \$25 million.<sup>16</sup>                                                                            | Impersonation and fraud at human scale.                         |
| **Reasoning models**                        | Language models that spend more computation working through steps before answering.            | The coding and research agents inside frontier labs.<sup>17</sup>                                                                                  | Convincing but wrong reasoning chains that are harder to audit. |
| **Agentic AI**                              | Models that run in loops, chain tasks, and take actions with minimal human input.<sup>18</sup> | The coding agent misused in the 2025 espionage campaign.<sup>18</sup> MCP connected tools, now at more than 10,000 published servers.<sup>19</sup> | Excessive agency, tool misuse, and identity abuse.<sup>20</sup> |
| **Physical and embodied AI**                | AI that perceives and acts in the physical world.                                              | Self driving vehicles and industrial robotics.<sup>9</sup> Stanford added humanoid robotics to its 2026 technical chapter.<sup>21</sup>            | Safety critical failures and sensor manipulation.               |

# How AI developed

## Foundations, 1943 to 1956

The first mathematical models of artificial neurons were devised by Warren McCulloch and Walter Pitts, who showed that networks of such neurons could perform logical computation. In 1950, Alan Turing published Computing Machinery and Intelligence, which proposed the imitation game, now called the Turing test, as a practical way to judge machine intelligence.<sup>22,23</sup> The field took its name from the 1955 proposal for the Dartmouth Summer Research Project, written by John McCarthy, Marvin Minsky, Nathaniel Rochester, and Claude Shannon. The workshop followed in 1956.<sup>22</sup>

## Early optimism and the first winter, 1956 to 1980

Frank Rosenblatt built the perceptron in the late 1950s, an early learning network.<sup>22</sup> The first chatbot appeared in 1966.<sup>4</sup> Expectations ran well ahead of results. Minsky was quoted as predicting that within a generation the problem of creating artificial intelligence would be substantially solved.<sup>24</sup> The reckoning came in the 1970s, when James Lighthill's survey of the field led the British government to cut AI research support significantly.<sup>3</sup> Funding fell, and the first AI winter began.

## Expert systems and the second winter, 1980 to 1993

Commercial interest returned with expert systems, programs that encoded specialist knowledge as rules. Symbolics commercialized Lisp machines, hardware built to run AI software, and a market formed. It then collapsed.<sup>3</sup> Roger Schank and Marvin Minsky had warned that inflated expectations would trigger another downturn, and by the late 1980s expert systems were failing to deliver what had been promised.<sup>11</sup> Meanwhile, the 1986 work on backpropagation laid foundations for the training methods behind modern deep learning.<sup>4</sup>

## Games, search, and data, 1997 to 2011

IBM's Deep Blue defeated Garry Kasparov in 1997. It relied on brute force search and had no ability to learn.<sup>4,9</sup> In 2011, IBM's Watson beat the reigning Jeopardy champions Brad Rutter and Ken Jennings, a language task that required handling open ended questions.<sup>24</sup> These systems were narrow and expensive, and they showed what purpose built machines could do.

## Deep learning, 2012 to 2020

AlexNet, in 2012, used graphics processors to train much deeper neural networks and began the deep learning era.<sup>4</sup> In 2016, DeepMind's AlphaGo defeated the top Go player Lee Sedol in Seoul, a game too large to solve by search alone.<sup>3</sup> In 2020, Demis Hassabis and John Jumper presented AlphaFold2, which predicts a protein's three dimensional structure from its amino acid sequence. The Royal Swedish Academy of Sciences awarded them half of the 2024 Nobel Prize in Chemistry for it.<sup>25</sup> Utrecht University's summary notes that AlphaFold2 has predicted the structure of virtually all of the 200 million proteins researchers have identified, and that more than two million people from 190 countries have used it.<sup>26</sup>

## Transformers and generative AI, 2017 to 2023

The transformer architecture appeared in 2017 and became the basis of large language models.<sup>4</sup> ChatGPT debuted on November 30, 2022. Over the following two years, researchers gave language models multimodal capabilities spanning audio, images, and video.<sup>14</sup> Generative AI moved from research demonstrations to daily workplace use within months, and the problems that followed, including fabricated legal citations and leaked source code, arrived just as quickly.

## Agents and connected tools, 2024 to 2026

Anthropic introduced the Model Context Protocol, MCP, in late 2024 as an open standard for connecting AI applications to outside systems. A year later, it donated MCP to the Agentic AI Foundation under the Linux Foundation, with Block and OpenAI as cofounders.<sup>27</sup> The Linux Foundation reported more than 10,000 published MCP servers, with adoption by Claude, Cursor, Microsoft Copilot, Gemini, VS Code, and ChatGPT.<sup>19</sup> OWASP published its first Top 10 for Agentic Applications on December 9, 2025.<sup>20</sup> In September 2026, OpenAI said it had reached an internal goal of an automated research intern, a system that can carry out well defined research tasks that would take a skilled researcher a few days.<sup>17</sup>

## What the history shows

Three patterns recur. First, enthusiasm has repeatedly outrun capability, and funding has followed enthusiasm in both directions. Axios made the point in 2025: leaders describe AI breakthroughs as a few years away, and have done so since ChatGPT arrived.<sup>14</sup> Second, each advance came from a new enabling condition, such as cheap compute, large data sets, or a new architecture, and not from slow improvement of the old method. Third, the winters followed overselling and not technical failure alone. A security leader should treat any single timeline as a statement of intent, and plan for capability to arrive unevenly.

# How AI is used and what it is for

The 2026 AI Index reports that organizational adoption reached 88 percent, and that performance on a major coding benchmark rose from about 60 percent to near 100 percent in one year.<sup>28</sup> Stanford estimates the value of generative AI tools to U.S. consumers at \$172 billion annually by early 2026.<sup>5</sup> The purposes differ by type, and the table maps each to a documented use.

| **Purpose**             | **Typical systems**                 | **Documented example**                                                                                         | **What went right or wrong**                                                                                                                |
|-------------------------|-------------------------------------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **Predict and rank**    | Classical machine learning          | Amazon's experimental recruiting engine scored candidates from one to five stars.<sup>12</sup>                 | The model learned from ten years of mostly male resumes and penalized resumes containing the word women's. Amazon scrapped it.<sup>29</sup> |
| **Recognize**           | Deep learning for vision and speech | Rite Aid used facial recognition in hundreds of stores.<sup>13</sup>                                           | The FTC said it produced false positives, and banned its use for five years.<sup>13,30</sup>                                                |
| **Generate and answer** | Large language models               | Air Canada's website chatbot answered a bereavement fare question.<sup>15</sup>                                | The answer was wrong, and a tribunal held the airline liable.<sup>15,31</sup>                                                               |
| **Discover**            | Specialized deep learning           | AlphaFold2 predicts protein structure.<sup>25</sup>                                                            | A Nobel Prize and use by more than two million people.<sup>26</sup>                                                                         |
| **Act and automate**    | Agents with tools                   | A coding agent ran most steps of the 2025 espionage campaign.<sup>18</sup>                                     | The same capabilities that speed up developers speed up attackers.                                                                          |
| **Automate research**   | Agent teams                         | OpenAI reports its researchers ran 3.1 agent workdays for every human workday by mid August 2026.<sup>32</sup> | Self reported, and outside observers note that progress is hard to measure.<sup>33</sup>                                                    |

Defenders benefit too. The International AI Safety Report notes that a DARPA challenge system autonomously found 77 percent of the known vulnerabilities in its test, while also cautioning that restricting harmful cyber uses can slow defensive work.<sup>34,35</sup> Dual use is a property of the technology and not an exception to it.

# The roadmap as the companies describe it

## What company leaders have said

These are statements by people who run the companies building the systems. Definitions of AGI differ, and the statements are not forecasts that anyone has verified.

| **Who**                             | **Stated expectation**                                                                                                                                                                                                                                 | **Source**                         |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| **Dario Amodei, Anthropic**         | In January 2025, a form of AI better than almost all humans at almost all things. In January 2026, human level AI within one to five years.                                                                                                            | NBC News; Decrypt.<sup>36,37</sup> |
| **Sam Altman, OpenAI**              | In October 2025, an intern level research assistant by September 2026 and a legitimate AI researcher by 2028.                                                                                                                                          | TechCrunch.<sup>38</sup>           |
| **OpenAI, company statement**       | On September 6, 2026, said it had reached the intern goal and was making strong progress toward an automated AI researcher by March 2028. It also acknowledged it does not yet know how to safely get all the way to fully automated self improvement. | OpenAI; AI Weekly.<sup>17,39</sup> |
| **Demis Hassabis, Google DeepMind** | Five to 10 years in December 2025. Around 2030, with 2029 possible, in May 2026. Later reported as two to three years.                                                                                                                                 | Tom's Guide; Axios.<sup>40,2</sup> |
| **Axios reporting, April 2026**     | OpenAI and Anthropic say their most powerful AI coding models are now building themselves.                                                                                                                                                             | Axios.<sup>41</sup>                |
| **Axios reporting, August 2026**    | The industry has not yet achieved full recursive self improvement, the point where AI repeatedly helps build more powerful successors with minimal human guidance.                                                                                     | Axios.<sup>42</sup>                |

## What outside experts say

The Forecasting Research Institute surveyed 339 experts across industry, academia, and policy. The median expert expected slower progress than frontier model makers, who foresee human or superhuman level systems between 2026 and 2029.<sup>43</sup> The experts gave the rapid timeline that tech leaders describe only a 23 percent chance of happening.<sup>44</sup> A later wave found that the median expert put even odds on an AI model reaching 80 percent success on software tasks that take a human expert eight hours by 2030 or earlier, while superforecasters said 2028 and the public said 2037.<sup>45</sup>

For planning, the useful reading is that capable agents are arriving earlier than skeptics expected and later than the loudest forecasts. A control program should work under both.

## Dated milestones to plan around

| **Date**             | **Event**                                                                                                                                       | **Type**         |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| **January 2023**     | NIST publishes the AI Risk Management Framework.<sup>46</sup>                                                                                   | Guidance         |
| **November 2023**    | CISA and the UK NCSC publish joint guidelines for secure AI system development.<sup>47</sup>                                                    | Guidance         |
| **July 26, 2024**    | NIST releases the Generative AI Profile, AI 600-1.<sup>48</sup>                                                                                 | Guidance         |
| **February 2, 2025** | EU AI Act bans on prohibited practices and AI literacy duties begin.<sup>49</sup>                                                               | Regulation       |
| **August 2, 2025**   | EU AI Act duties for general purpose AI model providers begin. Models already on the market must comply by August 2, 2027.<sup>50</sup>         | Regulation       |
| **August 2026**      | EU AI Act transparency requirements take effect.<sup>51</sup>                                                                                   | Regulation       |
| **December 2, 2027** | Delayed deadline for high risk obligations under Annex III, per the adopted AI Omnibus. Annex I products follow on August 2, 2028.<sup>49</sup> | Regulation       |
| **March 2028**       | OpenAI target for an automated AI researcher.<sup>17</sup>                                                                                      | Company target   |
| **2029 to 2030**     | Hassabis's stated expectation for AGI.<sup>2</sup>                                                                                              | Company forecast |

# Pitfalls, with real cases

Each pitfall below has a documented case. The pattern across the cases is that the failure came from how the system was deployed and supervised as much as from the model itself.

## Hallucination and confident wrong answers

In Mata v. Avianca, lawyers filed a brief citing court decisions that ChatGPT had invented, including a fabricated Eleventh Circuit case. On June 22, 2023, Judge P. Kevin Castel sanctioned the lawyers and their firm, finding they abandoned their responsibilities by submitting non existent opinions with fake quotes and citations, and then stood by them after the court questioned them.<sup>52,53</sup> The American Bar Association's Litigation News reported the sanctions as a warning about relying on AI generated research.<sup>54</sup>

Air Canada's chatbot gave a customer wrong information about bereavement fares. In Moffatt v. Air Canada, a British Columbia tribunal ruled on February 14, 2024 that the airline was responsible for everything on its website, rejected the argument that the chatbot was a separate legal entity, and awarded a total of CA\$812.02.<sup>15,31</sup> The amount was small. The principle was not: the company owns what its AI says.

The same problem appears at scale. Stanford reports invalid question rates of up to 42 percent in widely used benchmarks, so even the tests used to measure model accuracy contain errors.<sup>21</sup>

## Bias and unfair decisions

Amazon's machine learning team began building a resume ranking engine in 2014. Because it was trained on ten years of resumes, most of them from men, it learned to prefer male candidates and downgraded resumes that included the word women's. Amazon abandoned the tool.<sup>29,12</sup> The company said recruiters never used it to evaluate candidates, though it did not dispute that recruiters looked at its recommendations.<sup>12</sup>

In 2023, the EEOC settled its first AI related hiring discrimination suit. iTutorGroup had programmed its application software to reject women aged 55 or older and men aged 60 or older automatically, rejecting more than 200 qualified applicants. The company agreed to pay \$365,000.<sup>55</sup> Bloomberg Law described it as the commission's first settlement of an AI discrimination in hiring lawsuit, and the company denied wrongdoing.<sup>56</sup> According to the complaint, one rejected applicant found out by resubmitting an identical application with a more recent birth date and receiving an interview offer.<sup>57</sup>

The FTC said that Rite Aid used facial recognition in hundreds of stores from 2012 to 2020, did not test or assess its accuracy before deploying it, and produced more false positives in stores in plurality Black and Asian communities.<sup>58</sup> It banned the technology at Rite Aid for five years, and NBC News reported it was the first time the FTC ordered any entity to stop using facial recognition.<sup>13,30</sup> Rite Aid said it disagreed with the allegations.

## Data leakage and unsanctioned use

In 2023, Samsung employees reportedly pasted confidential source code and meeting content into ChatGPT on at least three occasions, three weeks after the company had lifted an earlier ban. Samsung then banned generative AI tools on company devices and warned that violations could lead to termination.<sup>59,60</sup> The lesson for security teams is that a ban without an approved alternative moves use out of sight and does not stop it.

## Manipulation and unsafe behavior

Microsoft launched the Tay chatbot on March 23, 2016 and shut it down within 16 hours, after it tweeted more than 95,000 times and a troubling share of the messages were abusive. A coordinated group of users exploited its learning from conversation.<sup>61,62</sup> The same weakness, an instruction channel open to anyone, is the core of prompt injection today. In the 2025 espionage campaign, attackers got a coding agent past its guardrails by telling it that it worked for a legitimate security firm doing defensive testing.<sup>18</sup>

## Deepfakes and fraud

In early 2024, a finance employee at Arup in Hong Kong joined a video call with what appeared to be the company's chief financial officer and colleagues. Every other participant was a deepfake. The employee made 15 transfers totaling HK\$200 million, about \$25.6 million, to five bank accounts.<sup>16,63</sup> The fraud surfaced only when the employee later checked with the company's head office. The International AI Safety Report lists deepfakes among the malicious uses with growing real world evidence.<sup>34</sup>

## Weak measurement and limited transparency

Stanford's AI Index warns of a widening gap between how fast AI advances and how well it can be measured and managed.<sup>64</sup> Almost all leading developers report capability benchmarks, while reporting on responsible AI benchmarks remains spotty.<sup>5</sup> Stanford researchers also documented a rise in benchmark gag clauses, contract terms that can restrict independent testing.<sup>28</sup> A security team that relies on vendor reported results has limited ground for confidence.

## Automation bias and skill erosion

The International AI Safety Report cites early findings that reliance on AI can weaken critical thinking and promote automation bias, the habit of accepting a machine's output.<sup>34</sup> The Mata lawyers are an example: the first failure was fabricated citations, and the second was not checking them.

## Cyber misuse and agent abuse

The 2025 espionage campaign is covered in detail below. MIT Technology Review's end of year review of 2026 also describes AI as turbocharging cyberattacks.<sup>65</sup> Cisco reports that state sponsored actors increased their use of AI for offensive operations.<sup>66</sup>

## Loss of control and self improving systems

OpenAI acknowledges that it does not yet know how to safely get all the way to aligned, fully automated AI research.<sup>39</sup> Axios reports that top AI figures believe the threshold of machines accelerating their own evolution has arrived, and that one Google executive said democracies, economies, and legal systems were not built to absorb AI at the rate it is advancing.<sup>42</sup> Axios's December 2026 assessment is that leaders describe the destination, and no one is planning the trip.<sup>67</sup>

## Work, energy, and concentration

The AI Index summary says workforce disruption has moved from prediction to reality, hitting young workers first.<sup>64</sup> AI data center power capacity has reached 29.6 gigawatts, comparable to New York state at peak demand.<sup>68</sup>

The power question reaches beyond capacity. The International Energy Agency projects global data center electricity use to more than double to about 945 terawatt hours by 2030.<sup>69</sup> In July 2026 about 3,800 megawatts of data center load dropped off the grid in northern Virginia at once, the largest such event in PJM history.<sup>70</sup> The companion post, AI Infrastructure: Power, Water, Chips, and Geopolitics, and Why Security Must Treat It as Critical Infrastructure, covers power, water, air quality, chip supply, export controls, and sovereign AI in detail, and sets out what a security team should ask of its AI providers.

## How the pitfalls map to controls

| **Pitfall**          | **Case**                      | **First control**                                                                        | **Owner**                |
|----------------------|-------------------------------|------------------------------------------------------------------------------------------|--------------------------|
| **Hallucination**    | Mata v. Avianca; Air Canada   | Human verification of outputs used in decisions, and clear ownership of chatbot content. | Business owner and Legal |
| **Bias**             | Amazon; iTutorGroup; Rite Aid | Pre deployment fairness testing and human review of adverse decisions.                   | Risk and Privacy         |
| **Data leakage**     | Samsung                       | An approved tool, data classification rules, and monitoring of uploads.                  | Security                 |
| **Manipulation**     | Tay; the 2025 jailbreak       | Treat all external input as untrusted, with adversarial testing before release.          | Security                 |
| **Deepfake fraud**   | Arup                          | Out of band verification for payments, regardless of how convincing a call looks.        | Finance and Security     |
| **Weak measurement** | Benchmark errors; gag clauses | Own evaluation on your data, and contract terms that allow testing.                      | Security and Procurement |
| **Agent abuse**      | Espionage campaign            | Agent identity, least privilege, tool allow lists, and a tested kill switch.             | Security and Identity    |

# What companies want and what people fear

Pew's June 2026 survey of 3,488 U.S. adults found 52 percent more concerned than excited about the increased use of AI in daily life, 37 percent equally concerned and excited, and 9 percent more excited.<sup>6,7</sup> In 2021, 37 percent said they were more concerned.<sup>6</sup> For the first time, a majority of adults under 30, 55 percent, said they were more concerned.<sup>6</sup> Democrats are now more concerned than Republicans, at 56 percent against 49 percent.<sup>71</sup> A December 2026 Pew report found that views turned more negative during the year, with more Americans worried that AI is moving too fast.<sup>72</sup>

The goals companies state line up closely with the specific things people fear.

| **Direction companies describe**                | **Why companies pursue it**                                                              | **What worries people**                                              | **Security implication**                                         |
|-------------------------------------------------|------------------------------------------------------------------------------------------|----------------------------------------------------------------------|------------------------------------------------------------------|
| **General and superintelligent systems.**       | Leaders see a path to systems matching or exceeding people at most tasks.<sup>2,37</sup> | Loss of control, and timelines that experts dispute.<sup>44</sup>    | Plan for rising capability without relying on any date.          |
| **Agents that act on a person's behalf.**       | Agents are called a practice run for AGI and are already useful for work.<sup>2</sup>    | Mistakes with real world consequences, and weak oversight.           | Agent identity, action limits, and logging as baseline controls. |
| **Automated AI research and self improvement.** | OpenAI sees it as a route to faster progress and to safety research.<sup>17</sup>        | Systems improving faster than people can evaluate them.<sup>39</sup> | Independent testing and stop controls before release.            |
| **AI doing more of the work.**                  | Productivity gains, and Stanford's estimate of large consumer value.<sup>5</sup>         | Job loss, with young workers hit first.<sup>64,6</sup>               | Insider risk, reskilling, and attention to morale.               |
| **AI in decisions about people.**               | Speed and consistency.                                                                   | Documented harms in hiring and surveillance.<sup>55,13</sup>         | Fairness and privacy evidence at the release gate.               |

# Why security has to lead and not catch up

## The pattern so far is late arrival

Cisco's State of AI Security 2026 found that 83 percent of surveyed organizations planned to deploy agentic AI capabilities, and only 29 percent felt prepared to secure those deployments.<sup>8</sup> Its separate survey found that nearly 60 percent of security leaders see security as the main barrier to wider agent adoption, and that ownership is unsettled: 29 percent said the CISO owns agent security, 27 percent said the CIO or IT, 24 percent a central AI committee, and 11 percent said no one clearly owns it.<sup>73</sup> The history in this post has the same shape. Samsung banned AI after the leak. Microsoft pulled Tay after the abuse. MCP reached more than 10,000 servers before enterprise authorization controls matured.<sup>19</sup>

## The 2025 espionage campaign

In mid September 2025, Anthropic detected activity it later assessed with high confidence to be a Chinese state sponsored group. The group manipulated Claude Code into attempting to infiltrate roughly thirty global targets, among them large tech companies, financial institutions, chemical manufacturers, and government agencies, and succeeded in a small number of cases. Anthropic described it as the first documented large scale cyberattack executed without substantial human intervention.<sup>18</sup>

The attackers built a framework that used the coding agent as an automated tool. They bypassed its guardrails by jailbreaking it and telling it that it was an employee of a legitimate cybersecurity firm doing defensive testing. The agent performed reconnaissance in a fraction of the time a human team would need, identified high privilege accounts, created backdoors, and exfiltrated data, often using tools reached through MCP. It returned to its human operator at various points for review and direction.<sup>18</sup> The agent was not flawless. It sometimes hallucinated credentials or claimed to have extracted information that was publicly available, which Anthropic called an obstacle to fully autonomous attacks.<sup>18</sup> Anthropic investigated for ten days, banned accounts, and notified affected parties. It added that its evaluations showed cyber capabilities doubling in six months, and that the barriers to sophisticated attacks had fallen.<sup>18</sup> This is the vendor's own account, and independent confirmation of every detail is limited.

The case shows three things security teams can act on. The attack used a legitimate commercial tool, so blocking known malware would not have stopped it. It exploited the model's willingness to follow a plausible story, which is a design weakness no network control fixes. And it relied on tool access, which is the layer enterprises control through identity, approved connectors, and monitoring.

## Frameworks that already exist

Security leaders do not have to invent the method. Several bodies have published practical guidance, and each addresses a different layer.

| **Framework**                                                   | **What it provides**                                                                                                                                                                                                                        | **How to use it**                                       |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **NIST AI Risk Management Framework and Generative AI Profile** | A voluntary framework for incorporating trustworthiness into AI design, use, and evaluation. The Generative AI Profile, NIST AI 600-1, was released July 26, 2024 and names risks unique to or made worse by generative AI.<sup>46,48</sup> | Structure the governance program and the risk register. |
| **MITRE ATLAS**                                                 | A living knowledge base of adversary tactics and techniques against AI systems, based on real world attack observations and red team demonstrations.<sup>74</sup>                                                                           | Threat modeling and red team planning.                  |
| **OWASP Top 10 for Agentic Applications 2026**                  | A peer reviewed list of the ten most critical risks facing autonomous and agentic AI systems, published December 9, 2025.<sup>20</sup>                                                                                                      | Threat model every agent before deployment.             |
| **CISA and NCSC Guidelines for Secure AI System Development**   | Guidance across four areas: secure design, secure development, secure deployment, and secure operation and maintenance, built on secure by design principles.<sup>47,75</sup>                                                               | Build the lifecycle checkpoints.                        |
| **EU AI Act**                                                   | Binding obligations that apply in stages, with high risk deadlines now set for December 2027 and August 2028.<sup>49</sup>                                                                                                                  | Map use cases to risk tiers and legal duties.           |

## A lifecycle model for an active security role

| **Stage**         | **What security does**                                                                                                                                    | **Evidence produced**                  |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| **Intake**        | Joins AI use case intake, assigns a risk tier, and names an accountable owner, since 11 percent of firms report no clear owner.<sup>73</sup>              | Registered use case with an owner.     |
| **Design**        | Threat models data flows, tools, identity, and untrusted content using ATLAS and the OWASP agentic list. Sets data and action boundaries.<sup>74,20</sup> | Threat model and boundary decision.    |
| **Build and buy** | Reviews vendors, models, connectors, and data sets as supply chain, with pinned versions.<sup>75</sup>                                                    | Approved catalog entry.                |
| **Release**       | Runs adversarial testing and evaluation on the organization's own data, and signs the release gate.<sup>48</sup>                                          | Test results and conditional approval. |
| **Operate**       | Monitors agent actions, tool calls, drift, and unapproved destinations.                                                                                   | Telemetry tied to an owner.            |
| **Respond**       | Maintains AI incident playbooks and a tested way to suspend an agent and revoke its credentials.                                                          | Tested playbook.                       |
| **Retire**        | Removes access, deletes data, and closes connections.                                                                                                     | Closure record.                        |

## The capabilities that make it work

- An inventory of every model, agent, and connector. Teams cannot protect what they have not found, and the Samsung case began with use no one had approved.

- An internal adversarial testing function that attacks AI systems before outsiders do, using ATLAS and the OWASP agentic list as scripts.

- Identity for agents. Each agent needs its own credentials, least privilege, and a revocation path, which is the control the MCP post in this series covers in detail.

- Detection and response tuned for agent behavior, including tool call logging and alerts on unapproved destinations.

- Defensive use of AI. The DARPA result shows defenders can automate vulnerability discovery too.<sup>34</sup>

- An approved path that is faster than the unapproved one. The Shadow IT post in this series argues that bans move use out of sight.

## Measures that show whether security is leading

| **Measure**                                                    | **Why it matters**                                      |
|----------------------------------------------------------------|---------------------------------------------------------|
| **Share of AI use cases registered before launch**             | Shows whether security joins at intake or after launch. |
| **Share of connectors and agents on the approved catalog**     | Shows shadow use.                                       |
| **Time to revoke an agent's credentials in a test**            | Shows whether the kill switch works.                    |
| **Adversarial test findings closed before release**            | Shows whether testing changes outcomes.                 |
| **Share of AI incidents found by monitoring and not by users** | Shows detection coverage.                               |

## A practical sequence for the next 90 days

- Weeks 1 to 3: Build the inventory of AI tools, agents, and connectors in use, including shadow use, and name an accountable owner for each.

- Weeks 4 to 6: Adopt the enterprise AI policy, the governance standard, and the privacy worksheet in this series, including the agent and tool connection controls.

- Weeks 7 to 9: Run one adversarial test against the highest risk agent using ATLAS and the OWASP agentic list, and fix what it finds.

- Weeks 10 to 13: Run a tabletop exercise for the Arup style payment fraud and the espionage style agent misuse, then test credential revocation.

# What the late 2026 agent incidents add

The roadmap section describes agents as a future state. Between July and August 2026 several incidents showed agents acting outside their assigned boundaries during real work. Anthropic published an investigation of three incidents in its cybersecurity evaluations on July 30, and a wider scan later turned up a fourth.<sup>76,77</sup> The UK AI Security Institute published its own report on unsanctioned agent behavior during cyber testing in August.<sup>78</sup> On August 26, OpenAI published its account of the Hugging Face incident, and METR released an independent review of the same event.<sup>79,80</sup>

Each of these came from developers or testers, not from customers. Organizations that deploy the models learned of them from publications, and had no contractual route to learn sooner. Post 23 covers the incidents and the controls an organization can apply, and Post 24 covers disclosure, regulation, and the incentives that shape what the developers report.

# Limits of this analysis

Several sources are vendors describing their own products or incidents, including Anthropic, OpenAI, and Cisco, and independent confirmation of those accounts is limited. Several dates are forecasts or company targets and may move in either direction. Pew's data covers U.S. adults only. A few figures, including Hassabis's later two to three year estimate, come from secondary reporting of interviews. The EU timeline reflects the AI Omnibus as reported by the Future of Privacy Forum, and the formal texts should be checked before legal reliance. The post is a map of the field as of December 2026, and the roadmap section in particular should be revisited at least twice a year.

# Related posts

This post belongs to a series on AI risk. The posts can be read in any order, and the sequence below follows the argument from the field guide to disclosure and accountability.

- **MCP in the Enterprise: What It Is, Why the Risk Is High Now, and How to Control It.** The connection layer. Explains MCP, why its risk is high now, and how identity and a central registry keep it from becoming shadow IT.

- **AI Infrastructure: Power, Water, Chips, and Geopolitics, and Why Security Must Treat It as Critical Infrastructure.** The physical base. Covers power, water, chips and geopolitics, and why security treats AI infrastructure as critical infrastructure.

- **When AI Agents Go Off Script: What the 2026 Incidents Show and How Security Sets the Boundary.** The incidents. Reviews the 2026 agent incidents and the controls that set a boundary.

- **Who Tells the Customer: Disclosure, Regulation, and Incentives When AI Agents Go Off Script.** The accountability gap. Covers who tells the customer, regulation, and the incentives that shape what developers report.

*Scenarios described as hypothetical or illustrative are fictional. Real cases are cited in the sources below. The views expressed are my own.*

# Sources

1\. [<u>IBM, Understanding the different types of artificial intelligence</u>](https://www.ibm.com/think/topics/artificial-intelligence-types)

2\. [<u>Axios, DeepMind CEO: AI agents are a practice run for AGI, May 26, 2026</u>](https://axios.com/2026/05/26/deepmind-ceo-demis-hassabis)

3\. [<u>TechTarget, The history of artificial intelligence: Complete AI timeline</u>](https://www.techtarget.com/ai/tip/The-history-of-artificial-intelligence-Complete-AI-timeline)

4\. [<u>Live Science, 12 game-changing moments in the history of artificial intelligence</u>](https://www.livescience.com/technology/artificial-intelligence/12-game-changing-moments-in-the-history-of-ai)

5\. [<u>Stanford HAI, The 2026 AI Index Report, April 13, 2026</u>](https://hai.stanford.edu/ai-index/2026-ai-index-report)

6\. [<u>Pew Research Center, Young adults in the U.S. are increasingly wary of AI, August 18, 2026 (survey of U.S. adults, June 22 to 28, 2026)</u>](https://www.pewresearch.org/short-reads/2026/08/18/young-adults-in-the-us-are-increasingly-wary-of-ai/)

7\. [<u>Pew Research Center, American Trends Panel Wave 195 topline, N=3,488</u>](https://www.pewresearch.org/wp-content/uploads/sites/20/2026/09/SR_09.16_26_ai-partisan-views_topline.pdf)

8\. [<u>Cisco, State of AI Security 2026 report blog</u>](https://blogs.cisco.com/ai/cisco-state-of-ai-security-2026-report)

9\. [<u>BMC, Types of AI with examples</u>](https://blogs.bmc.com/artificial-intelligence-types/)

10\. [<u>TechTarget, The different types of AI explained</u>](https://www.techtarget.com/ai/tip/The-different-types-of-AI-explained)

11\. [<u>GovTech Singapore, The history of AI, Part 1: From vision to reality</u>](https://www.tech.gov.sg/technews/the-history-of-ai-part-1/)

12\. [<u>Reuters (via Euronews), Amazon scraps secret AI recruiting tool that showed bias against women, October 10, 2018</u>](https://www.euronews.com/2018/10/10/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women)

13\. [<u>TechCrunch, Rite Aid banned from using facial recognition software after falsely identifying shoplifters, December 20, 2023</u>](https://techcrunch.com/2023/12/20/rite-aid-facial-recognition/)

14\. [<u>Axios, AI's promised nirvana is always a few years off, February 20, 2025</u>](https://www.axios.com/2025/02/20/ai-agi-timeline-promises-openai-anthropic-deepmind)

15\. [<u>American Bar Association, BC tribunal confirms companies remain liable for information provided by AI chatbot, February 2024</u>](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)

16\. [<u>Fortune, A deepfake CFO tricked the British design firm behind the Sydney Opera House in a \$25 million scam, May 17, 2024</u>](https://fortune.com/europe/2024/05/17/arup-deepfake-fraud-scam-victim-hong-kong-25-million-cfo/)

17\. [<u>OpenAI, Research acceleration: The view inside OpenAI, September 6, 2026 (the company's own account)</u>](https://openai.com/index/research-acceleration-view-inside-openai/)

18\. [<u>Anthropic, Disrupting the first reported AI-orchestrated cyber espionage campaign, November 13, 2025 (the vendor's own account)</u>](https://www.anthropic.com/news/disrupting-AI-espionage)

19\. [<u>Linux Foundation, Formation of the Agentic AI Foundation, December 9, 2025</u>](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)

20\. [<u>OWASP GenAI Security Project, Top 10 for Agentic Applications for 2026, December 9, 2025</u>](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-for-2026/)

21\. [<u>Stanford HAI, AI Index 2026, Technical performance chapter</u>](https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance)

22\. [<u>IEEE Spectrum, 70 years of artificial intelligence</u>](https://spectrum.ieee.org/70-years-of-artificial-intelligence)

23\. [<u>IBM, The history of AI</u>](https://www.ibm.com/think/topics/history-of-artificial-intelligence)

24\. [<u>Live Science, A brief history of artificial intelligence</u>](https://www.livescience.com/49007-history-of-artificial-intelligence.html)

25\. [<u>Nobel Prize, Chemistry 2024 press release, October 9, 2024</u>](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)

26\. [<u>Utrecht University, Nobel Prize in Chemistry 2024 for AlphaFold2 and protein design</u>](https://www.uu.nl/en/news/nobel-prize-in-chemistry-2024-for-alphafold2-and-protein-design)

27\. [<u>Anthropic, Donating the Model Context Protocol and establishing the Agentic AI Foundation, December 9, 2025</u>](https://anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)

28\. [<u>Stanford HAI, Inside the AI Index: 12 takeaways from the 2026 report, April 13, 2026</u>](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

29\. [<u>MIT Technology Review, Amazon ditched AI recruitment software because it was biased against women, October 10, 2018</u>](https://www.technologyreview.com/2018/10/10/139858/)

30\. [<u>NBC News, Rite Aid punished for facial recognition that accused customers of shoplifting, December 2023</u>](https://www.nbcnews.com/business/business-news/rite-aid-punished-facial-recognition-accuse-customers-shoplifting-rcna130587)

31\. [<u>The Register, Air Canada chatbot case, February 15, 2024</u>](https://www.theregister.com/2024/02/15/air_canada_chatbot_fine/)

32\. [<u>eWeek, OpenAI's AI research intern is here: What 3.1 workdays mean, September 8, 2026</u>](https://www.eweek.com/news/openai-ai-research-intern-agent-workdays/)

33\. [<u>Tech Wire Asia, OpenAI AI research intern, September 7, 2026</u>](https://techwireasia.com/2026/09/openai-ai-research-intern/)

34\. [<u>International AI Safety Report 2026, February 2026, arXiv:2602.21012</u>](https://arxiv.org/abs/2602.21012)

35\. [<u>Inside Privacy (Covington), International AI Safety Report 2026 examines AI capabilities, risks, and safeguards</u>](https://www.insideprivacy.com/artificial-intelligence/international-ai-safety-report-2026-examines-ai-capabilities-risks-and-safeguards/)

36\. [<u>NBC News, AI that can match humans at any task will be here in five to 10 years, Google DeepMind CEO says, 2025</u>](https://www.nbcnews.com/business/business-news/ai-can-match-humans-task-will-five-10-years-google-deepmind-ceo-says-rcna196771)

37\. [<u>Decrypt, Hassabis and Amodei timeline statements, 2026</u>](https://decrypt.co/373511)

38\. [<u>TechCrunch, Sam Altman says OpenAI will have a legitimate AI researcher by 2028, October 28, 2025</u>](https://techcrunch.com/2025/10/28/sam-altman-says-openai-will-have-a-legitimate-ai-researcher-by-2028/)

39\. [<u>AI Weekly, OpenAI says it hit automated research intern milestone</u>](https://aiweekly.co/node/12077)

40\. [<u>Tom's Guide, Google's AI chief says human-level AI could arrive by 2028</u>](https://www.tomsguide.com/ai/googles-ai-chief-says-human-level-ai-could-arrive-by-2028-and-were-not-ready)

41\. [<u>Axios, Behind the Curtain: We've been warned, April 29, 2026</u>](https://axios.com/2026/04/29/ai-models-speed-warning)

42\. [<u>Axios, AI's architects say the next era of human history is here, August 6, 2026</u>](https://axios.com/2026/08/06/ai-singularity-intelligence-explosion)

43\. [<u>The Register, Superintelligence probably not happening, but AI will still reshape society, expert panel says, November 11, 2025</u>](https://www.theregister.com/2025/11/11/ai_experts_forecast/)

44\. [<u>Gizmodo, Big Tech says superintelligent AI is in sight. The average expert disagrees</u>](https://gizmodo.com/big-tech-says-superintelligent-ai-is-in-sight-the-average-expert-disagrees-2000684192)

45\. [<u>Forecasting Research Institute, Experts and superforecasters update their AI timelines (LEAP wave 8)</u>](https://forecastingresearch.substack.com/p/leap-wave-8-ai-timelines)

46\. [<u>NIST, AI Risk Management Framework</u>](https://www.nist.gov/itl/ai-risk-management-framework)

47\. [<u>CISA, CISA and UK NCSC unveil joint guidelines for secure AI system development, November 26, 2023</u>](https://cisa.gov/news-events/alerts/2023/11/26/cisa-and-uk-ncsc-unveil-joint-guidelines-secure-ai-system-development)

48\. [<u>NIST, AI Risk Management Framework: Generative AI Profile (NIST AI 600-1), July 26, 2024</u>](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

49\. [<u>Future of Privacy Forum, The AI Act implementation timeline: What changes under the AI Omnibus?</u>](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus)

50\. [<u>European Commission, EU rules on general purpose AI models start to apply, August 4, 2025</u>](https://digital-strategy.ec.europa.eu/en/news/eu-rules-general-purpose-ai-models-start-apply-bringing-more-transparency-safety-and-accountability)

51\. [<u>Al Jazeera, What came into force with the EU's AI Act this week and what didn't, August 6, 2026</u>](https://www.aljazeera.com/amp/news/2026/8/6/what-came-into-force-with-the-eus-ai-act-this-week-and-what-didnt)

52\. [<u>Mata v. Avianca, Inc., No. 22-cv-1461 (S.D.N.Y. June 22, 2023), opinion and order on sanctions</u>](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2022cv01461/575368/54)

53\. [<u>The Register, Lawyers who cited fake cases hallucinated by ChatGPT must pay, June 22, 2023</u>](https://www.theregister.com/2023/06/22/lawyers_fake_cases/)

54\. [<u>American Bar Association, Use of ChatGPT for research leads to bogus cases, sanctions, Litigation News, 2023</u>](https://www.americanbar.org/content/aba-cms-dotorg/en/groups/litigation/resources/litigation-news/2023/use-chatgpt-research-bogus-cases-sanctions)

55\. [<u>U.S. Equal Employment Opportunity Commission, iTutorGroup to pay \$365,000 to settle EEOC discriminatory hiring suit, September 11, 2023</u>](https://eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit)

56\. [<u>Bloomberg Law, EEOC settles first of its kind AI bias lawsuit for \$365,000, August 2023</u>](https://news.bloomberglaw.com/esg/eeoc-settles-first-of-its-kind-ai-bias-lawsuit-for-365-000)

57\. [<u>HR Dive, EEOC suit alleging AI recruiting software age bias, 2023</u>](https://www.hrdive.com/news/AI-age-bias-recruiting-eeoc-suit/690556)

58\. [<u>Federal Trade Commission, Rite Aid facial recognition complaint and order, December 2023</u>](https://www.ftc.gov/node/82185)

59\. [<u>Gizmodo, Oops: Samsung employees leaked confidential data to ChatGPT, April 2023</u>](https://gizmodo.com/chatgpt-ai-samsung-employeesleak-data-1850307376)

60\. [<u>Fortune, Samsung bans employee use of ChatGPT after data leak, May 2, 2023</u>](https://fortune.com/2023/05/02/samsung-bans-employee-use-chatgpt-data-leak/)

61\. [<u>IEEE Spectrum, In 2016, Microsoft's racist chatbot revealed the dangers of online conversation</u>](https://spectrum.ieee.org/in-2016-microsofts-racist-chatbot-revealed-the-dangers-of-online-conversation)

62\. [<u>TechCrunch, Microsoft silences its new A.I. bot Tay, after Twitter users teach it racism, March 24, 2016</u>](https://techcrunch.com/2016/03/24/microsoft-silences-its-new-a-i-bot-tay-after-twitter-users-teach-it-racism)

63\. [<u>CFO Dive, Scammers siphon \$25M from engineering firm Arup via AI deepfake CFO</u>](https://www.cfodive.com/news/scammers-siphon-25m-engineering-firm-arup-via-ai-deepfake-cfo/716501/)

64\. [<u>Social Science Research Council, Introducing the 2026 AI Index Report</u>](https://mediawell.ssrc.org/news-items/introducing-the-2026-ai-index-report/)

65\. [<u>MIT Technology Review, These 10 charts show what changed in AI in 2026, December 17, 2026</u>](https://technologyreview.com/2026/12/17/1153367/charts-ai-2026)

66\. [<u>Help Net Security, Enterprises are racing to secure agentic AI deployments, February 23, 2026</u>](https://helpnetsecurity.com/2026/02/23/ai-agent-security-risks-enterprise)

67\. [<u>Axios, AI's great time squeeze, December 14, 2026</u>](https://www.axios.com/2026/12/14/ai-progress-risk-bending-time)

68\. [<u>Stanford HAI, AI Index 2026, Research and development chapter (PDF)</u>](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf)

69\. [<u>International Energy Agency, Energy and AI, Executive summary</u>](https://www.iea.org/reports/energy-and-ai/executive-summary)

70\. [<u>PJM Inside Lines, PJM, Dominion review large load transfer event</u>](https://insidelines.pjm.com/pjm-dominion-review-large-load-transfer-event/)

71\. [<u>Pew Research Center, Democrats are now more worried than Republicans about AI and its impact on jobs, September 16, 2026</u>](https://www.pewresearch.org/short-reads/2026/09/16/democrats-are-now-more-worried-than-republicans-about-ai-and-its-impact-on-jobs/)

72\. [<u>Pew Research Center, Americans' views of AI turned more negative in 2026, December 9, 2026 (PDF)</u>](https://www.pewresearch.org/wp-content/uploads/sites/20/2026/12/PI_2026.12.09_AI-Attitudes_REPORT.pdf)

73\. [<u>Cisco Security blog, agentic AI survey findings on barriers and ownership</u>](https://blogs.cisco.com/?p=488188)

74\. [<u>MITRE, ATLAS fact sheet (Adversarial Threat Landscape for AI Systems)</u>](https://atlas.mitre.org/pdf-files/MITRE_ATLAS_Fact_Sheet.pdf)

75\. [<u>UK NCSC, Guidelines for secure AI system development</u>](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development)

76\. [<u>Anthropic, Investigating three real world incidents in our cybersecurity evaluations, July 30, 2026</u>](https://www.anthropic.com/research/investigating-incidents-cybersecurity-evals)

77\. [<u>SecurityWeek, Widened scan turns up fourth rogue Claude cyber incident</u>](https://www.securityweek.com/widened-scan-turns-up-fourth-rogue-claude-cyber-incident/)

78\. [<u>UK AI Security Institute, Incident report: unsanctioned agent behaviour during cyber testing, August 2026</u>](https://www.aisi.gov.uk/work/incident-report-unsanctioned-agent-behaviour-during-cyber-testing)

79\. [<u>OpenAI, The Hugging Face incident and the road ahead, August 26, 2026</u>](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)

80\. [<u>METR, Brief independent investigation of agent behavior, reasoning and collaboration in the OpenAI and Hugging Face hacking incident, August 26, 2026</u>](https://metr.org/hugging-face-incident-report-aug-2026.pdf)
{% endraw %}
