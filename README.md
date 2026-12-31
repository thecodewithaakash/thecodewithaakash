# Aakash Saha

**Backend Engineer · TypeScript, Node.js, Express, MongoDB**

I build REST APIs and integrate AI into web applications and developer tools. On a fintech application, I reduced MongoDB query response time by **25%** by indexing frequently accessed data.

[LinkedIn](https://www.linkedin.com/in/aakashsaha-ks/) · Open to backend engineering roles

## Selected work

### [Downbot](https://github.com/thecodewithaakash/downbot)

A chat application that streams responses while keeping conversation history private to each user.

- Built three Express endpoints with ownership checks for conversation reads, JWT refresh token rotation, and MongoDB indexes for ordered message retrieval.
- Streamed model responses through LangChain and Server-Sent Events. The client keeps partial replies separate from completed messages.
- Added [7 API contract tests](https://github.com/thecodewithaakash/downbot/blob/main/backend/test/auth.contract.test.js) with Zod and Supertest to verify response schemas, status codes and cookie settings across 5 authentication endpoints.
- **All 41 tests passed** (22 backend, including the 7 contract tests, and 19 frontend).

### [AI Coding Assistant CLI](https://github.com/thecodewithaakash/ai-coding-assistant-cli)

A terminal assistant that can inspect local files and propose edits. Users approve each write before it runs.

- Routed requests across five file tools with LangGraph and validated tool inputs with Zod.
- Streamed NVIDIA Nemotron responses through an OpenAI-compatible API across multiple turns.

### [Open Agent](https://github.com/thecodewithaakash/open-agent) · Open-source contribution

I added a TypeScript tool that looks up sunrise, sunset and daylight duration using Open-Meteo. It preserves local times and checks location matches to avoid returning results for the wrong city. I added 18 tests covering lookups, timeouts and incomplete forecasts.

[Merged pull request #315](https://github.com/ankurdotio/open-agent/pull/315) · [Review the implementation and tests](https://github.com/ankurdotio/open-agent/pull/315/files)
