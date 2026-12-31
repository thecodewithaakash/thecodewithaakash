# Aakash Saha

**Backend Engineer**

Delhi, India · [LinkedIn](https://www.linkedin.com/in/aakashsaha-ks/) · [GitHub](https://github.com/thecodewithaakash)

## Professional Summary

Backend engineer with 18 months of freelance full-stack experience in fintech. Built REST APIs with Node.js and Express.js, optimized MongoDB queries, and integrated AI into chat applications and developer tools.

## Technical Skills

- **Backend** — TypeScript, JavaScript, Node.js, Express.js, HTTP, REST API design, Server-Sent Events (SSE)
- **Data and security** — MongoDB, Mongoose, indexing, query optimization, JWT authentication, authorization
- **Testing** — Unit tests, integration tests, API contract testing, Supertest, Vitest, Playwright, Node.js test runner
- **Delivery** — Git, GitHub Actions, CI/CD pipelines, Docker, AWS, Redis, BullMQ
- **Applied AI integrations** — LangChain, LangGraph, tool calling, Zod, OpenAI-compatible APIs, MCP

## Professional Experience

### Full Stack Engineer (Freelance)

Financial services project through Poojitha KM · Remote · Sep 2024 – Mar 2026

- Indexed frequently accessed MongoDB data, reducing query response time by 25%.
- Automated CI/CD pipelines with GitHub Actions, shortening deployment cycles by 20%.
- Reduced application load time by 20% through code splitting, lazy loading, and caching.
- Implemented end-to-end tests for the fintech application using Playwright.
- Led code and design reviews and maintained technical documentation for the engineering team.

## Projects

### [Downbot](https://github.com/thecodewithaakash/downbot) · Streaming Chat API

- Built three Express.js endpoints with owner-only chat history, JWT refresh token rotation and login rate limiting. Indexed MongoDB messages by conversation and creation time.
- Cached each user’s conversation list in Redis for 60 seconds. Used a [BullMQ message queue](https://github.com/thecodewithaakash/downbot/blob/main/backend/src/services/conversationCache.js) to refresh lists after new chats and retry failed jobs with exponential backoff.
- Streamed LangChain responses over SSE. Wrote [7 API contract tests](https://github.com/thecodewithaakash/downbot/blob/main/backend/test/auth.contract.test.js) with Zod and Supertest across five authentication endpoints. **All [26 backend](https://github.com/thecodewithaakash/downbot/tree/main/backend/test) and 19 frontend tests passed.**

### [AI Coding Assistant CLI](https://github.com/thecodewithaakash/ai-coding-assistant-cli) · Node.js and LangGraph

- Routed requests across five file tools, validated inputs with Zod, and required approval before writing files. Streamed NVIDIA Nemotron responses through an OpenAI-compatible API.
- All four workspace tests passed, covering path restrictions, file operations, and input validation.

## Open Source Achievements

### Open Agent · TypeScript Contributor

[GitHub fork](https://github.com/thecodewithaakash/open-agent) · [Merged PR #315](https://github.com/ankurdotio/open-agent/pull/315)

- Contributed a TypeScript tool that combines two third-party APIs from Open-Meteo to report sunrise, sunset, and daylight duration in local time. Verified regional matches to avoid returning results for the wrong city.
- Added 18 unit tests covering location matching, timeouts, and incomplete forecasts. All 347 server tests passed before the maintainers merged the change.

## Education

**Bachelor of Computer Applications** · Chandigarh University · Expected Jul 2027 · GPA 8.5/10
