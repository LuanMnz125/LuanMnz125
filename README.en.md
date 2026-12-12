<p align="center">
  <img src="assets/hero-en.svg" alt="Luan Menezes, AI Engineer: AI agent orchestration" width="100%">
</p>

<p align="right"><sub><a href="README.md">Português</a> · <b>English</b></sub></p>

### I put AI to work inside the company, not in a demo.

I am an AI Specialist on the product team at **Arkom**, based in Florianópolis, Brazil. I build agents that serve and sell over WhatsApp, wired to the real systems of the business (calendar, inventory, CRM). I also build the structure that lets them run safely in production: per-tenant isolation, a switch to turn each feature on and off, tests before every change and a way back.

My work is **orchestration**. I direct a team of specialised AI agents (architecture, data, quality, release), each with a role, rules and review. I define the problem, split it into parts, demand evidence and decide what goes to production.

## What I solve

| If the company needs to | What I deliver |
|---|---|
| Serve and qualify customers 24/7 on WhatsApp | An agent with its own knowledge base that hands the conversation to the team at the right moment |
| Sell without offering what is out of stock | An agent that checks live inventory and price in the ERP before answering |
| Book appointments without mistakes | An agent that writes to the real calendar and never confirms what was not saved |
| Stop copying data between systems | Automatic sync, with an audit trail and a one-command off switch |
| Grow without one customer affecting another | A multi-tenant database with isolation, a secrets vault and a release routine |

<p align="center">
  <img src="assets/fluxo-en.svg" alt="Anatomy of an agent in production: WhatsApp, queue, orchestrator with tools, output supervisor and reply" width="100%">
</p>

## Case studies

The full write-ups are in Portuguese.

| Case | The problem | What proves it |
|---|---|---|
| [Agent that books on the clinic's real calendar](casos/01-agente-agenda-clinica.md) | Patients write at any hour and the clinic only booked during office hours | 582 server tests and 21 UI tests; bookings with 4 states; a supervisor blocks made-up prices and false confirmations |
| [Sales agent with live inventory](casos/02-agente-vendedor-estoque.md) | A photo-album catalogue kept offering sold-out products | 8,836 variants checked one by one against the ERP; 12 ways of "claiming what is not there" closed, each with a test |
| [Sync between the CRM and the customer success platform](casos/03-sincronizacao-crm-cs.md) | The team copied CRM changes by hand | Engine swap proven byte for byte; 100 out of 100 on the rehearsal database; the Docker test found 3 defects that unit tests missed |
| [Rules for a multi-tenant database](casos/04-banco-multiempresa.md) | Hundreds of organisations and dozens of products in the same database | 4 risk levels, each with its own test; a 15-item checklist; 18 incidents turned into rules |

<sub>Work done at Arkom, as a team. Customers are unnamed for confidentiality. The figures come from tests and data loads, measured on the date shown in each case.</sub>

## How a feature reaches production

<p align="center">
  <img src="assets/metodo-en.svg" alt="Seven steps: plan, review, test locally, ship switched off, prove the switch, turn on and verify" width="100%">
</p>

1. **Plan:** scope, risks and what stays out, before any code.
2. **Review:** a data agent and a quality agent review the plan and the code.
3. **Test locally:** the change runs on a rehearsal database, never first in production.
4. **Ship switched off:** the feature goes live with the tenant's switch closed.
5. **Prove the switch:** without a login the answer is 401; with the switch off, 403.
6. **Turn on:** with 1 record first.
7. **Verify:** counts before and after, with the rollback command always ready.

## Principles

- **The model decides what to say. The code decides what is true.** Price, inventory and time slots only come from tools, never from the model's memory.
- **A new feature is born switched off.** Each tenant has its own switch, and turning it off takes 1 command.
- **A new part instead of changing what already works for others.**
- **A silent failure becomes an alert.** A stuck queue or a disconnected channel reports itself.
- **What has not been proven, I say has not been proven.**
- **Accounts, keys and servers belong to the customer.** I deliver the path without locking anyone in.

## Tools

**AI:** Claude Code and agent teams, OpenAI, Gemini, Anthropic, RAG with a knowledge base per customer
**Data and backend:** Supabase (Postgres, RLS, Edge Functions, pg_cron), TypeScript, Python
**Channels and integrations:** WhatsApp (official API and Evolution API), Bling, Clinicorp, Pipedrive
**Quality:** Vitest, Playwright, PGlite, Docker

## Contact

Instagram: [@luanmenezes.ia](https://www.instagram.com/luanmenezes.ia)
