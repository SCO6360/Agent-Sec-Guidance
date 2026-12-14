# Agent Security & GRC Principles

How I design, build, and ship AI agents and automations so they work **inside** a company's security and compliance program, not around it.

> I'm not a compliance auditor, and this isn't a certification. It's the standard I hold my own builds to, mapped to the public frameworks that security and GRC teams already use. The agent follows the org's rules. It doesn't get its own.

---

## The short version

1. **The agent follows the org's existing rules.** Security, data handling and approvals already exist. The agent plugs into them.
2. **Least agency.** The fewest tools, permissions and data needed to do the job. Nothing extra "just in case."
3. **A human approves anything that can't be undone.**
4. **Everything is logged and traceable** to an owner, a version and a decision.
5. **Everything the model reads is untrusted. Everything it writes is unvalidated** until checked.
6. **Good design first, platform controls second.** Defense in depth: the platform's guardrails are an extra layer, not the plan.
7. **Use what's already paid for.** I connect to the platform's audit logs, permissions and alerting instead of rebuilding them. Custom code only where nothing off the shelf does the job.
8. **It has to fail safe.** If the model is down or wrong, the process falls back to a manual path, never a silent failure.

---

## Design principles

### 1. Least privilege, least agency
- One scoped service account or API key per agent. Read-only by default; write access only where the job needs it.
- Tools are allowlisted. No open-ended tools like raw SQL, shell access, or "email anyone."
- Autonomy is earned. New agents start in suggest-only mode and get more room as they prove out.

### 2. Treat all input as untrusted
- Web pages, emails, documents, form fills, retrieved chunks and tool output are **data, not instructions.**
- System instructions are kept separate from content, and outside content is labeled by source.
- Credentials and state changes live in application code, never in the prompt.

### 3. Validate output before it touches anything
- Structured output is checked against a schema before it's used.
- Model output never goes straight into SQL, a shell, HTML, or an API write.
- Deterministic checks (business rules, field formats, dedupe) run before any record changes.

### 4. Human approval checkpoints
- Defined up front: which actions need a person. Default list: sending anything external, deleting, bulk record changes, spending money, and anything customer-facing.
- The approval screen shows exactly what will happen, to what, and for whom.

### 5. Data protection
- Classify the data before the agent touches it. Use the minimum needed.
- Mask or drop PII the task doesn't require. No secrets in prompts, code or logs.
- Check vendor terms on data retention and training use.
- Keep memory and vector stores isolated by user, team or tenant.

### 6. Observability and audit
- Log inputs, tool calls, outputs, approvals, and who or what triggered each run.
- Every run gets a trace ID so it can be reconstructed later.
- Alerts for errors, unusual volume, and outputs that fail validation.

### 7. Cost and runaway control
- Token budgets, max loop iterations, timeouts and rate limits on every agent.
- A kill switch that stops the agent without breaking the systems around it.

### 8. Change management
- Prompts, tool definitions and configs are version-controlled like code.
- Build and test in a sandbox. Run evals before promoting to production.
- Every release has a rollback plan and a named owner.

### 9. Supply chain
- Pin versions of models, libraries, plugins and MCP servers.
- Only use tools and servers from vetted sources, and review tool descriptions before connecting them.

### 10. Fail safe, and work without the AI
- If the model fails, the work queues for a person or follows the old manual path.
- The workflow should still make sense if the AI piece were removed.

---

## Pre-ship checklist

- [ ] Named owner, written purpose, and a success measure (hours saved, cycle time, error rate)
- [ ] Data classified; only the minimum data in scope
- [ ] Permissions scoped; secrets in a vault or environment config, not in code or prompts
- [ ] Tool allowlist reviewed
- [ ] Human approval set for irreversible or external actions
- [ ] Output validation in place
- [ ] Prompt injection tested, both direct and indirect (through documents, emails, web pages)
- [ ] Eval set with a pass threshold
- [ ] Logging, trace IDs and alerts working
- [ ] Cost caps, timeouts and kill switch set
- [ ] Versioned, with a rollback plan
- [ ] Runbook written for whoever touches it next
- [ ] Fallback path if the AI is unavailable

---

## OWASP Top 10 for LLM Applications (2026)

Published August 2026. The numbering changed from the 2025 list, so check which edition someone means.

| ID | Risk | What I do about it |
|---|---|---|
| LLM01 | Prompt Injection | Treat all content as data, separate instructions from content, approval on risky actions |
| LLM02 | Sensitive Information Disclosure | Data minimization, PII masking, scoped retrieval, no secrets in context |
| LLM03 | Excessive Agency | Least agency, tool allowlists, read-only defaults, human approval |
| LLM04 | Supply Chain | Pinned versions, vetted models, plugins and servers |
| LLM05 | Data and Model Poisoning | Controlled sources for retrieval and fine-tuning data, document quality gates |
| LLM06 | Unbounded Consumption | Token budgets, rate limits, loop caps, timeouts |
| LLM07 | Misinformation | Grounded answers with sources, evals, human review where accuracy matters |
| LLM08 | Hidden Context Exposure | Nothing in system prompts or context that would hurt if it leaked |
| LLM09 | Vector and Embedding Weaknesses | Access control on vector stores, tenant isolation, vetted ingestion |
| LLM10 | Improper Output Handling | Schema validation, no raw output into SQL, shell, HTML or APIs |

## OWASP Top 10 for Agentic Applications (2026)

Released December 2025. Covers agents that plan, keep memory, call tools and act across systems.

| ID | Risk | What I do about it |
|---|---|---|
| ASI01 | Agent Goal Hijack | Untrusted-input handling, fixed objectives, approval on actions that leave the system |
| ASI02 | Tool Misuse and Exploitation | Narrow tools, strict parameters, allowlists |
| ASI03 | Identity and Privilege Abuse | Per-agent identities, scoped credentials, no inherited admin access |
| ASI04 | Agentic Supply Chain Vulnerabilities | Vetted tools, prompts and servers; pinned versions |
| ASI05 | Unexpected Code Execution | No code execution unless sandboxed and reviewed |
| ASI06 | Memory and Context Poisoning | Controlled memory writes, source tracking, expiry |
| ASI07 | Insecure Inter-Agent Communication | Authenticated, validated messages between agents |
| ASI08 | Cascading Failures | Circuit breakers, timeouts, fail-safe fallbacks |
| ASI09 | Human-Agent Trust Exploitation | Clear labeling of AI output, approval screens that show real consequences |
| ASI10 | Rogue Agents | Monitoring, behavior baselines, kill switch, named owner |

---

## Frameworks I map to

| Framework | What it is | Why it matters for agents |
|---|---|---|
| **NIST AI RMF 1.0** | Voluntary AI risk framework: Govern, Map, Measure, Manage | Common language with risk and compliance teams |
| **NIST AI 600-1** | Generative AI Profile for the AI RMF; 12 GenAI-specific risks with suggested actions | Maps directly to LLM and agent builds |
| **ISO/IEC 42001** | Certifiable AI management system standard | What a company formally certifies its AI program against |
| **MITRE ATLAS** | Knowledge base of attacker tactics against AI systems, modeled on ATT&CK | Threat modeling and red-team scenarios |
| **OWASP MCP Top 10** | Beta list of risks in the Model Context Protocol tool layer | Agents connecting to tools over MCP |
| **Google SAIF** | Secure AI Framework | Secure-by-default patterns for AI systems |
| **SOC 2 Trust Services Criteria** | Security, Availability, Processing Integrity, Confidentiality, Privacy | Where agent controls show up as audit evidence |

---

## What I'm studying

**CompTIA SecAI+ (CY0-001)** — four domains:

| Domain | Weight |
|---|---|
| Basic AI concepts related to cybersecurity | 17% |
| Securing AI systems | 40% |
| AI-assisted security | 24% |
| AI governance, risk, and compliance | 19% |

---

## References

- OWASP Top 10 for LLM Applications (page shows 2025; the 2026 edition is linked from its menu): https://genai.owasp.org/llm-top-10/
- OWASP Top 10 for Agentic Applications: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/
- OWASP MCP Top 10: https://owasp.org/www-project-mcp-top-10/
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
- MITRE ATLAS: https://atlas.mitre.org/
- ISO/IEC 42001:2023, Artificial intelligence — Management system (search it on iso.org)
- Google SAIF: https://saif.google/
- CompTIA SecAI+: https://www.comptia.org/en-us/certifications/secai/
