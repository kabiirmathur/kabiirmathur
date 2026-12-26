### Kabiir Mathur · Applied AI Security Engineer

I build AI agents that run unattended in production, and keep them safe: shared state, guardrails, evals, human sign-off and audit trails. Security-first, on AWS.

**Try them live:** [kabiirlabs.com](https://kabiirlabs.com) is an AI voice receptionist you can call or talk to in your browser. [fernhollow-docs.vercel.app](https://fernhollow-docs.vercel.app) answers questions from a company handbook, cites every source and says "I don't know" when it should.

**Start here**

| Project | What it shows |
| --- | --- |
| [grantrace](https://github.com/kabiirmathur/grantrace) | Tests whether AI-agent gateways keep their permission promises while access changes and parts fail, the way Jepsen tests databases. Rediscovered 4 published bugs in 2 gateways and caught 18 of 18 deliberate breaks. |
| [unattended](https://github.com/kabiirmathur/unattended) | An AI agent that handles bookings, cancellations and deposit refunds for six fictional clinics, and the tests that try to break it. 378 conversations, 480 process kills, no refund lost or doubled. |
| [agent-db-role](https://github.com/kabiirmathur/agent-db-role) | Gives an AI agent its own Postgres login instead of trusting a check on its SQL. Of 13 attack queries, the text check let 9 through, a `SET ROLE` prefix 2, the agent's own login 0. |
| [frontdesk](https://github.com/kabiirmathur/frontdesk) | The code behind the live voice receptionist: calls, Google Calendar booking without double-booking, email confirmations, Stripe deposits. |
| [rag-checked-citations](https://github.com/kabiirmathur/rag-checked-citations) | Ask-your-documents assistant with checked citations. 96.7% answer accuracy on a 36-question eval, 6 of 6 "I don't know" on uncovered questions, pgvector, rate limits and a daily cost cap. |
| [aws-security-baseline](https://github.com/kabiirmathur/aws-security-baseline) | Terraform baseline mapped to all 63 CIS AWS v5.0.0 recommendations, multi-account per the AWS SRA, OIDC deploys with no stored keys, 285 IAM simulator checks, a tamper watcher the pipeline can't touch. |

Also: [ai-agent-kit](https://github.com/kabiirmathur/ai-agent-kit) (tool-calling agent loop with limits, 162 tests) · [halden-data-platform](https://github.com/kabiirmathur/halden-data-platform) (dbt analytics, 107 daily tests) · [opsflow](https://github.com/kabiirmathur/opsflow) (field-service automation, 254 tests) · [local-rag-kit](https://github.com/kabiirmathur/local-rag-kit) (offline RAG, 220 tests, mutation-tested) · [docs-chat](https://github.com/kabiirmathur/docs-chat) · [supabase-audit-kit](https://github.com/kabiirmathur/supabase-audit-kit)

**Stack:** Python · TypeScript · SQL · LLM APIs · RAG · voice agents · AWS · Terraform · dbt · Postgres · Docker

ISC2 Certified in Cybersecurity. Open to AI engineer and forward deployed engineer roles, fully remote from India. Reach me at kabiirmathur.dev@gmail.com
