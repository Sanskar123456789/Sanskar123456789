<img src="assets/header.svg" width="100%" alt="Sanskar Agarwal, full stack engineer at Lloyds Technology Centre">

<p>
<img src="https://img.shields.io/badge/TypeScript-2b44e0?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-2b44e0?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/Next.js-2b44e0?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/Node.js-2b44e0?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-2b44e0?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/SQL_Server-2b44e0?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="Microsoft SQL Server">
<img src="https://img.shields.io/badge/MongoDB-2b44e0?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Angular-2b44e0?style=flat-square&logo=angular&logoColor=white" alt="Angular">
<img src="https://img.shields.io/badge/Svelte-2b44e0?style=flat-square&logo=svelte&logoColor=white" alt="Svelte">
<img src="https://img.shields.io/badge/Google_Cloud-2b44e0?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
</p>

I'm a full stack engineer with nearly 4 years of experience. At Lloyds Technology Centre I build ETL pipelines on SQL Server, CI/CD pipelines and accessible components for the bank's React design system. Before that I built APIs and frontends at Mobius by Gaian and Navtech.

**[Portfolio](https://portfolio-xi-azure-99.vercel.app/)** · **[LinkedIn](https://www.linkedin.com/in/sanskar-agarwal-96654022b/)** · **[Email](mailto:sanskar.nav02@gmail.com)**

Open to relocating to the Netherlands, Germany, Singapore or the UAE.

## Career

<img src="assets/timeline.svg" width="100%" alt="Career timeline: Navtech Feb 2023 to Oct 2024, Mobius by Gaian Oct 2024 to Nov 2025, Lloyds Technology Centre Nov 2025 to present">

<details>
<summary><b>Lloyds Technology Centre</b>, Software Engineer II · Nov 2025 to present</summary>
<br>

- Built ETL pipeline features on Microsoft SQL Server (T-SQL) for financial data, with validation and audit trails, reducing processing errors by **~25%**
- Built CI/CD pipelines with SonarQube and automated test gates, improving deployment reliability by **~40%**
- Built **10+** WCAG 2.1 AA components in Interstellar, Lloyds' React design system, at **85%+** test coverage

</details>

<details>
<summary><b>Mobius by Gaian</b>, Full Stack Engineer · Oct 2024 to Nov 2025</summary>
<br>

- Published and maintained versioned Node.js packages used across the platform
- Led R&D on a custom JavaScript UI framework, cutting bundle size by **~90%** compared with Svelte
- Led a team of **4** engineers through sprint planning and code reviews

</details>

<details>
<summary><b>Navtech</b>, Software Engineer · Feb 2023 to Oct 2024</summary>
<br>

- Built REST APIs and WebSocket endpoints in Node.js and Express for an applicant tracking system
- Built its Next.js frontend from scratch, improving page load speed by **~40%**
- Worked on Angular client apps: RetroTax and PDX

</details>

## Languages

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sanskar123456789&langs_count=6&bg_color=f7f7f5&title_color=2b44e0&text_color=15181e&hide_border=true&border_radius=12&card_width=420&custom_title=Languages%20in%20my%20public%20repos" alt="Languages in my public repos: TypeScript, JavaScript, HTML, Java, SCSS, CSS">

## Featured projects

### [BankMCP](https://github.com/Sanskar123456789/bank-mcp)

A proof of concept for banking through an AI assistant. A REST API on SQLite exposes four MCP tools (log in, check balance, transfer, log out) to a Llama 3.2 model running locally through Ollama. Customers chat to check balances and move money; every transfer waits for their confirmation, uses an idempotency key and runs atomically. Passwords go to the bank API, never to the model.

```mermaid
sequenceDiagram
    participant C as Customer
    participant B as Chatbot
    participant L as Llama 3.2 (Ollama, local)
    participant M as Bank MCP server
    participant A as Bank REST API + SQLite
    C->>B: Transfer $25 to my other account
    B->>L: Message + available tools
    L->>B: Call transfer_money
    B->>C: Confirmation card
    C->>B: Confirm
    B->>M: transfer_money (idempotency key)
    M->>A: POST /accounts/:id/transfers
    A-->>C: Updated balance
```

### [rag](https://github.com/Sanskar123456789/rag)

A retrieval-augmented generation pipeline built from scratch in Node.js. It splits documents into chunks, embeds them locally with Ollama, finds the chunks closest to a question, and answers with citations to the source files.

<a href="https://github.com/Sanskar123456789/rag"><img src="assets/rag.svg" width="100%" alt="Animation of the RAG pipeline: chunk, embed, retrieve, answer"></a>

<details>
<summary>What I learned building it</summary>
<br>

- Retrieval quality matters more than the model: a confident wrong answer usually means the wrong chunks were retrieved
- Chunk boundaries matter: cutting mid-sentence quietly degrades everything downstream
- Embedding models often need query and document prefixes to perform well

</details>
