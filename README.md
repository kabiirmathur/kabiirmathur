### Kabiir Mathur · Applied AI Security Engineer

I build AI agents that can run unattended, and the tests that show whether they stay safe: shared state, guardrails, evals, human sign-off and audit trails. Security-first, on AWS.

**Try them live:** [kabiirlabs.com](https://kabiirlabs.com) is an AI voice receptionist you can call or talk to in your browser. [fernhollow-docs.vercel.app](https://fernhollow-docs.vercel.app) answers questions from a company handbook, cites every source and says "I don't know" when it should.

**Merged in other people's projects:** 29 pull requests in 12 projects. A few: a slow tool call sent twice, so a payment could go out twice ([MCPHub](https://github.com/samanhappy/mcphub/pull/2067)); failed tool calls logged as successes ([ToolHive](https://github.com/stacklok/toolhive/pull/7759)); "Don't run" leaving the command able to run later ([Dreamshift](https://github.com/dreamshiftdev/dreamshift/pull/8722)). [See them all](https://github.com/search?q=author%3Akabiirmathur+is%3Apr+is%3Amerged+-user%3Akabiirmathur&type=pullrequests).

**Start here**

| Project | What it shows |
| --- | --- |
| [grantrace](https://github.com/kabiirmathur/grantrace) | Tests whether AI-agent gateways keep their permission promises while access changes and parts fail, the way Jepsen tests databases. Rediscovered 3 published bugs and part of a 4th in 2 gateways, and caught 18 of 18 deliberate breaks. |
| [unattended](https://github.com/kabiirmathur/unattended) | An AI agent that handles bookings, cancellations and deposit refunds for six fictional clinics, and the tests that try to break it. 378 conversations, 878 process kills, no refund lost or doubled. |
| [agent-db-role](https://github.com/kabiirmathur/agent-db-role) | Gives an AI agent its own Postgres login instead of trusting a check on its SQL. Of 13 attack queries, the text check let 9 through, a `SET ROLE` prefix 2, the agent's own login 0. |
| [asides](https://github.com/kabiirmathur/asides) | Shows what your command-line tools print to your AI agent but not to you. Try it: `npx asides slack --help` |
| [frontdesk](https://github.com/kabiirmathur/frontdesk) | The code behind the live voice receptionist: calls, Google Calendar booking without double-booking, email confirmations, Stripe deposits. |
| [rag-checked-citations](https://github.com/kabiirmathur/rag-checked-citations) | Ask-your-documents assistant with checked citations. 96.7% answer accuracy on a 36-question eval, 6 of 6 "I don't know" on uncovered questions, pgvector, rate limits and a daily cost cap. |
| [aws-security-baseline](https://github.com/kabiirmathur/aws-security-baseline) | Terraform baseline mapped to all 63 CIS AWS v5.0.0 recommendations, multi-account per the AWS SRA, OIDC deploys with no stored keys, 285 IAM simulator checks, a tamper watcher the pipeline can't touch. |

**Stack:** Python · TypeScript · SQL · LLM APIs · RAG · voice agents · AWS · Terraform · dbt · Postgres · Docker

ISC2 Certified in Cybersecurity. Open to AI engineer and forward deployed engineer roles, fully remote from India. Reach me at kabiirmathur.dev@gmail.com
