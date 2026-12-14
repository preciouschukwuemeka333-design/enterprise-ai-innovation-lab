# Enterprise AI Innovation Lab — Release 02

20 synthetic business scenarios. Original UI retained with an added agent lab. Run `npm test` and `npm start`; open http://localhost:3000. A trained multinomial Naive Bayes classifier routes synthetic goals. Lexical retrieval returns scoped policy documents; tools calculate ROI, read policy or prepare a review checklist. No external actions. Optional Groq LLM adapter: set GROQ_API_KEY and GROQ_MODEL securely on the server. No credentials required for the base demo. LLM output is advisory; inference is unverified until configured and tested. Synthetic data only; no production or compliance claim.

## Deployment
Render free Node web service: build `npm test`, start `npm start`. Free-tier cold starts and usage limits apply. No paid resources authorized.

## Acceptance
Customer validation, production integrations, live LLM evaluation, full security review and learner assessment remain open. No claim of 100/100.

## Release 03
Ranked lexical retrieval over 100 synthetic documents (5 per scenario), 4-tool pilot plan, response citation-ID validation, nonce-based script CSP, cross-origin checks and bounded optional provider budget. No vector search or real customer integrations. Provider mocks are not live inference. In Render Environment set GROQ_API_KEY, GROQ_MODEL (an available JSON-output-capable model), ENABLE_LLM=true and LLM_DAILY_LIMIT=5 only after checking free quota. The cap counts attempts per UTC day per process, resets on restart and is not a hard billing cap. Keep billing disabled if available; do not enter private data. The model receives synthetic evidence and numeric inputs, not free-form user prompts. No regulated or external actions. Test using Agent Lab and inspect modelStatus in exported evidence. A successful model response does not establish factual accuracy.
