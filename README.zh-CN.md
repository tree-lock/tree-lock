<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:41B883,100:7C3AED&text=Hi%2C%20I%27m%20Tree&fontColor=ffffff&fontSize=50&fontAlignY=36&desc=AI%20Applications%20%C2%B7%20Full-Stack%20TypeScript&descSize=18&descAlignY=58&animation=fadeIn" alt="你好，我是 Tree，专注 AI 应用与 TypeScript 全栈开发" />
</p>

<p align="center"><a href="https://github.com/tree-lock/tree-lock/blob/main/README.md">English</a> · <strong>简体中文</strong></p>

<p align="center">
  <a href="mailto:xmolan0718@gmail.com"><img src="https://img.shields.io/badge/Email-xmolan0718%40gmail.com-41B883?style=flat-square&logo=gmail&logoColor=white" alt="联系 Tree · xmolan0718@gmail.com" /></a>
  <img src="https://komarev.com/ghpvc/?username=tree-lock&style=flat-square&color=7C3AED&label=Profile+Views" alt="主页访问量" />
  <img src="https://img.shields.io/github/stars/tree-lock?style=flat-square&color=41B883&label=Total+Stars&logo=github" alt="项目获星总数" />
  <img src="https://img.shields.io/github/followers/tree-lock?style=flat-square&color=7C3AED&label=Followers&logo=github" alt="关注者" />
</p>

我是 **Tree**，一名偏前端的全栈工程师，有 **5 年开发经验**，主力语言是 TypeScript。我参与开发的 AI 对话与故事创作工具支持 8 种语言。Web 端主要用 **React、Next.js 和 Node.js**，iOS 和 Android 端用 **React Native**。

## 近期工作

- **流式对话与断线恢复** · 在 Next.js 服务端实现访问权限校验、SSE 流式转发和取消信号传递。断线后，客户端先核对会话历史，再续接回复，保留已显示的文字，避免重复发送用户输入。
- **长对话滚动体验** · 为单聊和群聊实现虚拟消息列表。用户上滑翻阅历史时，列表顶部加载旧消息、底部逐字显示新回复，都能保持当前阅读位置。
- **React Native 跨平台开发** · 在 Android 上为文字、图片和视频消息分别估算行高，减少 FlashList 首次加载时的跳动。在 iOS 上修复切换输入法后键盘遮挡输入框的问题。
- **图片与视频生成** · 完善生成任务的重试和恢复流程，合并状态轮询。5 张插画同时生成时，浏览器 60 秒内的轮询请求从 **105 次降至 20 次，减少约 81%**。这是使用本地生产构建和模拟后端，分别运行 3 轮 Playwright 测试所得的中位数。
- **跨标签页通知** · 用 Web Locks 和 BroadcastChannel 让同一账号的多个标签页共享一条通知连接。持有连接的标签页关闭后，其他标签页可以接管。

## 精选项目

| 项目 | 功能与实现 |
| --- | --- |
| [intelligent-doc-qa](https://github.com/tree-lock/intelligent-doc-qa) | 基于 React、FastAPI 和 LangChain 的文档问答工具。通过检索增强生成（RAG）查找相关段落，支持流式回答和多轮追问。 |
| [mini-openclaw](https://github.com/tree-lock/mini-openclaw) | 用 TypeScript 编写的命令行聊天工具。完整对话保存在本地，新会话只加载历史摘要，减少上下文占用。 |
| [once-init](https://github.com/tree-lock/once-init) | TypeScript 异步工具库。多个调用方可以共享同一次异步操作的结果，避免重复请求。 |
| [ppt-online](https://github.com/tree-lock/ppt-online) | React 幻灯片编辑器，支持直接编辑、实时预览，以及导出可独立放映的 HTML 文件。 |
| [cursor-agent-ops](https://github.com/tree-lock/cursor-agent-ops) | 在 Cursor 中通过 MCP 工具自动操作浏览器，整理了可复用的成果导出和回滚流程。 |
| [bury](https://github.com/tree-lock/bury) | 浏览器端埋点库，通过统一配置采集点击、路由跳转和接口调用等事件。 |

## 我如何使用 AI 开发

我用 **Codex、Claude Code 和 Cursor** 推敲技术方案、起草代码，逐项审查改动、编写 Node.js 测试，并用 **Playwright** 验证桌面端和移动端的交互。

为了防止跨设备串消息，我写了一个回归用例，模拟用户在等待 AI 回复时切换会话，返回重连时又收到另一台设备的消息。测试会验证原会话能继续接收回复、无关消息不会混入，并且用户输入只发送一次。

## 其他技术与兴趣

- **Web 与移动端** · Vue、Nuxt、React Native、FlashList、TanStack Query、Tailwind CSS、Vite
- **后端与数据** · NestJS、Express、Bun、PostgreSQL、MySQL、MongoDB、Redis、Prisma、Drizzle、tRPC
- **部署与交付** · Docker、Linux、GitHub Actions、Vercel、AWS
- **业余兴趣** · Solidity 与 Foundry、智能家居自动化、组装电脑

[邮件联系](mailto:xmolan0718@gmail.com) · [更多项目](https://github.com/tree-lock?tab=repositories)
