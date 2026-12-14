# Enterprise AI Innovation Lab — Release 06

20 synthetic business scenarios. Original UI retained with an added agent lab. Run `npm test` and `npm start`; open http://localhost:3000. A trained multinomial Naive Bayes classifier routes synthetic goals. Lexical retrieval returns scoped policy documents; tools calculate ROI, read policy or prepare a review checklist. No external actions. Optional Groq LLM adapter: set GROQ_API_KEY and GROQ_MODEL securely on the server. No credentials required for the base demo. LLM output is advisory; inference is unverified until configured and tested. Synthetic data only; no production or compliance claim.

## Deployment
Render free Node web service: build `npm test`, start `npm start`. Free-tier cold starts and usage limits apply. No paid resources authorized.

## Acceptance
Customer validation, production integrations, live LLM evaluation, full security review and learner assessment remain open. No claim of 100/100.

## Release 03
Ranked lexical retrieval over 100 synthetic documents (5 per scenario), 4-tool pilot plan, response citation-ID validation, nonce-based script CSP, cross-origin checks and bounded optional provider budget. No vector search or real customer integrations. Provider mocks are not live inference. In Render Environment set GROQ_API_KEY, GROQ_MODEL (an available JSON-output-capable model), ENABLE_LLM=true and LLM_DAILY_LIMIT=5 only after checking free quota. The cap counts attempts per UTC day per process, resets on restart and is not a hard billing cap. Keep billing disabled if available; do not enter private data. The model receives synthetic evidence and numeric inputs, not free-form user prompts. No regulated or external actions. Test using Agent Lab and inspect modelStatus in exported evidence. A successful model response does not establish factual accuracy.

## Release 04
Live model startup probe uses one configured budget attempt per process startup; it runs the patient synthetic pilot workflow and records status, quote validation, source count only. No secret or response text in logs. Exact quotes and citation IDs are checked; free-form commentary is still not fact-checked. GPT-OSS low reasoning uses max_completion_tokens. World Bank public GDP data is fetched using a fixed allowlisted URL with timeout, schema validation, 10-minute cache and explicit failures; no fabricated fallback. See /api/integrations for process-local probe status. Mock tests do not prove external access. Public demo is not a production business integration or clinical/financial advice. Free-tier quotas are not a hard billing guarantee.

## Release 05
Executive sensitivity brief and sourced market benchmarks. World Bank connector retries a second fixed endpoint, validates aggregate and indicator, blocks untrusted redirects, caches failures, and returns a dated 2025 2.9% published snapshot when live retrieval fails. Source checked 2026-12-14: https://data.worldbank.org/country/world. Snapshot is NOT live API success. Two startup LLM evaluations use at most two existing per-process budget attempts. Benchmark measures deterministic code only; not network latency, concurrency or load capacity. See LAUNCH.md. Full penetration test, customer validation, browser acceptance and learner assessment remain open.

## Release 06
Added official Data360 fallback endpoint, bounded model-selected follow-up review, byte-based body limits, bounded rate tracking and local HTTP concurrency evaluation. See LEARN.md for beginner reproduction and scope limitations. No paid resources added. Release 05 retained in Git history. Live external data and model selection require runtime evidence; no production or customer certification.
