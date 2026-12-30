# Aakash Saha

**Backend Engineer · TypeScript, Node.js, Express, MongoDB**

I build REST APIs and integrate AI into web applications and developer tools. On a fintech application, I reduced MongoDB query response time by **25%** by indexing frequently accessed data.

[LinkedIn](https://www.linkedin.com/in/aakashsaha-ks/) · Open to backend engineering roles

## Engineering case studies

### [Downbot](https://github.com/thecodewithaakash/downbot)

A chat application that streams responses while keeping conversation history private to each user.

- Built three Express endpoints with ownership checks for conversation reads, JWT refresh token rotation, and MongoDB indexes for ordered message retrieval.
- Streamed Groq responses through LangChain and Server-Sent Events. The client keeps partial replies separate from completed messages.
- Ran 19 frontend tests covering stream parsing, session refresh, and chat rendering.

### [AI Coding Assistant CLI](https://github.com/thecodewithaakash/ai-coding-assistant-cli)

A terminal assistant that can inspect local files and propose edits. Users approve each write before it runs.

- Routed requests across three file tools with LangGraph and validated tool inputs with Zod.
- Streamed NVIDIA Nemotron responses through an OpenAI-compatible API across multiple turns.