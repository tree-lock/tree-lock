<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:41B883,100:7C3AED&text=Hi%2C%20I%27m%20Tree&fontColor=ffffff&fontSize=50&fontAlignY=36&desc=AI%20Applications%20%C2%B7%20Full-Stack%20TypeScript&descSize=18&descAlignY=58&animation=fadeIn" alt="Hi, I'm Tree — AI applications and full-stack TypeScript" />
</p>

<p align="center"><strong>English</strong> · <a href="https://github.com/tree-lock/tree-lock/blob/main/README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="mailto:xmolan0718@gmail.com"><img src="https://img.shields.io/badge/Email-xmolan0718%40gmail.com-41B883?style=flat-square&logo=gmail&logoColor=white" alt="Email Tree at xmolan0718@gmail.com" /></a>
  <img src="https://komarev.com/ghpvc/?username=tree-lock&style=flat-square&color=7C3AED&label=Profile+Views" alt="profile views" />
  <img src="https://img.shields.io/github/stars/tree-lock?style=flat-square&color=41B883&label=Total+Stars&logo=github" alt="stars" />
  <img src="https://img.shields.io/github/followers/tree-lock?style=flat-square&color=7C3AED&label=Followers&logo=github" alt="followers" />
</p>

I'm **Tree**, a frontend-focused full-stack engineer with **5 years of software development experience**. I build AI chat and storytelling tools in **TypeScript**, using **React, Next.js and Node.js** for the web and **React Native** for iOS and Android. The product supports eight languages.

## Recent work

- **Streaming chat.** I built a Next.js server layer that checks access, streams replies over Server-Sent Events (SSE) and passes cancellations upstream. If the connection drops, the client checks the conversation history and resumes the reply without resending the prompt or erasing text already on screen.
- **Long conversations.** I implemented a virtualized message list for both one-on-one and group chats. It keeps the reader’s place as older messages load above and new replies stream in below.
- **React Native on iOS and Android.** On Android, I tuned FlashList’s row height estimates for text, images and video to reduce jumps as chats load. On iOS, I fixed a layout issue that let the keyboard cover the text field when users switched input methods.
- **Image and video generation.** I added retry and recovery flows for media generation and batched status checks. With five images generating at once, the browser made **81% fewer polling requests** in 60 seconds (105 down to 20). These are medians from three local Playwright runs against a production build with a simulated backend.
- **Cross-tab notifications.** I used Web Locks and BroadcastChannel so tabs signed in to the same account can share one notification stream. If the tab holding the connection closes, another takes over.

## Selected projects

| Project | What it does |
| --- | --- |
| [intelligent-doc-qa](https://github.com/tree-lock/intelligent-doc-qa) | A document Q&A app using retrieval-augmented generation (RAG) with React, FastAPI and LangChain. It retrieves relevant passages and streams answers to follow-up questions. |
| [mini-openclaw](https://github.com/tree-lock/mini-openclaw) | A TypeScript CLI that saves full chat history locally and loads a short summary into the next session. |
| [once-init](https://github.com/tree-lock/once-init) | A TypeScript library that lets concurrent callers share the result of one async operation. |
| [ppt-online](https://github.com/tree-lock/ppt-online) | A React slide editor with inline editing, live previews and export to a standalone HTML presentation. |
| [cursor-agent-ops](https://github.com/tree-lock/cursor-agent-ops) | A Cursor workspace with MCP tools for browser automation and repeatable workflows for exporting and rolling back changes. |
| [bury](https://github.com/tree-lock/bury) | A browser analytics library for tracking clicks, navigation and API calls through a shared configuration. |

## How I work

I use **Codex, Claude Code and Cursor** to explore designs and draft code. I review the changes, write Node.js tests and run **Playwright** regressions across desktop and mobile layouts.

One test switches chats while the AI is preparing a reply, then simulates a reconnect that picks up a message from another device. It checks that the original reply resumes, the unrelated message stays hidden and the prompt goes out only once.

## Other tools and interests

- **Web and mobile** · Vue, Nuxt, React Native, FlashList, TanStack Query, Tailwind CSS, Vite
- **Backend and data** · NestJS, Express, Bun, PostgreSQL, MySQL, MongoDB, Redis, Prisma, Drizzle, tRPC
- **Delivery** · Docker, Linux, GitHub Actions, Vercel, AWS
- **Outside work** · Solidity and Foundry, smart home automation, building PCs

[Email me](mailto:xmolan0718@gmail.com) · [More projects](https://github.com/tree-lock?tab=repositories)
