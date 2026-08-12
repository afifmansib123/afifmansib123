## Afif Mansib Chowdhury

Technical Lead at **Sunmi Thailand**, where I lead engineering across Bangkok and Shanghai on **GPOS** — Thailand's best-selling retail POS software, running on 10,000+ merchant terminals.

Co-founder of **[Alienstacks](https://www.alienstacks.com)**, an engineering company in Bangkok and Tokyo building AI, application and IoT systems for clients across Japan, Belgium, Thailand and the United States.

---

### What I work on

Retail point of sale, payments, and the layer where software meets hardware — NFC reliability, payment idempotency, keeping a till trading when the network drops. More recently, agent systems that do real work in businesses where being confidently wrong is worse than being slow.

I'm the first non-Chinese engineer certified to Alibaba engineering standard on Sunmi's Max IoT platform, trained at Shanghai HQ alongside Sunmi and Alibaba engineers.

### Selected work

| Repository | What it is |
|---|---|
| **[ai-agent-orchestrator](https://github.com/afifmansib123/ai-agent-orchestrator)** | Multi-tenant orchestration for AI agents — per-call cost routing, token metering against tenant wallets, Fernet-encrypted BYOK, microVM execution. ~14.5k lines of Python. |
| **[ai-bookkeeping-agents](https://github.com/afifmansib123/ai-bookkeeping-agents)** | Bookkeeping agents for Japanese tax firms. Agents authenticate like employees through the public API; spreadsheets never reach the model; nothing commits without a human. |
| **[returns-settlement-api](https://github.com/afifmansib123/returns-settlement-api)** | Double-blind bidding engine for retail returns — sealed offers across six rounds, privacy wall enforced in code rather than by convention, integer-cents money throughout. |
| **[crowdfunding-mobile-app](https://github.com/afifmansib123/crowdfunding-mobile-app)** | Crowdfunding for Bangladesh — Expo app, Next.js web, Express API with the full SSLCommerz payment lifecycle including IPN. |

### How I build

**Models read; code counts.** Parsing and arithmetic stay in code. The model handles language, not ledgers.

**Boundaries are enforced, not remembered.** If the product promise is that one party can't see another's data, that belongs in a mapper the compiler checks — not in the discipline of whoever writes the next endpoint.

**Fail closed.** Sanitisers that aren't sure refuse. Auth guards default to locked. A new endpoint written carelessly should be unreachable, not open.

### Stack

`TypeScript` `Python` `Kotlin` · `Node.js` `NestJS` `FastAPI` `Express` · `React` `Next.js` `React Native` · `PostgreSQL` `MongoDB` `Redis` · `AWS` `Alibaba Cloud` `Docker`

---

Bangkok, Thailand · [afifmansib.com](https://www.afifmansib.com) · [LinkedIn](https://www.linkedin.com/in/afif-chowdhury-651b00240/) · afifmansib123@gmail.com
