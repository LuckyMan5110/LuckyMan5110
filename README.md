<p align="center">
  <img src="https://i.postimg.cc/6Wpx2Qvz/Code-Chef-Software-AI-Engineer.png" width="100%" alt="CodeChef — Software &amp; AI Engineer">
</p>

<h1 align="center">Hello from my desk&nbsp;<img src="https://api.iconify.design/fluent-emoji/waving-hand.svg?width=36" width="36" alt="👋"></h1>

<p align="center">
  I’m a <strong>Software &amp; AI Engineer</strong> with <strong>10+ years</strong> of experience building web applications.<br>
  I build SaaS platforms and AI tools for document search, customer support, and workflow automation.
</p>

<p align="center">
  <a href="https://github.com/LuckyMan5110#user-content-what-i-build"><img alt="Projects" src="https://img.shields.io/badge/Projects-6D4BC3?style=for-the-badge"></a>
  <a href="https://github.com/LuckyMan5110#user-content-my-toolkit"><img alt="Toolkit" src="https://img.shields.io/badge/Toolkit-206AA5?style=for-the-badge"></a>
  <a href="https://github.com/LuckyMan5110#user-content-how-i-work"><img alt="Process" src="https://img.shields.io/badge/Process-087F77?style=for-the-badge"></a>
</p>

<h2 align="center">What I build</h2>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://api.iconify.design/fluent-emoji/robot.svg?width=64" width="64" alt=""><br>
      <strong>Support assistants</strong><br>
      Give customers answers in chat using the guides your team already writes.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://api.iconify.design/fluent-emoji/books.svg?width=64" width="64" alt=""><br>
      <strong>Document Q&amp;A</strong><br>
      Upload a contract, ask “When can we renew?” and find the relevant clause.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://api.iconify.design/fluent-emoji/memo.svg?width=64" width="64" alt=""><br>
      <strong>Résumé reviews</strong><br>
      Compare a résumé with a job posting and see which experience to highlight.
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://api.iconify.design/fluent-emoji/bar-chart.svg?width=64" width="64" alt=""><br>
      <strong>SaaS dashboards</strong><br>
      Manage billing, invite team members, and control who can access each feature.
    </td>
  </tr>
</table>

<details align="center">
<summary><strong>See how the AI assistant works</strong></summary>
<div align="left">

> If I switch plans today, when does the new price take effect?

A help article might explain *how* to change plans without saying *when* the new price applies. That distinction matters when someone is about to spend money.

Here’s how I’d handle that question with **retrieval-augmented generation (RAG)**.

1. **Index the guides.** Split help articles into passages and save each passage with its source and embedding.
2. **Find the policy.** Use vector search to match “switch plans” with related phrases like “subscription changes.”
3. **Check the date.** If the policy gives a clear answer, draft a reply with a link to the source. If it doesn’t, send the question and the relevant articles to a support agent so the customer doesn’t have to start over.

```mermaid
flowchart LR
    S("Find the<br/>billing policy") --> C{"Timing<br/>clear?"}
    C -->|Yes| R(Draft a reply)
    C -->|No| H(Ask an agent)

    classDef input fill:#10243D,stroke:#60A5FA,color:#DBEAFE,stroke-width:2px
    classDef check fill:#292350,stroke:#A78BFA,color:#EDE9FE,stroke-width:2px
    classDef answer fill:#0D3536,stroke:#2DD4BF,color:#CCFBF1,stroke-width:2px
    classDef human fill:#422812,stroke:#FBBF24,color:#FEF3C7,stroke-width:2px
    class S input
    class C check
    class R answer
    class H human
```

</div>
</details>

<h2 align="center">My toolkit</h2>

<p align="center">
  <a href="https://developers.openai.com/api/docs"><img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-0E756F?style=flat-square"></a>
  <a href="https://platform.claude.com/docs/en/api/overview"><img alt="Anthropic API" src="https://img.shields.io/badge/Anthropic%20API-AA5236?style=flat-square"></a>
  <a href="https://docs.langchain.com/oss/python/langchain/overview"><img alt="LangChain" src="https://img.shields.io/badge/LangChain-484196?style=flat-square"></a>
  <a href="https://aws.amazon.com/what-is/retrieval-augmented-generation/"><img alt="RAG" src="https://img.shields.io/badge/RAG-185C96?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://www.typescriptlang.org/docs/"><img src="https://skillicons.dev/icons?i=ts" width="48" height="48" alt="TypeScript"></a>
  <a href="https://react.dev/learn"><img src="https://skillicons.dev/icons?i=react" width="48" height="48" alt="React"></a>
  <a href="https://nextjs.org/docs"><img src="https://skillicons.dev/icons?i=nextjs" width="48" height="48" alt="Next.js"></a>
  <a href="https://angular.dev/overview"><img src="https://skillicons.dev/icons?i=angular" width="48" height="48" alt="Angular"></a>
  <a href="https://tailwindcss.com/docs/installation/using-vite"><img src="https://skillicons.dev/icons?i=tailwind" width="48" height="48" alt="Tailwind CSS"></a>
  <a href="https://vercel.com/docs"><img src="https://skillicons.dev/icons?i=vercel" width="48" height="48" alt="Vercel"></a>
  <a href="https://docs.python.org/3/"><img src="https://skillicons.dev/icons?i=python" width="48" height="48" alt="Python"></a>
  <a href="https://nodejs.org/learn/getting-started/introduction-to-nodejs"><img src="https://skillicons.dev/icons?i=nodejs" width="48" height="48" alt="Node.js"></a>
  <a href="https://www.postgresql.org/docs/"><img src="https://skillicons.dev/icons?i=postgres" width="48" height="48" alt="PostgreSQL"></a>
  <a href="https://supabase.com/docs"><img src="https://skillicons.dev/icons?i=supabase" width="48" height="48" alt="Supabase"></a>
  <a href="https://docs.docker.com/"><img src="https://skillicons.dev/icons?i=docker" width="48" height="48" alt="Docker"></a>
  <a href="https://docs.github.com/en/actions"><img src="https://skillicons.dev/icons?i=githubactions" width="48" height="48" alt="GitHub Actions"></a>
</p>

<details align="center">
<summary><strong>View the full tech stack</strong></summary>

| Area | Tools and technologies |
| :--- | :--- |
| **AI** | `OpenAI API` `Anthropic API` `LangChain` `AI agents` `RAG` `Embeddings` `Vector search` |
| **Frontend** | `React` `Next.js` `Angular` `TypeScript` `JavaScript` `HTML` `CSS` `Tailwind CSS` |
| **Backend** | `Python` `Node.js` `Express.js` `REST APIs` |
| **Data** | `PostgreSQL` `Supabase` `Prisma` |
| **Delivery** | `Docker` `GitHub Actions` `CI/CD` `Vercel` `Netlify` |

</details>

<h2 align="center">How I work</h2>

<p align="center">
  I design the interface, build the APIs and database, and deploy the software to the cloud.<br>
  For AI features, I check whether the answers match the source material and when a person should step in.<br>
  I share progress throughout development and stay involved after launch to fix issues and improve performance.
</p>

<p align="center">
  <img src="https://api.iconify.design/fluent-emoji/hot-beverage.svg?width=42" width="42" alt=""><br>
  <strong>Have a project in mind?</strong><br>
  Tell me about one task your team would love to stop doing by hand.
</p>
