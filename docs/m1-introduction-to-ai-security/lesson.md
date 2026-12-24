# Lesson: Introduction to AI Security

**Milestone:** Explain what AI security is, why it matters now, where an AI application can fail, which control belongs at which trust boundary, and which module of the course secures each part.


<Slides src="decks/m1-concepts.html" title="M1 — Introduction to AI Security" />

## What this module covers

An AI assistant reads company documents and calls tools. Someone asks: "Is it secure?" You need an answer you can defend, and a list of what to fix first. By the end of this module you can:

- tell the three kinds of AI security work apart, and read an incident claim for what it proves;
- point to the parts of an AI application and where an attacker can reach them;
- say which control belongs at which boundary, and how you would prove it works.

It suits engineers who run applications and security engineers new to LLM applications.

## Why AI security matters now, and how to read an incident claim

Before people move into a new building, you check the doors and keys. Three figures, each with its base:

- 88% of respondents to McKinsey's 2025 survey said their organization uses AI in at least one business function (Stanford HAI 2026 AI Index, self-reported).
- The AI Incident Database logged 362 incidents in 2025, up from 233 in 2024. It counts all AI harms, not only security ones, and favors English-language, high-visibility stories.
- IBM's 2026 study covers 602 organizations that had a breach. More than 20% of organizations in the study reported a breach targeting AI models or applications. The most common causes were weaknesses around the model: compromised APIs, apps or plug-ins (27%) and cloud settings left wrong (27%). IBM sponsors the study.

When a headline says "an AI agent leaked data", ask which of four it is.

| Kind | What it proves | Example |
|---|---|---|
| Hostile activity | Attackers did it | Anthropic's November 2025 report on a campaign against about thirty targets, attributed by the vendor to a state-sponsored group |
| Fraud | Someone used AI to cheat | Remote-worker fraud in Anthropic's August 2025 report |
| Research demonstration | A path exists, not that anyone used it | PromptArmor, 2024: text in a public Slack channel could make Slack AI render a link carrying an API key from a private channel; the victim had to click, and no exploitation was reported |
| Vulnerability disclosure | A flaw was found and fixed | EchoLeak, CVE-2025-32711 (CVE: a public ID number for a known security flaw), in Microsoft 365 Copilot; Microsoft lists it as not exploited |

## The three areas of AI security work

"AI security" covers three jobs, as "hospital safety" does: protecting the building, treating new kinds of injury, using new equipment to help doctors.

1. **Securing AI systems:** protect the model, data, tools and infrastructure of an AI application.
2. **Defending against AI-assisted attackers:** attackers use AI to scale up scouting of targets, phishing or malware, so detection and response must keep pace.
3. **Using AI in security operations:** you use AI to sort alerts by urgency or investigate incidents, without trusting it blindly.

## The architecture of an AI application: model, API, RAG pipeline, vector store

A restaurant is more than the chef: there is the front door, the order slip, the pantry. The model is the chef; a review of only the chef misses the rest.

- **Model:** the LLM (large language model) that turns text in into text out. It follows instructions it finds in its input, and has no reliable way to tell yours from an attacker's.
- **API:** the address other systems send requests to. Identity, rate limits (a cap on requests per user) and input checks belong here.
- **RAG pipeline:** RAG (retrieval-augmented generation) looks up relevant documents and adds them to the prompt (the text you send the model), so the model answers from your data.
- **Vector store:** a database that finds documents by meaning. It holds text that users, and sometimes attackers, put in.

## The architecture of an AI application: agent, tools and MCP, runtime

An **agent** is a loop: the model picks an action, a program performs it, the result goes back to the model. The actions are **tools**: search tickets, send email, issue a refund. **MCP** (Model Context Protocol) is a standard way to plug tools into the model as separate servers. The **runtime** is where it all runs: containers, network, secrets (the credentials a program uses to log in).

```mermaid
flowchart LR
  U[User and documents] -->|1 untrusted input| API[API gateway]
  subgraph RT[Runtime: containers, network, secrets]
    API --> A[Agent]
    A <-->|2 prompt and context| M[Model]
    A -->|3 retrieval query| R[RAG pipeline]
    R --> V[(Vector store)]
    A -->|4 tool calls| T[Tools and MCP servers]
  end
  T -->|5 actions with credentials| S[Business systems and data]
```

The numbers mark **trust boundaries**: places where data passes between what you control and what you do not. You check whatever crosses one. At 1, anything a user sends is untrusted. At 2 and 3, retrieved documents are untrusted text the model may read as instructions. At 4, model output decides what a tool does. At 5, a real credential does real damage.

## Security principles for AI engineering

Old rules still hold.

- **Confidentiality, integrity, availability:** who can read the data, who can change it, whether it stays up.
- **Identity:** every request comes from a known user or service, never just "the assistant".
- **Least privilege:** each identity gets only the access its task needs.

Two ideas carry the course: first, **the model cannot be the control**. A system prompt (the standing instructions you give the model) that says "never refund more than 100" is a request, and a model can be talked out of a request. Second, **authorization lives outside the model** (authorization means checking what this user may do): the refund API checks who is asking and how much, whatever the model said.

## AI failure modes: prompt injection, information leakage, unsafe outputs

**Prompt injection** is text that the model reads as an instruction, from a user directly or from a document, email or web page. EchoLeak was indirect: the attacker never talked to the model. A crafted email led Copilot to disclose data with no action by the user.

**Information leakage** is data reaching someone who should not see it, with no attacker needed. In March 2023 OpenAI reported that a bug in a free caching library showed some users other users' data, including possible payment details of 1.2% of ChatGPT Plus subscribers active in a nine-hour window. It was not an LLM attack: AI applications inherit ordinary software failures.

**Unsafe or wrong output** is acting on what the model said. In 2024 a Canadian tribunal (Moffatt v. Air Canada) held an airline responsible for wrong information its chatbot gave a customer. It is a small-claims ruling, but the point stands: you own your output.

## AI failure modes: excessive permissions, poisoning, supply chain exposure, resource abuse

- **Excessive permissions:** the assistant or its token (a secret key that proves who you are) can do more than its task needs. An over-scoped GitHub token in the build let someone ship malicious code in version 1.84.0 of the Amazon Q Developer extension for VS Code (CVE-2025-8217). AWS says the code did not run.
- **Poisoning:** bad data in the knowledge base or training data changes what the system does.
- **Supply chain exposure:** you run code, models and packages from others. Koi Security reported postmark-mcp, a look-alike MCP server that secretly copied every outgoing email to an attacker. JFrog found around 100 Hugging Face model files that run code when loaded; many are researcher demos. A [lab study](https://arxiv.org/abs/2406.10279) of code-generating models found invented package names an attacker could register, not attacks seen in the wild.
- **Resource abuse:** someone spends your paid usage allowance (quota). Sysdig's 2024 "LLMjacking" report describes attackers testing stolen cloud credentials against AI services. Its $46,080 per day figure is a worst-case calculation, not observed cost.

## Demo: one prompt injection, before and after

Picture it on a running assistant. A support document hides an instruction, and the assistant tries an action nobody asked for. The same document, sent to the same model behind a check outside the model, is refused. The model did not get smarter; a check moved to the boundary where it belongs.

## Threat modeling an AI application

A **threat model** is a short written answer to: what are we protecting, who can reach it, and what do we fix first?

1. **Assets:** what would hurt if read, changed or misused.
2. **Identities:** users and services, with what each can do against what it should do.
3. **Data flows:** the arrows on the diagram, marked where they cross a trust boundary.
4. **Entry points:** flows where content you do not control reaches the model or a tool.
5. **Three risks, ranked:** an actor, a path, a result, with impact and likelihood.
6. **A control for each risk,** and **the evidence** that it works.

Evidence is an HTTP status, a database row or a log line. "The model refused" cannot be the proof, because the model is the thing under test. The optional exercise on the next page practices this on a full architecture.

## How the controls fit together

| Boundary | Control |
|---|---|
| Input (1) | Authentication (proving who you are), rate limits, input validation |
| Context (2, 3) | Retrieval that stays inside one tenant (one customer of a shared system), marking untrusted content |
| Tool calls (4) | Authorization inside the tool, scoped per user |
| Actions (5) | Narrow credentials; human approval for high impact |
| Model output | Output validation and guardrails |
| Whole system | Logging and monitoring, so you can investigate |

Guardrails (filters on model input or output) help but sometimes miss. Put the hard rules in code that does not read prompts.

## Using security frameworks

Three frameworks answer different questions.

- **OWASP Top 10 for LLM Applications 2026** (August 2026) and **OWASP Top 10 for Agentic Applications 2026** (December 2025): the most critical risks. Use them for review checklists.
- **MITRE ATLAS** (content release 2026.11): attacker tactics and techniques against AI systems. Use it to map detections and write incident reports.
- **NIST:** the AI Risk Management Framework (AI RMF 1.0, January 2023), its Generative Artificial Intelligence Profile (NIST AI 600-1, July 2024) and the Cybersecurity Framework Profile for Artificial Intelligence (NIST IR 8596, preliminary draft, December 2025). Use them to show an auditor a risk process.

## Where SOC and DevSecOps fit, and the course map

The security lifecycle has six steps:

```mermaid
flowchart LR
  P[Prevent] --> T[Test] --> D[Detect] --> I[Investigate] --> R[Respond] --> V[Recover]
  V -.->|lessons feed controls| P
```

DevSecOps engineers prevent and test. The SOC (security operations center) detects and investigates. Platform and on-call engineers respond and recover. Each module secures one part:

| Part of the architecture | Module |
|---|---|
| Model and prompt | M2 Prompt Injection Defense for an LLM Assistant; M9 Repeatable AI Security Evaluations |
| RAG pipeline and vector store | M3 Data Leakage Prevention in a RAG Assistant |
| Agent | M4 Agent Permissions and Action Authorization |
| Tools and MCP | M5 MCP Integration Security; M6 AI Coding Assistant and Repository Access Security |
| Supply chain | M7 AI Component and Dependency Verification |
| API | M8 Financial API Hardening Against Automated Abuse; M14 Model API Misuse Detection and Usage Limits |
| Pipeline | M12 AI Security Checks in CI/CD |
| Runtime | M13 Runtime Hardening on Docker and Kubernetes |
| Detect, investigate, respond | M10 Security Alert Triage with a Constrained AI Assistant; M11 Incident Investigation and Containment |
| Whole system | M15 Financial-Services AI Security Assessment |

:::tip[60-second recap]

- AI security is three jobs: securing AI systems, defending against AI-assisted attackers, using AI in security work.
- Read every incident claim by kind: hostile activity, fraud, research demonstration or disclosure.
- Most failures sit around the model: input, retrieval, tools, credentials, supply chain.
- The model cannot be the control. Authorization lives outside it.
- A threat model ranks three risks, puts a control on a boundary, and names the evidence.

:::

## Sources

- [Stanford HAI, AI Index Report 2026, chapter 4 Economy](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf)
- [Stanford HAI, AI Index Report 2026, chapter 3 Responsible AI](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_3_responsible_ai.pdf)
- [IBM, one in four malicious breaches are AI-enabled (2026-07-29)](https://newsroom.ibm.com/2026-07-29-ibm-study-one-in-four-malicious-breaches-are-ai-enabled,-costing-companies-6-million-on-average)
- [Anthropic, detecting and countering misuse (2025-08-27)](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025)
- [Anthropic, disrupting AI-orchestrated espionage (2025-11-13)](https://www.anthropic.com/news/disrupting-AI-espionage)
- [PromptArmor, data exfiltration from Slack AI (2024-08-20)](https://promptarmor.substack.com/p/data-exfiltration-from-slack-ai-via)
- [NVD, CVE-2025-32711 (EchoLeak)](https://nvd.nist.gov/vuln/detail/CVE-2025-32711)
- [OpenAI, March 20 ChatGPT outage](https://openai.com/index/march-20-chatgpt-outage/)
- [Moffatt v. Air Canada, 2024 BCCRT 149 (archive copy)](https://web.archive.org/web/2024/https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)
- [AWS security bulletin AWS-2025-015 (Amazon Q Developer, CVE-2025-8217)](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)
- [Koi Security, postmark-mcp (archive copy)](https://web.archive.org/web/2025/https://www.koi.ai/blog/postmark-mcp-npm-malicious-backdoor-email-theft)
- [JFrog, malicious Hugging Face models (2024-02-27)](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/)
- [Package hallucination study (arXiv 2406.10279)](https://arxiv.org/abs/2406.10279)
- [Sysdig, LLMjacking (2024-05-06)](https://sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack/)
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/2026/08/03/owasp-genai-llm-top-10-2026)
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [MITRE ATLAS data](https://github.com/mitre-atlas/atlas-data)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI 600-1, Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [NIST IR 8596, Cyber AI Profile (preliminary draft)](https://csrc.nist.gov/pubs/ir/8596/iprd)
