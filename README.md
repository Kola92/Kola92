# Adekola Olawale

Senior full-stack engineer based in Lagos, Nigeria. I build banking and payments software: internet banking platforms, payment APIs, and the backend work underneath them that has to be right the first time.

[LinkedIn](https://www.linkedin.com/in/adekola-olawale) · [Medium](https://medium.com/@Adekola_Olawale) · [Email](mailto:rolawale92@gmail.com)

## About me

- 8+ years shipping web products end to end, from the UI down to the database and the deploy.
- Most recently I've worked on internet banking platforms for two Nigerian banks, where secure authentication, audit trails and fast load times aren't optional.
- Deepest in Angular and TypeScript, and just as comfortable in React/Next.js, Node.js and Python (FastAPI, Django).
- I write down why I built things the way I did. Every project below has a decision log you can read.
- AWS Certified Developer (Associate).

## Selected projects

**[fintech-payment-api](https://github.com/Kola92/fintech-payment-api)**<br>
A payment processing API built the way payments need to work: idempotency keys checked against a hash of the request body, payment and webhook records written in one PostgreSQL transaction, and HMAC-signed webhooks retried with exponential backoff.<br>
`Node.js` `TypeScript` `Fastify` `PostgreSQL` `Redis` `BullMQ` `Docker`

**[rag-banking-health-assistant](https://github.com/Kola92/rag-banking-health-assistant)**<br>
Ask plain-English questions about Nigerian banking regulations and health insurance documents and get answers grounded in the source, with citations you can expand. [Live demo](https://rag-banking-health-assistant-c8f7.vercel.app)<br>
`Python` `FastAPI` `Qdrant` `Llama 3.1 (Groq)` `Next.js`

**[medication-adherence-checker](https://github.com/Kola92/medication-adherence-checker)**<br>
Tracks medication doses, sends scheduled email reminders, and checks a medication list for drug interactions against an openFDA-sourced catalog. API, worker and frontend are deployed as three separate services. [Live demo](https://medication-adherence-checker.vercel.app)<br>
`Node.js` `TypeScript` `Fastify` `PostgreSQL` `BullMQ` `Next.js`

**[realtime-fraud-detection](https://github.com/Kola92/realtime-fraud-detection)** (in progress)<br>
Scores every transaction with two independent signals, a rule engine and an Isolation Forest model, over a Redis Streams pipeline, and pushes flagged transactions to a live Angular dashboard. The data model, feature pipeline and rule engine are built and tested. Streaming, the model and the dashboard come next.<br>
`Python` `Redis Streams` `scikit-learn` `FastAPI` `Angular`

## Tech I work with

- **Frontend:** Angular, React, Next.js, Vue, TypeScript, Tailwind CSS, SCSS
- **Backend:** Node.js (Express, Fastify), Python (FastAPI, Django)
- **Data:** PostgreSQL, MongoDB, Redis, Qdrant
- **Cloud and tooling:** AWS, GCP, Docker, GitHub Actions, Vercel, Render
- **Testing:** Jest, Cypress, pytest
- **Exploring:** Web3 and blockchain, AI engineering (RAG and LLM tooling)

## Writing

I write about software engineering on [Medium](https://medium.com/@Adekola_Olawale), from Angular and PostgreSQL internals to backend design and AI.

---

Open to conversations about senior full-stack and backend roles, remote or hybrid. LinkedIn or email is the quickest way to reach me.
