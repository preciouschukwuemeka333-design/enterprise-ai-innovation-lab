# Enterprise AI Innovation Lab — beginner reproduction guide

This is a step-by-step learning reference for the implemented JavaScript/Node project. Complete the exercises yourself after reviewing the deployed portfolio. It is not a certification or evidence of independent proficiency.

## 1. Setup
Install Node.js 22+ from https://nodejs.org, Git from https://git-scm.com and VS Code if desired. Open a terminal:
```
git clone https://github.com/preciouschukwuemeka333-design/enterprise-ai-innovation-lab.git
cd enterprise-ai-innovation-lab
node --version
npm test
npm start
```
Git copies versioned source; cd changes directories; node executes JavaScript; npm runs scripts in package.json. Open http://localhost:3000. Ctrl+C stops the process. Core demo needs no package installation or API key. If port 3000 is busy, stop the competing process or set PORT in your shell. Never put keys in Git.

## 2. Architecture and source map
index.html contains HTML structure, CSS styles, and browser JavaScript. catalog.js contains 20 scenarios and financial formulas. agent.js implements tokenization, a small multinomial Naive Bayes classifier, BM25-style retrieval and bounded four-tool orchestration. provider.js calls Groq with JSON output, quote and citation checks, a request cap and timeout. reviewer.js validates a model-selected follow-up against three read-only actions or falls back. executive.js builds sensitivity and payback models. market.js retrieves external data from fixed World Bank endpoints, checks schemas, caches results and clearly labels dated fallback. diagnostics.js records live probe results. server.js implements routes, input validation, rate limits and security headers. package.json defines commands; test.js, release03-test.js through release06-test.js and http-test.js define regression tests. LAUNCH.md contains presentation copy.

## 3. Business discovery and financial math
Select Patient Access. Identify problem, buyer, baseline, scope and risk. Inputs: 2400 requests, 45% eligible, 4 avoidable cost and 149 monthly fee. Gross = 2400*0.45*4 = 4320; net = 4171. First-year net = net*12 minus setup. Time scenarios convert minutes to hours; recovery scenarios multiply two percentages. Potential capacity is not necessarily cash savings. Exercise: vary assumptions and compare 50%, 75%, 100% realization.

## 4. Programming basics
Open catalog.js. const declares a binding; arrays store lists; objects store named fields; functions accept arguments; return produces a value; throw rejects invalid input. Trace evaluate from inputs to output. Modify a synthetic scenario locally and run npm test. Add a test covering a boundary value. Do not change expected results just to make a test pass.

## 5. HTTP and JSON
Open browser developer tools Network. Run an executive brief. POST sends JSON to /api/brief; server validates and returns JSON. GET /health reports version and configuration, /api/integrations reports startup status, /api/market reports external context. /api/agent executes a bounded workflow, /api/explain requests an optional model explanation. Status 200 indicates response success; 400 invalid input; 413 body too large; 429 rate limit; 503 unavailable. Exercise: use invalid numerical inputs and observe rejection; inspect response fields and content-type.

## 6. AI and machine learning
AI is the broad discipline; ML learns patterns from data. Naive Bayes compares word likelihoods for labeled intents. This tiny corpus is not evidence of general accuracy. LLMs predict tokens from context. Prompts supply instructions and evidence. Exercise: add training examples to agent.js on a practice branch and test previously unseen phrases. Compare misclassifications with training examples. Distinguish confidence margins from calibrated probabilities.

## 7. Retrieval and grounding
RAG retrieves relevant information and supplies it to a generator. BM25-style scoring uses token frequency and rarity; this implementation is lexical, not embedding/vector search. Five synthetic documents per scenario. Inspect retrieve and documents in agent.js. Exercise: modify a policy and verify retrieval source ID and quoted text. A matching quote does not prove all generated statements are correct. Vector search, embeddings, model training and fine-tuning are separate future labs.

## 8. Agent orchestration
An agent sequences or selects tools toward a goal. Here a four-tool business plan reads policy, calculates ROI, drafts review and drafts a pilot. The optional model can select check_evidence, check_value or check_review as a follow-up. reviewer.js allowlists the selection and executes the bounded check; unsupported selections use deterministic fallback. Exercise: run a pilot, inspect trace and reviewAction, then run a restricted request. No external writes, real transactions or actual business approvals. Compare deterministic orchestration with model selection.

## 9. Secure model configuration
Use Render Environment to set GROQ_API_KEY, GROQ_MODEL, ENABLE_LLM=true, LLM_DAILY_LIMIT=5 only after checking free quota. Keep credentials private. The model receives synthetic sources and numerical results, not raw user requests. Startup can use two attempts. The per-process daily cap resets on restart and is not a hard billing cap. Inspect /api/integrations and exported modelStatus. If the key leaks, revoke and rotate it. Do not share secrets in chat or screenshots.

## 10. Security and evaluation
Threats include injection, credential leakage, input abuse, hallucination, cross-origin calls and denial of service. This project uses allowlists, numeric checks, request byte limits, bounded rate tracking, textContent, nonce CSP and no automatic external writes. Run npm test and inspect assertions. Mock tests check code behavior; live probes establish actual provider responses; local HTTP benchmarks do not measure public load or network latency. Exercise: invalid quotes, restricted action, oversized body, invalid origin and ambiguous intent. Review production limitations: no persistent identities, customer access isolation, durable quotas or independent penetration test.

## 11. External data and deployment
World Bank WDI V2 and Data360 are fixed source endpoints; check aggregate, indicator, period and numeric values. Dated fallback is not live retrieval. Use a separate Git branch: git switch -c practice; git status; git add <changed-file>; git commit -m "Practice". In Render free Node service set build npm test and start npm start, configure private environment variables, confirm deployment logs and /health. Roll back using prior verified commit in dashboard or a revert; do not force-push main. Free services can cold-start and upstream APIs can fail.

## 12. Presentation and independent assessment
Demo a business problem, change inputs, run the plan, inspect citations and reviewAction, export evidence and executive brief. Explain why ROI is hypothetical, RAG is lexical, model selection is bounded and security testing is not certification. Rebuild a scenario independently, document requirements, code, test and deploy. Interview questions: What is RAG? How do you handle hallucinations? Why are tools allowlisted? How do you measure savings? How do you roll back? Explain each using actual source. Learner acceptance requires independently demonstrated work; customer validation requires interviews and real pilot outcomes. Python/FastAPI, MCP/A2A, voice/CCaaS, vector databases, multi-agent frameworks and production integrations are future labs, not implemented capabilities.
