# CobaltoSec Responsible Disclosure Policy

CobaltoSec is the name under which Nicolás Padilla, an independent security researcher, publishes research on AI/MCP attack surface vulnerabilities.

---

## Our Commitment

We practice **coordinated disclosure**: we contact affected vendors privately, provide full technical details, and give a reasonable window to release a fix before we publish our findings publicly.

We aim to be straightforward and professional throughout the process. We don't sell vulnerabilities and we don't weaponize findings.

---

## Disclosure Timeline

The disclosure window depends on the vendor's size and the project's maintenance status.

| Tier | Vendor type | Window | Examples |
|------|-------------|--------|---------|
| **A** | Enterprise / major OSS | 90 days | Microsoft, Google, Anthropic, Notion, Heroku, SAP, Upstash |
| **B** | VC-backed startup / active OSS maintainer | 45 days | letta, milvus, nx, browserbase, llama_index |
| **C** | Long-tail indie project | 30 days | Individual maintainer, small OSS |

The window starts the day we open the GHSA draft and invite you as a collaborator.

---

## What to Expect

1. **GHSA invite** — You'll receive a GitHub Security Advisory collaboration invitation from the `CobaltoSec/advisories` repository.
2. **Technical details** — The advisory contains a full description of the vulnerability, proof of concept, and affected versions.
3. **Coordination window** — You have the full window to patch and release. We're available to answer questions during this period.
4. **Publication** — At the end of the window, the advisory is published regardless of patch status. If you've released a fix, we coordinate timing so users can update before the details are public.

---

## How to Respond

1. Accept the GHSA collaboration invite on GitHub.
2. Reply in the advisory thread with your timeline and any questions.
3. Notify us when a fix is ready — we'll coordinate the publish date.

If you can't find our invite or need to reach us directly, open an issue on this repository or contact us at **nicolas@cobalto-sec.tech**.

---

## If We Don't Hear Back

If we receive no response within the window, we publish the advisory as-is. We'll still update it post-publication if you release a patch later.

---

## Scope

We report vulnerabilities in:
- MCP servers and clients
- AI agent frameworks and orchestration tools
- LLM-integrated web applications (OWASP Agentic Top 10)

We do **not** report social engineering, spam, or purely theoretical issues without working proof of concept.

---

## Good Faith

We operate in good faith. We won't publicly discuss a finding before the window closes, won't share details with third parties, and won't use vulnerabilities for anything other than research and responsible reporting.

We ask vendors to extend the same courtesy: don't take legal action against us for research conducted under this policy.

---

*Last updated: 2026-07-08 — CobaltoSec*
