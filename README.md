<h1 align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&amp;color=0:13B3C5,16:175595,50:0D245B,84:253EA8,100:7D5ADD&amp;height=198&amp;text=AI%20%26amp%3B%20Full-Stack%20Developer&amp;fontSize=55&amp;fontColor=FFFFFF&amp;fontAlignY=42&amp;desc=SaaS%20platforms%20%20%C2%B7%20%20Internal%20tools%20%20%C2%B7%20%20Automation&amp;descSize=23&amp;descAlignY=66" width="100%" alt="AI &amp; Full-Stack Developer · SaaS platforms, internal tools, and automation">
</h1>

<p align="center">
  I’ve spent <strong>10+ years building web applications</strong> for startups and businesses.<br>
  I build AI features that help teams search documents, answer questions, and automate routine work.
</p>

<p align="center">
  <a href="#what-i-build">Projects</a> ·
  <a href="#ai-in-practice">AI example</a> ·
  <a href="#tech-stack">Stack</a> ·
  <a href="#how-i-work">Approach</a>
</p>

## What I build

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://api.iconify.design/ph/chat-circle-dots-duotone.svg?color=%230D9488&amp;width=36" width="36" height="36" alt=""><br>
      <strong>Support chatbots</strong><br>
      Customers get answers in chat based on the company’s own help articles.
    </td>
    <td width="50%" valign="top">
      <img src="https://api.iconify.design/ph/file-magnifying-glass-duotone.svg?color=%232582DE&amp;width=36" width="36" height="36" alt=""><br>
      <strong>Document Q&amp;A</strong><br>
      Teams ask questions about uploaded files to find a clause, a date, or a policy.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://api.iconify.design/ph/identification-card-duotone.svg?color=%238B5CF6&amp;width=36" width="36" height="36" alt=""><br>
      <strong>Résumé analysis</strong><br>
      Candidates see how their résumé matches a job posting and what to revise.
    </td>
    <td width="50%" valign="top">
      <img src="https://api.iconify.design/ph/squares-four-duotone.svg?color=%234F7DEA&amp;width=36" width="36" height="36" alt=""><br>
      <strong>SaaS dashboards</strong><br>
      Admins manage accounts, permissions, and payments from a single dashboard.
    </td>
  </tr>
</table>

## AI in practice

> If I switch plans today, when does the change take effect?

A support chatbot might find an article about *how* to switch plans. Before it replies, it needs to check whether the article also says *when* the change takes effect.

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

<details>
<summary><strong>How I’d build this with RAG</strong></summary>

I’d use **retrieval-augmented generation (RAG)** to ground the reply in the company’s help articles.

1. **Index the help articles.** Split each article into passages and store an embedding alongside the text and its source.
2. **Find the relevant policy.** Use vector search to match “switch plans” with passages about “subscription changes,” even when the wording differs.
3. **Check the evidence.** Ask the model to identify the sentence that establishes the effective date. If it finds one, draft a reply with a link to the article. Otherwise, pass the question and the retrieved passages to a support agent.

</details>

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,angular,tailwind" alt="TypeScript, JavaScript, React, Next.js, Angular, Tailwind CSS">
  <img src="https://skillicons.dev/icons?i=python,nodejs,postgres,supabase,docker,githubactions" alt="Python, Node.js, PostgreSQL, Supabase, Docker, GitHub Actions">
</p>

| Area | Tools and technologies |
| :--- | :--- |
| **AI** | `OpenAI API` `Anthropic API` `LangChain` `Embeddings` `Vector search` |
| **Frontend** | `React` `Next.js` `Angular` `TypeScript` `JavaScript` `HTML` `CSS` `Tailwind CSS` |
| **Backend** | `Python` `Node.js` `Express.js` `REST APIs` |
| **Data** | `PostgreSQL` `Supabase` `Prisma` |
| **Delivery** | `Docker` `GitHub Actions` `CI/CD` `Vercel` `Netlify` |

## How I work

I design responsive interfaces, build the APIs and databases behind them, and handle cloud deployment. I keep clients updated throughout development and stay involved after launch to fix issues and improve performance.

I’m especially interested in **AI agents** that automate workflows across multiple tools and APIs.
