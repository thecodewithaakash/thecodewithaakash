# Aakash Saha

**Backend Engineer · TypeScript, Node.js, Express, MongoDB**

I build APIs for applications where access control and response time matter. On a fintech project, I cut MongoDB query response time by **25%** by indexing frequently queried data. I also automated deployments with GitHub Actions and added Playwright regression tests.

[Connect on LinkedIn](https://www.linkedin.com/in/aakashsaha-ks/) · Open to backend engineering roles

## Backend projects

### [Skyra](https://github.com/thecodewithaakash/skyra-server) · Product catalog API

Anyone can browse products. Creating, editing and deleting listings requires a seller account. The Express middleware checks the seller role before processing uploads and limits each request to five images of up to 1 MB each.

[Follow a product request](https://github.com/thecodewithaakash/skyra-server/blob/main/src/routes/product.routes.js) · [Review input validation](https://github.com/thecodewithaakash/skyra-server/blob/main/src/validators/product.validator.js)

### [Students API](https://github.com/thecodewithaakash/go-students-api) · Go and SQLite

I used Go’s standard HTTP library to build endpoints for creating, listing and retrieving student records. A storage interface separates the HTTP handlers from SQLite.

[See the server setup](https://github.com/thecodewithaakash/go-students-api/blob/main/cmd/students-api/main.go) · [Inspect the storage interface](https://github.com/thecodewithaakash/go-students-api/blob/main/internal/storage/storage.go)

## Applied AI integrations

**Downbot** — I streamed model responses over Server-Sent Events using LangChain and Groq. The client displays partial replies separately from completed messages. The API restricts conversation reads to the owner and rotates JWT refresh tokens.

**Coding assistant CLI** — I used LangGraph to route requests across three file tools. Zod validates tool inputs, and the CLI asks for approval before writing files.