<p align="center">
  <a href="https://github.com/LuckyMan5110"><img src="https://avatars.githubusercontent.com/u/98742466?v=4" width="25%" alt=""><img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:101929,65:112842,100:293353&amp;height=285&amp;text=%26lt%3BCodeChef%20%2F%26gt%3B&amp;fontColor=68EAFF&amp;fontSize=88&amp;fontAlignY=41&amp;desc=%40LuckyMan5110&amp;descSize=38&amp;descAlignY=71&amp;fontFamily=monospace" width="75%" alt="CodeChef · @LuckyMan5110"></a>
</p>

<h1 align="center">Hello from my desk&nbsp;<img src="https://api.iconify.design/fluent-emoji/waving-hand.svg?width=36" width="36" alt="👋"></h1>

<p align="center">
  I’m an <strong>AI &amp; full-stack developer</strong> with <strong>10+ years</strong> of experience building for the web.<br>
  I build SaaS platforms and internal tools that help teams spend less time on repetitive work.
</p>

<p align="center">
  <a href="#what-i-build"><img alt="Projects" src="https://img.shields.io/badge/Projects-6D4BC3?style=for-the-badge"></a>
  <a href="#my-toolkit"><img alt="Toolkit" src="https://img.shields.io/badge/Toolkit-206AA5?style=for-the-badge"></a>
  <a href="#how-i-work"><img alt="Process" src="https://img.shields.io/badge/Process-087F77?style=for-the-badge"></a>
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
  <img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-0E756F?style=flat-square">
  <img alt="Anthropic API" src="https://img.shields.io/badge/Anthropic%20API-AA5236?style=flat-square">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-484196?style=flat-square">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-185C96?style=flat-square">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,angular,tailwind,vercel" alt="TypeScript, React, Next.js, Angular, Tailwind CSS, Vercel">
  <img src="https://skillicons.dev/icons?i=python,nodejs,postgres,supabase,docker,githubactions" alt="Python, Node.js, PostgreSQL, Supabase, Docker, GitHub Actions">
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
  I design the interface, build the APIs and database, and handle cloud deployment.<br>
  I share progress as I go and stay involved after launch to fix issues and improve performance.
</p>

<p align="center">
  <img src="https://api.iconify.design/fluent-emoji/hot-beverage.svg?width=42" width="42" alt=""><br>
  <strong>Have a project in mind?</strong><br>
  Tell me about one task your team would love to stop doing by hand.
</p>
