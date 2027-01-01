# Awesome-AI-Red-Teaming

## Top AI Red Teaming Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated AI Red Teaming, LLM Jailbreak Fuzzing, Multi-Turn Adversarial Testing & Agentic Vulnerability Assessment*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Red Teaming**. These tools systematically probe foundation models, RAG pipelines, conversational chatbots, and autonomous agents for prompt injections, jailbreaks, system prompt extraction, sensitive data leakage, toxic/unsafe generation, and unauthorized tool execution before and after deployment.



**Examples** include Palo Alto Networks AI Red Teaming, Lakera, HiddenLayer, Protect AI, Robust Intelligence, Mindgard, Promptfoo, CalypsoAI, SplxAI, and Virtue AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated multi-turn adversarial campaigns, CI/CD red-teaming suites, LLM vulnerability probing, and adversarial ML evasion/poisoning testing — ideal for AI red teamers, AppSec engineers, offensive security researchers, and MLSecOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global AI red teaming and adversarial AI security market is estimated at **$1.2B–$2.5B** in 2026–2027 and is projected to grow rapidly as enterprise GenAI and agentic deployments scale. The market is **moderately fragmented**, featuring a mix of major cybersecurity incumbents acquiring specialized startups (e.g., Palo Alto Networks/Protect AI, Cisco/Robust Intelligence, Check Point/Lakera, F5/CalypsoAI) alongside agile independent vendors and developer-first open-source ecosystems.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Robust Intelligence (Cisco AI Validation)](https://robustintelligence.com)** | Algorithmic AI red-teaming and validation engine running hundreds of automated adversarial tests across models and agents prior to production promotion. | Enterprise annual contracts (est. $25k+/yr) | Guided enterprise PoC / 14-day evaluation | ~$54B+ annual rev (Cisco) |
| **[Palo Alto Networks AI Red Teaming (Prisma AIRS)](https://paloaltonetworks.com)** | Automated enterprise AI red-teaming solution continuously simulating adversarial attacks across models, RAG pipelines, and agents to uncover prompt injections, data leaks, and policy bypasses. | Enterprise annual contracts (est. $50k+/yr) | Guided enterprise PoC / 30-day evaluation | ~$8.5B+ annual rev (PANW) |
| **[Protect AI (Recon)](https://protectai.com)** | Automated AI red-teaming product designed to probe generative AI applications and endpoints for OWASP LLM Top 10 vulnerabilities, hallucinations, and data exposure. | Enterprise annual contracts (est. $20k+/yr) | Guided enterprise PoC / free OSS tools | $700M acquisition (PANW) |
| **[Lakera (Lakera Red)](https://lakera.ai)** | Continuous AI red-teaming and vulnerability assessment suite utilizing real-world threat intelligence to stress-test LLM applications against evolving jailbreaks and prompt attacks. | $0/mo (Community); Enterprise from ~$1,000+/mo | Up to 10,000 requests/mo (Lakera Guard Community) | $300M acquisition (Check Point) |
| **[HiddenLayer](https://hiddenlayer.com)** | Adversarial AI security and red-teaming platform providing automated penetration testing, model extraction simulation, and machine learning detection and response (MLDR). | Enterprise annual contracts (est. $30k+/yr) | Guided enterprise PoC / 14-day evaluation | $200M+ valuation ($156M raised) |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform pairing continuous automated adversarial red-teaming campaigns with real-time inference guardrails. | Enterprise annual contracts (est. $25k+/yr) | Guided enterprise PoC / 14-day evaluation | $180M acquisition (F5) |
| **[Virtue AI (VirtueRed)](https://virtueai.com)** | Enterprise AI safety and red-teaming suite delivering automated adversarial stress-testing, multi-turn jailbreak discovery, and regulatory compliance verification. | Enterprise annual contracts (est. $20k+/yr) | Guided enterprise PoC / 14-day evaluation | $100M–$250M est. valuation ($30M raised) |
| **[Promptfoo Enterprise](https://promptfoo.dev)** | Enterprise AI red-teaming and continuous security testing platform generating dynamic, domain-specific adversarial attacks mapped to OWASP LLM Top 10, NIST AI RMF, and MITRE ATLAS. | $0/mo (OSS); Enterprise from ~$500+/mo | Up to 10,000 red-team probes/mo (OSS Community) | $50M+ est. valuation |
| **[Mindgard](https://mindgard.ai)** | Continuous attack-led AI security platform executing automated black-box and gray-box red-teaming campaigns across LLMs, multimodal models, and agentic workflows. | Enterprise annual contracts (est. $15k+/yr) | Guided enterprise PoC / 14-day evaluation | $42M raised |
| **[SplxAI (Probe)](https://splx.ai)** | Automated offensive AI security and red-teaming platform tailored for conversational AI agents, voice bots, and enterprise copilots to detect business-logic and safety flaws. | Enterprise annual contracts (est. $12k+/yr) | Guided enterprise PoC / 14-day evaluation | $9M raised |



## Open-Source GitHub Projects



- **[NVIDIA garak](https://github.com)**  

  Industry-standard open-source LLM vulnerability scanner and red-teaming framework featuring dozens of modular probe families for prompt injection, jailbreaks, data leakage, and hallucination.



- **[Microsoft PyRIT](https://github.com)**  

  Python Risk Identification Tool for generative AI enabling red teamers to orchestrate automated multi-turn adversarial conversations, attack converters, and LLM-as-a-judge scoring.



- **[Promptfoo (Open-Source CLI)](https://github.com)**  

  Developer-friendly open-source CLI and CI/CD red-teaming tool that synthesizes tailored adversarial test suites for RAG pipelines, agents, and LLM APIs.



- **[DeepTeam (Confident AI)](https://github.com)**  

  Open-source LLM red-teaming framework simulating 40+ vulnerability classes and multi-turn adversarial attack methods (crescendo, tree-of-attacks, encoding) in Python.



- **[CyberArk FuzzyAI](https://github.com)**  

  Automated open-source LLM fuzzer implementing diverse jailbreak techniques, persuasive mutations, and encoding bypasses to systematically evaluate model guardrail resilience.



- **[Meta Purple Llama (CyberSecEval)](https://github.com)**  

  Open-source security benchmark and evaluation suite measuring LLM susceptibility to prompt injection, cyberattack assistance, and insecure code generation.



- **[Agentic Security](https://github.com)**  

  Open-source agentic LLM vulnerability scanner and fuzzing harness built to stress-test endpoints, multi-agent systems, and MCP servers against tool misuse and exfiltration.



- **[Giskard](https://github.com)**  

  Open-source automated vulnerability scanner and testing library detecting prompt injection, sensitive information disclosure, stereotypes, and hallucinations in ML/LLM apps.



- **[Promptmap2](https://github.com)**  

  Open-source automated red-teaming tool that analyzes a target LLM application's rules and runs targeted adversarial prompts to extract system prompts and bypass restrictions.



- **[Microsoft Counterfit](https://github.com)**  

  Open-source command-line automation tool bringing classic security penetration-testing workflows to assess AI/ML models against adversarial evasion and extraction attacks.



- **[IBM Adversarial Robustness Toolbox (ART)](https://github.com)**  

  Comprehensive open-source Python library for red-teaming ML models against evasion, poisoning, extraction, and inference attacks across tabular, vision, audio, and text modalities.



- **[EasyJailbreak](https://github.com)**  

  Modular open-source research and red-teaming framework unifying 11+ state-of-the-art automated jailbreak algorithms (GCG, PAIR, TAP, AutoDAN) for systematic LLM stress testing.



- **[HarmBench](https://github.com)**  

  Standardized open-source evaluation framework and red-teaming benchmark comparing automated jailbreak attacks and refusal robustness across open-weight and frontier LLMs.



- **[Tencent AI-Infra-Guard](https://github.com)**  

  Full-stack open-source AI red-teaming and infrastructure scanner combining automated LLM jailbreak evaluation, MCP server security auditing, and deployment vulnerability checks.



- **[Augustus](https://github.com)**  

  Praetorian's high-speed Go-based open-source LLM vulnerability scanner implementing 210+ adversarial probes across 47 categories for prompt injection, jailbreaks, and data extraction.



- **[Petri (Anthropic / Safety Alignment)](https://github.com)**  

  Open-source automated auditing agent framework that explores model behaviors across multi-turn interactions to uncover deception, sycophancy, and alignment edge cases.



### Additional Strong Open-Source Options



- **[LLaMator](https://github.com)** for automated red-teaming, security benchmarking, and structured reporting of conversational AI endpoints.

- **[HouYi](https://github.com)** for black-box prompt-injection exploitation and automated payload optimization against LLM-integrated applications.

- **[PromptInject](https://github.com)** for reproducible, quantitative analysis of goal hijacking and prompt-leaking attacks on language models.

- **[TextAttack](https://github.com)** for adversarial NLP attacks, perturbation generation, and robustness benchmarking of text classifiers and language models.

- **[MITRE ATLAS](https://github.com)** for the community knowledge base of Adversarial Threat Landscape for Artificial-Intelligence Systems tactics and techniques.



**Frameworks for building custom systems**: Combine **NVIDIA garak** + **Promptfoo** (automated CI/CD probing) with **Microsoft PyRIT** or **DeepTeam** (multi-turn agentic red teaming), **CyberArk FuzzyAI** (jailbreak fuzzing), and **MITRE ATLAS** (threat modeling) for comprehensive open-source AI red teaming.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI red-teaming tools must only be used against models, endpoints, and applications you own or have explicit written authorization to test.

- Passing automated red-team scans lowers risk but does not guarantee immunity against novel zero-day adversarial exploits; always pair red teaming with runtime guardrails and least-privilege tool permissions.



---



**Made for AI red teamers, AppSec engineers, offensive security researchers, and open-source builders.**
