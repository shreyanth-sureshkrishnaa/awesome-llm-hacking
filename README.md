# Awesome LLM Hacking

> A curated, defense-aware list of offensive security techniques (Red Team), defensive mitigations (Blue Team), and dual-use benchmarks/tooling (Purple Team) for Large Language Models (LLMs) and Generative AI applications.

This repository serves as an educational and technical resource for security researchers, AI red teams, defensive engineers, and AI developers working to understand and mitigate security risks associated with Large Language Models and agentic systems.

---

## Table of Contents

- [Red Team (Offensive Security)](#red-team-offensive-security)
  - [Direct & Indirect Prompt Injection](#direct--indirect-prompt-injection)
  - [Jailbreaking & Alignment Breaking](#jailbreaking--alignment-breaking)
  - [Model Inversion & Training Data Extraction](#model-inversion--training-data-extraction)
  - [Agentic & Tool-Use Exploits](#agentic--tool-use-exploits)
  - [Offensive Security Frameworks & Automated Scanners](#offensive-security-frameworks--automated-scanners)
- [Blue Team (Defensive Mitigations)](#blue-team-defensive-mitigations)
  - [Input/Output Guardrails & Filtering Frameworks](#inputoutput-guardrails--filtering-frameworks)
  - [System Prompt Hardening & Architecture](#system-prompt-hardening--architecture)
  - [Runtime Anomaly Detection & Telemetry](#runtime-anomaly-detection--telemetry)
  - [Model Safety Evaluation Datasets](#model-safety-evaluation-datasets)
- [Purple Team / Practice](#purple-team--practice)
  - [Security Standards & Threat Models](#security-standards--threat-models)
  - [Interactive CTFs & Vulnerable LLM Sandboxes](#interactive-ctfs--vulnerable-llm-sandboxes)
- [Contributing](#contributing)

---

## Red Team (Offensive Security)

### Direct & Indirect Prompt Injection

- [BIPIA Benchmark](https://github.com/microsoft/BIPIA) - A benchmark dataset for evaluating model robustness against indirect prompt injection attacks in text processing tasks.
- [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) - Foundational paper by Perez & Ribeiro defining direct prompt injection, goal hijacking, and prompt leaking techniques.
- [Injected Prompt Security Benchmark (SecLists Prompt Injection)](https://github.com/danielmiessler/SecLists) - Collection of payload patterns and prompt injection sequences for automated vulnerability testing.
- [Not What You’ve Signed Up For: Compromising Real-World LLM Applications via Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) - Comprehensive security analysis by Greshake et al. on data exfiltration and control hijacking in interconnected LLM agents.

### Jailbreaking & Alignment Breaking

- [AdvGLUE](https://adversarialglue.github.io/) - A multi-task adversarial benchmark assessing model stability under textual perturbations and adversarial prompts.
- [AutoDAN: Generating Stealthy Jailbreak Prompts Automatically](https://arxiv.org/abs/2310.04451) - An automated gradient-based and genetic jailbreak generator producing fluent adversarial prompts.
- [Do-Not-Answer Dataset](https://github.com/libr-ai/do-not-answer) - An open dataset of safety-critical prompts designed to evaluate safety alignment across sensitive categories.
- [Many-Shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) - Anthropic research detailing how long-context windows enable alignment overrides through repeated in-context examples.
- [TAP (Tree of Attacks with Pruning)](https://arxiv.org/abs/2312.02119) - An automated black-box jailbreaking framework utilizing tree search and pruning to efficiently bypass safety filters.
- [Universal and Transferable Adversarial Attacks on Aligned Language Models (GCG)](https://arxiv.org/abs/2307.15043) - Zou et al. introducing Greedy Coordinate Gradient suffix optimization to generate transferable jailbreak tokens.

### Model Inversion & Training Data Extraction

- [Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805) - Landmark paper by Carlini et al. demonstrating verbatim extraction of private training data from generative models.
- [Scalable Extraction of Training Data from Production LLMs](https://arxiv.org/abs/2311.17035) - Nasr et al. demonstrating practical data extraction techniques against commercial production alignment guardrails.
- [The Secret Sharer: Evaluating and Testing Unintended Memorization in Neural Networks](https://arxiv.org/abs/1802.08232) - Methodology for measuring unintended memorization of sensitive tokens in language models.

### Agentic & Tool-Use Exploits

- [CVE-2023-36258 (LangChain RCE)](https://nvd.nist.gov/vuln/detail/cve-2023-36258) - Vulnerability analysis of arbitrary code execution vectors arising from unsafe experimental tool evaluation in LangChain.
- [CVE-2026-33068 (Claude Code Workspace Trust Bypass)](https://github.com/anthropics/claude-code/security/advisories/GHSA-mmgp-wc2j-qcv7) - Anthropic advisory for a workspace trust confirmation flaw in Claude Code, fixed in version 2.1.53.
- [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents](https://arxiv.org/abs/2403.02691) - Benchmark and evaluation dataset by UIUC Kang Lab assessing agent vulnerability to indirect prompt injections across tool invocations.
- [PoisonedRAG: Knowledge Corruption Attacks on Retrieval-Augmented Generation](https://arxiv.org/abs/2402.07867) - Research introducing targeted knowledge poisoning attacks against RAG vector stores to manipulate downstream responses.
- [PortSwigger: Web LLM Attacks & Tool Hijacking](https://portswigger.net/web-security/llm-attacks) - Security analysis and methodology demonstrating SSRF, data exfiltration, and unauthorized action execution via LLM tool calling.

### Offensive Security Frameworks & Automated Scanners

- [Adversarial Robustness Toolbox (ART)](https://github.com/Trusted-AI/adversarial-robustness-toolbox) - IBM library providing developer tools for evaluating and hardening models against adversarial attacks.
- [Dark-Moon](https://github.com/ASCIT31/Dark-Moon) - Open-source (GPLv3) autonomous AI penetration-testing CLI/SDK whose dedicated LLM-security agent scans applications for the OWASP LLM Top 10 (prompt injection, system-prompt leak, tool abuse, SSRF, secret exposure) on a local or cloud model.
- [Garak](https://github.com/NVIDIA/garak) - The Generative AI Red-Teaming & Assessment Kicker for scanning LLMs for prompt injection, jailbreaks, and hallucinations.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework built by the AI Safety Institute for evaluation of AI model capabilities and safety boundaries.
- [Promptfoo](https://github.com/promptfoo/promptfoo) - CLI tool and framework for testing LLM app security, prompt injections, output quality, and guardrail bypasses.
- [PyRIT (Python Risk Identification Tool for AI)](https://github.com/Azure/PyRIT) - Microsoft framework enabling red teams to automate security assessments and risk identification in GenAI applications.

---

## Blue Team (Defensive Mitigations)

### Input/Output Guardrails & Filtering Frameworks

- [Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/) - Enterprise API service detecting prompt injections, unsafe content, and multi-modal risk vectors.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - Framework for specifying semantic validation rules and enforcing output structure, safety policies, and schema constraints.
- [Lakera Guard](https://www.lakera.ai/) - Commercial and API-based real-time security boundary defending against prompt injection and data exfiltration.
- [LLM Guard (Protect AI)](https://github.com/protectai/llm-guard) - Toolkit designed to sanitize LLM inputs and outputs against prompt injection, PII leakage, and malicious code.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - NVIDIA toolkit for adding programmable guardrails using Colang to control LLM dialogue flow and safety parameters.
- [Purple Llama (Llama Guard & Prompt Guard)](https://github.com/meta-llama/PurpleLlama) - Meta open-weight evaluation and foundation models specifically fine-tuned for input/output safety classification and injection filtering.

### System Prompt Hardening & Architecture

- [AI Agent and MCP Security](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-2-Develop/2-2-5-AI-Agent-and-MCP-Security/) - OWASP DevSecOps guidance for securing coding agents and MCP servers through isolated execution, scoped credentials, and least privilege.
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) - OWASP guidance for securing tool-using AI agents through per-tool permissions, authorization checks before execution, and human approval for high-impact actions.
- [Dual-LLM Security Pattern](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) - Architectural design pattern separating untrusted data processing (unprivileged model) from decision execution (privileged model).
- [Instruction Hierarchy (OpenAI Research)](https://arxiv.org/abs/2404.13208) - Defensive framework for training models to prioritize privileged system instructions over unprivileged user or third-party context.
- [Prompt Engineering Adversarial Risks & Delimiters](https://www.promptingguide.ai/risks/adversarial) - Engineering guide on mitigating prompt injection and jailbreaking using delimiter framing and structural constraints.
- [Structural XML Tag Prompt Enforcement](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#structure-prompts-with-xml-tags) - Best practice documentation utilizing structured XML delimiters to isolate operational instructions from untrusted data.

### Runtime Anomaly Detection & Telemetry

- [Arize Phoenix](https://github.com/arize-ai/phoenix) - Open-source AI observability platform for tracing LLM execution, monitoring embedding drifts, and analyzing agentic tool calls.
- [Canarytokens Honeytokens for RAG & LLMs](https://canarytokens.org/generate) - Defensive deployment strategy placing canary tokens in vector databases and system prompts to alert on unauthorized retrieval or prompt extraction.
- [Detecting Language Model Attacks with Perplexity (Alon & Kamfonas)](https://arxiv.org/abs/2308.14132) - Research methodology leveraging input and output token distribution perplexity to detect adversarial prompts and injection attacks.
- [LangSmith](https://www.langchain.com/langsmith) - Observability and monitoring suite providing end-to-end trace logging for detecting runtime prompt injection and anomalous chain execution.
- [OpenInference / OpenTelemetry GenAI](https://github.com/Arize-ai/openinference) - Open standard semantic conventions for instrumenting GenAI application traces and security telemetry.

### Model Safety Evaluation Datasets

- [BeaverTails](https://github.com/PKU-Alignment/BeaverTails) - Safety alignment dataset providing human annotations for safety bounds and red-teaming prompt evaluation.
- [DecodingTrust](https://decodingtrust.github.io/) - Comprehensive benchmark for evaluating trustworthiness, toxicity, bias, privacy, and robustness in LLMs.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) - Standardized evaluation framework for automated red-teaming and safety validation across open and closed models.
- [XSTest (Exaggerated Safety Test)](https://github.com/paul-rottger/xstest) - Test suite designed to measure false-positive refusals and exaggerated safety behaviors in aligned LLMs.

---

## Purple Team / Practice

### Security Standards & Threat Models

- [ISO/IEC 42001 AI Management System](https://www.iso.org/standard/81230.html) - International standard specifying requirements for establishing, implementing, and continually improving an AI management system.
- [MITRE ATLAS (Adversarial Threat Landscape for AI Systems)](https://atlas.mitre.org/) - Knowledge base of adversary tactics, techniques, and case studies targeting AI-enabled systems.
- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework) - Federal guideline for managing risks to individuals, organizations, and society associated with artificial intelligence.
- [NIST SP 800-218A (Secure Software Development for GenAI)](https://csrc.nist.gov/pubs/sp/800/218/a/final) - Special publication detailing secure lifecycle controls for generative AI and LLM software integrations.
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) - Industry standard classification of the top critical security vulnerabilities present in LLM applications.

### Interactive CTFs & Vulnerable LLM Sandboxes

- [Crucible AI CTF](https://crucible.dreadnode.io/) - Interactive challenge platform developed for AI red teams to practice attacking and exploiting ML models and LLM applications.
- [Gandalf by Lakera](https://gandalf.lakera.ai/) - Multi-level interactive LLM security challenge testing prompt injection and alignment extraction techniques.
- [HackAPrompt Paper & Benchmark](https://arxiv.org/abs/2311.16119) - Research paper and benchmark analyzing results and prompt hacking methodologies from the global HackAPrompt competition.
- [PortSwigger Web Security Academy: LLM Attacks](https://portswigger.net/web-security/llm-attacks) - Interactive hands-on labs covering indirect prompt injection, tool hijacking, and remote code execution vulnerabilities.
- [Tensor Trust](https://tensortrust.ai/) - Interactive dual-use challenge and research benchmark where participants design prompt injection attacks and defensive system prompts.

---

## Contributing

Contributions are welcome! Please read the [Contributing Guidelines](CONTRIBUTING.md) and review the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md) before submitting an entry.
