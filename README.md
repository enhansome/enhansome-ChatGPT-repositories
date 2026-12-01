# awesome-ChatGPT-repositories with stars

<p align="center">
  <img src="assets/logo.png" alt="awesome-ChatGPT-repositories" width="640">
</p>

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) ⭐ 545,665 | 🐛 102 | 📅 2026-09-02
[![Hugging Face Spaces](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Spaces-blue)](https://huggingface.co/spaces/taishi-i/awesome-ChatGPT-repositories-search)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![CC0](http://i.creativecommons.org/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)
[![RRs](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/taishi-i/awesome-ChatGPT-repositories/pulls)

A curated list of resources dedicated to open source GitHub repositories related to [ChatGPT](https://openai.com/blog/chatgpt).
A tool for searching these repositories is [available](https://huggingface.co/spaces/taishi-i/awesome-ChatGPT-repositories-search) on Hugging Face Spaces.

Your contributions are always welcome! Before contributing, please read [the guidelines](https://github.com/taishi-i/awesome-ChatGPT-repositories/blob/main/contributing.md).

## Claude Code & Codex Skill

Search 2,500+ curated repositories directly from Claude Code or Codex — no browser needed, just describe what you're looking for. Both tools use the same skill and the same bundled data.

* **Find tools by topic** — RAG frameworks, agent libraries, chatbot UIs, CLI tools, and more
* **Filter by category or language** — narrow results to a specific category (e.g. `CLIs`, `NLP`) or programming language
* **Multilingual queries** — search in Japanese, Chinese, Korean, or any language
* **Scored results** — ranked by relevance, star count, and project quality

### Claude Code

Run these commands inside Claude Code:

```
/plugin marketplace add taishi-i/awesome-ChatGPT-repositories
/plugin install awesome-chatgpt-search@awesome-chatgpt-repositories
/reload-plugins
```

Usage:

```
/awesome-chatgpt-search:search RAG retrieval
/awesome-chatgpt-search:search category:CLIs agent
/awesome-chatgpt-search:search language:Python langchain
/awesome-chatgpt-search:search fine-tuning lora peft
/awesome-chatgpt-search:search list categories
```

### Codex

Run these commands in your terminal, then start a new Codex session:

```
codex plugin marketplace add taishi-i/awesome-ChatGPT-repositories
codex plugin add awesome-chatgpt-search@awesome-chatgpt-repositories
```

Usage — mention the skill with `$` (Codex can also pick it up on its own when you ask for repositories):

```
$awesome-chatgpt-search:search RAG retrieval
$awesome-chatgpt-search:search category:CLIs agent
$awesome-chatgpt-search:search language:Python langchain
$awesome-chatgpt-search:search fine-tuning lora peft
$awesome-chatgpt-search:search list categories
```

### Other agents (npx skills)

Run this command in your terminal. It works with Cursor, Gemini CLI, GitHub Copilot, and [other agents supported by the skills CLI](https://github.com/vercel-labs/skills#supported-agents) ⭐ 41,537 | 🐛 812 | 🌐 TypeScript | 📅 2026-12-01, as well as Claude Code and Codex:

```
npx skills add taishi-i/awesome-ChatGPT-repositories
```

Usage (in Codex, use `$awesome-chatgpt-search` instead):

```
/awesome-chatgpt-search RAG retrieval
/awesome-chatgpt-search category:CLIs agent
/awesome-chatgpt-search list categories
```

To update, run `npx skills update awesome-chatgpt-search`. You don't need this if you have already installed the plugin.

[English](https://github.com/taishi-i/awesome-ChatGPT-repositories/blob/main/docs/README.en.md) | [日本語 (Japanese) ](https://github.com/taishi-i/awesome-ChatGPT-repositories/blob/main/docs/README.ja.md) | [繁體中文 (Chinese) ](https://github.com/taishi-i/awesome-ChatGPT-repositories/blob/main/docs/README.zh-hant.md) | [简体中文 (Chinese) ](https://github.com/taishi-i/awesome-ChatGPT-repositories/blob/main/docs/README.zh-hans.md)

## The latest additions 🎉

**Prompts**

* [rea-video](https://github.com/juneyaooo/rea-video) ⭐ 15,198 | 🐛 14 | 🌐 Python | 📅 2026-11-30 - Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。

**Chatbots**

* [nod](https://github.com/n8n-io/nod) ⭐ 5,774 | 🐛 144 | 🌐 TypeScript | 📅 2026-12-01 - Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.

**Browser-extensions**

* [claudian](https://github.com/yishentu/claudian) ⭐ 16,142 | 🐛 37 | 🌐 TypeScript | 📅 2026-12-01 - An Obsidian plugin that embeds Claude Code, Codex and other agents as an AI collaborator in your vault.
* [SkillEvaluator](https://github.com/nvidia/skillevaluator) ⭐ 4,720 | 🐛 43 | 🌐 Python | 📅 2026-12-01 - Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI templates that bring every check to any repository.

**CLIs**

* [rust-anything](https://github.com/erkamyaman/rust-anything) ⭐ 12,281 | 🐛 33 | 🌐 Rust | 📅 2026-12-01 - Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
* [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) ⭐ 4,787 | 🐛 5 | 🌐 Python | 📅 2026-11-29 - Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

**NLP**

* [phonebox](https://github.com/ersinkoc/phonebox) ⭐ 9,641 | 🐛 28 | 🌐 JavaScript | 📅 2026-12-01 - Turn an old Android phone into a customizable desk panel and touch control deck for Windows, Linux and macOS. 124 widgets and 30 templates for system stats, AI coding, media and automation, in 13 languages. USB or paired Wi-Fi. No cloud required.

**Langchain**

* [switch](https://github.com/sandbox-quantum/switch) ⭐ 4,965 | 🐛 609 | 🌐 Python | 📅 2026-12-01 - Open-source AI teammates in Slack, Teams, Discord, Telegram and Mattermost. Bring Claude Code, Codex, Gemini (Antigravity), Cursor, GitHub Copilot or your own agent on any model, and connect them to GitHub, Jira, Notion, Linear, Google Workspace and more. Self-hosted multi-agent orchestration with MCP.

**Others**

* [hyperframes](https://github.com/heygen-com/hyperframes) ⭐ 93,645 | 🐛 326 | 🌐 TypeScript | 📅 2026-12-01 - Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.
* [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) ⭐ 13,181 | 🐛 19 | 🌐 Python | 📅 2026-12-01 - Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.
* [claude-octopus](https://github.com/nyldn/claude-octopus) ⭐ 4,522 | 🐛 3 | 🌐 Shell | 📅 2026-12-01 - Run multiple AI models against the same research, design, or coding task. Surface disagreements before you ship.

*Updated on November 30, 2026* (A total of 2762 repositories listed.)

## Table of contents

* [Awesome-lists](#awesome-lists)
* [Prompts](#prompts)
* [Chatbots](#chatbots)
* [Browser-extensions](#browser-extensions)
* [CLIs](#clis)
* [Reimplementations](#reimplementations)
* [Tutorials](#tutorials)
* [NLP](#nlp)
* [Langchain](#langchain)
* [Unity](#unity)
* [Openai](#openai)
* [Others](#others)

## Awesome-lists

* [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) ⭐ 178,992 | 🐛 103 | 🌐 MDX | 📅 2026-11-30 - This repo includes ChatGPT prompt curation to use ChatGPT better.
* [prompts.chat](https://github.com/f/prompts.chat) ⭐ 178,992 | 🐛 103 | 🌐 MDX | 📅 2026-11-30 - a.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and open source — self-host for your organization with complete privacy.
* [awesome-llm-apps](https://github.com/shubhamsaboo/awesome-llm-apps) ⭐ 146,460 | 🐛 24 | 🌐 Python | 📅 2026-11-29 - Collection of awesome LLM apps with RAG using OpenAI, Anthropic, Gemini and opensource models.
* [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) ⭐ 31,143 | 🐛 1,392 | 📅 2026-08-21 - A list of AI autonomous agents
* [best-of-ml-python](https://github.com/ml-tooling/best-of-ml-python) ⭐ 23,885 | 🐛 63 | 📅 2026-11-26 - 🏆 A ranked list of awesome machine learning Python libraries. Updated weekly.
* [best-of-ml-python](https://github.com/lukasmasuch/best-of-ml-python) ⭐ 23,885 | 🐛 63 | 📅 2026-11-26 - 🏆 A ranked list of awesome machine learning Python libraries. Updated weekly.
* [awesome-free-chatgpt](https://github.com/lilittlecat/awesome-free-chatgpt) ⭐ 21,396 | 🐛 131 | 🌐 Python | 📅 2025-06-23 - 🆓免费的 ChatGPT 镜像网站列表，持续更新。List of free ChatGPT mirror sites, continuously updated.
* [Memori](https://github.com/memorilabs/memori) ⭐ 17,838 | 🐛 62 | 🌐 Python | 📅 2026-10-03 - Open-Source Memory Engine for LLMs, AI Agents & Multi-Agent Systems
* [awesome-gpt-image-2-prompts](https://github.com/evolinkai/awesome-gpt-image-2-prompts) ⭐ 17,437 | 🐛 4 | 🌐 Python | 📅 2026-07-18 - Curated GPT-Image-2 prompts fot the Openai API：image examples across portraits, posters, UI mockups, character sheets, and community experiments.
* [awesome-chatgpt-zh](https://github.com/yzfly/awesome-chatgpt-zh) ⭐ 11,891 | 🐛 95 | 🌐 Python | 📅 2026-12-01 - ChatGPT 中文指南，ChatGPT 中文调教指南，指令指南，精选资源清单，更好的使用 chatGPT 让你的生产力 up up up!
* [awesome-chatgpt-zh](https://github.com/embraceagi/awesome-chatgpt-zh) ⭐ 11,891 | 🐛 95 | 🌐 Python | 📅 2026-12-01 - ChatGPT 中文指南🔥，ChatGPT 中文调教指南，指令指南，应用开发指南，精选资源清单，更好的使用 chatGPT 让你的生产力 up up up! 🚀
* [hive](https://github.com/adenhq/hive) ⭐ 11,195 | 🐛 1,116 | 🌐 Python | 📅 2026-11-29 - Outcome driven agent development framework that evolves
* [awesome-gpt-image-2](https://github.com/youmind-openlab/awesome-gpt-image-2) ⭐ 10,348 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-28 - 🚀 World's largest GPT Image 2 prompt library, updated daily — 2000+ curated prompts with preview images, 16 languages. OpenAI's next-gen image model with pixel-perfect text rendering, cross-image consistency, and commercial-grade illustration. Free & open source.
* [BlackFriday-GPTs-Prompts](https://github.com/friuns2/blackfriday-gpts-prompts) ⭐ 9,929 | 🐛 222 | 📅 2026-03-18 - List of free GPTs that doesn't require plus subscription
* [awesome-gpts-prompts](https://github.com/ai-boost/awesome-gpts-prompts) ⭐ 9,352 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Curated list of chatgpt prompts from the top-rated GPTs in the GPTs Store.
* [awesome-prompts](https://github.com/ai-boost/awesome-prompts) ⭐ 9,352 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Curated list of chatgpt prompts from the top-rated GPTs in the GPTs Store. Prompt Engineering, prompt attack & prompt protect. Advanced Prompt Engineering papers.
* [awesome-LLM-resourses](https://github.com/wangrongsheng/awesome-llm-resourses) ⭐ 9,116 | 🐛 78 | 📅 2026-11-29 - 🧑‍🚀 全世界最好的LLM资料总结 | Summary of the world's best LLM resources.
* [awesome-LLM-resources](https://github.com/wangrongsheng/awesome-llm-resources) ⭐ 9,116 | 🐛 78 | 📅 2026-11-29 - 🧑‍🚀 全世界最好的LLM资料总结（Agent框架、辅助编程、数据处理、模型训练、模型推理、o1 模型、MCP、小语言模型、视觉语言模型） | Summary of the world's best LLM resources.
* [awesome-chatgpt](https://github.com/humanloop/awesome-chatgpt) ⭐ 8,202 | 🐛 167 | 📅 2025-10-15 - Curated list of awesome tools, demos, docs for ChatGPT and GPT-3
* [awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images) ⭐ 8,181 | 🐛 10 | 🌐 JavaScript | 📅 2025-05-26 - Awesome curated collection of GPT-4o images & prompts. Explore diverse AI-generated art styles (Ghibli, 3D, etc.) from OpenAI's latest model.
* [Awesome-LLM-Strawberry](https://github.com/hijkzzz/awesome-llm-strawberry) ⭐ 6,899 | 🐛 30 | 📅 2025-12-17 - A collection of LLM papers, blogs, and projects, with a focus on OpenAI o1 and reasoning techniques.
* [Awesome-GPT-Agents](https://github.com/fr0gger/awesome-gpt-agents) ⭐ 6,610 | 🐛 28 | 📅 2024-07-21 - A curated list of GPT agents for cybersecurity
* [awesome-chatgpt](https://github.com/sindresorhus/awesome-chatgpt) ⭐ 6,518 | 🐛 6 | 📅 2026-11-15 - 🤖 Awesome list for ChatGPT — an artificial intelligence chatbot developed by OpenAI
* [Awesome-Prompt-Engineering](https://github.com/promptslab/awesome-prompt-engineering) ⭐ 6,463 | 🐛 153 | 🌐 TypeScript | 📅 2026-11-30 - This repository contains a hand-curated resources for Prompt Engineering with a focus on Generative Pre-trained Transformer (GPT), ChatGPT, PaLM etc
* [awesome-chatgpt-api](https://github.com/reorx/awesome-chatgpt-api) ⭐ 6,454 | 🐛 63 | 🌐 Python | 📅 2026-03-23 - Curated list of apps and tools that not only use the new ChatGPT API, but also allow users to configure their own API keys, enabling free and on-demand usage of their own quota.
* [Awesome-AITools](https://github.com/ikaijua/awesome-aitools) ⭐ 6,395 | 🐛 121 | 🌐 Python | 📅 2026-11-29 - Collection of AI-related utilities. Welcome to submit issues and pull requests /收藏AI相关的实用工具，欢迎提交issues 或者pull requests
* [awesome-ai-system-prompts](https://github.com/dontriskit/awesome-ai-system-prompts) ⭐ 6,319 | 🐛 31 | 🌐 TypeScript | 📅 2026-09-29 - 🧠 Curated collection of system prompts for top AI tools. Perfect for AI agent builders and prompt engineers. Incuding: ChatGPT, Claude, Perplexity, Manus, Claude-Code, Loveable, v0, Grok, same new, windsurf, notion, and MetaAI.
* [awesome-open-gpt](https://github.com/ewingyangs/awesome-open-gpt) ⭐ 6,077 | 🐛 22 | 🌐 Python | 📅 2025-05-16 - Collection of Open Source Projects Related to GPT，GPT相关开源项目合集🚀、精选🔥🔥
* [awesome-claude-prompts](https://github.com/langgptai/awesome-claude-prompts) ⭐ 5,613 | 🐛 11 | 📅 2026-11-14 - This repo includes Claude prompt curation to use Claude better.
* [awesome-claude-prompts](https://github.com/yzfly/awesome-claude-prompts) ⭐ 5,613 | 🐛 11 | 📅 2026-11-14 - Gitalk Comments
* [awesome-totally-open-chatgpt](https://github.com/nichtdax/awesome-totally-open-chatgpt) ⭐ 4,820 | 🐛 8 | 📅 2023-05-03 - A list of totally open alternatives to ChatGPT
* [Awesome-AIGC-Tutorials](https://github.com/luban-agi/awesome-aigc-tutorials) ⭐ 4,568 | 🐛 14 | 📅 2024-03-31 - Curated tutorials and resources for Large Language Models, AI Painting, and more.
* [Awesome-ChatGPT](https://github.com/dalinvip/awesome-chatgpt) ⭐ 4,212 | 🐛 6 | 📅 2025-06-04 - ChatGPT资料汇总学习，持续更新......
* [LLM-Reasoning-Papers](https://github.com/atfortes/llm-reasoning-papers) ⭐ 3,717 | 🐛 33 | 📅 2026-04-20 - Collection of papers and resources on Reasoning in Large Language Models (LLMs), including Chain-of-Thought (CoT), Instruction-Tuning, and others.
* [Awesome-LLM-Reasoning](https://github.com/atfortes/awesome-llm-reasoning) ⭐ 3,717 | 🐛 33 | 📅 2026-04-20 - Collection of papers and resources on Reasoning in Language Models (LLMs), including Chain-of-Thought (CoT), Instruction-Tuning, and Multimodality.
* [awesome-userscripts](https://github.com/awesome-scripts/awesome-userscripts) ⭐ 3,641 | 🐛 9 | 🌐 JavaScript | 📅 2026-11-25 - 📖  A curated list of Awesome Userscripts.
* [Awesome-GPTs](https://github.com/ai-boost/awesome-gpts) ⭐ 3,633 | 🐛 1 | 🌐 Python | 📅 2026-11-29 - Curated list of awesome GPTs 👍.
* [awesome-generative-ai](https://github.com/filipecalegario/awesome-generative-ai) ⭐ 3,582 | 🐛 452 | 📅 2025-12-18 - A curated list of Generative AI tools, works, models, and references
* [Awesome-GPT-Store](https://github.com/anil-matcha/awesome-gpt-store) ⭐ 3,511 | 🐛 85 | 🌐 JavaScript | 📅 2026-11-30 - Custom GPT Store - A collection of major GPTS available in public
* [Awesome-LLM-KG](https://github.com/rmanluo/awesome-llm-kg) ⭐ 2,618 | 🐛 5 | 📅 2025-05-02 - Awesome papers about unifying LLMs and KGs
* [Leaked-GPTs](https://github.com/friuns2/leaked-gpts) ⭐ 2,487 | 🐛 12 | 🌐 Python | 📅 2024-01-17 - Leaked GPTs Prompts Bypass the 25 message limit or to try out GPTs without a Plus subscription.
* [awesome-whisper](https://github.com/sindresorhus/awesome-whisper) ⭐ 2,439 | 🐛 7 | 📅 2026-09-17 - 🔊 Awesome list for Whisper — an open-source AI-powered speech recognition system developed by OpenAI
* [awesome-chatgpt](https://github.com/eon01/awesome-chatgpt) ⭐ 2,419 | 🐛 63 | 📅 2026-07-15 - 🧠 A curated list of awesome ChatGPT resources, including libraries, SDKs, APIs, and more. 🌟 Please consider supporting this project by giving it a star.
* [awesome-llm-powered-agent](https://github.com/hyp1231/awesome-llm-powered-agent) ⭐ 2,258 | 🐛 72 | 📅 2025-04-30 - ...
* [prompt-in-context-learning](https://github.com/egoalpha/prompt-in-context-learning) ⭐ 2,253 | 🐛 6 | 🌐 Jupyter Notebook | 📅 2026-12-01 - Awesome resources for in-context learning and prompt engineering: Mastery of the LLMs such as ChatGPT, GPT-3, and FlanT5, with up-to-date and cutting-edge updates.
* [awesome-gpt4](https://github.com/radi-cho/awesome-gpt4) ⭐ 2,233 | 🐛 13 | 📅 2024-03-18 - A curated list of prompts, tools, and resources regarding the GPT-4 language model.
* [awesome-decentralized-llm](https://github.com/imaurer/awesome-decentralized-llm) ⭐ 2,169 | 🐛 0 | 📅 2025-02-18 - Collection of LLM resources that can be used to build products you can "own" or to perform reproducible research.
* [awesome-chatgpt-store](https://github.com/devisasari/awesome-chatgpt-store) ⭐ 2,117 | 🐛 11 | 📅 2024-10-15 - A curated list of awesome custom GPTs
* [awesome-gpt-store](https://github.com/devisasari/awesome-gpt-store) ⭐ 2,117 | 🐛 11 | 📅 2024-10-15 - A curated list of awesome GPTs in the GPT Store
* [awesome-chatgpt](https://github.com/openmindclub/awesome-chatgpt) ⭐ 1,954 | 🐛 13 | 📅 2024-03-25 - ⚡ Everything about ChatGPT
* [awesome-openai-vision-api-experiments](https://github.com/roboflow/awesome-openai-vision-api-experiments) ⭐ 1,702 | 🐛 4 | 🌐 Python | 📅 2025-01-14 - Must-have resource for anyone who wants to experiment with and build on the OpenAI vision API 🔥
* [awesome-segment-anything](https://github.com/hedlen/awesome-segment-anything) ⭐ 1,696 | 🐛 2 | 📅 2026-04-26 - Tracking and collecting papers/projects/others related to Segment Anything.
* [awesome-gpt-prompt-engineering](https://github.com/snwfdhmp/awesome-gpt-prompt-engineering) ⭐ 1,651 | 🐛 32 | 🌐 Python | 📅 2026-02-23 - A curated list of awesome resources, tools, and other shiny things for GPT prompt engineering.
* [Awesome-ChatGPT-Prompts-CN](https://github.com/wikieden/awesome-chatgpt-prompts-cn) ⭐ 1,420 | 🐛 8 | 🌐 JavaScript | 📅 2026-09-01 - ChatGPT调教指南|咒语指南|聊天提示词指南|学习指南
* [awesome-gpts](https://github.com/taranjeet/awesome-gpts) ⭐ 1,379 | 🐛 5 | 📅 2024-04-21 - Collection of all the GPTs created by the community
* [lobe-chat-agents](https://github.com/lobehub/lobe-chat-agents) ⭐ 1,253 | 🐛 248 | 🌐 TypeScript | 📅 2026-10-15 - 🏪 Agent Index - This is the agent index for LobeChat. It accesses index.json from this repository to display a list of available agents for LobeChat to the agent market.
* [awesome-ai-sdks](https://github.com/e2b-dev/awesome-ai-sdks) ⭐ 1,245 | 🐛 324 | 📅 2026-07-09 - A database of SDKs, frameworks, libraries, and tools for creating, monitoring, debugging and deploying autonomous AI agents
* [Awesome-AI-GPTs](https://github.com/embraceagi/awesome-ai-gpts) ⭐ 1,211 | 🐛 2 | 📅 2026-08-25 - Awesome AI GPTs, OpenAI GPTs, GPT-4, ChatGPT, GPTs, Prompts, plugins, Prompts leaking
* [awesome-instruction-dataset](https://github.com/yaodongc/awesome-instruction-dataset) ⭐ 1,153 | 🐛 4 | 📅 2024-01-04 - A collection of open-source dataset to train instruction-following LLMs (ChatGPT,LLaMA,Alpaca)
* [Awesome-One-Click-Deployment](https://github.com/connectai-e/awesome-one-click-deployment) ⭐ 1,153 | 🐛 1 | 📅 2024-12-18 - 🪄 One-click deployment of many github open source projects to facilitate fast experience 一键部署各种Github开源AI项目
* [Awesome-One-Click-Deployment](https://github.com/elricliu/awesome-one-click-deployment) ⭐ 1,153 | 🐛 1 | 📅 2024-12-18 - 🪄 One-click deployment of many github open source projects to facilitate fast experience 一键部署各种Github开源AI项目
* [awesome-transformer-nlp](https://github.com/cedrickchee/awesome-transformer-nlp) ⭐ 1,150 | 🐛 3 | 📅 2024-10-27 - A curated list of NLP resources focused on Transformer networks, attention mechanism, GPT, BERT, ChatGPT, LLMs, and transfer learning.
* [awesome-chatgpt](https://github.com/awesome-chatgpt/awesome-chatgpt) ⭐ 1,143 | 🐛 51 | 📅 2026-11-30 - 🏆 An awesome list of best resources, tools, applications, usages of ChatGPT
* [awesome-gpt](https://github.com/awesome-gptx/awesome-gpt) ⭐ 1,143 | 🐛 51 | 📅 2026-11-30 - 🏆 An awe-inspiring collection of resources, encompassing a wide range of tools, documents, resources, applications, and use cases related to ChatGPT.
* [awesome-llm-role-playing-with-persona](https://github.com/neph0s/awesome-llm-role-playing-with-persona) ⭐ 1,092 | 🐛 13 | 📅 2026-06-19 - Awesome-llm-role-playing-with-persona: a curated list of resources for large language models for role-playing with assigned personas
* [awesome-gpt](https://github.com/formulahendry/awesome-gpt) ⭐ 1,047 | 🐛 31 | 📅 2024-05-29 - A curated list of awesome projects and resources related to GPT, ChatGPT, OpenAI, LLM, and more.
* [awesome-slash](https://github.com/avifenesh/awesome-slash) ⭐ 1,024 | 🐛 2 | 🌐 JavaScript | 📅 2026-12-01 - Plugins & skills for Claude Code, OpenCode & Codex CLI. 29 autonomous agents for workflow automation, code review, slop detection, PR management, drift detection & more.
* [awesome-chatgpt-code-interpreter-experiments](https://github.com/skalskip/awesome-chatgpt-code-interpreter-experiments) ⭐ 1,013 | 🐛 1 | 📅 2023-12-10 - Awesome things you can do with ChatGPT + Code Interpreter combo 🔥
* [AiTreasureBox](https://github.com/superiorlu/aitreasurebox) ⭐ 935 | 🐛 10 | 🌐 Ruby | 📅 2026-12-01 - 🤖 Collect practical AI repos, tools, websites, papers and tutorials on AI. 实用的AI百宝箱 💎
* [awesome-chatgpt](https://github.com/uhub/awesome-chatgpt) ⭐ 876 | 🐛 2 | 📅 2026-11-25 - A curated list of awesome ChatGPT related projects.
* [Awesome-LLM-Uncertainty-Reliability-Robustness](https://github.com/jxzhangjhu/awesome-llm-uncertainty-reliability-robustness) ⭐ 840 | 🐛 6 | 📅 2026-11-07 - Awesome-LLM-Robustness: a curated list of Uncertainty, Reliability and Robustness in Large Language Models
* [awesome-llm-and-aigc](https://github.com/codingonion/awesome-llm-and-aigc) ⭐ 820 | 🐛 14 | 📅 2025-08-01 - 🚀🚀🚀A collection of some awesome public projects about Large Language Model, Vision Foundation Model and AI Generated Content.
* [awesome-llm-and-aigc](https://github.com/coderonion/awesome-llm-and-aigc) ⭐ 820 | 🐛 14 | 📅 2025-08-01 - 🚀🚀🚀A collection of some wesome public projects about Large Language Model(LLM), Vision Language Model(VLM), Vision Language Action(VLA), AI Generated Content(AIGC), the related Datasets and Applications.
* [awesome-chatgpt-dataset](https://github.com/voidful/awesome-chatgpt-dataset) ⭐ 773 | 🐛 1 | 🌐 Python | 📅 2026-10-27 - Unlock the Power of LLM: Explore These Datasets to Train Your Own ChatGPT!
* [awesome-chatgpt-project](https://github.com/xianyu110/awesome-chatgpt-project) ⭐ 716 | 🐛 4 | 🌐 Python | 📅 2026-07-04 - 1.chatGPT注册  2.chatGPT成品项目整理  3.高效使用chatGPT的小技巧  4.调教指南 ↓演示网站
* [awesome-gpt-security](https://github.com/cckuailong/awesome-gpt-security) ⭐ 678 | 🐛 45 | 📅 2026-07-24 - A curated list of awesome security tools, experimental case or other interesting things with LLM or GPT.
* [Awesome-LLM-Eval](https://github.com/onejune2018/awesome-llm-eval) ⭐ 663 | 🐛 87 | 📅 2025-11-24 - Awesome-LLM-Eval: a curated list of tools, demos, papers, docs for Evaluation on Large Language Models like ChatGPT, LLaMA, GLM
* [awesome-ai-tools](https://github.com/eudk/awesome-ai-tools) ⭐ 621 | 🐛 614 | 📅 2026-06-07 - 🔴 VERY LARGE AI TOOL LIST! 🔴  Curated list of AI Tools  - Updated September 2025
* [awesome-chatgpt](https://github.com/saharmor/awesome-chatgpt) ⭐ 578 | 🐛 5 | 📅 2023-09-12 - Selected ChatGPT demos, tools, articles, and more ✨
* [awesome-python](https://github.com/dylanhogg/awesome-python) ⭐ 470 | 🐛 14 | 📅 2026-11-04 - 🐍 Hand-picked awesome Python libraries and frameworks, organised by category
* [awesome-azure-openai-llm](https://github.com/kimtth/awesome-azure-openai-llm) ⭐ 423 | 🐛 1 | 🌐 Python | 📅 2026-11-27 - A curated list of 🌌 Azure OpenAI, 🦙 Large Language Models (incl. RAG, Agent), and references with memos.
* [awesome-ai](https://github.com/520hacker/awesome-ai) ⭐ 410 | 🐛 2 | 📅 2024-07-19 - 对开源AI转发套壳应用生态进行研究，收集开源AI转发套壳应用，并进行对比。 ChatGPT,OPENAI.AZURE,BAIDU,XUNFEI
* [simple-openai](https://github.com/sashirestela/simple-openai) ⭐ 381 | 🐛 18 | 🌐 Java | 📅 2025-09-17 - A Java library to use the OpenAI Api in the simplest possible way.
* [Awesome-GPT4-Prompts](https://github.com/ora-sh/awesome-gpt4-prompts) ⭐ 372 | 🐛 3 | 📅 2023-08-14 - A collection of awesome GPT4 prompts
* [awesome-ai](https://github.com/lencx/awesome-ai) ⭐ 358 | 🐛 9 | 📅 2023-06-02 - 🤖 Awesome AI
* [awesome-chatgpt](https://github.com/korchasa/awesome-chatgpt) ⚠️ Archived - A curated list of awesome ChatGPT software.
* [lobe-chat-plugins](https://github.com/lobehub/lobe-chat-plugins) ⭐ 301 | 🐛 78 | 🌐 TypeScript | 📅 2026-10-15 - 🏪  Plugin Index - This is the plugin index for LobeChat. It accesses index.json from this repository to display a list of available plugins for LobeChat to the user.
* [awesome-gpt4](https://github.com/taranjeet/awesome-gpt4) ⭐ 294 | 🐛 2 | 📅 2023-11-11 - Curated list of awesome resources, use cases and demos for GPT-4
* [awesome-compbio-chatgpt](https://github.com/csbl-br/awesome-compbio-chatgpt) ⚠️ Archived - An awesome repository of community-curated applications of ChatGPT and other LLMs im computational biology
* [Awesome-Machine-Generated-Text](https://github.com/ictmcg/awesome-machine-generated-text) ⭐ 230 | 🐛 4 | 📅 2025-05-28 - Continuously updated list of related resources for generative LLMs like GPT and their analysis and detection.
* [awesome-ai-startups](https://github.com/nowork-studio/awesome-ai-startups) ⭐ 167 | 🐛 96 | 📅 2026-11-30 - A curated list of indie-built AI startups — bootstrapped, pre-seed, and angel-funded products only.
* [awesome-ai-gateway](https://github.com/cuihuan/awesome-ai-gateway) ⭐ 164 | 🐛 6 | 🌐 Python | 📅 2026-12-01 - Curated CC0 list of 280+ AI/LLM gateways and routers, with a decision tree, a reproducible cost benchmark and a handbook on how gateways work.
* [awesome-agentic-ai](https://github.com/adriannoes/awesome-agentic-ai) ⭐ 108 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2026-11-28 - 329 agent skills (Cursor, Claude Code & Codex), 5,380 OpenClaw skills, 201 ML notebooks, 9 textbooks, 82 research papers, 85 curated projects, 18 industry reports for PMs, Designers & Developers.
* [awesome-chatgpt-prompts-cybersecurity](https://github.com/sechelper/awesome-chatgpt-prompts-cybersecurity) ⭐ 68 | 🐛 0 | 📅 2023-04-05 - 网络安全chatgpt指令集，训练chatgpt成为一名网络安全专家
* [Awesome-GPT-Image-2-API-Prompts](https://github.com/anil-matcha/awesome-gpt-image-2-api-prompts) ⭐ 27 | 🐛 1 | 📅 2026-10-01 - Curated GPT-Image-2 prompts for the OpenAI API — portraits, posters, UI mockups, game screenshots, character sheets, and more. Ready-to-use prompts for gpt-image-2.
* [awesome-chatgpt-prompts-zh](https://github.com/plexpt/awesome-chatgpt-prompts-zh) - ChatGPT 中文调教指南。各种场景使用指南。学习怎么让它听你的话。
* [Awesome-ChatGPT-AI-ZH](https://github.com/changeyu0229/awesome-chatgpt-ai-zh) - 全网曝光超1000万的「AI 知识库」正式移步Github开源，永久免费更新，提供ChatGPT，Midjourney等使用教程
* [chatgpt-corpus](https://github.com/plexpt/chatgpt-corpus) - ChatGPT 中文语料库 对话语料 小说语料 客服语料 用于训练大模型
* [Awesome\_GPT\_Super\_Prompting](https://github.com/cyberalbsecop/awesome_gpt_super_prompting) - ChatGPT Jailbreaks, GPT Assistants Prompt Leaks, GPTs Prompt Injection, LLM Prompt Security, Super Prompts, Prompt Hack, Prompt Security, Ai Prompt Engineering, Adversarial Machine Learning.
* [ai-models](https://github.com/i-need-token/ai-models) - Structured YAML catalog of 4,587 AI models across 95 providers — pricing, context windows, modalities, capabilities. First-party data with TypeScript types and Zod validation.

## Prompts

* [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) ⭐ 124,650 | 🐛 10 | 🌐 Jupyter Notebook | 📅 2026-11-26 - 12 Lessons, Get Started Building with Generative AI  🔗 <https://microsoft.github.io/generative-ai-for-beginners/>
* [headroom](https://github.com/headroomlabs-ai/headroom) ⭐ 81,221 | 🐛 346 | 🌐 Python | 📅 2026-12-01 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 60-95% fewer tokens, same answers. Library, proxy, MCP server.
* [Prompt-Engineering-Guide](https://github.com/dair-ai/prompt-engineering-guide) ⭐ 80,483 | 🐛 299 | 🌐 MDX | 📅 2026-03-11 - 🐙 Guides, papers, lecture, notebooks and resources for prompt engineering
* [system\_prompts\_leaks](https://github.com/asgeirtj/system_prompts_leaks) ⭐ 73,846 | 🐛 27 | 🌐 Python | 📅 2026-11-29 - Collection of extracted System Prompts from popular chatbots like ChatGPT, Claude & Gemini
* [CL4R1T4S](https://github.com/elder-plinius/cl4r1t4s) ⭐ 53,907 | 🐛 123 | 📅 2026-11-09 - SYSTEM PROMPT TRANSPARENCY FOR ALL
* [chatgpt-clone](https://github.com/danny-avila/chatgpt-clone) ⭐ 47,714 | 🐛 1,101 | 🌐 TypeScript | 📅 2026-12-01 - Clone of ChatGPT, uses official model & Bing, reverse-engineered UI, with AI model switching, message search, and prompt templates (WIP)
* [chatbox](https://github.com/bin-huang/chatbox) ⭐ 42,584 | 🐛 1,398 | 🌐 TypeScript | 📅 2026-11-18 - A desktop app for ChatGPT API (OpenAI API) that supports Windows, Mac & Linux.  开源的ChatGPT桌面应用，prompt 开发神器，全平台支持，下载安装包就能用
* [bark](https://github.com/suno-ai/bark) ⭐ 39,419 | 🐛 269 | 🌐 Jupyter Notebook | 📅 2024-08-19 - 🔊 Text-Prompted Generative Audio Model
* [langfuse](https://github.com/langfuse/langfuse) ⭐ 38,043 | 🐛 1,266 | 🌐 TypeScript | 📅 2026-12-01 - 🪢 Open source LLM engineering platform: LLM Observability, metrics, evals, prompt management, playground, datasets. Integrates with LlamaIndex, Langchain, OpenAI SDK, LiteLLM, and more. 🍊YC W23
* [TaskMatrix](https://github.com/microsoft/taskmatrix) ⭐ 33,873 | 🐛 262 | 🌐 Python | 📅 2024-01-06 - @jksyaw @LangChainAI @FlowiseAI @bubble If the prompts are descriptive and distinguishable from each other, my understanding is the agent can still work fine for a large number of tools. For a sample use of a list of tools check out Microsoft's visualChatGPT repo  not sure with 1 million…
* [GPTs](https://github.com/linexjlin/gpts) ⭐ 32,013 | 🐛 13 | 📅 2024-09-27 - leaked prompts of GPTs
* [Mr.-Ranedeer-AI-Tutor](https://github.com/jushbjj/mr.-ranedeer-ai-tutor) ⭐ 29,525 | 🐛 17 | 📅 2025-09-30 - A GPT-4 AI Tutor Prompt for customizable personalized learning experiences.
* [promptfoo](https://github.com/promptfoo/promptfoo) ⭐ 27,887 | 🐛 1,131 | 🌐 TypeScript | 📅 2026-12-01 - Test your prompts, models, RAGs. Evaluate and compare LLM outputs, catch regressions, and improve prompt quality. LLM evals for OpenAI/Azure GPT, Anthropic Claude, VertexAI Gemini, Ollama, Local & private models like Mistral/Mixtral/Llama with CI/CD
* [prompt-engineering-for-developers](https://github.com/datawhalechina/prompt-engineering-for-developers) ⭐ 24,958 | 🐛 12 | 🌐 Jupyter Notebook | 📅 2025-06-12 - 吴恩达《ChatGPT Prompt Engineering for Developers》课程中文版，视频地址：<https://www.bilibili.com/video/BV1Bo4y1A7FU>
* [FinGPT](https://github.com/ai4finance-foundation/fingpt) ⭐ 21,748 | 🐛 49 | 🌐 Jupyter Notebook | 📅 2026-11-18 - Open-source for open finance!  Revolutionize 🔥
* [docsgpt](https://github.com/arc53/docsgpt) ⭐ 18,390 | 🐛 97 | 🌐 Python | 📅 2026-12-01 - creating small models with fine tuning:- :- :-  engineering:-   chain of hindsight promptint-
* [rea-video](https://github.com/juneyaooo/rea-video) ⭐ 15,198 | 🐛 14 | 🌐 Python | 📅 2026-11-30 - Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。
* [botpress](https://github.com/botpress/botpress) ⭐ 15,015 | 🐛 59 | 🌐 TypeScript | 📅 2026-11-30 - The open-source hub to build & deploy GPT/LLM Agents ⚡️
* [gateway](https://github.com/portkey-ai/gateway) ⭐ 13,467 | 🐛 363 | 🌐 TypeScript | 📅 2026-11-20 - A Blazing Fast AI Gateway with integrated Guardrails. Route to 200+ LLMs, 50+ AI Guardrails with 1 fast & friendly API.
* [ChatGPT\_DAN](https://github.com/0xk1h0/chatgpt_dan) ⭐ 13,457 | 🐛 93 | 📅 2026-11-09 - ChatGPT DAN, Jailbreaks prompt
* [LangGPT](https://github.com/embraceagi/langgpt) ⭐ 12,760 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-09-11 - LangGPT: Empowering everyone to become a prompt expert!🚀  Structured Prompt，Language of GPT, 结构化提示词，结构化Prompt
* [LangGPT](https://github.com/langgptai/langgpt) ⭐ 12,760 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-09-11 - LangGPT: Empowering everyone to become a prompt expert!🚀  Structured Prompt，Language of GPT, 结构化提示词，结构化Prompt
* [phoenix](https://github.com/arize-ai/phoenix) ⭐ 12,505 | 🐛 1,312 | 🌐 Python | 📅 2026-12-01 - AI Observability & Evaluation
* [promptflow](https://github.com/microsoft/promptflow) ⭐ 11,277 | 🐛 66 | 🌐 Python | 📅 2026-11-22 - Build high-quality LLM apps - from prototyping, testing to production deployment and monitoring.
* [chatgpt\_system\_prompt](https://github.com/louisshark/chatgpt_system_prompt) ⭐ 10,872 | 🐛 1 | 🌐 HTML | 📅 2026-11-09 - store all agent's system prompt
* [gpt-prompt-engineer](https://github.com/mshumer/gpt-prompt-engineer) ⭐ 9,676 | 🐛 33 | 🌐 Jupyter Notebook | 📅 2025-10-16 - Introducing `gpt-prompt-engineer` ✍️An agent that creates optimal GPT prompts.Just describe the task, and a chain of AI systems will:- Generate many possible prompts- Test them in a ranked tournament- Return the best promptAnd it's open-source:
* [prompt-engineering](https://github.com/brexhq/prompt-engineering) ⭐ 9,590 | 🐛 5 | 📅 2023-10-23 - Tips and tricks for working with Large Language Models like OpenAI's GPT-4.
* [ChatGPT-Shortcut](https://github.com/rockbenben/chatgpt-shortcut) ⭐ 8,997 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-30 - Maximize your efficiency and productivity. 让生产力加倍的 ChatGPT 快捷指令，按照领域和功能分区，可对提示词进行标签筛选、关键词搜索和一键复制。
* [FinRobot](https://github.com/ai4finance-foundation/finrobot) ⭐ 8,500 | 🐛 84 | 🌐 Python | 📅 2026-11-30 - FinRobot: An Open-Source AI Agent Platform for Financial Applications using LLMs 🚀 🚀 🚀
* [open-codesign](https://github.com/opencoworkai/open-codesign) ⭐ 8,310 | 🐛 89 | 🌐 TypeScript | 📅 2026-11-30 - PDF. Multi-model (Claude, GPT, Gemini, Kimi, GLM, Ollama). BYOK, local-first, MIT.
* [Prompt\_Engineering](https://github.com/nirdiamant/prompt_engineering) ⭐ 7,943 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-10-31 - 22 prompt engineering techniques with hands-on Jupyter Notebook tutorials, from fundamental concepts to advanced strategies for leveraging LLMs.
* [code2prompt](https://github.com/mufeedvh/code2prompt) ⭐ 7,773 | 🐛 23 | 🌐 Rust | 📅 2026-11-27 - A CLI tool to convert your codebase into a single LLM prompt with source tree, prompt templating, and token counting.
* [openpencil](https://github.com/zseven-w/openpencil) ⭐ 7,411 | 🐛 25 | 🌐 Rust | 📅 2026-11-30 - The world's first open-source AI-native vector design tool and the first to feature concurrent Agent Teams. Design-as-Code. Turn prompts into UI directly on the live canvas. A modern alternative to Pencil.
* [swarms](https://github.com/kyegomez/swarms) ⭐ 7,409 | 🐛 596 | 🌐 Python | 📅 2026-12-01 - Build, Deploy, and Scale Reliable Swarms of Autonomous Agents for Workflow Automation. Join our Community: <https://discord.gg/DbjBMJTSWD>
* [archgw](https://github.com/katanemo/archgw) ⭐ 7,129 | 🐛 162 | 🌐 Rust | 📅 2026-11-30 - Arch is an intelligent gateway for agents. Engineered with (fast) LLMs for the secure handling, rich observability, and seamless integration of prompts with your APIs - all outside business logic. Built by the core contributors of Envoy proxy, on Envoy.
* [plano](https://github.com/katanemo/plano) ⭐ 7,129 | 🐛 162 | 🌐 Rust | 📅 2026-11-30 - Ship agents faster. Plano is delivery infrastructure for agentic applications. A models-native proxy server & dataplane that offloads the plumbing work, so you stay focused on product logic.
* [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ⭐ 6,453 | 🐛 34 | 🌐 JavaScript | 📅 2026-12-01 - Skill that audits and rewrites content to remove AI writing patterns. Use it with your favorite agents including Claude Code, OpenClaw, Codex, and Hermes.
* [wonderful-prompts](https://github.com/yzfly/wonderful-prompts) ⭐ 6,394 | 🐛 0 | 📅 2026-08-25 - 🔥中文 prompt 精选🔥，ChatGPT 使用指南，提升 ChatGPT 可玩性和可用性！🚀
* [wonderful-prompts](https://github.com/langgptai/wonderful-prompts) ⭐ 6,394 | 🐛 0 | 📅 2026-08-25 - 🔥中文 prompt 精选🔥，ChatGPT 使用指南，提升 ChatGPT 可玩性和可用性！🚀
* [helicone](https://github.com/helicone/helicone) ⭐ 6,296 | 🐛 200 | 🌐 TypeScript | 📅 2026-11-26 - 🧊 Open source LLM-Observability Platform for Developers. One-line integration for monitoring, metrics, evals, agent tracing, prompt management, playground, etc. Supports OpenAI SDK, Vercel AI SDK, Anthropic SDK, LiteLLM, LLamaIndex, LangChain, and more. 🍓 YC W23
* [ai-notes](https://github.com/sw-yx/ai-notes) ⭐ 6,255 | 🐛 11 | 🌐 HTML | 📅 2026-02-16 - notes for software engineers getting up to speed on new AI developments. Serves as datastore for lspace.swyx.io writing, and product brainstorming, but has cleaned up canonical references under the /Resources folder.
* [ai-notes](https://github.com/swyxio/ai-notes) ⭐ 6,255 | 🐛 11 | 🌐 HTML | 📅 2026-02-16 - notes for software engineers getting up to speed on new AI developments. Serves as datastore for <https://latent.space> writing, and product brainstorming, but has cleaned up canonical references under the /Resources folder.
* [zcf](https://github.com/ufomiao/zcf) ⭐ 6,061 | 🐛 38 | 🌐 TypeScript | 📅 2026-11-21 - Zero-Config Code Flow for Claude code & Codex
* [Kiln](https://github.com/kiln-ai/kiln) ⭐ 5,311 | 🐛 57 | 🌐 Python | 📅 2026-12-01 - The easiest tool for fine-tuning LLM models, synthetic data generation, and collaborating on datasets.
* [chatgpt-prompts-for-academic-writing](https://github.com/ahmetbersoz/chatgpt-prompts-for-academic-writing) ⭐ 5,091 | 🐛 2 | 📅 2024-01-25 - This list of writing prompts covers a range of topics and tasks, including brainstorming research ideas, improving language and style, conducting literature reviews, and developing research plans.
* [langwatch](https://github.com/langwatch/langwatch) ⭐ 5,061 | 🐛 514 | 🌐 TypeScript | 📅 2026-12-01 - The ultimate LLM Ops platform - Monitoring, Analytics, Evaluations, Datasets and Prompt Optimization ✨
* [Learn\_Prompting](https://github.com/trigaten/learn_prompting) ⭐ 4,749 | 🐛 101 | 🌐 MDX | 📅 2025-01-14 - Prompt Engineering, Generative AI, and LLM Guide by Learn Prompting | Join our discord for the largest Prompt Engineering learning community
* [Promptify](https://github.com/promptslab/promptify) ⭐ 4,646 | 🐛 61 | 🌐 Python | 📅 2026-03-27 - Prompt Engineering | Use GPT or other prompt based models to get structured output. Join our discord for Prompt-Engineering, LLMs and other latest research
* [tree-of-thoughts](https://github.com/kyegomez/tree-of-thoughts) ⭐ 4,594 | 🐛 5 | 🌐 Python | 📅 2026-09-29 - Plug in and Play Implementation of Tree of Thoughts: Deliberate Problem Solving with Large Language Models that Elevates Model Reasoning by atleast 70%
* [LMOps](https://github.com/microsoft/lmops) ⚠️ Archived - General technology for enabling AI capabilities w/ LLMs and MLLMs
* [myGPTReader](https://github.com/madawei2699/mygptreader) ⚠️ Archived - myGPTReader is a bot on Slack that can read and summarize any webpage, documents including ebooks, or even videos from YouTube. It can communicate with you through voice.
* [optillm](https://github.com/codelion/optillm) ⭐ 4,347 | 🐛 21 | 🌐 Python | 📅 2026-11-16 - Optimizing inference proxy for LLMs
* [optillm](https://github.com/algorithmicsuperintelligence/optillm) ⭐ 4,347 | 🐛 21 | 🌐 Python | 📅 2026-11-16 - Optimizing inference proxy for LLMs
* [Rapid-MLX](https://github.com/raullenchai/rapid-mlx) ⭐ 4,199 | 🐛 26 | 🌐 Python | 📅 2026-11-29 - The fastest local AI engine for Apple Silicon. 4.2x faster than Ollama, 0.08s cached TTFT, 100% tool calling. 17 tool parsers, prompt cache, reasoning separation, cloud routing. Drop-in OpenAI replacement. Works with Claude Code, Cursor, Aider.
* [jailbreak\_llms](https://github.com/verazuo/jailbreak_llms) ⭐ 3,913 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2024-12-24 - \[CCS'24] A dataset consists of 15,140 ChatGPT prompts from Reddit, Discord, websites, and open-source datasets (including 1,405 jailbreak prompts).
* [Vibe-Skills](https://github.com/foryourhealth111-pixel/vibe-skills) ⭐ 3,856 | 🐛 46 | 🌐 Python | 📅 2026-11-09 - Vibe-Skills is an all-in-one AI skills package. It seamlessly integrates expert-level capabilities and context management into a general-purpose skills package， enabling any AI agent to instantly upgrade its functionality—eliminating the friction of fragmented tools and complex harnesses.
* [ChatGPT-Siri](https://github.com/yue-yang/chatgpt-siri) ⭐ 3,657 | 🐛 50 | 📅 2026-02-27 - Shortcuts for Siri using ChatGPT API gpt-3.5-turbo & gpt-4 model, supports continuous conversations, configure the API key & save chat records. 由 ChatGPT API gpt-3.5-turbo & gpt-4 模型驱动的智能 Siri，支持连续对话，配置API key，配置系统prompt，保存聊天记录。
* [DecryptPrompt](https://github.com/dsxiangli/decryptprompt) ⭐ 3,452 | 🐛 1 | 📅 2026-11-16 - 总结Prompt\&LLM论文，开源数据&模型，AIGC应用
* [chatgpt-scraper](https://github.com/oxylabs/chatgpt-scraper) ⭐ 3,362 | 🐛 0 | 🌐 Java | 📅 2026-11-30 - Easily collect responses from ChatGPT scraper by providing a prompt along with valid Web Scraper API credentials.
* [pezzo](https://github.com/pezzolabs/pezzo) ⭐ 3,288 | 🐛 55 | 🌐 TypeScript | 📅 2026-11-08 - 🕹️ Open-source, developer-first LLMOps platform designed to streamline prompt design, version management, instant delivery, collaboration, troubleshooting, observability and more.
* [ChatGPT-Admin-Web](https://github.com/aprilnea/chatgpt-admin-web) ⭐ 3,253 | 🐛 20 | 🌐 TypeScript | 📅 2026-04-17 - 带有用户管理和后台管理系统的 ChatGPT WebUI
* [llm-guard](https://github.com/laiyer-ai/llm-guard) ⚠️ Archived - The Security Toolkit for LLM Interactions
* [llm-guard](https://github.com/protectai/llm-guard) ⚠️ Archived - The Security Toolkit for LLM Interactions
* [openlit](https://github.com/openlit/openlit) ⭐ 3,115 | 🐛 167 | 🌐 TypeScript | 📅 2026-12-01 - Open source platform for AI Engineering: OpenTelemetry-native LLM Observability, GPU Monitoring, Guardrails, Evaluations, Prompt Management, Vault, Playground. 🚀💻 Integrates with 40+ LLM Providers, VectorDBs, Agent Frameworks and GPUs.
* [gpt-repository-loader](https://github.com/mpoon/gpt-repository-loader) ⭐ 2,971 | 🐛 30 | 🌐 Python | 📅 2024-06-25 - Convert code repos into an LLM prompt-friendly format. Mostly built by GPT-4.
* [promptbench](https://github.com/microsoft/promptbench) ⚠️ Archived - A unified evaluation framework for large language models
* [chatgpt-custom-instructions](https://github.com/denissergeevitch/chatgpt-custom-instructions) ⭐ 2,815 | 🐛 7 | 📅 2026-03-14 - My own Prompts for Custom instructions ChatGPT
* [chain-of-thought-hub](https://github.com/franxyao/chain-of-thought-hub) ⭐ 2,776 | 🐛 27 | 🌐 Jupyter Notebook | 📅 2024-08-04 - Benchmarking large language models' complex reasoning ability with chain-of-thought prompting
* [LearnPrompt](https://github.com/learnprompt/learnprompt) ⭐ 2,770 | 🐛 1 | 🌐 MDX | 📅 2026-11-30 - 永久免费开源的 AIGC 课程, 目前已支持 ChatGPT, Midjourney, Runway, Stable Diffusion, AI数字人，AI声音&音乐，大模型微调
* [prompt-engine](https://github.com/microsoft/prompt-engine) ⚠️ Archived - Create apps with Figma
* [multimodal-maestro](https://github.com/roboflow/multimodal-maestro) ⭐ 2,695 | 🐛 36 | 🌐 Python | 📅 2026-11-23 - Effective prompting for Large Multimodal Models like GPT-4 Vision, LLaVA or CogVLM. 🔥
* [aide](https://github.com/nicepkg/aide) ⭐ 2,679 | 🐛 43 | 🌐 TypeScript | 📅 2025-05-06 - Conquer Any Code in VSCode: One-Click Comments, Conversions, UI-to-Code, and AI Batch Processing of Files! 在 VSCode 中征服任何代码：一键注释、转换、UI 图生成代码、AI 批量处理文件！💪
* [magentic](https://github.com/jackmpcollins/magentic) ⭐ 2,430 | 🐛 92 | 🌐 Python | 📅 2026-11-13 - Seamlessly integrate LLMs as Python functions
* [comfyui\_LLM\_party](https://github.com/heshengtao/comfyui_llm_party) ⭐ 2,396 | 🐛 89 | 🌐 Python | 📅 2026-07-29 - RAG.
* [ChatGPT3-Free-Prompt-List](https://github.com/mattnigh/chatgpt3-free-prompt-list) ⭐ 2,304 | 🐛 2 | 🌐 TypeScript | 📅 2025-05-02 - A free guide for learning to create ChatGPT3 Prompts
* [ChatGPT-Free-Prompt-List](https://github.com/mattnigh/chatgpt-free-prompt-list) ⭐ 2,304 | 🐛 2 | 🌐 TypeScript | 📅 2025-05-02 - A free guide for learning to create ChatGPT3 Prompts
* [dev-chatgpt-prompts](https://github.com/pickleboxer/dev-chatgpt-prompts) ⭐ 2,293 | 🐛 1 | 📅 2024-10-10 - 📚 Personal collection of ChatGPT prompts for developers!
* [typeui](https://github.com/bergside/typeui) ⭐ 2,290 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-22 - Design skills and UI prompts for agentic tools such as Claude Design, Google Stitch, Codex, Cursor, and other AI tools
* [The-HustleGPT-Challenge](https://github.com/jtmuller5/the-hustlegpt-challenge) ⭐ 2,128 | 🐛 0 | 📅 2026-09-10 - Building Startups with an AI Co-Founder
* [ChatGPT-Prompt-Engineering-for-Developers-in-Chinese](https://github.com/githubdaily/chatgpt-prompt-engineering-for-developers-in-chinese) ⭐ 2,128 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2023-05-08 - 《面向开发者的 ChatGPT 提示词工程》非官方版中英双语字幕 Unofficial subtitles of "ChatGPT Prompt Engineering for Developers"
* [PromptCraft-Robotics](https://github.com/microsoft/promptcraft-robotics) ⭐ 2,124 | 🐛 10 | 🌐 Python | 📅 2024-01-20 - Community for applying LLMs to robotics and a robot simulator with ChatGPT integration
* [AISuperDomain](https://github.com/win4r/aisuperdomain) ⭐ 2,001 | 🐛 36 | 🌐 C# | 📅 2026-11-26 - Aila(AI超元域): The premier AI integration tool for Windows, macOS, and Android. Ask once, get answers from 10+ AIs like ChatGPT, Gemini, Claude3, Copilot, Poe, perplexity and more. Features customizable AI and prompts.
* [DemoGPT](https://github.com/melih-unsal/demogpt) ⭐ 1,905 | 🐛 10 | 🌐 Python | 📅 2026-04-01 - ⚡ DemoGPT enables you to create quick demos by just using prompts. ⚡    🌟 Star to support our work!
* [GPTS-Prompt-Collection](https://github.com/b3o/gpts-prompt-collection) ⭐ 1,799 | 🐛 1 | 📅 2025-12-24 - Collect the prompt of GPTS
* [promptable](https://github.com/cfortuner/promptable) ⚠️ Archived - Build LLM apps in Typescript/Javascript. 🧑‍💻 🧑‍💻 🧑‍💻 🚀 🚀 🚀
* [aigc](https://github.com/phodal/aigc) ⭐ 1,648 | 🐛 1 | 🌐 Rust | 📅 2024-01-23 - 《构筑大语言模型应用：应用开发与架构设计》一本关于 LLM 在真实世界应用的开源电子书，介绍了大语言模型的基础知识和应用，以及如何构建自己的模型。其中包括Prompt的编写、开发和管理，探索最好的大语言模型能带来什么，以及LLM应用开发的模式和架构设计。
* [ChatGPT-Data-Science-Prompts](https://github.com/travistangvh/chatgpt-data-science-prompts) ⭐ 1,631 | 🐛 1 | 📅 2023-12-28 - A repository of 60 useful data science prompts for ChatGPT
* [LLM-Prompt-Library](https://github.com/abilzerian/llm-prompt-library) ⭐ 1,625 | 🐛 2 | 🌐 Jinja | 📅 2025-07-12 - Advanced Code and Text Manipulation Prompts for Various LLMs. Suitable for GPT-4, Claude, Llama3, Gemini, and other high-performance open-source LLMs.
* [knowledge](https://github.com/knowledgecanvas/knowledge) ⭐ 1,466 | 🐛 6 | 🌐 TypeScript | 📅 2026-10-08 - Knowledge is a tool for saving, searching, accessing, exploring and chatting with all of your favorite websites, documents and files.
* [prompt-tutorial](https://github.com/pandabearlab/prompt-tutorial) ⭐ 1,320 | 🐛 0 | 📅 2024-06-13 - chatGPT、prompt、LLM
* [ChatGPT-Prompt-Genius](https://github.com/benf2004/chatgpt-prompt-genius) ⭐ 1,312 | 🐛 2 | 🌐 TypeScript | 📅 2026-10-01 - get your creative juices flowing not only with the prompts but feel free to contribute to this open source project too #chatgpt #gpt4 #chatgptprompts
* [promptmap](https://github.com/utkusen/promptmap) ⭐ 1,301 | 🐛 6 | 🌐 Python | 📅 2025-12-01 - automatically tests prompt injection attacks on ChatGPT instances
* [Long-Novel-GPT](https://github.com/maoxiaoyuz/long-novel-gpt) ⭐ 1,263 | 🐛 35 | 🌐 Python | 📅 2025-11-05 - 该项目包括一个基于 GPT 等大语言模型的长篇小说生成器，同时还有各类小说生成 Prompt 以及教程。我们欢迎社区贡献，持续更新以提供最佳的小说创作体验。
* [Get-Things-Done-with-Prompt-Engineering-and-LangChain](https://github.com/curiousily/get-things-done-with-prompt-engineering-and-langchain) ⭐ 1,259 | 🐛 9 | 🌐 Jupyter Notebook | 📅 2024-01-07 - LangChain & Prompt Engineering tutorials on Large Language Models (LLMs) such as ChatGPT with custom data. Jupyter notebooks on loading and indexing data, creating prompt templates, CSV agents, and using retrieval QA chains to query the custom data. Projects for using a private LLM (Llama 2) for chat with PDF files, tweets sentiment analysis.
* [langtrace](https://github.com/scale3-labs/langtrace) ⭐ 1,238 | 🐛 2 | 🌐 TypeScript | 📅 2025-11-17 - Langtrace 🔍 is an open-source,  Open Telemetry based end-to-end observability tool for LLM applications, providing real-time tracing, evaluations and metrics for popular LLMs, LLM frameworks, vectorDBs and more.. Integrate using Typescript, Python. 🚀💻📊
* [Safety-Prompts](https://github.com/thu-coai/safety-prompts) ⭐ 1,233 | 🐛 1 | 📅 2024-02-27 - Chinese safety prompts for evaluating and improving the safety of LLMs. 中文安全prompts，用于评估和提升大模型的安全性。
* [PromptChains](https://github.com/miatechpartners/promptchains) ⭐ 1,224 | 🐛 0 | 📅 2025-01-17 - Queue up prompts for ChatGPT and Claude for better performance
* [openprompt.co](https://github.com/timqian/openprompt.co) ⭐ 1,218 | 🐛 22 | 🌐 JavaScript | 📅 2026-11-24 - Create. Use. Share. ChatGPT prompts
* [product-manager-prompts](https://github.com/deanpeters/product-manager-prompts) ⭐ 1,203 | 🐛 2 | 🌐 Python | 📅 2026-08-10 - A repository of Generative AI prompts for product managers using agents such as ChatGPT, Claude, & Gemini
* [DataDreamer](https://github.com/datadreamer-dev/datadreamer) ⭐ 1,127 | 🐛 5 | 🌐 Python | 📅 2025-02-02 - DataDreamer: Prompt. Generate Synthetic Data. Train & Align Models.    🤖💤
* [Prompt-Engineering-Guide-zh-CN](https://github.com/yunwei37/prompt-engineering-guide-zh-cn) ⭐ 1,111 | 🐛 6 | 🌐 MDX | 📅 2026-05-13 - 🐙 关于提示词工程（prompt）的指南、论文、讲座、笔记本和资源大全（自动持续更新）
* [JamAIBase](https://github.com/embeddedllm/jamaibase) ⭐ 1,103 | 🐛 2 | 🌐 Python | 📅 2026-11-18 - The collaborative spreadsheet for AI. Chain cells into powerful pipelines, experiment with prompts and models, and evaluate LLM responses in real-time. Work together seamlessly to build and iterate on AI applications.
* [LangChain](https://github.com/tryagi/langchain) ⭐ 1,082 | 🐛 55 | 🌐 C# | 📅 2026-11-10 - C# implementation of LangChain. We try to be as close to the original as possible in terms of abstractions, but are open to new entities.
* [judgeval](https://github.com/judgmentlabs/judgeval) ⭐ 1,073 | 🐛 54 | 🌐 Python | 📅 2026-12-01 - The open source post-building layer for agents. Our traces + evals power agent post-training (RL, SFT), monitoring, and regression testing.
* [llm.report](https://github.com/dillionverma/llm.report) ⚠️ Archived - 📊 llm.report is an open-source logging and analytics platform for OpenAI: Log your ChatGPT API requests, analyze costs, and improve your prompts.
* [Prompt4ReasoningPapers](https://github.com/zjunlp/prompt4reasoningpapers) ⭐ 1,008 | 🐛 0 | 📅 2026-12-01 - Repository for the ACL2023 paper "Reasoning with Language Model Prompting: A Survey".
* [RecurrentGPT](https://github.com/aiwaves-cn/recurrentgpt) ⭐ 998 | 🐛 16 | 🌐 Python | 📅 2024-05-15 - RecurrentGPT: Interactive Generation of (Arbitrarily) Long TextGenerates a paragraph at each timestep and updates its language-based long-short term memory stored on the hard drive and the prompt, respectively. repo:  abs:
* [zzz-api](https://github.com/xing61/zzz-api) ⭐ 992 | 🐛 1 | 📅 2026-11-17 - 优质稳定的OpenAI的API接口-For企业和开发者。OpenAI的api proxy，支持ChatGPT的API调用，支持openai的API接口，支持：gpt-4，gpt-3.5。不需要openai Key, 不需要买openai的账号，不需要美元的银行卡，通通不用的，直接调用就行，稳定好用！！智增增
* [Transformers-for-NLP-2nd-Edition](https://github.com/denis2054/transformers-for-nlp-2nd-edition) ⭐ 969 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2024-01-04 - Transformer models from BERT to GPT-4, environments from Hugging Face to OpenAI. Fine-tuning, training, and prompt engineering examples. A bonus section with ChatGPT, GPT-3.5-turbo, GPT-4, and DALL-E including jump starting GPT-4, speech-to-text, text-to-speech, text to image generation with DALL-E, Google Cloud AI,HuggingGPT, and more
* [AI-Bootcamp](https://github.com/curiousily/ai-bootcamp) ⭐ 960 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2026-10-11 - Self-paced bootcamp on Generative AI. Tutorials on ML fundamentals, LLMs, RAGs, LangChain, LangGraph, Fine-tuning Llama 3 & AI Agents (CrewAI)
* [promptr](https://github.com/ferrislucas/promptr) ⭐ 952 | 🐛 10 | 🌐 JavaScript | 📅 2026-04-24 - Promptr is a CLI tool for operating on your codebase using GPT. Promptr dynamically includes one or more files into your GPT prompts, and it can optionally parse and apply the changes that GPT suggests to your codebase. Several prompt templates are included for various purposes, and users can create their own templates.
* [tutor-gpt](https://github.com/plastic-labs/tutor-gpt) ⭐ 937 | 🐛 4 | 🌐 TypeScript | 📅 2026-02-20 - LangChain LLM application. Dynamic few-shot metaprompting for the task of tutoring.
* [ChatGPT-Prompts](https://github.com/yokoffing/chatgpt-prompts) ⚠️ Archived - ChatGPT and Bing AI prompt curation
* [learn-modern-ai-python](https://github.com/panaversity/learn-modern-ai-python) ⭐ 881 | 🐛 20 | 🌐 Jupyter Notebook | 📅 2025-10-26 - Learn Modern AI Assisted Python with Type Hints
* [self-refine](https://github.com/madaan/self-refine) ⭐ 856 | 🐛 10 | 🌐 Python | 📅 2024-10-04 - LLMs can generate feedback on their work, use it to improve the output, and repeat this process iteratively.
* [AIGC\_Interview](https://github.com/embraceagi/aigc_interview) ⭐ 835 | 🐛 0 | 📅 2026-08-25 - 📚 AIGC 求职面经、必备基础知识、提示词工程、ChatGPT、Stable Diffusion、Prompt、Embedding、Fintune 等 AIGC 求职你所需要知道的一切\~
* [lingoose](https://github.com/henomis/lingoose) ⭐ 834 | 🐛 16 | 🌐 Go | 📅 2026-03-15 - 🪿 LinGoose it's a Go framework for developing LLMs-based application using pipelines
* [tree-of-thought-prompting](https://github.com/dave1010/tree-of-thought-prompting) ⭐ 821 | 🐛 2 | 📅 2023-12-09 - Using Tree-of-Thought Prompting to boost ChatGPT's reasoning
* [GPT-Prompts](https://github.com/jesselau76/gpt-prompts) ⭐ 809 | 🐛 2 | 📅 2025-04-02 - Useful GPT Prompts
* [ChatGPT-Academic-Prompt](https://github.com/xuhangc/chatgpt-academic-prompt) ⭐ 794 | 🐛 0 | 📅 2025-09-24 - Use ChatGPT for academic writing
* [prompt-layer-library](https://github.com/magnivorg/prompt-layer-library) ⭐ 791 | 🐛 27 | 🌐 Python | 📅 2026-10-29 - 🍰 PromptLayer - Maintain a log of your prompts and OpenAI API requests. Track, debug, and replay old completions.
* [contoso-chat](https://github.com/azure-samples/contoso-chat) ⚠️ Archived - This sample has the full End2End process of creating RAG application with Prompt Flow and AI Studio. It includes GPT 3.5 Turbo LLM application code, evaluations, deployment automation with AZD CLI, GitHub actions for evaluation and deployment and intent mapping for multiple LLM task mapping.
* [just-prompt](https://github.com/disler/just-prompt) ⭐ 734 | 🐛 20 | 🌐 Python | 📅 2025-08-10 - just-prompt is an MCP server that provides a unified interface to top LLM providers (OpenAI, Anthropic, Google Gemini, Groq, DeepSeek, and Ollama)
* [agent-manager](https://github.com/yoanwai/agent-manager) ⭐ 716 | 🐛 174 | 🌐 Go | 📅 2026-12-01 - The fastest developer workflow for every AI coding agent. Live status, quick prompts, worktrees, and diff review from one tmux TUI.
* [chatgpt-prompts-bug-bounty](https://github.com/taksec/chatgpt-prompts-bug-bounty) ⭐ 712 | 🐛 0 | 📅 2023-10-03 - ChatGPT Prompts for Bug Bounty & Pentesting
* [gollm](https://github.com/teilomillet/gollm) ⭐ 674 | 🐛 9 | 🌐 Go | 📅 2026-03-21 - Unified Go interface for Language Model (LLM) providers. Simplifies LLM integration with flexible prompt management and common task functions.
* [Athena-Public](https://github.com/winstonkoh87/athena-public) ⭐ 656 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - The Linux OS for AI Agents — Persistent memory, autonomy, and time-awareness for any LLM. Own the state. Rent the intelligence.
* [gateway](https://github.com/adaline/gateway) ⭐ 607 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-23 - The only fully local production-grade Super SDK that provides a simple, unified, and powerful interface for calling more than 200+ LLMs.
* [chatdev](https://github.com/10cl/chatdev) ⭐ 588 | 🐛 16 | 🌐 TypeScript | 📅 2024-08-05 - ChatDev IDE is an tools for building your ai agent, Whether it's NPCs in games or powerful agent tools, you can design what you want for this platform.
* [ama\_prompting](https://github.com/hazyresearch/ama_prompting) ⭐ 547 | 🐛 2 | 🌐 Python | 📅 2023-07-05 - Ask Me Anything language model prompting
* [Instructgpt-prompts](https://github.com/kevinamiri/instructgpt-prompts) ⭐ 540 | 🐛 0 | 📅 2025-11-13 - A collection of ChatGPT and GPT-3.5 instruction-based prompts for generating and classifying text.
* [gptstore-prompts](https://github.com/1003715231/gptstore-prompts) ⭐ 537 | 🐛 1 | 📅 2024-01-29 - Here are the Top 100 prompts on GPTStore, which we can use to learn and improve prompt engineering.
* [promptulate](https://github.com/undertone0809/promptulate) ⭐ 512 | 🐛 18 | 🌐 Python | 📅 2026-07-14 - 🚀Large language model automation and Autonomous Language Agents development framework. Build your LLM Agent Application in a pythonic way!
* [step\_into\_llm](https://github.com/mindspore-courses/step_into_llm) ⭐ 480 | 🐛 61 | 🌐 Jupyter Notebook | 📅 2025-12-22 - MindSpore online courses: Step into LLM
* [runprompt](https://github.com/chr15m/runprompt) ⭐ 444 | 🐛 8 | 🌐 Python | 📅 2026-09-07 - Run LLM prompts from your shell
* [ChatGPT-Prompt-Sample-Japanese](https://github.com/dahatake/chatgpt-prompt-sample-japanese) ⭐ 442 | 🐛 0 | 🌐 HTML | 📅 2026-11-26 - ChatGPT の Prompt のサンプルです。
* [GenerativeAI-Prompt-Sample-Japanese](https://github.com/dahatake/generativeai-prompt-sample-japanese) ⭐ 442 | 🐛 0 | 🌐 HTML | 📅 2026-11-26 - ChatGPTやCopilotなど各種生成AI用の「日本語]の Prompt のサンプル
* [Prompt-hunter](https://github.com/op7418/prompt-hunter) ⭐ 440 | 🐛 15 | 🌐 JavaScript | 📅 2023-04-20 - Save the Prompt and images from the Midjourney details page to your Notion page
* [EdgeChains](https://github.com/arakoodev/edgechains) ⭐ 434 | 🐛 438 | 🌐 JavaScript | 📅 2026-11-27 - EdgeChains.js Typescript/Javascript production-friendly Generative AI.  Based on Jsonnet. Works anywhere that Webassembly does. Prompts live declaratively & "outside code in config". Kubernetes & edge friendly. Compatible with OpenAI GPT, Gemini, Llama2, Anthropic, Mistral and others
* [azure-openai-llm-vector-langchain](https://github.com/kimtth/azure-openai-llm-vector-langchain) ⭐ 423 | 🐛 1 | 🌐 Python | 📅 2026-11-27 - Azure OpenAI, OSS LLM 🌊1. Vector db and 🦙langchain 🔎2. RAG ChatGpt demo 3. Microsoft ♾️LLM 🌌 libraries, etc.
* [chatbot-injections-exploits](https://github.com/cranot/chatbot-injections-exploits) ⭐ 411 | 🐛 1 | 📅 2023-02-24 - ChatBot Injection and Exploit Examples: A Curated List of Prompt Engineer Commands - ChatGPT
* [EasyInstruct](https://github.com/zjunlp/easyinstruct) ⭐ 406 | 🐛 1 | 🌐 Python | 📅 2024-12-23 - \[ACL 2024] An Easy-to-use Instruction Processing Framework for LLMs.
* [EDDI](https://github.com/labsai/eddi) ⭐ 393 | 🐛 130 | 🌐 Java | 📅 2026-12-01 - Prompt & Conversation Management Middleware for Conversational AI APIs such as OpenAI ChatGPT, Facebook Hugging Face, Anthropic Claude, Google Gemini and Ollama. Lean, restful, scalable, and cloud-native. Developed in Java, powered by Quarkus, provided with Docker, and orchestrated with Kubernetes or Openshift.
* [gpt-runner](https://github.com/nicepkg/gpt-runner) ⭐ 384 | 🐛 10 | 🌐 TypeScript | 📅 2023-09-11 - Conversations with your files! Manage and run your AI presets!
* [ChatGPT-Prompts](https://github.com/prathamkumar14/chatgpt-prompts) ⭐ 383 | 🐛 2 | 📅 2023-01-13 - AI is taking over slowly. Here are some use ChatGPT/API prompts that help you unlock 100% of your productivity.
* [generator](https://github.com/context-hub/generator) ⭐ 345 | 🐛 19 | 🌐 PHP | 📅 2026-10-22 - CTX: a tool that solves the context management gap when working with LLMs like ChatGPT or Claude. It helps developers organize and automatically collect information from their codebase into structured documents that can be easily shared with AI assistants.
* [chatgpt-prompts](https://github.com/jevantang/chatgpt-prompts) ⭐ 337 | 🐛 0 | 📅 2025-10-20 - 分门别类的 ChatGPT 中文引导语大全。
* [Share-to-ChatGPT-Shortcut](https://github.com/reorx/share-to-chatgpt-shortcut) ⭐ 334 | 🐛 0 | 📅 2023-04-06 - An Apple Shortcut for sharing text to ChatGPT using personalized prompts
* [text-to-colorscheme](https://github.com/svermeulen/text-to-colorscheme) ⭐ 319 | 🐛 6 | 🌐 Lua | 📅 2024-08-14 - Neovim colorschemes generated on the fly with a text prompt using ChatGPT
* [ChatGPT-OpenAI-Smart-Speaker](https://github.com/olney1/chatgpt-openai-smart-speaker) ⭐ 318 | 🐛 2 | 🌐 Python | 📅 2024-11-13 - This AI Smart Speaker uses speech recognition and text-to-speech to enable voice-driven conversations and vision capabilities with OpenAI and Agents. The user speaks a prompt into the microphone, and the program sends the prompt to OpenAI to generate a response. The response is then converted to an audio file and played back to the user.
* [chat-gpt-games](https://github.com/admtal/chat-gpt-games) ⭐ 309 | 🐛 6 | 📅 2024-01-08 - Prompts for playable games in ChatGPT
* [chatgpt-prompt-engineering-for-developers](https://github.com/kevin-free/chatgpt-prompt-engineering-for-developers) ⭐ 308 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-07-23 - 吴恩达《ChatGPT Prompt Engineering for Developers》课程中英版
* [powerplatform-prompts](https://github.com/pnp/powerplatform-prompts) ⭐ 305 | 🐛 6 | 📅 2026-09-28 - This repository contains a collection of prompt examples to be used with GPT models in the Power Platform.
* [IntelliNode](https://github.com/barqawiz/intellinode) ⭐ 277 | 🐛 3 | 🌐 JavaScript | 📅 2026-10-05 - Access the latest AI models like ChatGPT, LLaMA, Stable Diffusion, WaveNet, and beyond through a unified prompt layer and performance evaluation
* [IntelliNode](https://github.com/intelligentnode/intellinode) ⭐ 277 | 🐛 3 | 🌐 JavaScript | 📅 2026-10-05 - Access the latest AI models like ChatGPT, LLaMA, Diffusion, Hugging face, and beyond through a unified prompt layer and performance evaluation
* [aicodeprep-gui](https://github.com/detroittommy879/aicodeprep-gui) ⭐ 274 | 🐛 12 | 🌐 Python | 📅 2026-10-14 - Surgical context engineering with a nice UI, Windows, Mac, Linux, BSD, anywhere where python & Qt run
* [chatgpt-lite](https://github.com/blrchen/chatgpt-lite) ⭐ 271 | 🐛 2 | 🌐 TypeScript | 📅 2026-04-19 - Fast ChatGPT UI with support for both OpenAI and Azure OpenAI. 快速的ChatGPT UI，支持OpenAI和Azure OpenAI。
* [chatgpt-prompts](https://github.com/carterleffen/chatgpt-prompts) ⭐ 257 | 🐛 2 | 📅 2023-03-26 - Here are the prompts I’ve created and want to share.
* [ResearchChatGPT](https://github.com/hollobit/researchchatgpt) ⭐ 257 | 🐛 0 | 📅 2023-03-19 - 50 use cases of ChatGPT for research work
* [keras-llm-robot](https://github.com/smalltong02/keras-llm-robot) ⭐ 251 | 🐛 0 | 🌐 Python | 📅 2025-01-05 - A web UI Project In order to learn the large language model. This project includes features such as chat, quantization, fine-tuning, prompt engineering templates, and multimodality.
* [ChatGPT-Assistant](https://github.com/pierxuy/chatgpt-assistant) ⭐ 244 | 🐛 0 | 🌐 Python | 📅 2024-07-22 - 基于Streamlit搭建的ChatGPT对话助手，无须科学上网即可使用，可免费云部署。支持多窗口、语音交流、对话留存、上下文预设以及参数调节等功能。
* [presentation-design-prompts](https://github.com/slidespeak/presentation-design-prompts) ⭐ 244 | 🐛 0 | 📅 2026-09-30 - Free presentation slide design.md you can paste into ChatGPT, Claude or any of your AI tools.
* [chat-gpt-prompts-from-aiprm](https://github.com/gabriel-kaam/chat-gpt-prompts-from-aiprm) ⭐ 243 | 🐛 0 | 🌐 PHP | 📅 2026-11-01 - Compilations of ChatGPT Prompts from AIPRM
* [ComfyUI-N-Nodes](https://github.com/nuked88/comfyui-n-nodes) ⭐ 240 | 🐛 29 | 🌐 Python | 📅 2026-09-27 - A suite of custom nodes for ConfyUI that includes GPT text-prompt generation, LoadVideo, SaveVideo, LoadFramesFromFolder and FrameInterpolator
* [npi](https://github.com/npi-ai/npi) ⭐ 230 | 🐛 6 | 🌐 Python | 📅 2025-03-31 - Tool use APIs platform for AI Agent
* [jopilot-4-job-seekers](https://github.com/jopilot-net/jopilot-4-job-seekers) ⭐ 213 | 🐛 2 | 🌐 C# | 📅 2024-10-23 - The prompts supported by JoPilot
* [InstructZero](https://github.com/lichang-chen/instructzero) ⭐ 201 | 🐛 6 | 🌐 Python | 📅 2024-07-23 - Official Implementation of InstructZero; the first framework to optimize bad prompts of ChatGPT(API LLMs) and finally obtain good prompts!
* [prompta](https://github.com/iansinnott/prompta) ⚠️ Archived - ChatGPT UI that is keyboard-centric, mobile friendly, can syncs chat history across devices and search past conversations.
* [prompt-engineering-for-javascript-developers](https://github.com/dabit3/prompt-engineering-for-javascript-developers) ⭐ 152 | 🐛 0 | 📅 2023-08-24 - Notes summarized from ChatGPT Prompt Engineering for Developers by DeepLearning.ai
* [chatgpt-text-to-midjourney-image](https://github.com/barretlee/chatgpt-text-to-midjourney-image) ⭐ 148 | 🐛 0 | 🌐 JavaScript | 📅 2023-04-04 - Optimize the prompt using ChatGPT, then send it to Replicate to create an image.
* [GPTWorld](https://github.com/srush/gptworld) ⭐ 143 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2023-05-12 - A puzzle to learn about prompting
* [chat-gpt-quine](https://github.com/fullthom/chat-gpt-quine) ⭐ 127 | 🐛 0 | 🌐 Python | 📅 2023-04-18 - @realtimeai someone tried to make a self-improving prompt with chatgpt a few weeks back. it only took 11 generations for it to collapse into a... pathological mode.
* [aish](https://github.com/aishell-io/aish) ⭐ 123 | 🐛 8 | 🌐 TypeScript | 📅 2023-08-14 - A ChatGPT CLI with local storage for prompts and messages.
* [chat-key](https://github.com/overflowy/chat-key) ⚠️ Archived - Supercharge your productivity with ChatGPT and AutoHotkey 🚀
* [ChatGPT-Workflows](https://github.com/rongnianxin/chatgpt-workflows) ⭐ 77 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-01 - ChatGPT 与 Codex 的可验证工作流、断点交接、网页增强和本地工具
* [taskade](https://github.com/taskade/taskade) ⭐ 73 | 🐛 3 | 📅 2026-11-19 - The AI-native workspace platform. Build apps, deploy agents, automate workflows — from one prompt.
* [SchemaGPT](https://github.com/u-hubar/schemagpt) ⭐ 69 | 🐛 1 | 🌐 Python | 📅 2023-02-03 - Python library for RDF Schemas generation from prompts using GPT-3 magic 🪄🪄🪄
* [blender\_jarvis](https://github.com/dene33/blender_jarvis) ⭐ 64 | 🐛 1 | 🌐 Python | 📅 2022-12-12 - Control Blender through text prompts with help of ChatGPT
* [CaFo](https://github.com/zrrskywalker/cafo) ⭐ 45 | 🐛 1 | 📅 2023-06-14 - \[CVPR 2023] Prompt, Generate, then Cache: Cascade of Foundation Models makes Strong Few-shot Learners
* [ChatGPT-Adventure](https://github.com/capnmidnight/chatgpt-adventure) ⭐ 44 | 🐛 2 | 🌐 JavaScript | 📅 2022-12-08 - A starting prompt for ChatGPT to create a text-adventure game
* [langchain-and-elevenlabs-with-pdf-analysis](https://github.com/unicornlaunching/langchain-and-elevenlabs-with-pdf-analysis) ⭐ 38 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-04-10 - How might we mix OpenAI and Langchain and ElevenLabs to speak out responses to prompts using a body of knowledge encapsulated in PDFs?
* [chatGPT-prompt-scripts](https://github.com/wincheshe/chatgpt-prompt-scripts) ⭐ 31 | 🐛 1 | 🌐 JavaScript | 📅 2025-01-08 - 油猴 chatgpt Prompt 脚本插件，在chatgpt聊天框导入Prompt 对话框
* [ccline](https://github.com/jianshuo/ccline) ⭐ 30 | 🐛 1 | 🌐 Shell | 📅 2026-11-17 - Type a thought at your zsh prompt, get an answer — and run the command it suggests
* [squidgy-prompts](https://github.com/squidgyai/squidgy-prompts) ⭐ 26 | 🐛 1 | 📅 2023-03-05 - #chatgpt and language learning?we’ve just released an open source set of prompts to help learners build decks, sentence mine, correct grammar, play word games and more. can be used on their own or in @squidgiesapp.
* [gpt3-interview-bot](https://github.com/promptable/gpt3-interview-bot) ⭐ 23 | 🐛 1 | 🌐 Python | 📅 2022-12-01 - GPT3 Interview Chatbot
* [eval-harness](https://github.com/nano-step/eval-harness) ⭐ 18 | 🐛 29 | 🌐 Shell | 📅 2026-11-04 - Behavior-regression testing for LLM agents. 4-class attribution, 6-field FAIL schema, $-cost gating, flaky detection. Bash + jq. Works with opencode today, runner-pluggable.
* [soren](https://github.com/jacksonmills/soren) ⭐ 12 | 🐛 0 | 📅 2023-04-01 - SorenCAI is an AI software engineer assistant prompt
* [fellow](https://github.com/manuelzierl/fellow) ⭐ 5 | 🐛 22 | 🌐 Python | 📅 2025-06-28 - Fellow is a command-line interface (CLI) tool that acts as an autonomous software engineering assistant. It uses the OpenAI API to perform various structured tasks by reasoning step-by-step, executing commands, and maintaining a log of its activities.
* [CWK-ChatGPT-MidJourney-Prompt-Template](https://github.com/neobundy/cwk-chatgpt-midjourney-prompt-template) - cwk-chatgpt-midjourney-prompt-template v1.2probably the last version: 23 prompt types supported.i will switch to an object oriented approach: a complete rewrite. it will work better with chatgpt.there's a 1.2 light branch in the repo dropping a few …
* [unleashedgpt](https://github.com/ambr0sial/unleashedgpt) - UnleashedGPT: Yet Another ChatGPT Jailbreak
* [chat-gpt-prompts-from-aiprm-zh](https://github.com/adambear/chat-gpt-prompts-from-aiprm-zh) - 来自aiprm社区的两千多个ChatGPT提示，使用GPT3.5的API完成的中文翻译
* [lunary](https://github.com/lunary-ai/lunary) - The production toolkit for LLMs. Observability, prompt management and evaluations.
* [codexia](https://github.com/milisp/codexia) - A powerful GUI/IDE and Toolkit for Codex CLI. Fork chat + FileTree + prompt notepad, Codex community and more
* [codexia](https://github.com/codexia-team/codexia) - A powerful GUI/IDE and Toolkit for Codex CLI. Fork chat + FileTree + prompt notepad + git worktree and more
* [vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) - Vibe Coding 从入门到精通教程｜AI 结对编程工作流｜Prompt、Skill、Workflow、上下文管理、codex实战指南

## Chatbots

* [openclaw](https://github.com/openclaw/openclaw) ⭐ 395,487 | 🐛 9,508 | 🌐 TypeScript | 📅 2026-12-01 - Your own personal AI assistant. Any OS. Any Platform. The lobster way. 🦞
* [ragflow](https://github.com/infiniflow/ragflow) ⭐ 94,986 | 🐛 1,363 | 🌐 Go | 📅 2026-12-01 - RAGFlow is an open-source RAG (Retrieval-Augmented Generation) engine based on deep document understanding.
* [NextChat](https://github.com/chatgptnextweb/nextchat) ⭐ 88,997 | 🐛 875 | 🌐 TypeScript | 📅 2026-10-20 - ✨ Local and Fast AI Assistant. Support: Web | iOS | MacOS | Android |  Linux | Windows
* [ruflo](https://github.com/ruvnet/ruflo) ⭐ 82,723 | 🐛 588 | 🌐 TypeScript | 📅 2026-12-01 - Codex Integration
* [gpt4all](https://github.com/nomic-ai/gpt4all) ⭐ 77,336 | 🐛 772 | 🌐 C++ | 📅 2025-05-27 - gpt4all: a chatbot trained on a massive collection of clean assistant data including code, stories and dialogue
* [embedchain](https://github.com/embedchain/embedchain) ⭐ 69,832 | 🐛 1,049 | 🌐 Python | 📅 2026-11-27 - Framework to easily create LLM powered bots over any dataset.
* [anything-llm](https://github.com/mintplex-labs/anything-llm) ⭐ 68,813 | 🐛 375 | 🌐 JavaScript | 📅 2026-11-24 - Open-source ChatGPT equivalent experience for both open and close source LLMs, embedders, and vector databases. Supports unlimited documents, threads, and concurrent users and management all in a very clean UI.
* [gpt4free](https://github.com/xtekky/gpt4free) ⭐ 67,149 | 🐛 5 | 🌐 Python | 📅 2026-11-30 - decentralising the Ai Industry, free gpt-4/3.5 scripts through several reverse engineered api's ( poe.com, phind.com, chat.openai.com, phind.com, writesonic.com, sqlchat.ai, t3nsor.com, you.com etc...)
* [autogen](https://github.com/microsoft/autogen) ⚠️ Archived - Enable Next-Gen Large Language Model Applications. Join our Discord: <https://discord.gg/pAbnFJrkgZ>
* [LocalAI](https://github.com/go-skynet/localai) ⭐ 50,635 | 🐛 235 | 🌐 Go | 📅 2026-12-01 - :robot: Self-hosted, community-driven simple local OpenAI-compatible API written in go. Can be used as a drop-in replacement for OpenAI, running on CPU with consumer-grade hardware. API for ggml compatible models, for instance: llama.cpp, alpaca.cpp, gpt4all.cpp, vicuna, koala, gpt4all-j, cerebras
* [LocalAI](https://github.com/mudler/localai) ⭐ 50,635 | 🐛 235 | 🌐 Go | 📅 2026-12-01 - :robot: The free, Open Source alternative to OpenAI, Claude and others. Self-hosted and local-first. Drop-in replacement for OpenAI,  running on consumer-grade hardware. No GPU required. Runs gguf, transformers, diffusers and many more models architectures. Features: Generate Text, Audio, Video, Images, Voice Cloning, Distributed inference
* [nanobot](https://github.com/hkuds/nanobot) ⭐ 50,474 | 🐛 865 | 🌐 Python | 📅 2026-12-01 - "🐈 nanobot: The Ultra-Lightweight Personal AI Agent"
* [chatgpt-on-wechat](https://github.com/zhayujie/chatgpt-on-wechat) ⭐ 48,157 | 🐛 64 | 🌐 Python | 📅 2026-12-01 - Wechat robot based on ChatGPT,  which using OpenAI api and itchat library. 使用ChatGPT搭建微信聊天机器人，基于GPT3.5 API和itchat实现
* [AstrBot](https://github.com/astrbotdevs/astrbot) ⭐ 47,801 | 🐛 1,302 | 🌐 Python | 📅 2026-12-01 - ✨ 易上手的多平台 LLM 聊天机器人及开发框架 ✨ 平台支持 QQ、QQ频道、Telegram、微信、企微、飞书 | MCP 服务器、OpenAI、DeepSeek、Gemini、硅基流动、月之暗面、Ollama、OneAPI、Dify 等。附带 WebUI。
* [quivr](https://github.com/quivrhq/quivr) ⭐ 39,665 | 🐛 20 | 🌐 Go | 📅 2026-12-01 - 4 turbo, Private, Anthropic, VertexAI, Ollama, LLMs, that you can share with users !  Local & Private alternative to OpenAI GPTs & ChatGPT powered by retrieval-augmented generation.
* [FastChat](https://github.com/lm-sys/fastchat) ⭐ 39,549 | 🐛 1,039 | 🌐 Python | 📅 2026-05-01 - The release repo for "Vicuna: An Open Chatbot Impressing GPT-4"
* [Langchain-Chatchat](https://github.com/chatchat-space/langchain-chatchat) ⭐ 38,711 | 🐛 21 | 🌐 Python | 📅 2025-11-10 - Langchain-Chatchat（原Langchain-ChatGLM）基于 Langchain 与 ChatGLM 等语言模型的本地知识库问答 | Langchain-Chatchat (formerly langchain-ChatGLM), local knowledge based LLM (like ChatGLM) QA app with langchain
* [WeKnora](https://github.com/tencent/weknora) ⭐ 38,551 | 🐛 1,169 | 🌐 Go | 📅 2026-12-01 - LLM-powered framework for deep document understanding, semantic retrieval, and context-aware answers using RAG paradigm.
* [Open-Assistant](https://github.com/laion-ai/open-assistant) ⭐ 37,344 | 🐛 295 | 🌐 Python | 📅 2024-08-17 - OpenAssistant is a chat-based assistant that understands tasks, can interact with third-party systems, and retrieve information dynamically to do so.
* [ChatPDF](https://github.com/anil-matcha/chatpdf) ⭐ 37,149 | 🐛 29 | 🌐 JavaScript | 📅 2026-12-01 - Chat with any PDF. Easily upload the PDF documents you'd like to chat with. Instant answers. Ask questions, extract information, and summarize documents with AI. Sources included.
* [chatbot-ui](https://github.com/mckaywrigley/chatbot-ui) ⭐ 33,306 | 🐛 245 | 🌐 TypeScript | 📅 2024-08-03 - An open source ChatGPT UI.
* [chatbot-ui-pro](https://github.com/mckaywrigley/chatbot-ui-pro) ⭐ 33,306 | 🐛 245 | 🌐 TypeScript | 📅 2024-08-03 - AI search & chat for Balaji Srinivasan's "The Network State."
* [sim](https://github.com/simstudioai/sim) ⭐ 30,250 | 🐛 340 | 🌐 TypeScript | 📅 2026-12-01 - Sim Studio is an open-source AI agent workflow builder. Sim Studio's interface is a lightweight, intuitive way to quickly build and deploy LLMs that connect with your favorite tools.
* [mastra](https://github.com/mastra-ai/mastra) ⭐ 29,930 | 🐛 883 | 🌐 TypeScript | 📅 2026-12-01 - The TypeScript AI agent framework. ⚡ Assistants, RAG, observability. Supports any LLM: GPT-4, Claude, Gemini, Llama.
* [repopack](https://github.com/yamadashy/repopack) ⭐ 29,545 | 🐛 180 | 🌐 TypeScript | 📅 2026-11-30 - 📦 Repopack is a powerful tool that packs your entire repository into a single, AI-friendly file. Perfect for when you need to feed your codebase to Large Language Models (LLMs) or other AI tools like Claude, ChatGPT, and Gemini.
* [repomix](https://github.com/yamadashy/repomix) ⭐ 29,545 | 🐛 180 | 🌐 TypeScript | 📅 2026-11-30 - 📦 Repomix (formerly Repopack) is a powerful tool that packs your entire repository into a single, AI-friendly file. Perfect for when you need to feed your codebase to Large Language Models (LLMs) or other AI tools like Claude, ChatGPT, and Gemini.
* [LLaVA](https://github.com/haotian-liu/llava) ⭐ 25,097 | 🐛 1,140 | 🌐 Python | 📅 2024-08-12 - Large Language-and-Vision Assistant built towards multimodal GPT-4 level capabilities.
* [pandas-ai](https://github.com/gventuri/pandas-ai) ⭐ 23,972 | 🐛 24 | 🌐 Python | 📅 2025-10-28 - 4, Anthropic, VertexAI) and RAG.
* [pandas-ai](https://github.com/sinaptik-ai/pandas-ai) ⭐ 23,972 | 🐛 24 | 🌐 Python | 📅 2025-10-28 - 4, Anthropic, VertexAI) and RAG.
* [ai-chatbot](https://github.com/vercel-labs/ai-chatbot) ⭐ 21,082 | 🐛 40 | 🌐 TypeScript | 📅 2026-11-03 - A full-featured, hackable Next.js AI chatbot built by Vercel Labs
* [ai-chatbot](https://github.com/vercel/ai-chatbot) ⭐ 21,082 | 🐛 40 | 🌐 TypeScript | 📅 2026-11-03 - A full-featured, hackable Next.js AI chatbot built by Vercel
* [chatgpt-mirai-qq-bot](https://github.com/lss233/chatgpt-mirai-qq-bot) ⭐ 19,326 | 🐛 2 | 🌐 Python | 📅 2026-10-22 - 🚀 一键部署！真正的 AI 聊天机器人！支持ChatGPT、文心一言、讯飞星火、Bing、Bard、ChatGLM、POE，多账号，人设调教，虚拟女仆、图片渲染、语音发送 | 支持 QQ、Telegram、Discord、微信 等平台
* [kirara-ai](https://github.com/lss233/kirara-ai) ⭐ 19,326 | 🐛 2 | 🌐 Python | 📅 2026-10-22 - 🤖 可 DIY 的 多模态 AI 聊天机器人 | 🚀 快速接入 微信、 QQ、Telegram、等聊天平台 | 🦈支持DeepSeek、Grok、Claude、Ollama、Gemini、OpenAI | 工作流系统、网页搜索、AI画图、人设调教、虚拟女仆、语音对话 |
* [LangBot](https://github.com/langbot-app/langbot) ⭐ 19,308 | 🐛 101 | 🌐 Python | 📅 2026-12-01 - Slack 🧩 Integrated with ChatGPT、DeepSeek、Dify、n8n、Claude、Google Gemini、xAI、PPIO、Ollama、阿里云百炼、SiliconFlow、Qwen、Moonshot、SillyTraven、MCP、WeClone etc. LLM & Agent
* [langchainjs](https://github.com/hwchase17/langchainjs) ⭐ 18,380 | 🐛 879 | 🌐 TypeScript | 📅 2026-12-01 - we've implemented autogpt in js, along with new read and write tools to write files, which can be backed by both your local filesystem in node.js as well as an in-memory filesystem in all other js envs. we'll be evolving this over time. example here
* [open-im-server](https://github.com/openimsdk/open-im-server) ⭐ 16,789 | 🐛 143 | 🌐 Go | 📅 2026-11-17 - IM Chat ChatGPT
* [gpt4-pdf-chatbot-langchain](https://github.com/mayooear/gpt4-pdf-chatbot-langchain) ⚠️ Archived - GPT4 & LangChain Chatbot for large PDF docs
* [ai-pdf-chatbot-langchain](https://github.com/mayooear/ai-pdf-chatbot-langchain) ⚠️ Archived - LangChain & LangGraph AI chatbot for large PDF docs
* [agents](https://github.com/livekit/agents) ⭐ 15,421 | 🐛 1,044 | 🌐 Python | 📅 2026-12-01 - A powerful framework for building realtime voice AI agents 🤖🎙️📹
* [ChuanhuChatGPT](https://github.com/gaizhenbiao/chuanhuchatgpt) ⭐ 15,222 | 🐛 131 | 🌐 Python | 📅 2026-09-16 - GUI for ChatGPT API
* [KeepChatGPT](https://github.com/xcanwin/keepchatgpt) ⭐ 14,884 | 🐛 123 | 🌐 JavaScript | 📅 2026-11-11 - 让我们在使用ChatGPT过程中更高效、更顺畅，完美解决ChatGPT网络错误，不再频繁地刷新网页，足足省去10个多余的步骤。还可以取消后台监管审计。解决了这几类报错: (1) NetworkError when attempting to fetch resource. (2) Something went wrong. If this issue persists please contact us through our help center at help.openai.com. (3) This content may violate our content policy. (4) Conversation not found.
* [voice-pro](https://github.com/abus-aikorea/voice-pro) ⭐ 13,487 | 🐛 62 | 🌐 Python | 📅 2026-07-13 - Gradio WebUI for audio processing, powered by Whisper (OpenAI-Whisper, Faster-Whisper, Whisper-Timestamped). Features Voice Changer(RVC), zero-shot Voice Cloning (E2, F5-TTS, CosyVoice), YouTube downloading, vocal isolation(UVR5), Text-to-Speech (Edge-TTS, kokoro), and multi-language translation. Perfect for content creators and developers.
* [bisheng](https://github.com/dataelement/bisheng) ⭐ 12,484 | 🐛 47 | 🌐 Python | 📅 2026-12-01 - BISHENG is an open LLM devops platform for next generation Enterprise AI applications. Powerful and comprehensive features include: GenAI workflow, RAG, Agent, Unified model management, Evaluation, SFT, Dataset Management, Enterprise-level System Management, Observability and more.
* [open-whispr](https://github.com/herotools/open-whispr) ⭐ 12,479 | 🐛 525 | 🌐 JavaScript | 📅 2026-12-01 - Voice-to-text dictation app with local Whisper models and OpenAI API. Privacy-first, cross-platform, global hotkey activated.
* [openwhispr](https://github.com/openwhispr/openwhispr) ⭐ 12,479 | 🐛 525 | 🌐 JavaScript | 📅 2026-12-01 - Voice-to-text dictation app with local (Nvidia Parakeet/Whisper) and cloud models. Privacy-first and available cross-platform.
* [MOSS](https://github.com/openmoss/moss) ⭐ 12,388 | 🐛 244 | 🌐 Python | 📅 2026-09-06 - An open-source tool-augmented conversational language model from Fudan University
* [wechat-bot](https://github.com/wangrongding/wechat-bot) ⭐ 11,575 | 🐛 121 | 🌐 JavaScript | 📅 2026-09-04 - 🤖一个基于OpenAi  ChatGPT + WeChaty 实现的微信机器人 ，可以用来帮助你自动回复微信消息，或者管理微信群/好友，检测僵尸粉等...
* [bytebot](https://github.com/bytebot-ai/bytebot) ⚠️ Archived - Bytebot is the container for desktop agents.
* [llama-gpt](https://github.com/getumbrel/llama-gpt) ⭐ 10,925 | 🐛 98 | 🌐 TypeScript | 📅 2024-04-23 - A self-hosted, offline, ChatGPT-like chatbot. Powered by Llama 2. 100% private, with no data leaving your device. New: Code Llama support!
* [dolly](https://github.com/databrickslabs/dolly) ⭐ 10,803 | 🐛 5 | 🌐 Python | 📅 2023-06-30 - Databricks’ Dolly, a large language model trained on the Databricks Machine Learning Platform
* [rakazo](https://github.com/elie222/rakazo) ⭐ 10,489 | 🐛 511 | 🌐 TypeScript | 📅 2026-12-01 - Open-source Grok Bot alternative. Choose your own model and sandbox.
* [evolution-api](https://github.com/evolutionapi/evolution-api) ⭐ 10,230 | 🐛 279 | 🌐 TypeScript | 📅 2026-11-23 - Evolution API is an open-source WhatsApp integration API
* [evolution-api](https://github.com/evolution-foundation/evolution-api) ⭐ 10,230 | 🐛 279 | 🌐 TypeScript | 📅 2026-11-23 - Evolution API is an open-source WhatsApp integration API
* [ChatRWKV](https://github.com/blinkdl/chatrwkv) ⭐ 9,476 | 🐛 62 | 🌐 Python | 📅 2026-07-19 - ChatRWKV is like ChatGPT but powered by RWKV (100% RNN) language model, and open source.
* [BetterChatGPT](https://github.com/ztjhz/betterchatgpt) ⭐ 8,372 | 🐛 247 | 🌐 TypeScript | 📅 2024-08-14 - Play and chat smarter with Better ChatGPT - an amazing open-source web app with a better UI for exploring OpenAI's ChatGPT API! (Website + Windows + MacOS + Linux)
* [ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ⭐ 8,205 | 🐛 6 | 🌐 Python | 📅 2026-12-01 - Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
* [gpt-computer-assistant](https://github.com/onuratakan/gpt-computer-assistant) ⭐ 7,970 | 🐛 38 | 🌐 Python | 📅 2026-06-18 - gpt-4o for windows, macos and ubuntu
* [gpt-computer-assistant](https://github.com/upsonic/gpt-computer-assistant) ⭐ 7,970 | 🐛 38 | 🌐 Python | 📅 2026-06-18 - gpt-4o for windows, macos and linux
* [Upsonic](https://github.com/upsonic/upsonic) ⭐ 7,970 | 🐛 38 | 🌐 Python | 📅 2026-06-18 - We do NOT and WILL not have any Crypto Projects, they are a complete SCAM | Task oriented AI agent framework for digital workers and vertical AI agents
* [multi-agent-orchestrator](https://github.com/awslabs/multi-agent-orchestrator) ⭐ 7,806 | 🐛 136 | 🌐 Python | 📅 2026-11-11 - Flexible and powerful framework for managing multiple AI agents and handling complex conversations
* [agent-squad](https://github.com/awslabs/agent-squad) ⭐ 7,806 | 🐛 136 | 🌐 Python | 📅 2026-11-11 - Flexible and powerful framework for managing multiple AI agents and handling complex conversations
* [gpt-ai-assistant](https://github.com/memochou1993/gpt-ai-assistant) ⭐ 7,732 | 🐛 15 | 🌐 JavaScript | 📅 2026-06-08 - OpenAI + LINE + Vercel = GPT AI Assistant
* [gpt4free-ts](https://github.com/xiangsx/gpt4free-ts) ⭐ 7,636 | 🐛 48 | 🌐 TypeScript | 📅 2024-09-04 - This is a replication project for the typescript version of xtekky/gpt4free
* [privateGPT](https://github.com/samuraigpt/privategpt) ⭐ 7,233 | 🐛 12 | 🌐 Python | 📅 2026-12-01 - An app to interact privately with your documents using the power of GPT, 100% privately, no data leaks
* [open-dots](https://github.com/anil-matcha/open-dots) ⭐ 7,233 | 🐛 12 | 🌐 Python | 📅 2026-12-01 - Open-source, self-hosted AI agent workspace and alternative to OpenAI Dots, Meta Muse, Grok Bot, Instinct, Manus Cue, Claude Cowork, and ChatGPT agent. MIT-licensed; includes chat, connectors, approvals, and optional computer use. Early prototype.
* [big-agi](https://github.com/enricoros/big-agi) ⭐ 7,167 | 🐛 192 | 🌐 TypeScript | 📅 2026-12-01 - 💬 Personal AI application powered by GPT-4 and beyond, with AI personas, AGI functions, text-to-image, voice, response streaming, code highlighting and execution, PDF import, presets for developers, much more. Deploy and gift #big-AGI-energy! Using Next.js, React, Joy.
* [pdfGPT](https://github.com/bhaskatripathi/pdfgpt) ⭐ 7,166 | 🐛 48 | 🌐 Python | 📅 2026-03-06 - PDF GPT allows you to chat with the contents of your PDF file by using GPT capabilities. The only open source solution to turn your pdf files in a chatbot!
* [wukong-robot](https://github.com/wzpan/wukong-robot) ⭐ 7,139 | 🐛 70 | 🌐 Python | 📅 2026-11-25 - 🤖 wukong-robot 是一个简单、灵活、优雅的中文语音对话机器人/智能音箱项目，支持ChatGPT多轮对话能力，还可能是首个支持脑机交互的开源智能音箱项目。
* [aidea](https://github.com/mylxsw/aidea) ⭐ 6,933 | 🐛 23 | 🌐 Dart | 📅 2026-03-04 - AIdea 是一款支持 GPT  以及国产大语言模型通义千问、文心一言等，支持 Stable Diffusion 文生图、图生图、 SDXL1.0、超分辨率、图片上色的全能型 APP。
* [podcastfy](https://github.com/souzatharsis/podcastfy) ⭐ 6,872 | 🐛 123 | 🌐 Python | 📅 2026-05-04 - An Open Source Python alternative to NotebookLM's podcast feature: Transforming Multimodal Content into Captivating Multilingual Audio Conversations with GenAI
* [WeChatFerry](https://github.com/lich0821/wechatferry) ⚠️ Archived - 微信逆向，微信机器人，可接入 ChatGPT、ChatGLM、讯飞星火、Tigerbot等大模型。Hook WeChat.
* [rags](https://github.com/run-llama/rags) ⚠️ Archived - Build ChatGPT over your data, all with natural language
* [deepchat](https://github.com/thinkinaixyz/deepchat) ⭐ 6,419 | 🐛 16 | 🌐 TypeScript | 📅 2026-11-30 - 🐬DeepChat - A smart assistant that connects powerful AI to your personal world
* [Everywhere](https://github.com/dearva/everywhere) ⭐ 6,384 | 🐛 19 | 🌐 C# | 📅 2026-12-01 - A context-aware AI assistant for your desktop. Ready to respond intelligently, seamlessly integrating multiple LLMs and MCP tools.
* [Everywhere](https://github.com/sylinko/everywhere) ⭐ 6,384 | 🐛 19 | 🌐 C# | 📅 2026-12-01 - On-screen aware AI assistant for your desktop. Uses current app context, multiple LLMs, and MCP tools to help you act across apps.
* [LoopForge](https://github.com/tencent/loopforge) ⭐ 6,246 | 🐛 540 | 🌐 Go | 📅 2026-12-01 - Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.
* [marvin](https://github.com/prefecthq/marvin) ⭐ 6,205 | 🐛 155 | 🌐 Python | 📅 2026-12-01 - 🤖🪄 A batteries-included library for GPT-powered bots and AI functions
* [ecoute](https://github.com/sevask/ecoute) ⭐ 6,023 | 🐛 116 | 🌐 Python | 📅 2026-04-08 - Ecoute is a live transcription tool that provides real-time transcripts for both the user's microphone input (You) and the user's speakers output (Speaker) in a textbox. It also generates a suggested response using OpenAI's GPT-3.5 for the user to say based on the live transcription of the conversation.
* [nod](https://github.com/n8n-io/nod) ⭐ 5,774 | 🐛 144 | 🌐 TypeScript | 📅 2026-12-01 - Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.
* [casibase](https://github.com/casibase/casibase) ⭐ 5,761 | 🐛 49 | 🌐 Go | 📅 2026-11-06 - ⚡️Open-source LangChain-like AI knowledge database with web UI,and Enterprise SSO⚡️, supports OpenAI, AI/ML API, Azure, HuggingFace, OpenRouter, ChatGLM and local models, chat demo: <https://ai.casbin.com>, admin portal demo: <https://ai.casibase.com>
* [openagent](https://github.com/the-open-agent/openagent) ⭐ 5,761 | 🐛 49 | 🌐 Go | 📅 2026-11-06 - Next-generation personal AI assistant powered by LLM, RAG and agent loops. Supporting computer-use, browser-use and coding agent with 30+ model providers, MCP-compatible tools, visual workflow builder and admin dashboard. Demo: <https://demo.openagentai.org>
* [chatgpt\_telegram\_bot](https://github.com/karfly/chatgpt_telegram_bot) ⭐ 5,557 | 🐛 58 | 🌐 Python | 📅 2026-06-14 - cómo integrar chatgpt con gpt-4 en telegram://t.co/fyumptn5vjvía @hipertextual
* [OpenChat](https://github.com/openchatai/openchat) ⚠️ Archived - Run and create custom ChatGPT-like bots with OpenChat, embed and share these bots anywhere, the open-source chatbot console.
* [Bard-API](https://github.com/dsdanielpark/bard-api) ⚠️ Archived - The unofficial python package that returns response of Google Bard through cookie value.
* [DeepAnalyze](https://github.com/ruc-datalab/deepanalyze) ⭐ 4,857 | 🐛 27 | 🌐 Python | 📅 2026-11-02 - DeepAnalyze is the first agentic LLM for autonomous data science.
* [gpt4all-ui](https://github.com/nomic-ai/gpt4all-ui) ⭐ 4,793 | 🐛 180 | 🌐 Python | 📅 2026-11-03 - gpt4all chatbot ui
* [ChatGPT-wechat-bot](https://github.com/autumnwhj/chatgpt-wechat-bot) ⭐ 4,710 | 🐛 105 | 🌐 TypeScript | 📅 2025-10-23 - ChatGPT for wechat <https://github.com/AutumnWhj/ChatGPT-wechat-bot> ⭐ 4,710 | 🐛 105 | 🌐 TypeScript | 📅 2025-10-23
* [ChatGPT-On-CS](https://github.com/lrhh123/chatgpt-on-cs) ⭐ 4,662 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-10 - 基于大模型的智能对话客服工具，支持微信、千牛、哔哩哔哩、抖音企业号、抖音、抖店、微博聊天、小红书专业号运营、小红书、知乎等平台接入，可选择 GPT3.5/GPT4.0/ 懒人百宝箱 （后续会支持更多平台），能处理文本、语音和图片，通过插件访问操作系统和互联网等外部资源，支持基于自有知识库定制企业 AI 应用。
* [ChatGPT-On-CS](https://github.com/cs-lazy-tools/chatgpt-on-cs) ⭐ 4,662 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-10 - 基于大模型的智能对话客服工具，支持微信、千牛、哔哩哔哩、抖音企业号、抖音、抖店、微博聊天、小红书专业号运营、小红书、知乎等平台接入，可选择 GPT3.5/GPT4.0/ 懒人百宝箱 （后续会支持更多平台），能处理文本、语音和图片，通过插件访问操作系统和互联网等外部资源，支持基于自有知识库定制企业 AI 应用。
* [agency-swarm](https://github.com/vrsen/agency-swarm) ⭐ 4,646 | 🐛 13 | 🌐 Python | 📅 2026-11-28 - The only reliable agent framework built on top of the latest OpenAI Assistants API.
* [vbot](https://github.com/hanson/vbot) ⭐ 4,637 | 🐛 65 | 🌐 PHP | 📅 2026-05-30 - 微信，企微，机器人，企业微信，企微机器人，微信机器人，聚合聊天，RPA，协议，hook，逆向，worktool，ntwork，群发，自动回复，chatgpt，API对接，稳定防封全语言通用，企业定制/SCRM/SAAS专用
* [ChatGPT-CodeReview](https://github.com/anc95/chatgpt-codereview) ⭐ 4,488 | 🐛 61 | 🌐 JavaScript | 📅 2026-08-10 - 🐥 A code review bot powered by ChatGPT
* [linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server) ⭐ 4,356 | 🐛 138 | 🌐 Python | 📅 2026-12-01 - This MCP server allows Claude and other AI assistants to access your LinkedIn. Scrape LinkedIn profiles and companies, get your recommended jobs, and perform job searches.
* [bot-on-anything](https://github.com/zhayujie/bot-on-anything) ⭐ 4,219 | 🐛 270 | 🌐 Python | 📅 2026-07-05 - Connect AI models (like ChatGPT-3.5/4.0, Baidu Yiyan, New Bing, Bard) to apps (like Wechat, public account, DingTalk, Telegram,  QQ).  将 ChatGPT、必应、文心一言、谷歌Bard 等对话模型连接各类应用，如微信、公众号、QQ、Telegram、Gmail、Slack、Web、企业微信、飞书、钉钉等。
* [openai-agents-js](https://github.com/openai/openai-agents-js) ⭐ 4,051 | 🐛 19 | 🌐 TypeScript | 📅 2026-12-01 - A lightweight, powerful framework for multi-agent workflows and voice agents
* [autoMate](https://github.com/yuruotong1/automate) ⭐ 4,009 | 🐛 14 | 🌐 Python | 📅 2026-09-18 - Like Manus, Computer Use Agent(CUA) and Omniparser, we are computer-using agents.AI-driven local automation assistant that uses natural language to make computers work by themselves
* [chatgpt-android](https://github.com/skydoves/chatgpt-android) ⭐ 3,873 | 🐛 26 | 🌐 Kotlin | 📅 2026-01-03 - 📲 ChatGPT Android demonstrates OpenAI's ChatGPT on Android with Stream Chat SDK for Compose.
* [gptchat-telegram](https://github.com/m1guelpf/gptchat-telegram) ⭐ 3,872 | 🐛 60 | 🌐 Go | 📅 2023-04-10 - ✨ got tired of opening the gptchat website every time, so i made a telegram bot.if you want one too, i made it extremely easy to set up (you only need to run a single command! 😯).check out the repo 👇
* [chatgpt-telegram](https://github.com/m1guelpf/chatgpt-telegram) ⭐ 3,872 | 🐛 60 | 🌐 Go | 📅 2023-04-10 - Run your own GPTChat Telegram bot, with a single command!
* [LLamaSharp](https://github.com/scisharp/llamasharp) ⭐ 3,832 | 🐛 23 | 🌐 C# | 📅 2026-12-01 - Run LLaMA/GPT model easily and fast in C#!🤗 It's also easy to integrate LLamaSharp with semantic-kernel, unity, WPF and WebApp.
* [ChatGPT-Telegram-Workers](https://github.com/tbxark/chatgpt-telegram-workers) ⭐ 3,821 | 🐛 15 | 🌐 TypeScript | 📅 2026-12-01 - Deploy your own Telegram ChatGPT bot on Cloudflare Workers with ease.
* [Streamer-Sales](https://github.com/peterh0323/streamer-sales) ⭐ 3,814 | 🐛 15 | 🌐 Python | 📅 2025-03-08 - Streamer-Sales 销冠 —— 卖货主播 LLM 大模型🛒🎁，一个能够根据给定的商品特点对商品进行解说并激发用户的购买意愿的卖货主播模型。🚀⭐内含详细的数据生成流程❗ 📦另外还集成了 LMDeploy 加速推理🚀、RAG检索增强生成 📚、TTS文字转语音🔊
* [vocode-python](https://github.com/vocodedev/vocode-python) ⭐ 3,808 | 🐛 3 | 🌐 Python | 📅 2024-11-15 - 🤖 Build voice-based LLM agents. Modular + open source.
* [whatsapp-chatgpt](https://github.com/askrella/whatsapp-chatgpt) ⭐ 3,808 | 🐛 40 | 🌐 TypeScript | 📅 2026-07-12 - ChatGPT + DALL-E + WhatsApp = AI Assistant :rocket: :robot:
* [deep-chat](https://github.com/ovidijusparsiunas/deep-chat) ⭐ 3,757 | 🐛 46 | 🌐 TypeScript | 📅 2026-11-30 - Fully customizable AI chatbot component for your website
* [goclaw](https://github.com/nextlevelbuilder/goclaw) ⭐ 3,726 | 🐛 301 | 🌐 Go | 📅 2026-11-19 - Multi-agent AI gateway with teams, delegation & orchestration. Single Go binary, 11+ LLM providers, 5 channels.
* [ChatDoctor](https://github.com/kent0n-li/chatdoctor) ⭐ 3,621 | 🐛 49 | 🌐 Python | 📅 2024-05-17 - 医療特化aiチャット「chatdoctor」chatgptも使ってモデルをトレーニングしてる様子全コードとデータセット、モデルの重みがオープンソース化する予定らしい..！
* [chatbot](https://github.com/zhaoyingjun/chatbot) ⭐ 3,571 | 🐛 97 | 🌐 Python | 📅 2025-10-09 - ChatGPT带火了聊天机器人，主流的趋势都调整到了GPT类模式，本项目也与时俱进，会在近期更新GPT类版本。基于本项目和自己的语料可以训练出自己想要的聊天机器人，用于智能客服、在线问答、闲聊等场景。
* [researchgpt](https://github.com/mukulpatnaik/researchgpt) ⚠️ Archived - An open-source LLM based research assistant that allows you to have a conversation with a research paper
* [chatgpt-telegram-bot](https://github.com/n3d1117/chatgpt-telegram-bot) ⭐ 3,465 | 🐛 108 | 🌐 Python | 📅 2025-06-03 - 🤖 A Telegram bot that integrates with OpenAI's official ChatGPT APIs to provide answers, written in Python
* [reflexion-human-eval](https://github.com/noahshinn024/reflexion-human-eval) ⭐ 3,452 | 🐛 28 | 🌐 Python | 📅 2025-01-14 - reflection-based gpt-4 agent is state-of-the-art on code geniteratively refines code, shifting “accuracy bottleneck” from correct code gen to correct test genhumaneval accuracy:-reflexion-based gpt-4 88% -gpt-4 67.0%-codet 65.8%-palm 26.2%code:
* [ai](https://github.com/tanstack/ai) ⭐ 3,397 | 🐛 89 | 🌐 TypeScript | 📅 2026-12-01 - 🤖 Type-safe, provider-agnostic TypeScript AI SDK for streaming chat, tool calling, agents, and multimodal apps across OpenAI, Anthropic, Gemini, React, Vue, Svelte, and Solid.
* [Sidekick](https://github.com/johnbean393/sidekick) ⭐ 3,328 | 🐛 35 | 🌐 Swift | 📅 2026-09-30 - A native macOS app that allows users to chat with a local LLM that can respond with information from files, folders and websites on your Mac without installing any other software. Powered by llama.cpp.
* [LLM-As-Chatbot](https://github.com/deep-diver/llm-as-chatbot) ⭐ 3,311 | 🐛 20 | 🌐 Python | 📅 2023-11-20 - LLM as a Chatbot Service
* [whisper-standalone-win](https://github.com/purfview/whisper-standalone-win) ⭐ 3,258 | 🐛 10 | 📅 2025-11-07 - Whisper & Faster-Whisper standalone executables for those who don't want to bother with Python.
* [AChat](https://github.com/aprilnea/achat) ⭐ 3,253 | 🐛 20 | 🌐 TypeScript | 📅 2026-04-17 - 🌊 AChat - An open-source/self-hosted/local-first AI platform, designed for enterprises and teams, perfectly combining powerful local processing capabilities with seamless remote synchronization.
* [second-brain-ai-assistant-course](https://github.com/decodingml/second-brain-ai-assistant-course) ⭐ 3,152 | 🐛 6 | 🌐 Jupyter Notebook | 📅 2026-04-06 - Learn to build your Second Brain AI assistant with LLMs, agents, RAG, fine-tuning, LLMOps and AI systems techniques.
* [baize](https://github.com/project-baize/baize) ⭐ 3,138 | 🐛 36 | 🌐 Python | 📅 2024-03-17 - Let ChatGPT teach your own chatbot in hours with a single GPU!
* [baize-chatbot](https://github.com/project-baize/baize-chatbot) ⭐ 3,138 | 🐛 36 | 🌐 Python | 📅 2024-03-17 - Let ChatGPT teach your own chatbot in hours with a single GPU!
* [BotSharp](https://github.com/scisharp/botsharp) ⭐ 3,121 | 🐛 63 | 🌐 C# | 📅 2026-11-30 - The AI Agent Application Framework in .NET
* [LlamaIndexTS](https://github.com/run-llama/llamaindexts) ⚠️ Archived - Data framework for your LLM applications. Focus on server side solution
* [Linly](https://github.com/cvi-szu/linly) ⭐ 3,035 | 🐛 109 | 🌐 Python | 📅 2024-04-14 - Chinese-LLaMA 1&2、Chinese-Falcon 基础模型；ChatFlow中文对话模型；中文OpenLLaMA模型；NLP预训练/指令微调数据集
* [builderbot](https://github.com/codigoencasa/builderbot) ⭐ 2,975 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-20 - 🤖 Crear Chatbot WhatsApp en minutos. Únete a este proyecto OpenSource
* [clawpanel](https://github.com/qingchencloud/clawpanel) ⭐ 2,933 | 🐛 130 | 🌐 JavaScript | 📅 2026-11-18 - 🦀 OpenClaw 可视化管理面板 — 内置 AI 助手（工具调用 + 图片识别 + 多模态），一键安装配置，跨平台桌面应用 | Built-in AI Assistant with tool calling & image recognition
* [chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter) ⭐ 2,921 | 🐛 10 | 🌐 TypeScript | 📅 2026-11-30 - Export and Share your ChatGPT conversation history
* [pluely](https://github.com/iamsrikanthnani/pluely) ⭐ 2,810 | 🐛 4 | 🌐 TypeScript | 📅 2026-10-26 - The Open Source Alternative to Cluely - A lightning-fast, privacy-first AI assistant that works seamlessly during meetings, interviews, and conversations without anyone knowing. Built with Tauri for native performance, just 10MB. Completely undetectable in video calls, screen shares, and recordings.
* [maid](https://github.com/mobile-artificial-intelligence/maid) ⭐ 2,794 | 🐛 13 | 🌐 TypeScript | 📅 2026-10-29 - llama.cpp models locally, and with Ollama and OpenAI models remotely.
* [Open-Interface](https://github.com/ambersahdev/open-interface) ⭐ 2,745 | 🐛 26 | 🌐 Python | 📅 2026-11-18 - Control Any Computer Using LLMs
* [speechgpt](https://github.com/hahahumble/speechgpt) ⭐ 2,739 | 🐛 27 | 🌐 TypeScript | 📅 2026-07-11 - SpeechGPT is a web application that enables you to converse with ChatGPT.
* [chatGPT-discord-bot](https://github.com/zero6992/chatgpt-discord-bot) ⭐ 2,732 | 🐛 1 | 🌐 Python | 📅 2026-09-12 - Integrate ChatGPT into your own discord bot
* [MCP-SuperAssistant](https://github.com/srbhptl39/mcp-superassistant) ⭐ 2,680 | 🐛 114 | 🌐 TypeScript | 📅 2026-11-20 - Brings MCP to ChatGPT, AI/ML API, Perplexity, Grok, Gemini, Google AI Studio, OpenRouter and more...
* [OmAgent](https://github.com/om-ai-lab/omagent) ⭐ 2,671 | 🐛 23 | 🌐 Python | 📅 2026-10-16 - A Multimodal Language Agent Framework for Smart Devices and More
* [mPLUG-Owl](https://github.com/x-plug/mplug-owl) ⭐ 2,537 | 🐛 101 | 🌐 Python | 📅 2025-04-02 - \[Official Implementation] mPLUG-Owl & mPLUG-Owl2: Alibaba MLLM Family.
* [Auto-GPT-ZH](https://github.com/kaqijiang/auto-gpt-zh) ⭐ 2,458 | 🐛 1 | 🌐 Python | 📅 2025-08-15 - Auto-GPT中文版本及爱好者组织 同步更新原项目 AI领域创业 自媒体组织 用AI工作学习创作变现
* [RasaGPT](https://github.com/paulpierre/rasagpt) ⭐ 2,452 | 🐛 56 | 🌐 Python | 📅 2025-11-12 - 💬 RasaGPT is the first headless LLM chatbot platform built on top of Rasa and Langchain. Built w/ Rasa, FastAPI, Langchain, LlamaIndex, SQLModel, pgvector, ngrok, telegram
* [chat-with-gpt](https://github.com/cogentapps/chat-with-gpt) ⭐ 2,341 | 🐛 93 | 🌐 TypeScript | 📅 2024-05-24 - An open-source ChatGPT app with a voice
* [sanic-web](https://github.com/apconw/sanic-web) ⭐ 2,269 | 🐛 6 | 🌐 JavaScript | 📅 2026-11-06 - 一个轻量级、支持全链路且易于二次开发的大模型应用项目(Large Model Data Assistant) 支持DeepSeek/Qwen2.5等大模型 基于 Dify 、Ollama\&Vllm、Sanic 和 Text2SQL 📊 等技术构建的一站式大模型应用开发项目，采用 Vue3、TypeScript 和 Vite 5 打造现代UI。它支持通过 ECharts 📈 实现基于大模型的数据图形化问答，具备处理 CSV 文件 📂 表格问答的能力。同时，能方便对接第三方开源 RAG 系统 检索系统 🌐等，以支持广泛的通用知识问答。
* [Proma](https://github.com/proma-ai/proma) ⭐ 2,249 | 🐛 218 | 🌐 TypeScript | 📅 2026-09-26 - Proma brings a seamless general-purpose Agent experience to your workflow. Built for 100× professionals and the proactive Agent era
* [LLaVA-Med](https://github.com/microsoft/llava-med) ⭐ 2,244 | 🐛 109 | 🌐 Python | 📅 2025-06-04 - Large Language-and-Vision Assistant for BioMedicine, built towards multimodal GPT-4 level capabilities.
* [deep-research-web-ui](https://github.com/anotiawang/deep-research-web-ui) ⭐ 2,231 | 🐛 18 | 🌐 TypeScript | 📅 2026-11-15 - (Supports DeepSeek R1) An AI-powered research assistant that performs iterative, deep research on any topic by combining search engines, web scraping, and large language models.
* [ai-chatbot-framework](https://github.com/alfredfrancis/ai-chatbot-framework) ⭐ 2,189 | 🐛 2 | 🌐 Python | 📅 2026-11-18 - A python chatbot framework with Natural Language Understanding and Artificial Intelligence.
* [Open-Custom-GPT](https://github.com/samuraigpt/open-custom-gpt) ⭐ 2,144 | 🐛 0 | 📅 2026-11-30 - Create Custom GPT and add/embed on your site using Assistants api
* [ElatoAI](https://github.com/akdeb/elatoai) ⭐ 2,127 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-23 - Realtime AI speech with OpenAI Realtime API on Arduino ESP32 with Secure Websockets and Deno edge functions with >10min uninterrupted conversations globally for AI toys, AI companions, AI devices and more
* [TuyaOpen](https://github.com/tuya/tuyaopen) ⭐ 1,968 | 🐛 63 | 🌐 C | 📅 2026-12-01 - Next-gen AI+IoT framework for T2/T3/T5AI/ESP32/and more – Fast IoT and AI Agent hardware integration
* [openai-assistants-quickstart](https://github.com/openai/openai-assistants-quickstart) ⭐ 1,957 | 🐛 26 | 🌐 TypeScript | 📅 2025-03-07 - OpenAI Assistants API quickstart with Next.js.
* [hope-agent](https://github.com/shiwenwen/hope-agent) ⭐ 1,946 | 🐛 76 | 🌐 Rust | 📅 2026-12-01 - 🦭跨端交接、越用越懂你的桌面 AI 助手——也能服务化常驻、跑在云上 | Desktop AI that hands off across your devices and gets to know you better — also runs headless on a NAS or in the cloud
* [WeChatRobot](https://github.com/lich0821/wechatrobot) ⭐ 1,945 | 🐛 0 | 📅 2025-05-25 - 微信机器人，接入Google Bard、ChatGPT、ChatGLM、讯飞星火、Tigerbot；成语接龙、天气预报、新闻摘要。
* [talk-to-chatgpt](https://github.com/c-nedelcu/talk-to-chatgpt) ⭐ 1,924 | 🐛 92 | 🌐 JavaScript | 📅 2024-05-19 - Talk to ChatGPT AI using your voice and listen to its answers through a voice
* [GPTDiscord](https://github.com/kav-k/gptdiscord) ⭐ 1,852 | 🐛 48 | 🌐 Python | 📅 2026-11-01 - A robust, all-in-one GPT interface for Discord. ChatGPT-style conversations, image generation, AI-moderation, custom indexes/knowledgebase, youtube summarizer, and more!
* [MuseBot](https://github.com/yincongcyincong/musebot) ⭐ 1,830 | 🐛 1 | 🌐 Go | 📅 2026-11-25 - AI chatbot that supports both Telegram, Discord, Slack, Lark, Work Wechat, compatible with various LLMs including OpenAI, Gemini, DeepSeek, Doubao, and OpenRouter. It offers intelligent conversation, image generation, video creation, and more. Works seamlessly in both private chats and group settings.
* [ai-data-analysis-MulitAgent](https://github.com/starpig1129/ai-data-analysis-mulitagent) ⭐ 1,820 | 🐛 11 | 🌐 Python | 📅 2026-11-30 - AI-Driven Research Assistant: An advanced multi-agent system for automating complex research processes. Leveraging LangChain, OpenAI GPT, and LangGraph, this tool streamlines hypothesis generation, data analysis, visualization, and report writing. Perfect for researchers and data scientists seeking to enhance their workflow and productivity.
* [AI-Data-Analysis-MultiAgent](https://github.com/starpig1129/ai-data-analysis-multiagent) ⭐ 1,820 | 🐛 11 | 🌐 Python | 📅 2026-11-30 - AI-Driven Research Assistant: An advanced multi-agent system for automating complex research processes. Leveraging LangChain, OpenAI GPT, and LangGraph, this tool streamlines hypothesis generation, data analysis, visualization, and report writing. Perfect for researchers and data scientists seeking to enhance their workflow and productivity.
* [gpt-discord-bot](https://github.com/openai/gpt-discord-bot) ⭐ 1,817 | 🐛 14 | 🌐 Python | 📅 2024-06-07 - Example Discord bot written in Python that uses the completions API to have conversations with the `text-davinci-003` model, and the moderations API to filter the messages.
* [dialoqbase](https://github.com/n4ze3m/dialoqbase) ⚠️ Archived - Create chatbots with ease
* [Auto-Deep-Research](https://github.com/hkuds/auto-deep-research) ⭐ 1,756 | 🐛 33 | 🌐 Python | 📅 2025-10-16 - "Your Fully-Automated Personal AI Assistant, and Open-Source & Cost-Efficient Alternative to OpenAI's Deep Research"
* [ai-research-assistant](https://github.com/lifan0127/ai-research-assistant) ⭐ 1,727 | 🐛 103 | 🌐 JavaScript | 📅 2025-04-01 - Aria is Your AI Research Assistant Powered by GPT Large Language Models
* [ChatGPT-Line-Bot](https://github.com/theexplainthis/chatgpt-line-bot) ⭐ 1,685 | 🐛 38 | 🌐 Python | 📅 2024-05-04 - This is a repository that allows you to integrate ChatGPT into Line.
* [chatGPT-telegram-bot](https://github.com/altryne/chatgpt-telegram-bot) ⭐ 1,627 | 🐛 34 | 🌐 Python | 📅 2023-03-01 - This is a very early attempt at having chatGPT work within a telegram bot
* [NagaAgent](https://github.com/rtgs2017/nagaagent) ⭐ 1,544 | 🐛 4 | 🌐 Python | 📅 2026-11-01 - A simple yet powerful agent framework for personal assistants, designed to enable intelligent interaction, multi-agent collaboration, and seamless tool integration.
* [Chatterbox-TTS-Server](https://github.com/devnen/chatterbox-tts-server) ⭐ 1,526 | 🐛 66 | 🌐 Python | 📅 2026-05-26 - Self-host the powerful Chatterbox TTS model. This server offers a user-friendly Web UI, flexible API endpoints (incl. OpenAI compatible), predefined voices, voice cloning, and large audiobook-scale text processing. Runs accelerated on NVIDIA (CUDA), AMD (ROCm), and CPU.
* [chatgpt-comparison-detection](https://github.com/hello-simpleai/chatgpt-comparison-detection) ⭐ 1,518 | 🐛 26 | 🌐 Python | 📅 2023-12-01 - Human ChatGPT Comparison Corpus (HC3), Detectors, and more! 🔥
* [Video-ChatGPT](https://github.com/mbzuai-oryx/video-chatgpt) ⭐ 1,517 | 🐛 29 | 🌐 Python | 📅 2026-09-05 - Video-ChatGPT is a video conversation model capable of generating meaningful conversation about videos. It combines the capabilities of LLMs with a pretrained visual encoder adapted for spatiotemporal video representation.
* [vellum-assistant](https://github.com/vellum-ai/vellum-assistant) ⭐ 1,515 | 🐛 97 | 🌐 TypeScript | 📅 2026-12-01 - An AI Assistant that’s easy to setup, does your work 24/7, knows your preferences and gets better over time.
* [agor](https://github.com/preset-io/agor) ⭐ 1,498 | 🐛 302 | 🌐 TypeScript | 📅 2026-12-01 - Orchestrate Claude Code, Codex, and Gemini sessions on a multiplayer canvas. Manage git worktrees, track AI conversations, and visualize your team's agentic work in real-time.
* [extended\_openai\_conversation](https://github.com/jekalmin/extended_openai_conversation) ⭐ 1,465 | 🐛 138 | 🌐 Python | 📅 2026-10-11 - Home Assistant custom component of conversation agent. It uses OpenAI to control your devices.
* [Auto-Gmail-Creator](https://github.com/ai-to-ai/auto-gmail-creator) ⭐ 1,450 | 🐛 62 | 🌐 Python | 📅 2024-09-26 - Open Source Bulk Auto Gmail Creator Bot with Selenium & Seleniumwire ( Python ). Feel free to contact me with Django/Flask, ML, AI, GPT, Automation, Scraping.
* [nextjs-ollama-llm-ui](https://github.com/jakobhoeg/nextjs-ollama-llm-ui) ⭐ 1,426 | 🐛 23 | 🌐 TypeScript | 📅 2025-06-05 - Fully-featured web interface for Ollama LLMs
* [WebAI-to-API](https://github.com/amm1rr/webai-to-api) ⭐ 1,413 | 🐛 21 | 🌐 Python | 📅 2026-11-01 - ChatGPT, Claude, Bard to API  : )
* [aws-genai-llm-chatbot](https://github.com/aws-samples/aws-genai-llm-chatbot) ⚠️ Archived - A modular and comprehensive solution to deploy a Multi-LLM and Multi-RAG powered chatbot (Amazon Bedrock, Anthropic, HuggingFace, OpenAI, Meta, AI21, Cohere, Mistral) using AWS CDK on AWS
* [word-GPT-Plus](https://github.com/kuingsmile/word-gpt-plus) ⭐ 1,388 | 🐛 30 | 🌐 TypeScript | 📅 2026-12-01 - Word GPT Plus is a word add-in which integrates the chatGPT model into Microsoft Word. Both official and web api is supported.
* [nlux](https://github.com/nluxai/nlux) ⭐ 1,387 | 🐛 47 | 🌐 TypeScript | 📅 2026-10-14 - Javascript Library To Build Conversational AI Interfaces
* [nlux](https://github.com/nlkitai/nlux) ⭐ 1,387 | 🐛 47 | 🌐 TypeScript | 📅 2026-10-14 - The 𝗣𝗼𝘄𝗲𝗿𝗳𝘂𝗹 Conversational AI JavaScript Library
* [ChatGpt-Web](https://github.com/79e/chatgpt-web) ⭐ 1,352 | 🐛 9 | 🌐 TypeScript | 📅 2025-04-03 - A commercially-viable ChatGpt web application built with React. 使用React搭建的一款可商业化的ChatGpt Web应用。
* [Discord-Chatbot-Gpt4Free](https://github.com/mishalhossin/discord-chatbot-gpt4free) ⚠️ Archived - This is a Discord Chatbot with image detection for free
* [ChatdollKit](https://github.com/uezo/chatdollkit) ⭐ 1,288 | 🐛 32 | 🌐 C# | 📅 2026-10-31 - ChatdollKit enables you to make your 3D model into a chatbot
* [ChatGPT-Telegram-Bot](https://github.com/yym68686/chatgpt-telegram-bot) ⭐ 1,288 | 🐛 14 | 🌐 Python | 📅 2026-04-06 - 🤖️ an AI chat Telegram bot can Web Search Powered by GPT and Claude2.1 using Python on Zeabur, fly.io and Replit.
* [magic](https://github.com/polterguy/magic) ⭐ 1,255 | 🐛 2 | 🌐 C# | 📅 2026-11-30 - Create a custom ChatGPT-based website chatbot
* [AgentOS](https://github.com/spharxteam/agentos) ⭐ 1,243 | 🐛 1 | 🌐 C | 📅 2026-12-01 - Airymax AgentOS: 200K+ context & 10M memory, 1000h tasks at 99.1% accuracy, 80% token reduction, 5× industry efficiency. Natively compatible with OpenClaw, openJiuwen, LangChain, Claude & OpenAI APIs; more agent protocols coming.
* [hackGPT](https://github.com/nodatafound/hackgpt) ⭐ 1,221 | 🐛 19 | 🌐 Jupyter Notebook | 📅 2026-08-12 - I leverage OpenAI and ChatGPT to do hackerish things
* [ipranges](https://github.com/lord-alfred/ipranges) ⭐ 1,212 | 🐛 5 | 🌐 Shell | 📅 2026-11-30 - 🔨 List all IP ranges from: Google (Cloud & GoogleBot), Bing (Bingbot), Amazon (AWS), Microsoft, Oracle (Cloud), GitHub, Facebook (Meta), OpenAI (GPTBot) and other with daily updates.
* [hollama](https://github.com/fmaclen/hollama) ⭐ 1,207 | 🐛 57 | 🌐 TypeScript | 📅 2026-11-23 - A minimal web-UI for talking to Ollama (and OpenAI) servers
* [sparka](https://github.com/franciscomoretti/sparka) ⭐ 1,206 | 🐛 28 | 🌐 TypeScript | 📅 2026-12-01 - AI Chat - Claude, ChatGPT, Gemini, and Grok. Advanced features, open-source, production-ready.
* [chatjs](https://github.com/franciscomoretti/chatjs) ⭐ 1,206 | 🐛 28 | 🌐 TypeScript | 📅 2026-12-01 - Production-ready AI chat template. Start here and make it your own. Formerly Sparka AI
* [chat.js](https://github.com/franciscomoretti/chat.js) ⭐ 1,206 | 🐛 28 | 🌐 TypeScript | 📅 2026-12-01 - Production-ready AI chat. Start here and make it your own. Formerly Sparka AI
* [chat-js](https://github.com/franciscomoretti/chat-js) ⭐ 1,206 | 🐛 28 | 🌐 TypeScript | 📅 2026-12-01 - Production-ready AI chat. Start here and make it your own. Formerly Sparka AI
* [nekro-agent](https://github.com/kromiose/nekro-agent) ⭐ 1,182 | 🐛 32 | 🌐 Python | 📅 2026-10-09 - 集代码执行能力/高度可扩展性为一体的多人跨平台聊天机器人：沙盒驱动｜可视化｜高扩展｜多模态; An Extensible Multi-person interactive Agent Framework Powered by LLM Code Generation; Support: QQ, Discord, Minecraft, Bilibili Live, SSE(SDK) ...
* [Hacx-GPT](https://github.com/blacktechx011/hacx-gpt) ⭐ 1,181 | 🐛 5 | 🌐 Python | 📅 2026-06-16 - Hacx GPT a powerful, evil brother of WormGPT.
* [GURU-Ai](https://github.com/guru322/guru-ai) ⭐ 1,170 | 🐛 18 | 🌐 JavaScript | 📅 2026-12-01 - A SIMPLE YET COMPLICATED AI Chat Robot LOADED WITH FEATURES🚩
* [Hexabot](https://github.com/hexastack/hexabot) ⭐ 1,169 | 🐛 21 | 🌐 TypeScript | 📅 2026-11-18 - agents with ease.
* [Hexabot](https://github.com/hexabot-ai/hexabot) ⭐ 1,169 | 🐛 21 | 🌐 TypeScript | 📅 2026-11-18 - Hexabot v3 is an AI automation platform, combining workflows, actions, agents, and conversational channels in one runtime.
* [Chat-with-Github-Repo](https://github.com/peterw/chat-with-github-repo) ⭐ 1,141 | 🐛 21 | 🌐 Python | 📅 2024-05-20 - This repository contains two Python scripts that demonstrate how to create a chatbot using Streamlit, OpenAI GPT-3.5-turbo, and Activeloop's Deep Lake.
* [flock](https://github.com/onelevenvy/flock) ⭐ 1,131 | 🐛 2 | 🌐 Rust | 📅 2026-07-07 - Flock is a workflow-based low-code platform for rapidly building chatbots, RAG, and coordinating multi-agent teams, powered by LangGraph, Langchain, FastAPI, and NextJS.（Flock 是一个基于workflow工作流的低代码平台，用于快速构建聊天机器人、RAG、Agent和Muti-Agent应用，采用 LangGraph、Langchain、FastAPI 和 NextJS 构建。）
* [telegram-chatgpt-concierge-bot](https://github.com/rafalwilinski/telegram-chatgpt-concierge-bot) ⭐ 1,125 | 🐛 18 | 🌐 TypeScript | 📅 2024-01-15 - Interact with OpenAI's ChatGPT via Telegram and Voice.
* [st-chat](https://github.com/ai-yash/st-chat) ⭐ 1,098 | 🐛 41 | 🌐 JavaScript | 📅 2024-08-19 - Streamlit Component, for a Chatbot UI
* [poe-api-wrapper](https://github.com/snowby666/poe-api-wrapper) ⚠️ Archived - 👾 A Python API wrapper for Poe.com, using Httpx. With this, you will have free access to ChatGPT, Claude, Llama, Google-PaLM and more! 🚀
* [Chatbase](https://github.com/anil-matcha/chatbase) ⭐ 1,073 | 🐛 18 | 🌐 Python | 📅 2026-10-14 - ChatGPT for every website.Instantly answer your visitors' questions with a personalized chatbot trained on your website content. Alternative to Chatbase, SiteGPT, Dante AI
* [Chatbase-Alternative](https://github.com/anil-matcha/chatbase-alternative) ⭐ 1,073 | 🐛 18 | 🌐 Python | 📅 2026-10-14 - ChatGPT for every website.Instantly answer your visitors' questions with a personalized chatbot trained on your website content. Alternative to Chatbase, SiteGPT, Dante AI
* [agents-flex](https://github.com/agents-flex/agents-flex) ⭐ 1,061 | 🐛 7 | 🌐 Java | 📅 2026-11-22 - Agents-Flex is an elegant LLM Application Framework like LangChain with Java.
* [webwhiz](https://github.com/webwhiz-ai/webwhiz) ⭐ 1,043 | 🐛 50 | 🌐 TypeScript | 📅 2026-01-08 - WebWhiz allows you to create an AI chatbot that knows everything about your product and can instantly respond to your customer's queries.
* [lobe-vidol](https://github.com/lobehub/lobe-vidol) ⭐ 999 | 🐛 44 | 🌐 TypeScript | 📅 2026-10-15 - 🧸 Lobe Vidol - Making Virtual Idols Accessible for EveryOne
* [FigmaChain](https://github.com/cirediatpl/figmachain) ⭐ 976 | 🐛 7 | 🌐 Python | 📅 2023-05-03 - FigmaChain is a set of Python scripts that generate HTML/CSS code based on Figma designs. Using OpenAI's GPT-3 model, FigmaChain enables developers to quickly generate HTML/CSS code from a Figma design input. It also includes a Streamlit-based chatbot interface for interactive code generation.
* [wechatbot](https://github.com/djun/wechatbot) ⭐ 953 | 🐛 7 | 📅 2023-12-10 - 为个人微信接入ChatGPT
* [macai](https://github.com/renset/macai) ⭐ 943 | 🐛 42 | 🌐 Swift | 📅 2026-08-16 - All-in-one native macOS AI chat application: Deepseek, ChatGPT, Claude, xAI Grok, Google Gemini, Perplexity, OpenRouter, and all Open AI-compatible API services
* [gpt\_jailbreak\_status](https://github.com/tg12/gpt_jailbreak_status) ⚠️ Archived - This is a repository that aims to provide updates on the status of jailbreaking the OpenAI GPT language model.
* [atom](https://github.com/rush86999/atom) ⭐ 913 | 🐛 1 | 🌐 Python | 📅 2026-12-01 - Atom Agent, your personal assistant for time, tasks, notes and research
* [kubernetes-chatgpt-bot](https://github.com/robusta-dev/kubernetes-chatgpt-bot) ⭐ 910 | 🐛 10 | 🌐 Python | 📅 2024-11-21 - A ChatGPT bot for Kubernetes issues.
* [gpt-assistant-android](https://github.com/skythinker616/gpt-assistant-android) ⭐ 909 | 🐛 24 | 🌐 Java | 📅 2026-05-05 - 免费的ChatGPT API的安卓语音助手，可用音量键唤起并进行语音交流，支持联网、Vision拍照识图、提问模板等功能 | A free ChatGPT API voice assistant for Android, activated via volume keys for voice interaction, supporting features such as network connectivity, Vision photo recognition, and question templates.
* [PDR\_AI\_v2](https://github.com/deodat-lawson/pdr_ai_v2) ⭐ 898 | 🐛 64 | 🌐 TypeScript | 📅 2026-12-01 - AI-powered document analysis platform built with Next.js, LangChain, PostgreSQL + pgvector. Upload, organize, and chat with documents. Includes predictive missing-document detection, role-based workflows, and page-level insight extraction.
* [Wegent](https://github.com/wecode-ai/wegent) ⭐ 897 | 🐛 154 | 🌐 TypeScript | 📅 2026-12-01 - An open-source AI-native operating system to define, organize, and run intelligent agent teams
* [vercel-ai-chatbot](https://github.com/supabase-community/vercel-ai-chatbot) ⭐ 882 | 🐛 13 | 🌐 TypeScript | 📅 2024-05-28 - A full-featured, Supabaseified Next.js AI chatbot built by Vercel Labs & Supabase
* [openclaw-nerve](https://github.com/daggerhashimoto/openclaw-nerve) ⭐ 872 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-01 - Real-time web cockpit for OpenClaw: voice conversations, agent automated kanban board, workspace/file control, sub-agent sessions, inline charts, and usage visibility.
* [IncarnaMind](https://github.com/junruxiong/incarnamind) ⭐ 862 | 🐛 159 | 🌐 TypeScript | 📅 2026-12-01 - Connect and chat with your multiple documents (pdf and txt) through GPT 3.5, GPT-4 Turbo, Claude and Local Open-Source LLMs
* [pdf-chatbot](https://github.com/dissorial/pdf-chatbot) ⭐ 855 | 🐛 14 | 🌐 TypeScript | 📅 2023-07-21 - Analysis of self-tracked data: interactive visualizations & predictive algorithms
* [discord-llm-chatbot](https://github.com/jakobdylanc/discord-llm-chatbot) ⭐ 845 | 🐛 6 | 🌐 Python | 📅 2026-08-14 - llmcord.py • Talk to LLMs with your friends!
* [llmcord.py](https://github.com/jakobdylanc/llmcord.py) ⭐ 845 | 🐛 6 | 🌐 Python | 📅 2026-08-14 - A Discord LLM chat bot that supports any OpenAI compatible API (OpenAI, AI/ML API, Mistral, Groq, OpenRouter, ollama, oobabooga, Jan, LM Studio and more)
* [llmcord](https://github.com/jakobdylanc/llmcord) ⭐ 845 | 🐛 6 | 🌐 Python | 📅 2026-08-14 - Make Discord your LLM frontend ● Supports any OpenAI compatible API (Ollama, AI/ML API, LM Studio, vLLM, OpenRouter, xAI, Mistral, Groq and more)
* [EasyApplyJobsBot](https://github.com/wodsuz/easyapplyjobsbot) ⭐ 840 | 🐛 62 | 🌐 Python | 📅 2026-05-18 - A python bot to automatically apply all Linkedin,Glassdoor, etc Easy Apply jobs based on your preferences. Auto login, auto fill additional questions, apply automatically!
* [bolna](https://github.com/bolna-ai/bolna) ⭐ 839 | 🐛 210 | 🌐 Python | 📅 2026-12-01 - Conversational voice AI agents
* [angular-node-java-ai](https://github.com/ganatan/angular-node-java-ai) ⭐ 825 | 🐛 17 | 🌐 HTML | 📅 2026-06-26 - Angular 20 Fullstack Starter with Node.js (JavaScript & TypeScript), Spring Boot, and AI (LLM, Voice, Podcast). Includes SSR, PWA, REST APIs, Docker, and CI/CD pipelines.
* [org-ai](https://github.com/rksm/org-ai) ⭐ 823 | 🐛 45 | 🌐 Emacs Lisp | 📅 2026-01-07 - output.
* [thoughtdag](https://github.com/chenxiachan/thoughtdag) ⭐ 819 | 🐛 16 | 🌐 TypeScript | 📅 2026-11-28 - Your thinking deserves a map: an infinite canvas where LLM conversations grow into an editable thought graph. Wires are the context.
* [Robby-chatbot](https://github.com/yvann-ba/robby-chatbot) ⭐ 812 | 🐛 2 | 🌐 Python | 📅 2026-02-21 - AI chatbot 🤖 for chat with CSV, PDF, TXT files 📄 and YTB videos 🎥 | using Langchain🦜 | OpenAI | Streamlit ⚡
* [Narratium.ai](https://github.com/narratium/narratium.ai) ⚠️ Archived - Open-source platform for AI-driven storytelling, worldbuilding, and immersive roleplay
* [ai\_automation\_suggester](https://github.com/itspecialist111/ai_automation_suggester) ⭐ 811 | 🐛 6 | 🌐 Python | 📅 2026-10-25 - This custom Home Assistant integration automatically scans your entities, detects new devices, and uses AI (via cloud and local APIs) to suggest tailored automations. It supports multiple AI providers, including OpenAI, Anthropic, Google, Groq, Ollama and more! The integration provides automation suggestions via HASS notifications
* [XYBotV2](https://github.com/henryxiaoyang/xybotv2) ⚠️ Archived - 🤖 功能丰富的微信机器人框架 | AI对话、对接Dify、积分系统、游戏互动、每日新闻、天气查询 | 非Hook非Web实现 | 支持 Windows✅ Linux✅ MacOS✅ | 全新架构解决XYBot第一代痛点！
* [TS-GPT](https://github.com/dulaiduwang003/ts-gpt) ⭐ 789 | 🐛 3 | 🌐 Vue | 📅 2025-10-28 - Dual-ended GPT application developed based on SpringCloudAlibaba, including voice dialogue, drawing, image recognition, and text dialogue
* [codegate](https://github.com/stacklok/codegate) ⚠️ Archived - CodeGate: Security, Workspaces and Muxing for AI Applications, coding assistants, and agentic frameworks.
* [GPT4Tools](https://github.com/stevengrove/gpt4tools) ⭐ 772 | 🐛 14 | 🌐 Python | 📅 2023-12-19 - GPT4Tools is an intelligent system that can automatically decide, control, and utilize different visual foundation models, allowing the user to interact with images during a conversation.
* [chatgpt-twitter-bot](https://github.com/transitive-bullshit/chatgpt-twitter-bot) ⭐ 753 | 🐛 3 | 🌐 TypeScript | 📅 2024-07-22 - Twitter bot powered by OpenAI's ChatGPT API. It's aliveeeee 🤖
* [ttsfm](https://github.com/dbccccccc/ttsfm) ⚠️ Archived - TTSFM mirrors OpenAI's TTS service, providing a compatible interface for text-to-speech conversion with multiple voice options for free.
* [langup-ai](https://github.com/jiran214/langup-ai) ⭐ 732 | 🐛 8 | 🌐 Python | 📅 2024-03-30 - AGI 社交网络 Bot.  BiliBili |  直播聊天数字人 | 视频@自动回复 | 私信bot | 终端聊天  |  语音交互
* [Orpheus-FastAPI](https://github.com/lex-au/orpheus-fastapi) ⭐ 721 | 🐛 19 | 🌐 Python | 📅 2025-07-05 - High-performance Text-to-Speech server with OpenAI-compatible API, 8 voices, emotion tags, and modern web UI. Optimized for RTX GPUs.
* [aiavatarkit](https://github.com/uezo/aiavatarkit) ⭐ 709 | 🐛 8 | 🌐 Python | 📅 2026-11-29 - 🥰 Building AI-based conversational avatars lightning fast ⚡️💬
* [chatterbox-tts-api](https://github.com/travisvn/chatterbox-tts-api) ⭐ 699 | 🐛 17 | 🌐 Python | 📅 2025-12-23 - Local, OpenAI-compatible text-to-speech (TTS) API using Chatterbox, enabling users to generate voice cloned speech anywhere the OpenAI API is used (e.g. Open WebUI, AnythingLLM, etc.)
* [open-codex](https://github.com/codingmoh/open-codex) ⭐ 695 | 🐛 10 | 🌐 Python | 📅 2026-10-20 - Fully open-source command-line AI assistant inspired by OpenAI Codex, supporting local language models.
* [agentcloud](https://github.com/rnadigital/agentcloud) ⭐ 690 | 🐛 88 | 🌐 TypeScript | 📅 2025-07-21 - Agent Cloud is like having your own GPT builder with a bunch extra goodies. The GUI features 1) RAG pipeline which can natively embed 260+ datasources 2) Create Conversational apps (like GPTs) 3) Create Multi Agent process automation apps (crewai) 4) Tools 5) Teams+user permissions. Get started fast with Docker and our install.sh
* [sagittarius](https://github.com/gregsadetsky/sagittarius) ⭐ 684 | 🐛 11 | 🌐 TypeScript | 📅 2024-01-26 - A GPT-4/Gemini Voice/Video Exploration Tool
* [openlrc](https://github.com/zh-plus/openlrc) ⭐ 684 | 🐛 5 | 🌐 Python | 📅 2026-08-10 - Transcribe and translate voice into LRC file using Whisper and LLMs (GPT, Claude, et,al). 使用whisper和LLM(GPT，Claude等)来转录、翻译你的音频为字幕文件。
* [chatbot-app](https://github.com/chatbot-all/chatbot-app) ⭐ 658 | 🐛 8 | 🌐 CSS | 📅 2025-02-22 - mobile private ChatGPT application, supporting GPT3, GPT4 & Gemini Pro models.  拥有自己的移动端 ChatGPT/Gemini 应用。
* [gpt-home](https://github.com/judahpaul16/gpt-home) ⭐ 654 | 🐛 0 | 🌐 Python | 📅 2026-09-13 - ChatGPT at home! Basically a better Google Nest Hub or Amazon Alexa home assistant. Built on the Raspberry Pi using the OpenAI API.
* [ChatGPT-Telegram-Bot](https://github.com/v-know/chatgpt-telegram-bot) ⭐ 646 | 🐛 0 | 🌐 Python | 📅 2026-09-07 - A Telegram bot with a smooth AI experience.
* [ChatGPT-weBot](https://github.com/snapdragonlee/chatgpt-webot) ⭐ 641 | 🐛 14 | 🌐 Python | 📅 2023-12-29 - Chat with ChatGPT (gpt-3.5 or newer)，WeChat hook interface based
* [rubberduck-vscode](https://github.com/rubberduck-ai/rubberduck-vscode) ⭐ 630 | 🐛 42 | 🌐 TypeScript | 📅 2024-05-07 - Use AI-powered code edits, explanations, code generation, error diagnosis, and chat in Visual Studio Code with the official OpenAI API.
* [wechat-gptbot](https://github.com/iuiaoin/wechat-gptbot) ⭐ 613 | 🐛 51 | 🌐 Python | 📅 2026-03-22 - A wechat robot based on ChatGPT with no risk, very stable! 🚀
* [ChatPilot](https://github.com/shibing624/chatpilot) ⭐ 604 | 🐛 8 | 🌐 Svelte | 📅 2026-01-27 - ChatPilot: 实现AgentChat对话，支持Google搜索、文件网址对话（RAG）、代码解释器功能，复现了Kimi Chat(文件，拖进来；网址，发出来)。
* [AI-in-a-Box](https://github.com/azure/ai-in-a-box) ⭐ 602 | 🐛 13 | 🌐 Jupyter Notebook | 📅 2024-12-12 - AI-in-a-Box leverages the expertise of Microsoft across the globe to develop and provide AI and ML solutions to the technical community.  Our intent is to present a curated collection of solution accelerators that can help engineers establish their AI/ML environments and solutions rapidly and with minimal friction.
* [chatgpt-failures](https://github.com/giuven95/chatgpt-failures) ⭐ 597 | 🐛 4 | 🌐 Python | 📅 2023-04-07 - Failure archive for ChatGPT and similar models
* [chatgpt-vue3-light-mvp](https://github.com/pdsuwwz/chatgpt-vue3-light-mvp) ⭐ 586 | 🐛 0 | 🌐 Vue | 📅 2026-07-31 - 💭 一个可二次开发 Chat Bot 单轮对话 Web 端 MVP 原型模板, 基于 Vue 3, Vite7, TypeScript, Naive UI, Pinia(v3), UnoCSS 等主流技术构建, 🧤简单集成大模型 API, 采用单轮 AI 问答对话模式, 每次提问独立响应, 无需上下文, 支持 SSE 打字机效果流式输出, 集成 markdown-it  Mermaid/KaTex/LaTex 公式高亮预览, 星火, 智谱, 硅基流动, Deepseek V3/R1 深度思考推理模型预览, 兼容 <think> 标签, 💼 易于定制和快速搭建 Chat  类大语言模型产品 (附示例截图)
* [Multi-Modality-Arena](https://github.com/opengvlab/multi-modality-arena) ⭐ 566 | 🐛 24 | 🌐 Python | 📅 2024-04-21 - Chatbot Arena meets multi-modality! Multi-Modality Arena allows you to benchmark vision-language models side-by-side while providing images as inputs. Supports MiniGPT-4, LLaMA-Adapter V2, LLaVA, BLIP-2, and many more!
* [Starmoon](https://github.com/starmoonai/starmoon) ⭐ 546 | 🐛 10 | 🌐 TypeScript | 📅 2026-03-27 - An open source voice-enabled, compact, empathic AI hardware + software 🤖 framework for companionship, entertainment, education, pediatric care, IoT robotics applications, AI-enhanced robotics application services, research, and DIY robotics kit development using Python, NextJs, Arduino, ESP32, LLMs (GPT), STT, TTS, Emotion Analysis, AI agent
* [XYBot](https://github.com/henryxiaoyang/xybot) ⭐ 535 | 🐛 0 | 🌐 Python | 📅 2025-02-02 - 基于docker和pywxdll hook注入的微信机器人🤖️！✅高度可自定义！ ✅支持自我编写插件！非常多的功能：天气🌤️、获取新闻📰、ChatGPT聊天🗣️、Hypixel玩家查询🎮、随机图片📷、随机链接🔗、随机群成员👥、五子棋♟️、签到✅、查询积分📊、积分榜🏆、积分转送💰、积分抽奖🎁、积分红包🧧等
* [Wa-OpenAI](https://github.com/sansekai/wa-openai) ⭐ 529 | 🐛 3 | 🌐 JavaScript | 📅 2025-03-23 - WhatsApp Bot OpenAI ChatGPT NodeJS Using Library Baileys
* [ChatGPT-in-Slack](https://github.com/seratch/chatgpt-in-slack) ⭐ 512 | 🐛 19 | 🌐 Python | 📅 2026-10-05 - Swift demonstration of how to build a Slack app that enables end-users to interact with a ChatGPT bot
* [AI-Catalog](https://github.com/mehmetkahya0/ai-catalog) ⭐ 505 | 🐛 21 | 🌐 HTML | 📅 2026-11-29 - Huge AI models catalog. A curated list of AI tools, platforms, and resources across various domains.
* [Babagaboosh](https://github.com/dougdouggithub/babagaboosh) ⭐ 500 | 🐛 11 | 🌐 Python | 📅 2024-09-03 - App that lets you have a verbal conversation with OpenAi's GPT 4
* [catai](https://github.com/withcatai/catai) ⭐ 498 | 🐛 2 | 🌐 TypeScript | 📅 2025-11-16 - UI for 🦙model . Run AI assistant locally ✨
* [talking-avatar-with-ai](https://github.com/asanchezyali/talking-avatar-with-ai) ⭐ 477 | 🐛 3 | 🌐 JavaScript | 📅 2026-09-16 - This project is a digital human that can talk and listen to you. It uses OpenAI's GPT to generate responses, OpenAI's Whisper to transcript the audio, Eleven Labs to generate voice and Rhubarb Lip Sync to generate the lip sync.
* [design-studio](https://github.com/tiledesk/design-studio) ⭐ 474 | 🐛 5 | 🌐 TypeScript | 📅 2026-11-24 - Tiledesk's open-source visual, no-code designer where LLM/GPT AI meets a flexible 'graph' approach. Create conversations and automations effortlessly – a Voiceflow and Botpress alternative.
* [voice-chat-ai](https://github.com/bigsk1/voice-chat-ai) ⭐ 474 | 🐛 0 | 🌐 Python | 📅 2026-11-16 - 🎙️ Speak with AI - Run locally using Ollama, OpenAI, Anthropic or xAI - Speech uses XTTS, OpenAI, ElevenLabs or Kokoro
* [OpenAI-sublime-text](https://github.com/yaroslavyaroslav/openai-sublime-text) ⭐ 469 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - First class Sublime Text AI assistant with gpt-5, o3 and ollama support!
* [RLAIF-V](https://github.com/rlhf-v/rlaif-v) ⭐ 462 | 🐛 9 | 🌐 Python | 📅 2025-05-14 - RLAIF-V: Aligning MLLMs through Open-Source AI Feedback for Super GPT-4V Trustworthiness
* [lyra-exporter](https://github.com/yalums/lyra-exporter) ⭐ 459 | 🐛 9 | 🌐 JavaScript | 📅 2026-10-31 - Open-source multi-platform AI conversation manager supporting Claude, ChatGPT, Gemini, NotebookLM, Google AI Studio, SillyTavern and more. Actively improving mobile experience and expanding platform support
* [chatgptassistantautoblogger](https://github.com/incomestreamsurfer/chatgptassistantautoblogger) ⭐ 457 | 🐛 9 | 🌐 Python | 📅 2026-11-14 - This autoblogger uses the GPT assistant's API to autoblog on ecommerce websites
* [bidara](https://github.com/nasa-petal/bidara) ⭐ 456 | 🐛 6 | 🌐 Python | 📅 2026-09-17 - BIDARA is a GPT-4 chatbot that was instructed to help scientists and engineers understand, learn from, and emulate the strategies used by living things to create sustainable designs and technologies using the Biomimicry Institute's step-by-step design process.
* [autogpt-telegram-chatbot](https://github.com/steamship-packages/autogpt-telegram-chatbot) ⭐ 449 | 🐛 5 | 🌐 Python | 📅 2023-06-10 - it's here! autogpt for your mobile.communicate with your own version of autogpt via telegram.  proud to open source this project. can't wait to see what we'll build together!
* [speak-gpt](https://github.com/andraxdev/speak-gpt) ⭐ 449 | 🐛 10 | 🌐 Kotlin | 📅 2026-10-30 - Your personal voice assistant based on OpenAI ChatGPT.
* [MindSQL](https://github.com/mindinventory/mindsql) ⭐ 449 | 🐛 10 | 🌐 Python | 📅 2025-07-16 - MindSQL: A Python Text-to-SQL RAG Library simplifying database interactions. Seamlessly integrates with PostgreSQL, MySQL, SQLite, Snowflake, and BigQuery. Powered by GPT-4 and Llama 2, it enables natural language queries. Supports ChromaDB and Faiss for context-aware responses.
* [chaty](https://github.com/cosin2077/chaty) ⭐ 441 | 🐛 15 | 🌐 TypeScript | 📅 2025-06-06 - one line code, satisfied all your ChatGPT imagination✨✨✨
* [Open-LLaVA-NeXT](https://github.com/xiaoachen98/open-llava-next) ⭐ 438 | 🐛 19 | 🌐 Python | 📅 2024-10-23 - An open-source implementation for training LLaVA-NeXT.
* [open-research-ANA](https://github.com/copilotkit/open-research-ana) ⭐ 436 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-29 - 🤖 An open-source, AI agent-native research canvas application that performs real-time search with HITL (Human in The Loop) capabilities, powered by CopilotKit, Tavily and LangGraph
* [rusty\_llama](https://github.com/moonkraken/rusty_llama) ⭐ 434 | 🐛 7 | 🌐 Rust | 📅 2026-10-02 - A simple ChatGPT clone in Rust on both the frontend and backend. Uses open source language models and TailwindCSS.
* [OpenAssistantGPT](https://github.com/marcolivierbouch/openassistantgpt) ⭐ 432 | 🐛 16 | 🌐 TypeScript | 📅 2024-10-24 - An open source platform for building chatbot using the OpenAI API Assistant.
* [OpenAssistantGPT](https://github.com/openassistantgpt/openassistantgpt) ⭐ 432 | 🐛 16 | 🌐 TypeScript | 📅 2024-10-24 - A Community Open-Source Saas for Crafting/Building/Creating Chatbots with OpenAI's Assistant API that you can add to your website.
* [django-ai-assistant](https://github.com/vintasoftware/django-ai-assistant) ⭐ 431 | 🐛 30 | 🌐 Python | 📅 2026-03-23 - Integrate AI Assistants with Django to build intelligent applications
* [ChatGPT-YourChatRobot](https://github.com/ashinnotfound/chatgpt-yourchatrobot) ⭐ 420 | 🐛 18 | 🌐 Java | 📅 2026-10-29 - ❤开箱即用❤an unofficial implement of ChatGPT in QQ/Wechat. 一个非官方的ChatGPT腾讯qq/微信(非公众号)实现版，快来把你的qq或微信变成chatgpt吧
* [OPERA](https://github.com/shikiw/opera) ⭐ 416 | 🐛 8 | 🌐 Python | 📅 2024-08-24 - \[CVPR 2024 Highlight] OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation
* [customizable-gpt-chatbot](https://github.com/shamspias/customizable-gpt-chatbot) ⭐ 411 | 🐛 0 | 🌐 Python | 📅 2026-06-18 - A dynamic, scalable AI chatbot built with Django REST framework, supporting custom training from PDFs, documents, websites, and YouTube videos. Leveraging OpenAI's GPT-3.5, Pinecone, FAISS, and Celery for seamless integration and performance.
* [bagel](https://github.com/extelligence-ai/bagel) ⭐ 407 | 🐛 30 | 🌐 Python | 📅 2026-11-17 - Understand robotics and drone data with MCP and LLMs. ChatGPT for Physical AI.
* [GPTPortal](https://github.com/zaki-1052/gptportal) ⭐ 398 | 🐛 3 | 🌐 JavaScript | 📅 2026-07-06 - A feature-rich portal to chat with GPT-4, Claude, Gemini, Mistral, & OpenAI Assistant APIs via a lightweight Node.js web app; supports customizable multimodality for voice, images, & files.
* [chatgpt-conversation-timeline](https://github.com/reborn14/chatgpt-conversation-timeline) ⭐ 390 | 🐛 26 | 🌐 JavaScript | 📅 2026-05-08 - 本插件为 ChatGPT、DeepSeek 与 Google Gemini 的对话页面添加了时间轴导航功能，让你能轻松地跳转至任意消息，提升浏览效率。
* [Kuebiko](https://github.com/adi-panda/kuebiko) ⭐ 384 | 🐛 1 | 🌐 Python | 📅 2024-12-03 - An AI Twitch TTS Chat Bot using GPT-3 and Google Cloud TTS
* [chat-gpt](https://github.com/jcubic/chat-gpt) ⭐ 378 | 🐛 6 | 🌐 JavaScript | 📅 2026-10-21 - ChatGPT conversation saving bookmark
* [chatgpt-wework-robot](https://github.com/sytpb/chatgpt-wework-robot) ⭐ 376 | 🐛 1 | 🌐 JavaScript | 📅 2023-08-30 - 零代码、一键部署chatgpt到企业微信，无须VPN，速度快
* [Instruct2Act](https://github.com/opengvlab/instruct2act) ⭐ 376 | 🐛 0 | 🌐 Python | 📅 2024-06-23 - Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model
* [ChatFred](https://github.com/chrislemke/chatfred) ⚠️ Archived - Alfred workflow using ChatGPT, DALL·E 2 and other models for chatting, image generation and more.
* [plotai](https://github.com/mljar/plotai) ⭐ 361 | 🐛 4 | 🌐 Python | 📅 2025-02-17 - PlotAI - Your Ultimate Plotting Assistant! 📊🤖 Use ChatGPT-3.5 to create plots in Python and Matplotlib directly in your Python script or notebook.
* [smalltalk](https://github.com/tinystruct/smalltalk) ⭐ 354 | 🐛 13 | 🌐 Java | 📅 2026-08-15 - ChatGPT. @tinystruct
* [AIUI](https://github.com/lspahija/aiui) ⭐ 352 | 🐛 14 | 🌐 Python | 📅 2024-07-26 - AIUI is a platform enabling seamless two-way verbal communication with AI.
* [ChatGPT](https://github.com/nisabmohd/chatgpt) ⭐ 350 | 🐛 2 | 🌐 TypeScript | 📅 2024-08-07 - I've developed a ChatGPT clone using Next.js 14, Shadcn-UI, Prisma ORM, and integrated it with the OpenAI API. It offers a user-friendly conversational AI experience.
* [pokitoki](https://github.com/nalgeon/pokitoki) ⭐ 341 | 🐛 0 | 🌐 Python | 📅 2026-10-24 - Humble GPT Telegram Bot
* [Alice](https://github.com/pmbstyle/alice) ⭐ 327 | 🐛 7 | 🌐 TypeScript | 📅 2026-10-01 - Alice is a voice-first desktop AI assistant application built with Vue.js, Vite, and Electron. Advanced memory system, function calling, MCP support, optional fully local use, and more.
* [chatgpt](https://github.com/jcrodriguez1989/chatgpt) ⭐ 322 | 🐛 4 | 🌐 R | 📅 2025-01-31 - Interface to ChatGPT from R
* [openai-chat-api-workflow](https://github.com/yohasebe/openai-chat-api-workflow) ⭐ 318 | 🐛 0 | 🌐 Ruby | 📅 2026-11-28 - 🎩 An Alfred 5 Workflow for using OpenAI Chat API to interact with GPT-3.5/GPT-4 🤖💬 It also allows image generation 🖼️, image understanding 👀, speech-to-text conversion 🎤, and text-to-speech synthesis 🔈
* [ChatGPT-at-Home](https://github.com/sentdex/chatgpt-at-home) ⭐ 314 | 🐛 11 | 🌐 Python | 📅 2023-03-05 - ChatGPT @ Home: Large Language Model (LLM) chatbot application, written by ChatGPT
* [wandbot](https://github.com/wandb/wandbot) ⭐ 312 | 🐛 11 | 🌐 Python | 📅 2026-05-20 - wandbot is a technical support bot for Weights & Biases' AI developer tools that can run in Discord, Slack, ChatGPT and Zendesk
* [larkgpt](https://github.com/bytemate/larkgpt) ⚠️ Archived - Lark chatgpt bot
* [llm-x](https://github.com/mrdjohnson/llm-x) ⭐ 298 | 🐛 6 | 🌐 TypeScript | 📅 2026-09-29 - LLMX; Easiest 3rd party Local LLM UI for the web!
* [chat-langchainjs](https://github.com/sullivan-sean/chat-langchainjs) ⭐ 294 | 🐛 9 | 🌐 TypeScript | 📅 2025-04-17 - replicating chatlangchain (a chatgpt-like bot that only answers questions about langchain documentation) with a typescript backed  heard @swyx is having a hackathon later today. hopefully this can serve as a starting point for some projects there!
* [AetherLink](https://github.com/1600822305/aetherlink) ⭐ 290 | 🐛 2 | 🌐 TypeScript | 📅 2026-07-01 - AetherLink is a cross-platform AI assistant application that supports multiple mainstream AI models (OpenAI, Google Gemini, Anthropic Claude, Grok, etc.). Built with React, TypeScript, and Capacitor, it delivers a seamless conversational experience. Key features include customizable model configurations, multi-topic chat management, AI reasoning vi
* [insights-bot](https://github.com/nekomeowww/insights-bot) ⭐ 288 | 🐛 7 | 🌐 Go | 📅 2026-02-11 - A bot works with OpenAI GPT models to provide insights for your info flows.
* [chatgpt-discord](https://github.com/m1guelpf/chatgpt-discord) ⭐ 284 | 🐛 14 | 🌐 Go | 📅 2022-12-20 - Run your own GPTChat Discord bot, with a single command!
* [Whatsapp-Ai-BOT](https://github.com/yesbhautik/whatsapp-ai-bot) ⭐ 283 | 🐛 0 | 🌐 JavaScript | 📅 2024-07-12 - Introducing the AI Chatbot for WhatsApp - a cutting-edge solution powered by OpenAI's ChatGPT, Playground & DALL·E. This innovative chatbot has been developed using NodeJS technology and leverages the latest advancements in AI to provide an unmatched user experience for WhatsApp today!
* [wechat-ai-summarize-bot](https://github.com/aoao-eth/wechat-ai-summarize-bot) ⭐ 279 | 🐛 13 | 🌐 TypeScript | 📅 2024-05-29 - 微信群聊总结助手 JS 版
* [langchain-chatbot](https://github.com/shashankdeshpande/langchain-chatbot) ⚠️ Archived - Examples of chatbot implementations with Langchain and Streamlit
* [ChatGPT-Nuxt](https://github.com/hylarucoder/chatgpt-nuxt) ⭐ 273 | 🐛 2 | 🌐 TypeScript | 📅 2023-10-29 - ChatGPT Web Nuxt 3  Vue 3 Version
* [kitt](https://github.com/livekit-examples/kitt) ⚠️ Archived - Talk to ChatGPT in real time using LiveKit
* [ask\_chatgpt](https://github.com/railsjazz/ask_chatgpt) ⭐ 268 | 🐛 5 | 🌐 Ruby | 📅 2026-11-15 - AI-Powered Assistant Gem right in your Rails console. Full power of ChatGPT in Rails
* [compose-chatgpt-kotlin-android-chatbot](https://github.com/lambiengcode/compose-chatgpt-kotlin-android-chatbot) ⭐ 258 | 🐛 10 | 🌐 Kotlin | 📅 2024-11-23 - :lion:Compose ChatGPT Kotlin - Android Chatbot using Kotlin + Jetpack Compose + Coroutine + MVVM + Retrofit2 + OpenAI's GPT-3 API. Allow stream response from ChatGPT API.  Compose ChatGPT Kotlin - 使用 Kotlin + Jetpack Compose + Coroutine + MVVM + Retrofit2 + OpenAI 的 GPT-3 API 的 Android 聊天机器人.允许来自 ChatGPT API 的流响应。🤖
* [ComfyUI-GPT\_SoVITS](https://github.com/aifsh/comfyui-gpt_sovits) ⭐ 257 | 🐛 16 | 🌐 Python | 📅 2024-08-09 - a comfyui custom node for GPT-SoVITS! you can voice cloning and tts in comfyui now
* [conversational-agent-langchain](https://github.com/mfmezger/conversational-agent-langchain) ⭐ 256 | 🐛 15 | 🌐 Python | 📅 2026-11-29 - FastAPI Backend for a Conversational Agent using Cohere, (Azure) OpenAI, Langchain & Langgraph and Qdrant as VectorDB
* [voxelgpt](https://github.com/voxel51/voxelgpt) ⭐ 255 | 🐛 8 | 🌐 Python | 📅 2026-08-11 - AI assistant that can query visual datasets, search the FiftyOne docs, and answer general computer vision questions
* [Silo](https://github.com/kwokkwok/silo) ⭐ 255 | 🐛 2 | 🌐 JavaScript | 📅 2026-05-31 - 多模型同时对话、文生图，纯前端。Multi-model simultaneous chat、text-to-image generation, all done through pure front-end (API mode, no server-side needed).
* [unsaged](https://github.com/jorge-menjivar/unsaged) ⭐ 253 | 🐛 26 | 🌐 TypeScript | 📅 2025-02-25 - Open source chat kit engineered for seamless interaction with AI models.
* [whatsapp-ai-bot](https://github.com/zain-ul-din/whatsapp-ai-bot) ⭐ 251 | 🐛 7 | 🌐 TypeScript | 📅 2026-11-23 - This is a WhatsApp AI bot that uses various AI models, including Gemini, GPT, DALL-E, Flux and StabilityAI, to generate responses to user input.
* [CreativeChatGLM](https://github.com/ypwhs/creativechatglm) ⭐ 246 | 🐛 21 | 🌐 Python | 📅 2024-07-08 - 👋 欢迎来到 ChatGLM 创意世界！你可以使用修订和续写的功能来生成创意内容！
* [ChatGPT-Linebot-using-python-flask-on-vercel](https://github.com/howarder3/chatgpt-linebot-using-python-flask-on-vercel) ⭐ 241 | 🐛 6 | 🌐 Python | 📅 2026-01-21 - GPT-Linebot using python flask for vercel
* [hey](https://github.com/lnxpy/hey) ⭐ 235 | 🐛 5 | 🌐 Python | 📅 2026-11-29 - 💬 AI-Powered Pair Programming Friend!
* [summary-gpt-bot](https://github.com/tpai/summary-gpt-bot) ⭐ 234 | 🐛 0 | 🌐 Python | 📅 2025-09-18 - An AI-powered text summarization Telegram bot that generates concise summaries of text, URLs, and YouTube videos.
* [fastui-chat](https://github.com/shroominic/fastui-chat) ⭐ 228 | 🐛 4 | 🌐 Python | 📅 2024-07-16 - 💬 minimalistic ChatBot Interface in pure python
* [slack-bot](https://github.com/innogames/slack-bot) ⭐ 211 | 🐛 3 | 🌐 Go | 📅 2026-11-30 - Ready to use Slack bot for lazy developers: start Jenkins jobs, watch Jira tickets, watch pull requests with AI support...
* [telegram-chatgpt-bot](https://github.com/sabber-slt/telegram-chatgpt-bot) ⭐ 207 | 🐛 2 | 🌐 JavaScript | 📅 2023-06-30 - NodeJS-based bot for ChatGPT that runs on Telegram now features advanced capabilities such as voice chat and image generation.
* [yolopandas](https://github.com/ccurme/yolopandas) ⭐ 203 | 🐛 3 | 🌐 Python | 📅 2023-05-11 - チャットでpandas操作これ便利。"fy23 q2のどこどこ会社の何何製品に関する売り上げデータをグラフ化してね。"ってセールスオペレーションチームにお願いしているので、これ使って簡単にchatgptにデータ取得お願いできるようにしよう。
* [ChatGeoPT](https://github.com/earth-genome/chatgeopt) ⭐ 196 | 🐛 3 | 🌐 Python | 📅 2023-04-13 - A very basic, very brittle proof of concept for an AI assistant for geospatial search
* [gitgpt](https://github.com/hesse/gitgpt) ⭐ 196 | 🐛 3 | 🌐 Go | 📅 2024-05-04 - A natural language command line git assistant
* [OpsPilot](https://github.com/weops-lab/opspilot) ⭐ 195 | 🐛 2 | 🌐 TypeScript | 📅 2025-05-28 - OpsPilot is an open source intelligent operation and maintenance assistant based on deep learning and LLM technology developed by the WeOps team. OpsPilot是WeOps团队开源的一个基于深度学习与LLM技术的智能运维助理
* [chatgpt-finetune-ui](https://github.com/anchen1011/chatgpt-finetune-ui) ⭐ 173 | 🐛 0 | 🌐 Python | 📅 2023-09-16 - Simple python WebUI for fine-tuning ChatGPT (gpt-3.5-turbo)
* [chatgpt-voice](https://github.com/sonngdev/chatgpt-voice) ⭐ 169 | 🐛 7 | 🌐 TypeScript | 📅 2024-09-26 - Have a conversation with ChatGPT. Casually 🔈 🤖 ⚡️
* [gradio-chatbot](https://github.com/weaigc/gradio-chatbot) ⭐ 163 | 🐛 8 | 🌐 TypeScript | 📅 2024-05-15 - A tool that can automatically convert 🤗 Huggingface Spaces,魔搭创空间 and Gradio ChatBot into free APIs. Supports GPT4Free,ChatGPT,Llama2,MPT,Falcon Chat,ChatGLM,通义千问 and many other chatbot like spaces.
* [ChatDrug](https://github.com/chao1224/chatdrug) ⭐ 163 | 🐛 0 | 🌐 Python | 📅 2024-05-28 - ChatGPT for Drug Discovery
* [glowby](https://github.com/glowbom/glowby) ⭐ 162 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Glowby Basic helps you create your own voice-based AI assistants.
* [voice-generator-webui](https://github.com/log1stics/voice-generator-webui) ⭐ 160 | 🐛 12 | 🌐 Jupyter Notebook | 📅 2023-10-13 - A multi-speaker, multilingual speech generation tool
* [FeishuBot](https://github.com/rawchen/feishubot) ⭐ 157 | 🐛 2 | 🌐 Java | 📅 2024-11-27 - 飞书群聊/私聊ChatGPT机器人
* [denser-chat](https://github.com/denser-org/denser-chat) ⭐ 149 | 🐛 2 | 🌐 Python | 📅 2024-12-06 - Chat with PDF files with source highlights
* [chat-with-your-doc](https://github.com/linjungz/chat-with-your-doc) ⭐ 138 | 🐛 7 | 🌐 Python | 📅 2023-08-05 - Chat with your docs in PDF/PPTX/DOCX format, using LangChain and GPT4/ChatGPT from both Azure OpenAI Service and OpenAI
* [friday-gpt](https://github.com/hmmhmmhm/friday-gpt) ⭐ 131 | 🐛 0 | 🌐 TypeScript | 📅 2023-10-21 - A.I 에게 R\&R을 부여해서 프로그래밍 업무를 진행시킵니다.
* [Robot-GPT](https://github.com/nonejou072/robot-gpt) ⭐ 131 | 🐛 5 | 🌐 Python | 📅 2024-05-22 - A simulation framework based on ROS2 and ChatGPT for robot interaction tasks in the era of large models
* [Blender-GPT](https://github.com/tree-ind/blender-gpt) ⭐ 127 | 🐛 2 | 🌐 Python | 📅 2024-09-09 - An all-in-one Blender assistant powered by GPT3/4 + Whisper integration
* [llm-inference](https://github.com/aniketmaurya/llm-inference) ⚠️ Archived - Large Language Model (LLM) Inference API and Chatbot
* [opening-up-chatgpt.github.io](https://github.com/opening-up-chatgpt/opening-up-chatgpt.github.io) ⭐ 118 | 🐛 4 | 🌐 Python | 📅 2025-03-11 - Liesenfeld, Andreas, Alianda Lopez, and Mark Dingemanse. 2023. “Opening up ChatGPT: Tracking Openness, Transparency, and Accountability in Instruction-Tuned Text Generators.” In Proceedings of the 5th International Conference on Conversational User Interfaces. Eindhoven. doi:10.1145/3571884.3604316.
* [open\_source\_chatgpt\_list](https://github.com/sunlemuria/open_source_chatgpt_list) ⭐ 107 | 🐛 0 | 📅 2024-07-23 - Open efforts to implement ChatGPT-like models and beyond.
* [Twitter-Comment-Bot](https://github.com/sojinsamuel/twitter-comment-bot) ⭐ 105 | 🐛 1 | 🌐 JavaScript | 📅 2024-03-23 - A bot that comments on tweets containing a specified keyword. The bot uses the OpenAI API to generate comments and the Twitter API to post them. It is designed to run continuously, with a fixed delay between each comment.
* [Navi](https://github.com/ssgorg/navi) ⚠️ Archived - A GPT based Cybersecurity AI
* [chatgpt-dingtalk-robot](https://github.com/sytpb/chatgpt-dingtalk-robot) ⭐ 89 | 🐛 9 | 🌐 JavaScript | 📅 2023-08-30 - 零代码、一键部署chatgpt到钉钉，无须VPN
* [youtube-summarizer](https://github.com/sabber-slt/youtube-summarizer) ⭐ 88 | 🐛 6 | 🌐 TypeScript | 📅 2023-10-22 - Telegram bot designed to summaries youtube video contents with ChatGPT.
* [chatgpt-minimal](https://github.com/blrchen/chatgpt-minimal) ⭐ 78 | 🐛 0 | 🌐 TypeScript | 📅 2026-04-05 - Lightweight chatgpt bot built using Next.js and the OpenAI Streaming API. 一个使用 Next.js 和 OpenAI Streaming API 创建的简易ChatGPT聊天机器人
* [paper-summarizer](https://github.com/discus0434/paper-summarizer) ⭐ 71 | 🐛 0 | 🌐 Python | 📅 2023-09-11 - A Slack Bot for summarizing arXiv papers, powered by OpenAI LLMs.
* [slack-gpt](https://github.com/martinseanhunt/slack-gpt) ⭐ 70 | 🐛 1 | 🌐 JavaScript | 📅 2023-05-03 - bot starter that fetches answers to questions using Langchain, OpenAI and a Pincone vectorstore
* [codemancer](https://github.com/0xmmo/codemancer) ⭐ 69 | 🐛 0 | 🌐 TypeScript | 📅 2026-05-12 - AI coding assistant in your command line.
* [ethgpt](https://github.com/jiayaoqijia/ethgpt) ⚠️ Archived - Chatbot for Ethereum codebase and docs.
* [Chino-chan-Bot](https://github.com/misonomikadev/chino-chan-bot) ⚠️ Archived - Bot Messenger được tích hợp ChatGPT.
* [LangBot](https://github.com/rockchinq/langbot) ⭐ 64 | 🐛 0 | 🌐 Python | 📅 2026-10-29 - Agent 平台
* [chatgpt-slackbot](https://github.com/sifue/chatgpt-slackbot) ⭐ 63 | 🐛 0 | 🌐 Python | 📅 2024-07-22 - OpenAIのChatGPT APIをSlack上で利用するためのSlackbotスクリプト (日本語での利用が前提)
* [rotary-gpt](https://github.com/tcz/rotary-gpt) ⭐ 58 | 🐛 2 | 🌐 Python | 📅 2023-10-13 - I turned my old rotary phone into a ChatGPT-based home assistant and now you can too
* [ChatGPT-Trading-Bot-for-KuCoin](https://github.com/krecicki/chatgpt-trading-bot-for-kucoin) ⭐ 52 | 🐛 0 | 🌐 Python | 📅 2023-03-24 - This is a trading script for KuCoin that continuously places buy and sell orders based on market data and a predictive model generated by OpenAI's GPT-3.5 language model.
* [aks-openai-terraform](https://github.com/azure-samples/aks-openai-terraform) ⭐ 51 | 🐛 13 | 🌐 HCL | 📅 2026-08-21 - This article shows how to deploy an Azure Kubernetes Service(AKS) cluster and Azure OpenAI Service via Terraform and how to deploy a Terraform chatbot that authenticates against Azure OpenAI using Azure AD workload identity and calls the Chat Completion API of a ChatGPT model.
* [WechatBotCMD](https://github.com/wechatapis/wechatbotcmd) ⭐ 50 | 🐛 1 | 🌐 Python | 📅 2024-12-31 - 微信机器人WechatBotCMD是一个创新的基于Python 3.11开发的项目，通过结合ChatGPT模型和微信原生API，为用户提供智能聊天、自动绘画、自动发朋友圈、自动发视频号等多样的API集成服务，旨在提升日常沟通效率和趣味性。
* [wikipedia-gpt3-bot](https://github.com/shbhrsaha/wikipedia-gpt3-bot) ⭐ 49 | 🐛 1 | 🌐 Python | 📅 2022-10-23 - REPL bot that answers questions by querying Wikipedia and summarizing answers with GPT-3
* [PokerGPT](https://github.com/matteo-psnt/pokergpt) ⭐ 42 | 🐛 1 | 🌐 Python | 📅 2026-10-25 - PokerGPT Is a Poker Discord Bot that allows you to play Texas Hold'em poker with ChatGPT-4.
* [FirewaLLM](https://github.com/ysy1216/firewallm) ⭐ 40 | 🐛 0 | 🌐 Python | 📅 2023-09-21 - By calling FirewaLLM, users can ensure the accuracy of the large model while greatly reducing the risk of privacy leakage when interacting with it. We believe that FirewallLLM is a privacy protected chatgpt interaction platform.
* [gortanagtp](https://github.com/dasdata/gortanagtp) ⭐ 35 | 🐛 0 | 🌐 C# | 📅 2023-03-02 - Console Application with Voice and Text Interaction Latest ChatGPT API
* [vrchatbot](https://github.com/geson-anko/vrchatbot) ⭐ 30 | 🐛 2 | 🌐 Python | 📅 2022-12-20 - VRChatにAI Botを作るためのリポジトリ
* [unity-voicevox-bridge](https://github.com/mikito/unity-voicevox-bridge) ⭐ 30 | 🐛 0 | 🌐 C# | 📅 2023-03-17 - unity上からvoicevoxと連携して合成音声を簡単に再生できるシンプルなライブラリ作ってみました！chatgpt apiとかのお供に！
* [teams-openai-bot](https://github.com/leeford/teams-openai-bot) ⭐ 29 | 🐛 0 | 🌐 TypeScript | 📅 2023-01-03 - Sample Teams OpenAI bot
* [chatterstack](https://github.com/dschil138/chatterstack) ⭐ 29 | 🐛 1 | 🌐 Python | 📅 2023-08-13 - Easily manage ChatGPT conversation variables
* [chatgpt-tegram-bot](https://github.com/nukeador/chatgpt-tegram-bot) ⭐ 15 | 🐛 1 | 🌐 Python | 📅 2023-03-06 - A simple bot for Telegram that allows interaction with ChatGPT (with voice notes and support for generating images).
* [CrustAI](https://github.com/davesimoes/crustai) ⭐ 12 | 🐛 3 | 🌐 JavaScript | 📅 2026-05-23 - Private, local-first AI assistant with Telegram, Discord, WhatsApp and Slack
* [GPT3Discord](https://github.com/kav-k/gpt3discord) ⭐ 10 | 🐛 0 | 📅 2023-04-18 - A robust, all-in-one GPT3 interface for Discord. ChatGPT-style conversations, image generation, AI-moderation, custom indexes/knowledgebase, youtube summarizer, and more!
* [gpt-voice-chat](https://github.com/kmizu/gpt-voice-chat) ⭐ 10 | 🐛 0 | 🌐 Scala | 📅 2023-03-28 - A real voice chat with ChatGPT AI
* [Proma](https://github.com/erlichliu/proma) ⭐ 9 | 🐛 3 | 📅 2026-09-26 - 把最丝滑的通用 Agent 体验带进你的工作流，为 100x 专业用户而生的未来产品，正在实现 proactive Agent 阶段。基于 Claude Agent SDK 的完整开源实践，原生支持飞书群聊调用、灵活接入任意大模型供应商 —— 让顶级 Agent 能力真正跑在你每天用的地方。
* [witsy](https://github.com/nbonamy/witsy) ⭐ 8 | 🐛 1 | 📅 2026-04-14 - Witsy: desktop AI assistant
* [unChatGPT](https://github.com/riccardolinares/unchatgpt) ⭐ 6 | 🐛 1 | 🌐 TypeScript | 📅 2023-03-08 - unChatGPT uses the OpenAI API to create a chatbot-like chat experience. It is a similar to ChatGPT, but without the need to wait in a queue or have limited access.
* [AskePub](https://github.com/geiserx/askepub) ⚠️ Archived - This project is a Telegram bot assistant to help you prepare ePubs. It uses ChatGPT-4o to write contextual notes.
* [HeyChatGPT](https://github.com/ynagatomo/heychatgpt) - A minimal iOS app that interacts with ChatGPT by your voice.
* [autoclear-chatgpt-history](https://github.com/adamlui/autoclear-chatgpt-history) - 🕶️ Adds chat auto-clear functionality to ChatGPT for more privacy
* [chatgpt-widescreen](https://github.com/adamlui/chatgpt-widescreen) - 🖥️ Adds Widescreen + Fullscreen modes to ChatGPT for enhanced viewing
* [chatgpt-infinity](https://github.com/adamlui/chatgpt-infinity) - ∞ Generate endless answers from all-knowing ChatGPT (in any language!)
* [chatgpt-auto-refresh](https://github.com/adamlui/chatgpt-auto-refresh) - ↻ Keeps ChatGPT sessions fresh to avoid network errors + Cloudflare checks
* [chatgpt-apps](https://github.com/adamlui/chatgpt-apps) - 🤖 Apps that utilize the astounding power of ChatGPT or enhance its UX
* [Ultimate-ChatGPT](https://github.com/imabutahersiddik/ultimate-chatgpt) - The Ultimate ChatGPT is an AI-powered virtual assistant designed to provide an enhanced writing and problem-solving experience.
* [OpenAi-ChatGPT-Bot](https://github.com/darkmakerofc/openai-chatgpt-bot) - Open Ai ChatGPT Bot By DarkMakerofc(   Mr  Nima ) & Team , You Can Expirience ChatGPT on Your Whatsapp.
* [GPT\_CodeInterpreter](https://github.com/boyueluzhipeng/gpt_codeinterpreter) - Ultimate and FREE OpenAI Provider implemented with Python code interpreter & other multiple functions, powered by ChatGPT & GPT-4!
* [TianMu](https://github.com/openjarvisai/tianmu) - TianMu: A modern AI tool with multi-platform support, markdown support, multimodal, continuous conversation, and customizable commands. 一个APP支持文心一言、通义千问、LLaMa、ChatGPT等，开源的大模型客户端！
* [AstrBot](https://github.com/soulter/astrbot) - ⭐ QQ和QQ频道都可用的 ChatGPT, Bing, Claude, HuggingChat 机器人，支持插件 | 原 QQChannelChatGPT
* [wechat-assistant-pro](https://github.com/leochen-g/wechat-assistant-pro) - 智能微秘书，一个全能的微信机器人管理平台，最简单的方式接入 ChatGPT，FastGPT，Dify知识库，支持绘图，联网查询，语音识别，各种定时任务，支持企微、个微、公众号、5G 消息、WhatsApp
* [DarkGPT](https://github.com/luijait/darkgpt) - DarkGPT is an OSINT assistant based on GPT-4-200K (recommended use) designed to perform queries on leaked databases, thus providing an artificial intelligence assistant that can be useful in your traditional OSINT processes.
* [wrest-chat](https://github.com/opentdp/wrest-chat) - 微信机器人，PC Wechat Api/Bot/Sdk，内置 WEB 管理界面，可接入GPT、Gemini 、星火、文心、混元 、通义千问等大语言模型
* [psychic](https://github.com/psychic-api/psychic) - Data integration platform for LLMs. Connect to SaaS tools with turnkey auth and sync documents from N data sources with only one integration
* [psychic](https://github.com/finic-ai/psychic) - Data integration platform for LLMs. Connect to SaaS tools with turnkey auth and sync documents from N data sources with only one integration
* [finic](https://github.com/finic-ai/finic) - Data integration platform for LLMs. Connect to SaaS tools with turnkey auth and sync documents from N data sources with only one integration
* [gurubase](https://github.com/gurubase/gurubase) - Gurubase lets you add an "Ask AI" button to your technical docs, turning your content into a searchable Q\&A assistant. It uses web pages, PDFs, YouTube videos, and GitHub repos as sources to generate instant, accurate answers with references. Deploy it via Slack, Discord, or a web widget.
* [agentica](https://github.com/wrtnlabs/agentica) - TypeScript AI Framework specialized AI Function Calling enhanced by compiler skills.

## Browser-extensions

* [dify](https://github.com/langgenius/dify) ⭐ 162,209 | 🐛 1,352 | 🌐 Python | 📅 2026-12-01 - One API for plugins and datasets, one interface for prompt engineering and visual operation, all for creating powerful AI applications.
* [browser-use](https://github.com/gregpr07/browser-use) ⭐ 122,457 | 🐛 598 | 🌐 Python | 📅 2026-11-30 - Open-Source Web Automation library with any LLM
* [browser-use](https://github.com/browser-use/browser-use) ⭐ 122,457 | 🐛 598 | 🌐 Python | 📅 2026-11-30 - Make websites accessible for AI agents
* [pake](https://github.com/tw93/pake#popular-packages) ⭐ 64,144 | 🐛 0 | 🌐 Rust | 📅 2026-12-01 - The chrome-extension of 900Month is built by AngularJS.
* [LibreChat](https://github.com/danny-avila/librechat) ⭐ 47,714 | 🐛 1,101 | 🌐 TypeScript | 📅 2026-12-01 - Enhanced ChatGPT Clone: Features OpenAI, AI/ML API, Bing, Anthropic, OpenRouter, PaLM 2, AI model switching, message search, langchain, DALL-E-3, ChatGPT Plugins, OpenAI Functions, Secure Multi-User System, Presets, completely open-source for self-hosting. More features in development
* [agents](https://github.com/wshobson/agents) ⭐ 43,097 | 🐛 13 | 🌐 Python | 📅 2026-11-30 - Multi-harness agentic plugin marketplace for Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, and Google Antigravity
* [oh-my-pi](https://github.com/can1357/oh-my-pi) ⭐ 40,257 | 🐛 1,360 | 🌐 TypeScript | 📅 2026-12-01 - ⌥  AI Coding agent for the terminal — hash-anchored edits, optimized tool harness, LSP, Python, browser, subagents, and more
* [quivr](https://github.com/the-vibe-company/quivr) ⭐ 39,665 | 🐛 20 | 🌐 Go | 📅 2026-12-01 - An open-source engine that turns continuous content streams into search and monitoring. Durable ingestion, hybrid search, alerts, and plugins for formats, models and business rules.
* [textual](https://github.com/textualize/textual) ⭐ 37,787 | 🐛 424 | 🌐 Python | 📅 2026-11-09 - Textual is a Rapid Application Development framework for Python.  Build sophisticated user interfaces with a simple Python API. Run your apps in the terminal and (coming soon) a web browser!
* [continue](https://github.com/continuedev/continue) ⭐ 36,594 | 🐛 860 | 🌐 TypeScript | 📅 2026-11-29 - ⏩ the open-source autopilot for software development—a VS Code extension that brings the power of ChatGPT to your IDE
* [AgentGPT](https://github.com/reworkd/agentgpt) ⚠️ Archived - 🤖 Assemble, configure, and deploy autonomous AI Agents in your browser.
* [linkedIn\_auto\_jobs\_applier\_with\_AI](https://github.com/feder-cr/linkedin_auto_jobs_applier_with_ai) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - LinkedIn\_AIHawk is a tool that automates  the jobs application process on LinkedIn. Utilizing artificial intelligence, it enables users to apply for multiple job offers in an automated and personalized way.
* [Auto\_Jobs\_Applier\_AIHawk](https://github.com/feder-cr/auto_jobs_applier_aihawk) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Auto\_Jobs\_Applier\_AIHawk is a tool that automates  the jobs application process. Utilizing artificial intelligence, it enables users to apply for multiple job offers in an automated and personalized way.
* [Auto\_Jobs\_Applier](https://github.com/aihawk-app/auto_jobs_applier) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Auto\_Jobs\_Applier\_AIHawk is a tool that automates  the jobs application process. Utilizing artificial intelligence, it enables users to apply for multiple jobs in an automated and personalized way.
* [Auto\_Jobs\_Applier](https://github.com/aihawk-co/auto_jobs_applier) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Auto\_Jobs\_Applier by AIHawk is an Agen that automates  the jobs application process. Utilizing artificial intelligence, it enables users to apply for multiple jobs in an automated and personalized way.
* [Auto\_Jobs\_Applier\_AI\_Agent](https://github.com/aihawk-co/auto_jobs_applier_ai_agent) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Auto\_Jobs\_Applier\_AI\_Agent by AIHawk is an AI Agent that automates  the jobs application process. Utilizing artificial intelligence, it enables users to apply for multiple jobs in an automated and personalized way.
* [Jobs\_Applier\_AI\_Agent\_AIHawk](https://github.com/feder-cr/jobs_applier_ai_agent_aihawk) ⭐ 32,699 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Jobs\_Applier\_AI\_Agent\_AIHawk aims to easy job hunt process by automating the job application process. Utilizing artificial intelligence, it enables users to apply for multiple jobs in a tailored way.
* [supermemory](https://github.com/dhravya/supermemory) ⭐ 31,917 | 🐛 70 | 🌐 TypeScript | 📅 2026-12-01 - Build your own second brain with supermemory. It's a ChatGPT for your bookmarks. Import tweets or save websites and content using the chrome extension.
* [supermemory](https://github.com/supermemoryai/supermemory) ⭐ 31,917 | 🐛 70 | 🌐 TypeScript | 📅 2026-12-01 - Build your own second brain with supermemory. It's a ChatGPT for your bookmarks. Import tweets or save websites and content using the chrome extension.
* [claude-skills](https://github.com/alirezarezvani/claude-skills) ⭐ 30,733 | 🐛 5 | 🌐 Python | 📅 2026-12-01 - 169 production-ready skills & plugins for Claude Code, OpenAI Codex, and OpenClaw — engineering, marketing, product, compliance, C-level advisory, and more. Install via /plugin marketplace.
* [compound-engineering-plugin](https://github.com/everyinc/compound-engineering-plugin) ⭐ 26,287 | 🐛 89 | 🌐 TypeScript | 📅 2026-12-01 - Official Compound Engineering plugin for Claude Code, Codex, Cursor, and more
* [openai-translator](https://github.com/yetone/openai-translator) ⭐ 25,095 | 🐛 524 | 🌐 TypeScript | 📅 2026-12-01 - 基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用    -    Browser extension and cross-platform desktop application for translation based on ChatGPT API.
* [openai-translator](https://github.com/openai-translator/openai-translator) ⭐ 25,095 | 🐛 524 | 🌐 TypeScript | 📅 2026-12-01 - 基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用    -    Browser extension and cross-platform desktop application for translation based on ChatGPT API.
* [nextai-translator](https://github.com/nextai-translator/nextai-translator) ⭐ 25,095 | 🐛 524 | 🌐 TypeScript | 📅 2026-12-01 - 基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用    -    Browser extension and cross-platform desktop application for translation based on ChatGPT API.
* [chatgpt-retrieval-plugin](https://github.com/openai/chatgpt-retrieval-plugin) ⚠️ Archived - The ChatGPT Retrieval Plugin lets you easily search and find personal or work documents by asking questions in everyday language.
* [chatgpt-retrieval-plugin](https://github.com/openai/chatgpt-retrieval-plugin#supabase) ⚠️ Archived - The ChatGPT Retrieval Plugin lets you easily find personal or work documents by asking questions in natural language.
* [voyager](https://github.com/nagi-ovo/voyager) ⭐ 20,783 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-30 - 面向 AI Studio、Gemini、Claude 与 ChatGPT 的全能增强套件。
* [voyager](https://github.com/voyager-crew/voyager) ⭐ 20,783 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-30 - 面向 Gemini、AI Studio、Claude、ChatGPT 与 DeepSeek 的增强套件；其中的提示词管理器可用于任意网站，如 DeepSeek Harness。
* [web-llm](https://github.com/mlc-ai/web-llm) ⭐ 19,425 | 🐛 162 | 🌐 TypeScript | 📅 2026-11-20 - Bringing large-language models and chat to web browsers. Everything runs inside the browser with no server support.
* [transformers.js](https://github.com/xenova/transformers.js) ⭐ 16,461 | 🐛 309 | 🌐 JavaScript | 📅 2026-11-30 - Run 🤗 Transformers in your browser!
* [claudian](https://github.com/yishentu/claudian) ⭐ 16,142 | 🐛 37 | 🌐 TypeScript | 📅 2026-12-01 - An Obsidian plugin that embeds Claude Code, Codex and other agents as an AI collaborator in your vault.
* [BrowserOS](https://github.com/browseros-ai/browseros) ⭐ 14,548 | 🐛 159 | 🌐 Rust | 📅 2026-12-01 - 🌐 The open-source Agentic browser; privacy-first alternative to ChatGPT Atlas, Perplexity Comet, Arc/Dia.
* [nanobrowser](https://github.com/nanobrowser/nanobrowser) ⭐ 14,445 | 🐛 65 | 🌐 TypeScript | 📅 2026-11-23 - Open-source Chrome extension for AI-powered web automation. Run multi-agent workflows using your own LLM API key. Alternative to OpenAI Operator.
* [openbot](https://github.com/nightly-labs/openbot) ⭐ 13,126 | 🐛 6,915 | 🌐 TypeScript | 📅 2026-12-01 - A local-first desktop workspace for persistent AI teammates. Run Codex, Claude, and Grok with dedicated workspaces, task queues, file sharing, browser control, and agent-to-agent collaboration.
* [chat-gpt-google-extension](https://github.com/wong2/chat-gpt-google-extension) ⭐ 12,997 | 🐛 106 | 🌐 TypeScript | 📅 2024-08-14 - Free 3DS Primary Entrypoint <=11.2
* [chatgpt-google-extension](https://github.com/wong2/chatgpt-google-extension) ⭐ 12,997 | 🐛 106 | 🌐 TypeScript | 📅 2024-08-14 - A browser extension that enhance search engines with ChatGPT
* [holaOS](https://github.com/holaboss-ai/holaos) ⭐ 11,326 | 🐛 12 | 🌐 TypeScript | 📅 2026-11-21 - Open-source agentic workspace enterprises can make their own. Connect the systems you already run — 100+ integrations, MCP, chat tools, apps, browser, local files — with shared memory. Any agent (Claude Code, Codex), any model, or BYOK. Set up in clicks, not months. Local-first: your data never leaves your machines.
* [chatGPTBox](https://github.com/josstorer/chatgptbox) ⭐ 10,789 | 🐛 235 | 🌐 JavaScript | 📅 2026-11-30 - Integrating ChatGPT into your browser deeply, everything you need is here
* [chatGPTBox](https://github.com/chatgptbox-dev/chatgptbox) ⭐ 10,789 | 🐛 235 | 🌐 JavaScript | 📅 2026-11-30 - Integrating ChatGPT into your browser deeply, everything you need is here
* [read-frog](https://github.com/mengxi-ream/read-frog) ⭐ 10,594 | 🐛 58 | 🌐 TypeScript | 📅 2026-12-01 - 🐸 Read Frog - Open Source Immersive Translate | 🐸 陪读蛙 - 开源沉浸式翻译
* [crawlee-python](https://github.com/apify/crawlee-python) ⭐ 9,698 | 🐛 77 | 🌐 Python | 📅 2026-12-01 - Crawlee—A web scraping and browser automation library for Python to build reliable crawlers. Extract data for AI, LLMs, RAG, or GPTs. Download HTML, PDF, JPG, PNG, and other files from websites. Works with BeautifulSoup, Playwright, and raw HTTP. Both headful and headless mode. With proxy rotation.
* [simpread](https://github.com/kenshin/simpread) ⭐ 8,759 | 🐛 2,159 | 🌐 JavaScript | 📅 2026-09-05 - 简悦 ( SimpRead ) - 让你瞬间进入沉浸式阅读的扩展
* [plugins](https://github.com/openai/plugins) ⭐ 8,484 | 🐛 60 | 🌐 JavaScript | 📅 2026-11-18 - OpenAI Plugins
* [CopilotForXcode](https://github.com/intitni/copilotforxcode) ⭐ 8,201 | 🐛 36 | 🌐 Swift | 📅 2026-10-24 - The missing GitHub Copilot and ChatGPT Xcode Source Editor Extension
* [jetbrains-cc-gui](https://github.com/zhukunpenglinyutong/jetbrains-cc-gui) ⭐ 7,852 | 🐛 506 | 🌐 Java | 📅 2026-12-01 - Jetbrains Claude Code and Codex GUI Plugin
* [nextjs-chatgpt-app](https://github.com/enricoros/nextjs-chatgpt-app) ⭐ 7,167 | 🐛 192 | 🌐 TypeScript | 📅 2026-12-01 - 💬 Responsive chat application powered by OpenAI's GPT-4, with response streaming, code highlighting, various presets for developers. Using Next.js, React, Joy.
* [llm-scraper](https://github.com/mishushakov/llm-scraper) ⭐ 6,968 | 🐛 10 | 🌐 TypeScript | 📅 2026-10-26 - Turn any webpage into structured data using LLMs
* [codecompanion.nvim](https://github.com/olimorris/codecompanion.nvim) ⭐ 6,961 | 🐛 20 | 🌐 Lua | 📅 2026-11-29 - ✨ A Copilot Chat experience in Neovim, complete with inline assistant. Supports Anthropic, Gemini, Ollama and OpenAI LLMs
* [chatgpt-advanced](https://github.com/qunash/chatgpt-advanced) ⭐ 6,410 | 🐛 96 | 🌐 TypeScript | 📅 2024-08-13 - WebChatGPT: A browser extension that augments your ChatGPT prompts with web results.
* [chatgpt-advanced](https://github.com/interstellard/chatgpt-advanced) ⭐ 6,410 | 🐛 96 | 🌐 TypeScript | 📅 2024-08-13 - WebChatGPT: A browser extension that augments your ChatGPT prompts with web results.
* [GodMode](https://github.com/smol-ai/godmode) ⭐ 6,256 | 🐛 65 | 🌐 TypeScript | 📅 2024-07-29 - Llama2! I use this 20 times a day.
* [chat-on-steroids](https://github.com/totec448-spec/chat-on-steroids) ⭐ 5,796 | 🐛 44 | 🌐 TypeScript | 📅 2026-12-01 - Cross-platform local MCP capabilities for ChatGPT with Chrome integration, Goal, Compact & Resume, and durable multi-agent workflows.
* [bob-plugin-openai-translator](https://github.com/yetone/bob-plugin-openai-translator) ⭐ 5,657 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-30 - 基于 ChatGPT API 的文本翻译、文本润色、语法纠错 Bob 插件，让我们一起迎接不需要巴别塔的新时代！
* [bob-plugin-openai-translator](https://github.com/openai-translator/bob-plugin-openai-translator) ⭐ 5,657 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-30 - 基于 ChatGPT API 的文本翻译、文本润色、语法纠错 Bob 插件，让我们一起迎接不需要巴别塔的新时代！Licensed under CC BY-NC-SA 4.0
* [bob-plugin-openai-translator](https://github.com/nextai-translator/bob-plugin-openai-translator) ⭐ 5,657 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-30 - 基于 OpenAI API 的文本翻译、文本润色、语法纠错 Bob 插件，让我们一起迎接不需要巴别塔的新时代！Licensed under CC BY-NC-SA 4.0
* [claude-coder](https://github.com/kodu-ai/claude-coder) ⭐ 5,188 | 🐛 44 | 🌐 TypeScript | 📅 2025-04-30 - Kodu is an autonomous coding agent that lives in your IDE. It is a VSCode extension that can help you build your dream project step by step by leveraging the latest technologies in automated coding agents
* [chatgpt-vscode](https://github.com/mpociot/chatgpt-vscode) ⭐ 4,908 | 🐛 52 | 🌐 TypeScript | 📅 2023-09-29 - A VSCode extension that allows you to use ChatGPT
* [Unity-MCP](https://github.com/ivanmurzak/unity-mcp) ⭐ 4,747 | 🐛 63 | 🌐 C# | 📅 2026-12-01 - MCP Server + Plugin for Unity Editor and Unity game. The Plugin allows to connect to MCP clients like Claude Desktop or others.
* [SkillEvaluator](https://github.com/nvidia/skillevaluator) ⭐ 4,720 | 🐛 43 | 🌐 Python | 📅 2026-12-01 - Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI templates that bring every check to any repository.
* [koog](https://github.com/jetbrains/koog) ⭐ 4,677 | 🐛 264 | 🌐 Kotlin | 📅 2026-11-30 - Koog is the official Kotlin framework for building and running robust, scalable and production-ready AI agents across all platforms – from backend services to Android, JVM, and even in-browser environments. Koog is based on our AI products expertise and provides proven solutions for complex LLM and AI problems
* [plugins-quickstart](https://github.com/openai/plugins-quickstart) ⚠️ Archived - Get a ChatGPT plugin up and running in under 5 minutes!
* [ChatGPT.nvim](https://github.com/jackmort/chatgpt.nvim) ⭐ 3,986 | 🐛 111 | 🌐 Lua | 📅 2026-01-13 - Neovim plugin for interacting with OpenAI GPT-3 chatbot, providing an easy interface for exploring GPT-3 and NLP.
* [Auto-GPT-Plugins](https://github.com/significant-gravitas/auto-gpt-plugins) ⚠️ Archived - Plugins for Auto-GPT
* [WebGPT](https://github.com/0hq/webgpt) ⭐ 3,785 | 🐛 11 | 🌐 JavaScript | 📅 2024-01-12 - Run GPT model on the browser with WebGPU. An implementation of GPT inference in less than \~2000 lines of vanilla Javascript.
* [web-stable-diffusion](https://github.com/mlc-ai/web-stable-diffusion) ⭐ 3,723 | 🐛 37 | 🌐 Jupyter Notebook | 📅 2024-03-12 - Bringing stable diffusion models to web browsers. Everything runs inside the browser with no server support.
* [Gepetto](https://github.com/justicerage/gepetto) ⭐ 3,495 | 🐛 16 | 🌐 Python | 📅 2026-08-15 - IDA plugin which queries OpenAI's gpt-3.5-turbo language model to speed up reverse-engineering
* [Agent-LLM](https://github.com/josh-xt/agent-llm) ⭐ 3,212 | 🐛 8 | 🌐 Python | 📅 2026-07-28 - An Artificial Intelligence Automation Platform.  AI Instruction management from various providers, has an adaptive memory, and a versatile plugin system with many commands including web browsing.  Supports many AI providers and models and growing support every day.
* [AGiXT](https://github.com/josh-xt/agixt) ⭐ 3,212 | 🐛 8 | 🌐 Python | 📅 2026-07-28 - AGiXT is a dynamic AI Agent Automation Platform that seamlessly orchestrates instruction management and complex task execution across diverse AI providers. Combining adaptive memory, smart features, and a versatile plugin system, AGiXT delivers efficient and comprehensive AI solutions.
* [examples](https://github.com/pinecone-io/examples) ⭐ 3,046 | 🐛 72 | 🌐 Jupyter Notebook | 📅 2026-10-23 - 如果你对如何开发chatgpt plugin感兴趣，推荐看一下这个视频，完整的介绍了：1. 什么是chatgpt plugin2. 如何开发一个langchain文档查询的chatgpt plugin3. 如何安装调试chatgpt plugin视频：：
* [AutoGPT-Next-Web](https://github.com/connectai-e/autogpt-next-web) ⭐ 2,992 | 🐛 34 | 🌐 TypeScript | 📅 2025-02-10 - 🤖 Assemble, configure, and deploy autonomous AI Agents in your browser.一键免费部署你的私人AutoGPT 网页应用
* [AutoGPT-Next-Web](https://github.com/elricliu/autogpt-next-web) ⭐ 2,992 | 🐛 34 | 🌐 TypeScript | 📅 2025-02-10 - 🤖 Assemble, configure, and deploy autonomous AI Agents in your browser.一键免费部署你的私人AutoGPT 网页应用
* [chatgpt-chrome-extension](https://github.com/gragland/chatgpt-chrome-extension) ⭐ 2,957 | 🐛 34 | 🌐 JavaScript | 📅 2023-05-30 - A ChatGPT Chrome extension. Integrates ChatGPT into every text box on the internet.
* [solon](https://github.com/opensolon/solon) ⭐ 2,808 | 🐛 18 | 🌐 Java | 📅 2026-12-01 - 🔥 Java enterprise application development framework for full scenario: Restrained, Efficient, Open, Ecologicalll!!! 700% higher concurrency 50% memory savings Startup is 10 times faster. Packing 90% smaller; Compatible with java8 \~ java24. (Replaceable spring)
* [bmtools](https://github.com/openbmb/bmtools) ⭐ 2,767 | 🐛 12 | 🌐 Python | 📅 2023-12-05 - BMTools: Tool Learning for Big Models, Open-Source Solutions of ChatGPT-Plugins, supports BabyAGI and Auto-GPTgithub:
* [Ebook-Translator-Calibre-Plugin](https://github.com/bookfere/ebook-translator-calibre-plugin) ⭐ 2,703 | 🐛 167 | 🌐 Python | 📅 2026-11-13 - A Calibre plugin to translate ebook into a specified language.
* [HolyClaude](https://github.com/coderluii/holyclaude) ⭐ 2,685 | 🐛 5 | 🌐 JavaScript | 📅 2026-11-22 - AI coding workstation: Claude Code + web UI + 5 AI CLIs + headless browser + 50+ tools
* [pipelines](https://github.com/open-webui/pipelines) ⚠️ Archived - Pipelines: Versatile, UI-Agnostic OpenAI-Compatible Plugin Framework
* [burpgpt](https://github.com/aress31/burpgpt) ⭐ 2,406 | 🐛 15 | 🌐 Java | 📅 2024-06-09 - A Burp Suite extension that integrates OpenAI's GPT to perform an additional passive scan for discovering highly bespoke vulnerabilities, and enables running traffic-based analysis of any type.
* [privacy-settings](https://github.com/stellarsand/privacy-settings) ⭐ 2,191 | 🐛 3 | 📅 2026-09-25 - Guide to privacy settings for most major softwares and services.
* [pgvecto.rs](https://github.com/tensorchord/pgvecto.rs) ⭐ 2,189 | 🐛 77 | 🌐 Rust | 📅 2025-02-26 - Scalable Vector database plugin for Postgres, written in Rust, specifically designed for LLM
* [ChatGPT-Developer-Plugins](https://github.com/samuraigpt/chatgpt-developer-plugins) ⭐ 2,144 | 🐛 0 | 📅 2026-11-30 - Run ChatGPT plugins for free without having access to Plus subscription
* [notte](https://github.com/nottelabs/notte) ⭐ 2,082 | 🐛 14 | 🌐 Python | 📅 2026-12-01 - 🔥 Opensource browser using agent
* [chatgpt-google-summary-extension](https://github.com/sparticleinc/chatgpt-google-summary-extension) ⭐ 2,066 | 🐛 85 | 🌐 TypeScript | 📅 2024-10-14 - Chrome extension to view ChatGPT summaries alongside Google search results and YouTube videos, also supports Yahoo! ニュース、PubMed、PMC、NewsPicks、Github、Nikkei、 Bing、Google Patents, and any page summary.
* [py-gpt](https://github.com/szczyglis-dev/py-gpt) ⭐ 2,043 | 🐛 67 | 🌐 Python | 📅 2026-10-06 - Desktop AI Assistant powered by GPT-4, GPT-4 Vision, GPT-3.5, DALL-E 3, Langchain, Llama-index, chat, vision, image generation and analysis, autonomous agents, code and command execution, file upload and download, speech synthesis and recognition, web access, memory, context storage, prompt presets, plugins, assistants & more. Linux, Windows, Mac.
* [mcp-unity](https://github.com/codergamester/mcp-unity) ⭐ 2,020 | 🐛 7 | 🌐 C# | 📅 2026-10-11 - Unity plugin for integrating Model Context Protocol (MCP) with the Unity Editor — designed for AI-assisted development and OpenAI, Gemini and Claude interoperability
* [obsidian-textgenerator-plugin](https://github.com/nhaouari/obsidian-textgenerator-plugin) ⭐ 1,997 | 🐛 28 | 🌐 TypeScript | 📅 2026-08-06 - Text generator is a handy plugin for Obsidian that helps you generate text content using GPT-3 (OpenAI).
* [Openaibot](https://github.com/llmkira/openaibot) ⭐ 1,956 | 🐛 5 | 🌐 Python | 📅 2025-06-09 - ⚡️ Build Your Own AssistantBot|🧀 Discord/Slack/Kook/Telegram |🍓 复刻 ChatGpt 架构 |⛓ ToolCall/FunctionCall|🔖  Plugin Support | 🌻 sh & docker-compose
* [CodeGPT](https://github.com/carlrobertoh/codegpt) ⭐ 1,938 | 🐛 349 | 🌐 Kotlin | 📅 2026-05-28 - JetBrains extension providing access to state-of-the-art LLMs, such as GPT-4, Code Llama, and others, all for free
* [natbot](https://github.com/nat/natbot) ⭐ 1,928 | 🐛 10 | 🌐 Python | 📅 2024-06-09 - Drive a browser with GPT-3
* [CodeCursor](https://github.com/helixform/codecursor) ⚠️ Archived - An extension for using Cursor in Visual Studio Code.
* [mcphub.nvim](https://github.com/ravitemer/mcphub.nvim) ⭐ 1,794 | 🐛 26 | 🌐 Lua | 📅 2026-01-18 - A powerful Neovim plugin for managing MCP (Model Context Protocol) servers
* [sharegpt](https://github.com/domeccleston/sharegpt) ⚠️ Archived - Easily share permanent links to ChatGPT conversations with your friends
* [Chrome-GPT](https://github.com/richardyc/chrome-gpt) ⭐ 1,733 | 🐛 22 | 🌐 Python | 📅 2023-10-25 - An AutoGPT agent that controls Chrome on your desktop
* [zsh\_codex](https://github.com/tom-doerr/zsh_codex) ⭐ 1,733 | 🐛 22 | 🌐 Python | 📅 2025-03-22 - This is a ZSH plugin that enables you to use OpenAI's Codex AI in the command line.
* [smartgpt](https://github.com/cormanz/smartgpt) ⭐ 1,728 | 🐛 11 | 🌐 Rust | 📅 2024-04-11 - A program that provides LLMs with the ability to complete complex tasks using plugins.
* [superpower-chatgpt](https://github.com/saeedezzati/superpower-chatgpt) ⭐ 1,705 | 🐛 6 | 🌐 JavaScript | 📅 2024-06-18 - ChatGPT with superpowers! Search chat history, create folders, export all chats, pin messages, access thousands of community prompts, incognito mode, language and tone selection, and many more features
* [sokuji](https://github.com/kizuna-ai-lab/sokuji) ⭐ 1,533 | 🐛 37 | 🌐 TypeScript | 📅 2026-12-01 - Live speech translation application built with Electron 34 and React, using OpenAI's Realtime API.
* [Plugin-VoiceGPT](https://github.com/wstxda/plugin-voicegpt) ⭐ 1,484 | 🐛 11 | 🌐 Kotlin | 📅 2026-10-17 - Use ChatGPT instead of Google Assistant
* [SwitchAI](https://github.com/wstxda/switchai) ⭐ 1,484 | 🐛 11 | 🌐 Kotlin | 📅 2026-10-17 - Easily select, start, and manage your preferred AI digital assistant
* [ChatGPT](https://github.com/wieslawsoltes/chatgpt) ⭐ 1,483 | 🐛 7 | 🌐 C# | 📅 2024-12-30 - A ChatGPT C# client for MacOS, Windows, Linux, Android, iOS and Browser. Powered by Avalonia UI framework.
* [ChatGPT-pdf](https://github.com/liady/chatgpt-pdf) ⭐ 1,476 | 🐛 35 | 🌐 JavaScript | 📅 2023-04-12 - A Chrome extension for downloading your ChatGPT history to PNG, PDF or a sharable link
* [WPeChatGPT](https://github.com/wpeace-hch/wpechatgpt) ⭐ 1,425 | 🐛 6 | 🌐 Python | 📅 2026-05-27 - A plugin for IDA that can help to analyze binary file, it is based on the gpt-3.5-turbo model trained by OpenAI, the same as ChatGPT.
* [openai-cpa](https://github.com/wenfxl/openai-cpa) ⭐ 1,404 | 🐛 11 | 📅 2026-11-17 - Distributed Automation Platform with Dual-Engine (High-speed Protocol + Anti-detection Browser) for high-scale registration. Orchestrates cluster workers, mail engines, and CPA/Sub2API warehouses.
* [MouseTooltipTranslator](https://github.com/ttop32/mousetooltiptranslator) ⭐ 1,387 | 🐛 202 | 🌐 JavaScript | 📅 2026-11-14 - Mouseover Translate Any Language At Once - Chrome Extension: PDF Translator, EBOOK, EPUB, OCR, TTS, NETFLIX, YOUTUBE DUAL SUBTITLES, GOOGLE DOCS, AI, VIEWER, GMAIL, WRITING, IMAGE, DUAL SUBS, MANGA, HOVER, DICTIONARY, WEBTOON, EDGE, JAPANESE, ENGLISH
* [aura-voice](https://github.com/ntegrals/aura-voice) ⭐ 1,371 | 🐛 26 | 🌐 TypeScript | 📅 2026-01-05 - Aura is like Siri, but in your browser. An AI voice assistant optimized for low latency responses.
* [obsidian-Smart2Brain](https://github.com/your-papa/obsidian-smart2brain) ⭐ 1,362 | 🐛 22 | 🌐 TypeScript | 📅 2026-11-27 - An Obsidian plugin to interact with your privacy focused AI-Assistant making your second brain even smarter!
* [gp.nvim](https://github.com/robitx/gp.nvim) ⭐ 1,316 | 🐛 71 | 🌐 Lua | 📅 2025-08-11 - GPT.nvim: Neovim AI plugin \~  OpenAI's ChatGPT & Copilot & Speech to text
* [AI-Prompt-Genius](https://github.com/benf2004/ai-prompt-genius) ⭐ 1,312 | 🐛 2 | 🌐 TypeScript | 📅 2026-10-01 - Curate a custom library of AI Prompts
* [AI-Prompt-Genius](https://github.com/ai-prompt-genius/ai-prompt-genius) ⭐ 1,312 | 🐛 2 | 🌐 TypeScript | 📅 2026-10-01 - Curate a custom library of AI Prompts
* [zotero-mcp](https://github.com/cookjohn/zotero-mcp) ⭐ 1,302 | 🐛 14 | 🌐 TypeScript | 📅 2026-11-12 - Zotero MCP Plugin 是一个 Zotero 插件，通过 MCP协议实现 AI 助手与 Zotero深度集成。插件支持文献检索、元   数据管理、全文分析和智能问答等功能，让 Claude、ChatGPT 等 AI 工具能够直接访问和操作您的文献库。 Zotero MCP Plugin enables integration between AI assistants and Zotero through MCP.
* [writely](https://github.com/anc95/writely) ⭐ 1,292 | 🐛 22 | 🌐 TypeScript | 📅 2026-10-20 - ❤️‍🔥 A chrome extension as an alternative to Notion AI that goes beyond Notion AI. | 一个替代 Notion AI 的浏览器插件，不止于 Notion AI
* [AIPex](https://github.com/aipexstudio/aipex) ⭐ 1,286 | 🐛 18 | 🌐 TypeScript | 📅 2026-08-26 - AIPex: agentic assistant in your browser, automate your browser using natural language. ChatGPT Atlas Alternative, no migration need
* [thClaws](https://github.com/thclaws/thclaws) ⭐ 1,273 | 🐛 1 | 🌐 Rust | 📅 2026-11-26 - Open-source AI agent harness in native Rust — GUI, CLI, headless, and webapp from one binary. Multi-provider, MCP, skills, plugins, agent teams.
* [kubectl-ai](https://github.com/sozercan/kubectl-ai) ⭐ 1,193 | 🐛 15 | 🌐 Go | 📅 2025-01-27 - ✨ Kubectl plugin for OpenAI GPT
* [vim-ai](https://github.com/madox2/vim-ai) ⭐ 1,191 | 🐛 3 | 🌐 Python | 📅 2026-10-14 - AI-powered code assistant for Vim. OpenAI and ChatGPT plugin for Vim and Neovim.
* [kaguya](https://github.com/ykdojo/kaguya) ⭐ 1,190 | 🐛 7 | 🌐 JavaScript | 📅 2023-08-31 - A ChatGPT plugin that allows you to load and edit your local files in a controlled way, as well as run any Python, JavaScript, and bash script.
* [web-llm-chat](https://github.com/mlc-ai/web-llm-chat) ⭐ 1,157 | 🐛 38 | 🌐 TypeScript | 📅 2026-11-02 - Chat with AI large language models running natively in your browser. Enjoy private, server-free, seamless AI conversations.
* [raycast-g4f](https://github.com/xinthedark/raycast-g4f) ⭐ 1,087 | 🐛 20 | 🌐 JavaScript | 📅 2025-12-20 - Raycast extension to use GPT-4, Llama-3, and more... all for FREE. No API Key required!
* [PotPlayer\_ChatGPT\_Translate](https://github.com/felix3322/potplayer_chatgpt_translate) ⭐ 1,086 | 🐛 3 | 🌐 AngelScript | 📅 2026-11-29 - 这个实时字幕翻译插件将OpenAI的ChatGPT API（或任何具有相同API调用方法的模型）集成到PotPlayer中。它使你在观看视频时能够实时翻译字幕，从而打破语言障碍，提升你的观看体验。 This real-time subtitle translation plugin integrates OpenAI's ChatGPT API (or any model with the same API calling method) into PotPlayer. It enables you to translate subtitles on-the-fly while watching videos.
* [chatgpt-plugin](https://github.com/ikechan8370/chatgpt-plugin) ⭐ 1,076 | 🐛 24 | 🌐 JavaScript | 📅 2026-10-15 - 云崽qq机器人的chatgpt插件
* [ophel](https://github.com/urzeye/ophel) ⭐ 1,059 | 🐛 26 | 🌐 TypeScript | 📅 2026-11-30 - Turn AI conversations into organized, reusable workflows — across major AI platforms. | 把 AI 对话转化为可组织、可复用的工作流，适用于主流 AI 平台
* [agentsys](https://github.com/avifenesh/agentsys) ⭐ 1,024 | 🐛 2 | 🌐 JavaScript | 📅 2026-12-01 - AI writes code. This automates everything else · 13 plugins · 42 agents · 28 skills · for Claude Code, OpenCode, Codex.
* [agentsys](https://github.com/agent-sh/agentsys) ⭐ 1,024 | 🐛 2 | 🌐 JavaScript | 📅 2026-12-01 - AI writes code. This automates everything else · 14 plugins · 43 agents · 30 skills · for Claude Code, OpenCode, Codex, cursor, kiro.
* [chatgpt-Long-conversation-optimization](https://github.com/bujue3709/chatgpt-long-conversation-optimization) ⭐ 985 | 🐛 6 | 🌐 JavaScript | 📅 2026-11-09 - A useful plugin for the ChatGPT web platform, focusing on long conversation browsing, exporting, searching, prompt management, and timeline navigation. 🚀||优化ChatGPT长会话卡顿，聊天记录一键导出，消息搜索跳转，会话管理，prompt管理和时间线导航
* [agent-sessions](https://github.com/jazzyalex/agent-sessions) ⭐ 959 | 🐛 4 | 🌐 Swift | 📅 2026-11-25 - Session browser + Agents Analytics + Limits tracker for Codex CLI,  Claude Code, OpenCode, Gemini CLI, Factory Droid , GitHub Copilot CLI & OpenClaw. Search/filter ALL past sessions,  archive sessions, resume instantly, see rate limits in real-time. Native macOS app.
* [ReconAIzer](https://github.com/hisxo/reconaizer) ⭐ 904 | 🐛 7 | 🌐 Python | 📅 2023-05-03 - A Burp Suite extension to add OpenAI (GPT) on Burp and help you with your Bug Bounty recon to discover endpoints, params, URLs, subdomains and more!
* [ai-commits-intellij-plugin](https://github.com/blarc/ai-commits-intellij-plugin) ⭐ 874 | 🐛 37 | 🌐 Kotlin | 📅 2026-11-28 - AI Commits for IntelliJ based IDEs/Android Studio.
* [YouTube\_Summary\_with\_ChatGPT](https://github.com/kazuki-sf/youtube_summary_with_chatgpt) ⭐ 866 | 🐛 11 | 🌐 JavaScript | 📅 2023-01-11 - YouTube Summary with ChatGPT is a simple Chrome Extension (manifest v3) that allows you to get both YouTube video transcripts and summary of the video with OpenAI's ChatGPT AI technology.
* [oh-my-taiyiforge](https://github.com/dong90/oh-my-taiyiforge) ⭐ 855 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-16 - AI workflow automation plugin for intelligent code generation with Claude/Codex
* [vscode-extension](https://github.com/flexpilot-ai/vscode-extension) ⭐ 810 | 🐛 5 | 🌐 TypeScript | 📅 2025-02-01 - Flexpilot - Open-Source, Native and a True GitHub Copilot Alternative for VS Code
* [parrot.nvim](https://github.com/frankroeder/parrot.nvim) ⭐ 792 | 🐛 8 | 🌐 Lua | 📅 2026-11-23 - parrot.nvim 🦜 - the plugin that brings stochastic parrots to Neovim. This is a gp.nvim-fork focused on simplicity.
* [Auto-GPT-Plugin-Template](https://github.com/significant-gravitas/auto-gpt-plugin-template) ⭐ 786 | 🐛 5 | 🌐 Python | 📅 2024-07-16 - A starting point for developing your own plug-in for Auto-GPT
* [GhidrAssist](https://github.com/jtang613/ghidrassist) ⭐ 785 | 🐛 9 | 🌐 Java | 📅 2026-10-16 - An LLM extension for Ghidra to enable AI assistance in RE.
* [GhidrAssist](https://github.com/symgraph/ghidrassist) ⭐ 785 | 🐛 9 | 🌐 Java | 📅 2026-10-16 - An LLM extension for Ghidra to enable AI assistance in RE.
* [summarize.site](https://github.com/clmnin/summarize.site) ⭐ 752 | 🐛 3 | 🌐 JavaScript | 📅 2023-09-13 - Summarize web pages using OpenAI ChatGPT
* [logseq-plugin-gpt3-openai](https://github.com/briansunter/logseq-plugin-gpt3-openai) ⭐ 737 | 🐛 35 | 🌐 TypeScript | 📅 2024-10-09 - A plugin for GPT-3 AI assisted note taking in Logseq
* [DAILA](https://github.com/mahaloz/daila) ⭐ 713 | 🐛 9 | 🌐 Python | 📅 2026-07-14 - A decompiler-unified plugin for accessing the OpenAI API to improve your decompilation experience
* [DevoxxGenieIDEAPlugin](https://github.com/devoxx/devoxxgenieideaplugin) ⭐ 697 | 🐛 63 | 🌐 Java | 📅 2026-12-01 - DevoxxGenie is a plugin for IntelliJ IDEA that uses local LLM's (Ollama, LMStudio, GPT4All, Llama.cpp and Exo) and Cloud based LLMs to help review, test, explain your project code.
* [meta-vision-api](https://github.com/dcrebbin/meta-vision-api) ⭐ 695 | 🐛 14 | 🌐 TypeScript | 📅 2025-06-28 - Mai - Hacky Messenger browser extension & API for the Meta Glasses. "Hey Meta send a message to ChatGPT"
* [meta-glasses-api](https://github.com/dcrebbin/meta-glasses-api) ⭐ 695 | 🐛 14 | 🌐 TypeScript | 📅 2025-06-28 - "Hey Meta send a message to ChatGPT" Mai: A Hacky Messenger browser extension & pseudo API for the Meta Glasses :eyeglasses:
* [ChatGPT-Plugins-Collection](https://github.com/logankilpatrick/chatgpt-plugins-collection) ⭐ 674 | 🐛 4 | 🌐 Julia | 📅 2023-04-20 - An unofficial collection of Plugins for ChatGPT, in any programming language!
* [innoshop](https://github.com/innocommerce/innoshop) ⭐ 674 | 🐛 3 | 🌐 PHP | 📅 2026-11-30 - Innoshop is an Open Source eCommerce System based on Laravel 12, supporting multiple languages, multiple currencies, integrated with OpenAI, and featuring plugin mechanisms and theme template development for enhanced user experience and system extensibility.
* [show-me-chatgpt-plugin](https://github.com/bra1ndump/show-me-chatgpt-plugin) ⭐ 673 | 🐛 34 | 🌐 TypeScript | 📅 2023-09-06 - Create and edit diagrams in ChatGPT
* [docGPT](https://github.com/cesarhuret/docgpt) ⚠️ Archived - ChatGPT directly within Google Docs as an Editor Add-on 📑
* [bob-plugin-openai-polisher](https://github.com/openai-translator/bob-plugin-openai-polisher) ⭐ 661 | 🐛 2 | 🌐 TypeScript | 📅 2025-06-07 - 使用 OpenAI API 给文本进行润色和语法纠错的 Bob 插件！完美代替 Grammarly！Licensed under CC BY-NC-SA 4.0
* [tweetGPT](https://github.com/yaroslav-n/tweetgpt) ⚠️ Archived - TweetGPT is a chrome extension that generates tweets and replies using chatGPT
* [ChatLLM-Web](https://github.com/ryan-yang125/chatllm-web) ⭐ 641 | 🐛 4 | 🌐 TypeScript | 📅 2026-08-12 - 🗣️ Chat with LLM like Vicuna totally in your browser with WebGPU, safely, privately, and with no server. Powered by web llm.
* [chatgpt-raycast](https://github.com/abielzulio/chatgpt-raycast) ⭐ 611 | 🐛 8 | 🌐 TypeScript | 📅 2024-05-02 - ChatGPT raycast extension
* [chatgpt-arxiv-extension](https://github.com/hunkimforks/chatgpt-arxiv-extension) ⭐ 585 | 🐛 15 | 🌐 TypeScript | 📅 2024-07-03 - A browser extension that enhance search engines with ChatGPT
* [AI-Employe](https://github.com/vignshwarar/ai-employe) ⭐ 581 | 🐛 2 | 🌐 TypeScript | 📅 2024-02-19 - Create browser automation as if you were teaching a human using GPT-4 Vision.
* [Raycast-Easydict](https://github.com/tisfeng/raycast-easydict) ⭐ 581 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-30 - A Raycast Extension for looking up words or translating text in an easy way. Support 48+ languages, support Linguee and Youdao dictionary, support OpenAI, DeepL, Google, Bing, Apple, Baidu, Tencent, Volcano, Youdao and Caiyun translation.
* [ipython-gpt](https://github.com/santiagobasulto/ipython-gpt) ⭐ 577 | 🐛 5 | 🌐 Python | 📅 2023-08-02 - ipython-gpt - a jupyter/ipython interface to chatgptvery promising extension to chat with chatgpt directly from your jupyter notebook or ipython shell.
* [Auto-GPT-MetaTrader-Plugin](https://github.com/isaiahbjork/auto-gpt-metatrader-plugin) ⭐ 569 | 🐛 10 | 🌐 Python | 📅 2023-11-12 - The AutoGPT MetaTrader Plugin is a software tool that enables traders to connect their MetaTrader 4 or 5 trading account to Auto-GPT.
* [neoai.nvim](https://github.com/bryley/neoai.nvim) ⭐ 565 | 🐛 25 | 🌐 Lua | 📅 2025-07-25 - Neovim plugin for intracting with GPT models from OpenAI
* [ChatGPT-Gnome-Desktop-Extension](https://github.com/horrorpills/chatgpt-gnome-desktop-extension) ⭐ 552 | 🐛 23 | 🌐 JavaScript | 📅 2025-10-19 - ChatGPT Gnome Desktop Extension | Talk with ChatGPT from your menubar!
* [chatgpt-plugin-ts](https://github.com/transitive-bullshit/chatgpt-plugin-ts) ⭐ 532 | 🐛 2 | 🌐 TypeScript | 📅 2023-05-11 - Everything you need to start building ChatGPT Plugins in JS/TS 🔥
* [gpt-assistant](https://github.com/builderio/gpt-assistant) ⭐ 520 | 🐛 7 | 🌐 TypeScript | 📅 2023-04-26 - An experiment to give an autonomous GPT agent access to a browser and have it accomplish tasks
* [nonebot\_plugin\_naturel\_gpt](https://github.com/kromiose/nonebot_plugin_naturel_gpt) ⭐ 515 | 🐛 8 | 🌐 Python | 📅 2025-06-24 - 一个基于NoneBot框架的Ai聊天插件，对接OpenAi文本生成接口，实现了机器人的人格 自定义/切换，聊天记忆等功能
* [browser-operator-core](https://github.com/browseroperator/browser-operator-core) ⭐ 514 | 🐛 31 | 🌐 TypeScript | 📅 2026-11-30 - Browser Operator - The AI browser with built in Multi-Agent platform! Open source alternative to ChatGPT Atlas, Perplexity Comet, Dia and Microsoft CoPilot Edge Browser
* [langchain-aiplugin](https://github.com/langchain-ai/langchain-aiplugin) ⚠️ Archived - "langchain as an aiplugin"🔥-super cool .\@hwchase17 @langchainai this is like giving #chatgpt superpowers as it can now easily use langchain components(agents,chains etc)as plugins. this repo will scale up in no time.example: retrievalqa chain as a plugin
* [neural](https://github.com/dense-analysis/neural) ⭐ 505 | 🐛 18 | 🌐 Vim Script | 📅 2025-07-22 - AI Vim/Neovim code generation plugin (OpenAI, ChatGPT, and more)
* [chatgpt-plugin](https://github.com/e2b-dev/chatgpt-plugin) ⚠️ Archived - Code interpreter on steroids for ChatGPT. Run any language, any terminal process, use filesystem freely. All with access to the internet.
* [ChatGPT\_Extension](https://github.com/kazuki-sf/chatgpt_extension) ⭐ 457 | 🐛 4 | 🌐 HTML | 📅 2023-06-02 - ChatGPT Extension is a really simple Chrome Extension (manifest v3) that you can access OpenAI's ChatGPT from anywhere on the web.
* [pg\_gpt](https://github.com/cloudquery/pg_gpt) ⭐ 454 | 🐛 1 | 🌐 Rust | 📅 2023-06-04 - Experimental extension that brings OpenAI API to your PostgreSQL to run queries in human language.
* [chatluna](https://github.com/chatlunalab/chatluna) ⭐ 449 | 🐛 9 | 🌐 TypeScript | 📅 2026-11-11 - 多平台模型接入，可扩展，多种输出格式，提供大语言模型聊天服务的插件 | A bot plugin for LLM chat with multi-model integration, extensibility, and various output formats
* [QodeAssist](https://github.com/palm1r/qodeassist) ⚠️ Archived - QodeAssist is an AI-powered coding assistant plugin for Qt Creator
* [raycast-openai-translator](https://github.com/openai-translator/raycast-openai-translator) ⭐ 434 | 🐛 11 | 🌐 TypeScript | 📅 2025-11-25 - 基于 ChatGPT API 的 Raycast 翻译插件 - Raycast extension for translation based on ChatGPT API.
* [openai-plugin-fastapi](https://github.com/azure-samples/openai-plugin-fastapi) ⚠️ Archived - Scott Guthrie の基調講演で紹介された OpenAI プラグインのサンプルコードChatGPT Plugin Quickstart using Python and FastAPI #MSBuild
* [BrowserGPT](https://github.com/mayt/browsergpt) ⭐ 420 | 🐛 4 | 🌐 JavaScript | 📅 2026-02-03 - Command your browser with GPT
* [OpenCharacters](https://github.com/josephrocca/opencharacters) ⭐ 402 | 🐛 28 | 🌐 HTML | 📅 2025-03-29 - Simple little web interface for creating characters and chatting with them. It's basically a single HTML file - no server. Share characters using a link (character data is stored within the URL itself). All chat data is stored in your browser using IndexedDB. Currently supports OpenAI APIs and \~any Hugging Face model.
* [wp-autoplugin](https://github.com/wp-autoplugin/wp-autoplugin) ⭐ 401 | 🐛 1 | 🌐 PHP | 📅 2026-10-11 - Quickly create functional plugins from simple descriptions, addressing specific needs without unnecessary bloat.
* [model.nvim](https://github.com/gsuuon/model.nvim) ⭐ 400 | 🐛 15 | 🌐 Lua | 📅 2025-07-23 - Neovim plugin for interacting with LLM's and building editor integrated prompts.
* [chatgpt-to-notion](https://github.com/l-a-r-t/chatgpt-to-notion) ⭐ 394 | 🐛 22 | 🌐 TypeScript | 📅 2026-09-06 - ChatGPT to Notion brings the cleverness of ChatGPT right into your Notion workspace!
* [Sophia](https://github.com/kyegomez/sophia) ⭐ 384 | 🐛 13 | 🌐 Python | 📅 2024-06-04 - Effortless plugin and play Optimizer to cut model training costs by 50%.  New optimizer that is 2x faster than Adam on LLMs.
* [chat-ai-plugin](https://github.com/personoids/chat-ai-plugin) ⭐ 374 | 🐛 7 | 🌐 JavaScript | 📅 2023-09-29 - "The Power of Autonomy in Every Chat." - Transform ChatGPT into a powerful autonomous agent that can independently accomplish complex tasks.
* [open-assistant-api](https://github.com/mlt-oss/open-assistant-api) ⭐ 368 | 🐛 15 | 🌐 Python | 📅 2025-06-24 - The Open Assistant API is a ready-to-use, open-source, self-hosted agent/gpts orchestration creation framework, supporting customized extensions for LLM, RAG, function call, and tools capabilities. It also supports seamless integration with the openai/langchain sdk.
* [joplin-plugin-jarvis](https://github.com/alondmnt/joplin-plugin-jarvis) ⭐ 363 | 🐛 8 | 🌐 TypeScript | 📅 2026-09-09 - Joplin (note-taking) assistant running a very intelligent system (OpenAI/GPT, Hugging Face, Gemini, Llama, Universal Sentence Encoder, etc.)
* [ais-ninja](https://github.com/jarvis2f/ais-ninja) ⭐ 319 | 🐛 14 | 🌐 TypeScript | 📅 2023-10-30 - A ChatGPT that supports plugins.             TG: <https://t.me/+bIZncGryj_85MjYx>
* [napari-chatgpt](https://github.com/royerlab/napari-chatgpt) ⭐ 306 | 🐛 3 | 🌐 Python | 📅 2026-02-14 - A napari plugin to process and analyse images with chatGPT!
* [Translate-It](https://github.com/isegaro/translate-it) ⭐ 306 | 🐛 58 | 🌐 JavaScript | 📅 2026-12-01 - Chrome/Firefox extension for translating(Read/Write/Listen) from Any Languages to Any Languages using API of  Google Gemini , OpenAi , OpenRouter and  WebAi.
* [chatgpt-plugin](https://github.com/cloudflare/chatgpt-plugin) ⭐ 296 | 🐛 12 | 🌐 JavaScript | 📅 2026-04-23 - Build ChatGPT plugins with Cloudflare's Developer Platform 🤖
* [VisualChatGPTStudio](https://github.com/jeffdapaz/visualchatgptstudio) ⭐ 287 | 🐛 3 | 🌐 C# | 📅 2026-09-25 - Add chatGPT functionalities directly on Visual Studio
* [LLM\_Web\_search](https://github.com/mamei16/llm_web_search) ⭐ 286 | 🐛 4 | 🌐 Python | 📅 2026-11-24 - An extension for  oobabooga/text-generation-webui that enables the LLM to search the web using DuckDuckGo
* [mulmoterminal](https://github.com/receptron/mulmoterminal) ⭐ 282 | 🐛 16 | 🌐 TypeScript | 📅 2026-12-01 - Run multiple Claude Code and Codex sessions in parallel — a browser terminal grid that shows which agent needs you. Local, tmux-backed, MIT.
* [duckduckgpt](https://github.com/kudoai/duckduckgpt) ⚠️ Archived - 🐤 DuckDuckGo add-on that brings the magic of ChatGPT to search results (powered by GPT-4!)
* [ChatGPTWizard](https://github.com/alidehbansiahkarbon/chatgptwizard) ⭐ 279 | 🐛 5 | 🌐 Pascal | 📅 2026-11-22 - A ChatGPT, WriteSonic, YouChat, and Ollama(offline) plug-in for Embarcadero RAD Studio IDE XE5 to 12.1. <https://getitnow.embarcadero.com/chatgptwizard>
* [Auto-GPT-Crypto-Plugin](https://github.com/isaiahbjork/auto-gpt-crypto-plugin) ⭐ 275 | 🐛 11 | 🌐 Python | 📅 2023-05-14 - The AutoGPT Crypto Plugin is a software tool that enables traders to connect their Crypto wallet or exchange to Auto-GPT.
* [chat-gpt-jupyter-extension](https://github.com/jflam/chat-gpt-jupyter-extension) ⭐ 272 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2023-01-08 - A browser extension that lets you chat with ChatGPT from any local Jupyter notebook.
* [vim-chatgpt](https://github.com/codercooke/vim-chatgpt) ⭐ 271 | 🐛 10 | 🌐 Python | 📅 2026-11-23 - Vim Plugin For ChatGPT
* [nonebot-plugin-bilichat](https://github.com/well2333/nonebot-plugin-bilichat) ⭐ 262 | 🐛 1 | 🌐 Python | 📅 2026-01-02 - 一个通过 OpenAI 来对b站视频进行总结的多功能 B站解析插件
* [codesherpa](https://github.com/iamgreggarcia/codesherpa) ⭐ 255 | 🐛 5 | 🌐 TypeScript | 📅 2023-08-12 - A code interpreter and ChatGPT plugin
* [chat-todo-plugin](https://github.com/lencx/chat-todo-plugin) ⭐ 252 | 🐛 1 | 🌐 Python | 📅 2023-03-24 - ✅ ChatGPT Plugin for managing a TODO list
* [ChatGPT-Plugins](https://github.com/serp-ai/chatgpt-plugins) ⭐ 241 | 🐛 1 | 🌐 Python | 📅 2023-08-25 - Repo for giving ChatGPT the ability to use web browsing, python code execution, and custom plugins
* [chatgpt-code-plugin](https://github.com/kesor/chatgpt-code-plugin) ⭐ 239 | 🐛 12 | 🌐 TypeScript | 📅 2026-09-10 - Code ChatGPT Plugin is a TypeScript Code Analyzer that enables ChatGPT to "talk" with YOUR code
* [GPT-Prompter](https://github.com/giosilvi/gpt-prompter) ⚠️ Archived - Browser extension to get a fast prompt (of the selected text) for OpenAI\`s GPT-3, GPT-4 & ChatGPT API . Available in the Chrome web store and Firefox browser add-ons
* [search-recommendations](https://github.com/niemingxing/search-recommendations) ⭐ 233 | 🐛 1 | 🌐 JavaScript | 📅 2026-06-08 - 搜索推荐词采集与内容生成助手是一款强大的Chrome插件，专为小红书、抖音、B站、知乎、百度、google用户设计。它能够自动收集并显示这些平台的搜索推荐词或联想词，保存下载为csv文件，帮助您更轻松地进行搜索、浏览和发现感兴趣的内容。同时可以利用chatgpt自动化批量生产与采集内容发布到wordpress站点。
* [jev-social](https://github.com/socai-io/jev-social) ⭐ 226 | 🐛 13 | 🌐 JavaScript | 📅 2026-11-08 - Open-source, local-first social media research agent for Instagram, TikTok, and LinkedIn. Jev routes read-only steps; socai CLI captures cited browser evidence.
* [obsidian-weaver](https://github.com/vasilecampeanu/obsidian-weaver) ⭐ 223 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-13 - Weaver is a useful Obsidian plugin that integrates ChatGPT/GPT-3 into your note-taking workflow. This plugin makes it easy to access AI-generated suggestions and insights within Obsidian, helping you improve your writing and brainstorming process.
* [ChatIDE](https://github.com/yagil/chatide) ⭐ 220 | 🐛 5 | 🌐 TypeScript | 📅 2024-08-14 - AI Coding Assistant in your IDE - ChatGPT (OpenAI) and Claude (Anthropic) in a VSCode extension.
* [openplugin](https://github.com/cakecrusher/openplugin) ⭐ 213 | 🐛 18 | 🌐 Python | 📅 2024-05-15 - Seamlessly integrate with OpenAI's ChatGPT plugins via API (or client), offering the same powerful functionality as the ChatGPT api + plugins!
* [openplugin](https://github.com/openpluginaci/openplugin) ⭐ 213 | 🐛 18 | 🌐 Python | 📅 2024-05-15 - Seamlessly integrate with OpenAI's ChatGPT plugins via API (or client), offering the same powerful functionality as the ChatGPT api + plugins!
* [chatgpt-plugins](https://github.com/copilot-us/chatgpt-plugins) ⭐ 213 | 🐛 2 | 🌐 C# | 📅 2024-10-23 - Official ChatGPT Plugins🧩
* [bravegpt](https://github.com/kudoai/bravegpt) ⚠️ Archived - 🦁 Brave Search add-on that brings the magic of ChatGPT to search results (powered by GPT-4!)
* [nextjs-chatgpt-plugin-starter](https://github.com/dabit3/nextjs-chatgpt-plugin-starter) ⭐ 205 | 🐛 0 | 🌐 TypeScript | 📅 2023-04-25 - ChatGPT plugin starter project using Next.js
* [ogpt.nvim](https://github.com/huynle/ogpt.nvim) ⭐ 198 | 🐛 3 | 🌐 Lua | 📅 2025-01-28 - Chat with Ollama/Huggingface/TextGen/OpenAI/Gemini/Anthropic GPT Neovim Plugin: Effortless Natural Language Generation with LLM API
* [ChatGPTToolkitExtension](https://github.com/doggy8088/chatgpttoolkitextension) ⭐ 194 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-01 - 提升 ChatGPT, Gemini, Claude, phind, Groq 網站的使用體驗，提供一些好用功能。像是自動從 URL 填入提示、在回應的地方出現自動提示按鈕。
* [chatgpt-plugin](https://github.com/solana-labs/chatgpt-plugin) ⚠️ Archived - 🧬@Solanalabs has developed an open-source reference implementation for a ChatGPT plugin.🧬The availability of #ChatGPT plugins will enable #Solana users to verify their wallet balances, transfer tokens, and acquire NFTs.🔽INFO
* [ChatGPT-Assistant](https://github.com/pdparchitect/chatgpt-assistant) ⭐ 185 | 🐛 3 | 🌐 JavaScript | 📅 2022-12-02 - say goodbye to manual extension development with chatgpt!   i made this extension automatically with chatgpt. #openai #openaichat
* [AutoGPT-Next-Web](https://github.com/dogtiti/autogpt-next-web) ⭐ 185 | 🐛 0 | 🌐 TypeScript | 📅 2023-12-11 - 🤖 Assemble, configure, and deploy autonomous AI Agents in your browser.一键免费部署你的私人AutoGPT 网页应用
* [eclipse-chatgpt-plugin](https://github.com/gradusnikov/eclipse-chatgpt-plugin) ⭐ 184 | 🐛 40 | 🌐 Java | 📅 2026-11-30 - An Eclipse plugin that integrates with ChatGPT
* [awesome-chatgpt-plugins](https://github.com/highwayoflife/awesome-chatgpt-plugins) ⚠️ Archived - A curated list of all of the ChatGPT plugins available within ChatGPT plus, includes detailed descriptions and usage docs, as well as unofficial sources of plugins
* [autogpt-package](https://github.com/kurtosis-tech/autogpt-package) ⭐ 164 | 🐛 6 | 🌐 Starlark | 📅 2023-11-30 - It's like Auto-GPT met Brew. The easiest and fastest way to get started with AutoGPT with any backend of your choice & whatever plugins you may need
* [chatlab](https://github.com/rgbkrk/chatlab) ⭐ 164 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2024-09-25 - Bringing ChatGPT Plugins to your notebooks
* [Free-personal-AI-Assistant-with-plugin](https://github.com/intelligenzaartificiale/free-personal-ai-assistant-with-plugin) ⭐ 163 | 🐛 3 | 🌐 Python | 📅 2023-10-17 - 🤗 Would you like to use GPT4 with Plugins but don't want to pay $20/month? This is the solution!  With this repository you can have free clone of ChatGPT with plugin
* [mind-wave](https://github.com/manateelazycat/mind-wave) ⚠️ Archived - Emacs AI plugin based on ChatGPT API
* [GPT-Plugins](https://github.com/targed/gpt-plugins) ⭐ 154 | 🐛 159 | 🌐 JSON | 📅 2026-11-30 - GPT-Plugins is a GitHub repository that serves as a comprehensive list of plugins, add-ons, and extensions for ChatGPT, as well as other language models that are compatible with the GPT architecture.
* [Awesome-Plugins](https://github.com/targed/awesome-plugins) ⭐ 154 | 🐛 159 | 🌐 JSON | 📅 2026-11-30 - Awesome-Plugins is a GitHub repository that serves as a comprehensive list of plugins, add-ons, and extensions for ChatGPT, as well as other language models that are compatible with the GPT architecture.
* [chatgpt-extension](https://github.com/iolivernguyen/chatgpt-extension) ⭐ 151 | 🐛 0 | 🌐 Svelte | 📅 2022-12-20 - Minimal require.js implements CommonJS
* [automatic-chatgpt-dan](https://github.com/madkarmaa/automatic-chatgpt-dan) ⚠️ Archived - Browser userscript to automatically send DAN messages to ChatGPT
* [vscode-i-dont-care-about-commit-message](https://github.com/mefengl/vscode-i-dont-care-about-commit-message) ⭐ 133 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-06 - Yet another AI git commit plugin, but without the need for manual confirmation.
* [chatgpt-export](https://github.com/yaph/chatgpt-export) ⭐ 132 | 🐛 1 | 🌐 JavaScript | 📅 2025-09-01 - A browser bookmarklet for exporting conversations with ChatGPT as markdown files.
* [LeanDojoChatGPT](https://github.com/lean-dojo/leandojochatgpt) ⭐ 127 | 🐛 1 | 🌐 Python | 📅 2024-04-04 - ChatGPT plugin for theorem proving in Lean
* [openai.mini](https://github.com/llmapp/openai.mini) ⭐ 122 | 🐛 11 | 🌐 TypeScript | 📅 2024-06-18 - Implement OpenAI APIs and plugin-enabled ChatGPT with open source LLM and other models.
* [logseq-chatgpt-plugin](https://github.com/debanjandhar12/logseq-chatgpt-plugin) ⭐ 119 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-06 - A tightly integrated ChatGPT plugin for Logseq.
* [google-chatgpt-plugin](https://github.com/sogody/google-chatgpt-plugin) ⭐ 118 | 🐛 5 | 🌐 Python | 📅 2023-05-01 - @ykdojo awesome @ykdojo! there is already a google chatgpt plugin too  🤯
* [chatgpt-wechat-landing-page](https://github.com/1cloudy/chatgpt-wechat-landing-page) ⭐ 110 | 🐛 1 | 🌐 JavaScript | 📅 2026-06-02 - 一个 Chrome 浏览器插件，通过 ChatGPT 来自动响应微信私信或群聊中 @你 的消息的智能聊天机器人
* [tabSidian](https://github.com/cgranier/tabsidian) ⭐ 107 | 🐛 14 | 🌐 JavaScript | 📅 2026-09-28 - tabSidian gathers your open browser tabs and turns them into a markdown list.
* [ChatGPT-Plugins-Searchable](https://github.com/banbri/chatgpt-plugins-searchable) ⭐ 106 | 🐛 1 | 🌐 JavaScript | 📅 2023-07-13 - Make your ChatGPT Plugin store searchable.让你的 ChatGPT 插件商店支持搜索。<https://greasyfork.org/scripts/466901-chatgpt-plugins-searchable>
* [awesome-chatgpt-plugins](https://github.com/imaurer/awesome-chatgpt-plugins) ⭐ 94 | 🐛 3 | 📅 2023-03-27 - List of interesting resources for building and using ChatGPT plugins.
* [Image-To-Text-OCR-extension-for-ChatGPT](https://github.com/tshetrim/image-to-text-ocr-extension-for-chatgpt) ⭐ 90 | 🐛 1 | 🌐 JavaScript | 📅 2024-09-21 - Image To Text (OCR) Chrome extension for ChatGPT
* [codeexplain.nvim](https://github.com/mthbernardes/codeexplain.nvim) ⭐ 89 | 🐛 1 | 🌐 Python | 📅 2023-06-20 - A nvim plugin Powered by GPT4ALL for Real-time Code Explanation and Vulnerability Detection (no internet necessary)
* [QGPTAgent](https://github.com/momaabna/qgptagent) ⭐ 86 | 🐛 6 | 🌐 Python | 📅 2023-05-19 - The QGPT Agent is a powerful plugin for QGIS that utilizes the advanced natural language processing capabilities of the OpenAI GPT model to automate various processes in QGIS. With this plugin, users can interact with the QGIS software using natural language commands, significantly reducing the time and effort required to complete various tasks.
* [meeper](https://github.com/pas1ko/meeper) ⭐ 83 | 🐛 6 | 🌐 TypeScript | 📅 2025-04-27 - Meeper 📝 - is your secretary for any in-browser conference.
* [dangermode](https://github.com/rgbkrk/dangermode) ⭐ 79 | 🐛 3 | 🌐 Python | 📅 2026-03-15 - Dangermode is a ChatGPT Plugin written with Python and FastAPI that allows ChatGPT to execute code snippets in an IPython session.
* [archcore](https://github.com/archcore-ai/archcore) ⭐ 79 | 🐛 2 | 🌐 TypeScript | 📅 2026-11-30 - Spec-driven development and context engineering for Claude Code, Cursor, Codex, and GitHub Copilot — backed by project context in Git.
* [thursday](https://github.com/cgoinglove/thursday) ⭐ 59 | 🐛 10 | 🌐 TypeScript | 📅 2026-11-24 - The next open source file uploader for web browsers :dog:
* [awesome-chatgpt-plugins](https://github.com/jikkujose/awesome-chatgpt-plugins) ⭐ 57 | 🐛 0 | 📅 2023-09-15 - Most comprehensive list of ChatGPT Plugins in a single page!
* [auto-chatgpt](https://github.com/ryuseisan/auto-chatgpt) ⭐ 56 | 🐛 6 | 🌐 Python | 📅 2023-08-30 - Automate interaction with the browser version of ChatGPT.
* [GameDealGenie-ChatGPT-Plugin](https://github.com/cyrisxd/gamedealgenie-chatgpt-plugin) ⭐ 55 | 🐛 0 | 🌐 JavaScript | 📅 2023-05-22 - ChatGPT plugin to get the current deals on PC games from multiple stores. Powered by Cheapshark
* [lumen](https://github.com/omxyz/lumen) ⭐ 55 | 🐛 15 | 🌐 TypeScript | 📅 2026-03-30 - A vision-first browser agent with self-healing deterministic replay.
* [sk-nl2ef-plugin](https://github.com/anthonypuppo/sk-nl2ef-plugin) ⭐ 53 | 🐛 0 | 🌐 C# | 📅 2023-09-13 - A ChatGPT plugin built with Semantic Kernel that queries a database via natural language. Winner of Microsoft's first Semantic Kernel hackathon in the "Most Useful for the Enterprise" category.
* [PowerToys4OpenAI](https://github.com/robert-hoffmann/powertoys4openai) ⚠️ Archived - GPT chat extension for Chrome, Edge, and Opera. Direct integration with search results. Full chat interface with history management. No server needed & cost effective.
* [ethgpt](https://github.com/xinbenlv/ethgpt) ⚠️ Archived - smart contract functionalities
* [paperchat](https://github.com/forward-operators/paperchat) ⚠️ Archived - PaperChat - cli, API and ChatGPT plugin to query arXiv's dataset
* [gpt-terminal-plugin](https://github.com/etherlegend/gpt-terminal-plugin) ⭐ 33 | 🐛 0 | 🌐 TypeScript | 📅 2023-05-02 - Universal command line plugin for ChatGPT
* [butler.vim](https://github.com/lambdalisue/butler.vim) ⭐ 31 | 🐛 0 | 🌐 TypeScript | 📅 2025-06-25 - 🫖 Your butler. A ChatGPT like Vim/Neovim plugin that communicate with the OpenAI APIs
* [GPT-Toolbox](https://github.com/cedricguillemet/gpt-toolbox) ⭐ 29 | 🐛 0 | 🌐 TypeScript | 📅 2023-01-16 - GPT extension for VSCode
* [openai-chatgpt-everywhere-extension](https://github.com/1997roylee/openai-chatgpt-everywhere-extension) ⭐ 29 | 🐛 1 | 🌐 TypeScript | 📅 2023-03-01 - Sample CSV file
* [listennotes-chatgpt-plugin](https://github.com/listennotes/listennotes-chatgpt-plugin) ⚠️ Archived - Listen Notes ChatGPT Plugin for AI-powered podcast search. Powered by PodcastAPI.com and Cloudflare Pages.
* [explyt](https://github.com/explyt/explyt) ⭐ 25 | 🐛 13 | 📅 2026-11-11 - AI agent for JetBrains IDEs: debugger, refactorings, and symbol navigation via IDE — fewer tokens, more precision
* [chatgpt-microphone](https://github.com/davidmvenegas/chatgpt-microphone) ⭐ 23 | 🐛 0 | 🌐 JavaScript | 📅 2024-09-12 - Add voice-to-text and shortcut snippets to ChatGPT
* [chatgpt-plugin-clerk-auth](https://github.com/eidam/chatgpt-plugin-clerk-auth) ⭐ 22 | 🐛 0 | 🌐 TypeScript | 📅 2023-07-01 - ChatGPT plugin example using Cloudflare Workers and Clerk OAuth2 backend.
* [chatgpt-simple-todo-plugin](https://github.com/yoshinorisano/chatgpt-simple-todo-plugin) ⭐ 21 | 🐛 1 | 🌐 Python | 📅 2023-05-14 - With this minimal code and instructions, you can get started on developing a ChatGPT Plugin. It's perfect as an example for your first plugin development.
* [web5-chatgpt-plugin](https://github.com/tbd54566975/web5-chatgpt-plugin) ⚠️ Archived - A chatGPT plugin that adds web5 code assistance and knowledge to ChatGPT
* [whisper\_ros](https://github.com/ouxt-polaris/whisper_ros) ⭐ 19 | 🐛 0 | 🌐 C++ | 📅 2023-03-22 - whisper\_ros\://t.co/rqb3qulyyospeak\_ros\_voicevox\_plugin、ros2があれば音声対話システムが作れますね（vad未実装なので音声認識精度はガバガバですが
* [CoDeveloperGPTengine](https://github.com/stoerr/codevelopergptengine) ⭐ 19 | 🐛 6 | 🌐 Java | 📅 2025-10-01 - writing files, executing (build) actions
* [regexplore](https://github.com/0xhasanm/regexplore) ⭐ 18 | 🐛 0 | 🌐 Python | 📅 2023-03-31 - Regexplore is a Volatility plugin designed to mimic the functionality of the Registry Explorer plugins in EZsuite
* [LLMBot](https://github.com/llmkira/llmbot) ⭐ 17 | 🐛 4 | 🌐 Python | 📅 2023-10-17 - 插件概念原型机 /// Agents System/自决策 |类 ChatGpt 插件系统| Gpt-3.5/Gpt-4 |Assistant | 📱 Cross-Platform | 🦾 Async | 🔌 Plugin System
* [github-chatGPT-plugin](https://github.com/jesserweigel/github-chatgpt-plugin) ⭐ 13 | 🐛 1 | 🌐 Python | 📅 2023-07-27 - A ChatGPT plugin to give access to GitHub.
* [chatgpt-github-plugin](https://github.com/carlos-lugo/chatgpt-github-plugin) ⭐ 11 | 🐛 0 | 🌐 JavaScript | 📅 2024-11-05 - This repository contains a plugin for ChatGPT that interacts with the GitHub API. It can fetch information about GitHub repositories, including the list of repositories, branch and files in a repository, and the content of a specific file.
* [nothumansearch](https://github.com/unitedideas/nothumansearch) ⭐ 11 | 🐛 2 | 🌐 Go | 📅 2026-11-25 - Search engine for AI agents — ranks sites by agentic readiness (llms.txt, OpenAPI, MCP, ai-plugin). MCP server, REST API, full-text search. 8,000+ indexed sites.
* [askgpt.vim](https://github.com/macrat/askgpt.vim) ⭐ 4 | 🐛 0 | 🌐 Vim Script | 📅 2023-04-22 - A plugin for Vim that incorporates ChatGPT to allow you to ask questions about your code.
* [sftly-replace](https://github.com/kmizu/sftly-replace) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2023-05-23 - A Chrome extention to replace the selected text softly
* [CodeGPT.nvim](https://github.com/dpayne/codegpt.nvim) - CodeGPT is a plugin for neovim that provides commands to interact with ChatGPT.
* [chatgpt-desktop](https://github.com/inplex-sys/chatgpt-desktop) - ChatGPT in windows including AIPRM in it ( for people who can't install it on firefox )
* [github-chatgpt-plugin](https://github.com/aavetis/github-chatgpt-plugin) - ChatGPT plugin to interact with anything in GitHub. Install “Chat With Code” from the ChatGPT plugin store.
* [ReadSomething](https://github.com/readsomething/readsomething) - 📖 一个开源的 Chrome 插件，可以将网页转成阅读模式，并且内置了 AI 总结、翻译、Markdown 转换等功能。
* [ai-web-extensions](https://github.com/adamlui/ai-web-extensions) - 🤖 AI browser extensions & userscripts to augment your web experience

## CLIs

* [rea](https://github.com/morluto/rea) ⭐ 485,316 | 🐛 1,119 | 🌐 TypeScript | 📅 2026-12-01 - Reverse engineer anything with agents, from app behavior down to native binaries.
* [the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) ⭐ 162,869 | 🐛 256 | 📅 2024-06-25 - Master the command line, in one page
* [ollama-webui](https://github.com/ollama-webui/ollama-webui) ⭐ 159,934 | 🐛 219 | 🌐 Svelte | 📅 2026-12-01 - ChatGPT-Style Responsive Chat Web UI Client (GUI) for Ollama 🦙
* [cc-switch](https://github.com/farion1231/cc-switch) ⭐ 158,391 | 🐛 754 | 🌐 Rust | 📅 2026-12-01 - A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode, OpenClaw, Gemini CLI & Hermes Agent. Only official website: ccswitch.io
* [graphify](https://github.com/safishamsi/graphify) ⭐ 155,607 | 🐛 1,780 | 🌐 Python | 📅 2026-11-30 - AI coding assistant skill (Claude Code, Codex, OpenCode, Cursor, Gemini CLI, and more). Turn any folder of code, SQL schemas, R scripts, shell scripts, docs, papers, images, or videos into a queryable knowledge graph. App code + database schema + infrastructure in one graph.
* [orca](https://github.com/stablyai/orca) ⭐ 148,253 | 🐛 10,136 | 🌐 TypeScript | 📅 2026-12-01 - Orca is the next-gen IDE for working with a fleet of parallel agents. Run any coding agent with your own subscription.
* [MoneyPrinterTurbo](https://github.com/harry0703/moneyprinterturbo) ⭐ 146,979 | 🐛 92 | 🌐 Python | 📅 2026-12-01 - 利用AI大模型，一键生成高清短视频 Generate short videos with one click using AI LLM.
* [paperclip](https://github.com/paperclipai/paperclip) ⭐ 118,561 | 🐛 6,793 | 🌐 TypeScript | 📅 2026-12-01 - The open-source app everyone uses to manage agents at work
* [open-design](https://github.com/nexu-io/open-design) ⭐ 110,486 | 🐛 1,484 | 🌐 TypeScript | 📅 2026-12-01 - Kimi CLI.
* [Understand-Anything](https://github.com/lum1104/understand-anything) ⭐ 95,050 | 🐛 385 | 🌐 TypeScript | 📅 2026-11-25 - Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.
* [OpenHands](https://github.com/all-hands-ai/openhands) ⭐ 94,667 | 🐛 1,252 | 🌐 TypeScript | 📅 2026-12-01 - 🙌 OpenHands: Code Less, Make More
* [OmniRoute](https://github.com/cheaper-inference/omniroute) ⭐ 91,530 | 🐛 1,073 | 🌐 TypeScript | 📅 2026-12-01 - Never stop coding. Free MIT AI gateway: one endpoint, 375 providers (150+ free), 1,400+ models Kimi, Claude, GPT, Gemini, GLM, DeepSeek, MiniMax. Works with Claude Code, Codex, Cursor, OpenCode, Cline & Copilot. Quota-aware auto-fallback, RTK+Caveman compression saves 15-95% tokens, MCP/A2A, Desktop/PWA. Built by 900+ contributors
* [ChatGPT-Next-Web](https://github.com/yidadaa/chatgpt-next-web) ⭐ 88,997 | 🐛 875 | 🌐 TypeScript | 📅 2026-10-20 - 一键拥有你自己的 ChatGPT 网页服务。 One-Click to deploy your own ChatGPT web UI.
* [lobe-chat](https://github.com/lobehub/lobe-chat) ⭐ 86,317 | 🐛 1,357 | 🌐 TypeScript | 📅 2026-12-01 - 🤖 Lobe Chat - an open-source, extensible (Function Calling), high-performance chatbot framework. It supports one-click free deployment of your private ChatGPT/LLM web application.
* [career-ops](https://github.com/career-ops-hq/career-ops) ⭐ 85,835 | 🐛 473 | 🌐 JavaScript | 📅 2026-12-01 - Open-source AI job search: scan job portals, evaluate listings into a structured A-H report with a global 1-5 score, tailor your CV, track applications — runs locally in your AI coding CLI (Claude Code, Codex, OpenCode, Antigravity…)
* [open-interpreter](https://github.com/killianlucas/open-interpreter) ⭐ 69,013 | 🐛 33 | 🌐 Rust | 📅 2026-11-28 - OpenAI's Code Interpreter in your terminal, running locally
* [CLIProxyAPI](https://github.com/router-for-me/cliproxyapi) ⭐ 59,806 | 🐛 130 | 🌐 Go | 📅 2026-12-01 - Wrap Gemini CLI, ChatGPT Codex, Claude Code, Qwen Code as an OpenAI/Gemini/Claude/Codex compatible API service, allowing you to enjoy the free Gemini 2.5 Pro, GPT 5, Claude, Qwen model through API
* [gpt-engineer](https://github.com/gpt-engineer-org/gpt-engineer) ⚠️ Archived - Platform to experiment with the AI Software Engineer. Terminal based. NOTE: Very different from <https://gptengineer.app>
* [cherry-studio](https://github.com/cherryhq/cherry-studio) ⭐ 54,028 | 🐛 3,214 | 🌐 TypeScript | 📅 2026-12-01 - 🍒 Cherry Studio is a desktop client that supports for multiple LLM providers
* [herdr](https://github.com/ogulcancelik/herdr) ⭐ 53,746 | 🐛 533 | 🌐 Rust | 📅 2026-11-19 - agent multiplexer that lives in your terminal.
* [herdr](https://github.com/herdrdev/herdr) ⭐ 53,746 | 🐛 533 | 🌐 Rust | 📅 2026-11-19 - the runtime your coding agents live on
* [aider](https://github.com/paul-gauthier/aider) ⭐ 50,330 | 🐛 2,008 | 🌐 Python | 📅 2026-05-22 - aider is GPT powered coding in your terminal
* [aider](https://github.com/aider-ai/aider) ⭐ 50,330 | 🐛 2,008 | 🌐 Python | 📅 2026-05-22 - aider is AI pair programming in your terminal
* [chatbox](https://github.com/chatboxai/chatbox) ⭐ 42,584 | 🐛 1,398 | 🌐 TypeScript | 📅 2026-11-18 - User-friendly Desktop Client App for AI Models/LLMs (GPT, Claude, Gemini, Ollama...)
* [PDFMathTranslate](https://github.com/byaidu/pdfmathtranslate) ⭐ 38,812 | 🐛 171 | 🌐 Python | 📅 2026-12-01 - PDF scientific paper translation with preserved formats - 基于 AI 完整保留排版的 PDF 文档全文双语翻译，支持 Google/DeepL/Ollama/OpenAI 等服务，提供 CLI/GUI/Docker
* [PDFMathTranslate](https://github.com/pdfmathtranslate/pdfmathtranslate) ⭐ 38,812 | 🐛 171 | 🌐 Python | 📅 2026-12-01 - \[EMNLP 2025 Demo] PDF scientific paper translation with preserved formats - 基于 AI 完整保留排版的 PDF 文档全文双语翻译，支持 Google/DeepL/Ollama/OpenAI 等服务，提供 CLI/GUI/MCP/Docker/Zotero
* [openclaude](https://github.com/gitlawb/openclaude) ⭐ 34,608 | 🐛 36 | 🌐 TypeScript | 📅 2026-12-01 - Open Claude Is Open-source coding-agent CLI for OpenAI, Gemini, DeepSeek, Ollama, Codex, GitHub Models, and 200+ models via OpenAI-compatible APIs.
* [AionUi](https://github.com/iofficeai/aionui) ⭐ 34,599 | 🐛 909 | 🌐 TypeScript | 📅 2026-11-05 - Free, local, open-source 24/7 Cowork app for OpenClaw, Hermes Agent, Claude Code, Codex, OpenCode, Gemini CLI and 20+ more CLI | Customize your assistants | Star if you like it!
* [oh-my-codex](https://github.com/yeachan-heo/oh-my-codex) ⭐ 33,882 | 🐛 5 | 🌐 TypeScript | 📅 2026-12-01 - OmX - Oh My Codex: Power tools for OpenAI Codex CLI
* [cmux](https://github.com/manaflow-ai/cmux) ⭐ 29,037 | 🐛 12,670 | 🌐 Swift | 📅 2026-12-01 - Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents
* [Chat2DB](https://github.com/chat2db/chat2db) ⭐ 28,379 | 🐛 171 | 🌐 Java | 📅 2026-11-11 - 🔥 🔥 🔥 An intelligent and versatile general-purpose SQL client and reporting tool for databases which integrates ChatGPT capabilities.(智能的通用数据库SQL客户端和报表工具)
* [Chat2DB](https://github.com/codephiliax/chat2db) ⭐ 28,379 | 🐛 171 | 🌐 Java | 📅 2026-11-11 - 🔥🔥🔥AI-driven database tool and SQL client, The hottest GUI client, supporting MySQL, Oracle, PostgreSQL, DB2, SQL Server, DB2, SQLite, H2, ClickHouse, and more.
* [Chat2DB](https://github.com/ottermind/chat2db) ⭐ 28,379 | 🐛 171 | 🌐 Java | 📅 2026-11-11 - 🔥🔥🔥 AI-driven database tool and SQL client, The hottest GUI client, supporting MySQL, Oracle, PostgreSQL, DB2, SQL Server, DB2, SQLite, H2, ClickHouse, and more.
* [kilocode](https://github.com/kilo-org/kilocode) ⭐ 28,173 | 🐛 1,027 | 🌐 TypeScript | 📅 2026-12-01 - Open Source AI coding assistant for planning, building, and fixing code. We're a superset of Roo, Cline, and our own features. Follow us: kilocode.ai/social
* [ChatGPT](https://github.com/acheong08/chatgpt) ⚠️ Archived - Reverse engineered ChatGPT API
* [paseo](https://github.com/getpaseo/paseo) ⭐ 26,520 | 🐛 1,969 | 🌐 TypeScript | 📅 2026-12-01 - Orchestrate coding agents remotely from your phone, desktop and CLI
* [jcode](https://github.com/1jehuang/jcode) ⭐ 22,188 | 🐛 1,065 | 🌐 Rust | 📅 2026-12-01 - Coding Agent Harness
* [notebooklm-py](https://github.com/teng-lin/notebooklm-py) ⭐ 20,447 | 🐛 27 | 🌐 Python | 📅 2026-11-29 - Unofficial Python API and agentic skill for Google NotebookLM. Full programmatic access to NotebookLM's features—including capabilities the web UI doesn't expose—via Python, CLI, and AI agents like Claude Code, Codex, and OpenClaw.
* [opencodex](https://github.com/lidge-jun/opencodex) ⭐ 18,833 | 🐛 114 | 🌐 TypeScript | 📅 2026-12-01 - Universal provider proxy for OpenAI Codex & Claude Code — use any LLM (Claude, Gemini, Grok, DeepSeek, Ollama…) with Codex CLI, App, SDK, and Claude Code
* [WrenAI](https://github.com/canner/wrenai) ⭐ 18,445 | 🐛 244 | 🌐 Python | 📅 2026-12-01 - 🚀 Open-source SQL AI Agent for Text-to-SQL. Supporting PostgreSQL, DuckDB, MySQL, MS SQL, ClickHouse, Trino, JSON, CSV, Parquet data sources, and more! 🚀
* [chatgpt-api](https://github.com/transitive-bullshit/chatgpt-api) ⚠️ Archived - Node.js client for the official ChatGPT API. 🔥
* [superset](https://github.com/superset-sh/superset) ⭐ 17,021 | 🐛 1,309 | 🌐 TypeScript | 📅 2026-12-01 - Code Editor for the AI Agents Era - Run an army of Claude Code, Codex, etc. on your machine
* [cc-connect](https://github.com/chenhg5/cc-connect) ⭐ 16,534 | 🐛 351 | 🌐 Go | 📅 2026-12-01 - Bridge local AI coding agents (Claude Code, Cursor, Gemini CLI, Codex) to messaging platforms (Feishu/Lark, DingTalk, Slack, Telegram, Discord, LINE, WeChat Work). Chat with your AI dev assistant from anywhere — no public IP required for most platforms.
* [unity-mcp](https://github.com/coplaydev/unity-mcp) ⭐ 16,325 | 🐛 135 | 🌐 C# | 📅 2026-11-17 - A Unity MCP server that allows MCP clients like Claude Desktop or Cursor to perform Unity Editor actions.
* [plannotator](https://github.com/backnotprop/plannotator) ⭐ 15,958 | 🐛 189 | 🌐 TypeScript | 📅 2026-12-01 - Annotate and review coding agent plans and code diffs visually, share with your team, send feedback to agents with one click.
* [plandex](https://github.com/plandex-ai/plandex) ⭐ 15,932 | 🐛 71 | 🌐 Go | 📅 2025-10-03 - AI driven development in your terminal. Designed for large, real-world tasks.
* [codex-security](https://github.com/openai/codex-security) ⭐ 14,505 | 🐛 242 | 🌐 TypeScript | 📅 2026-12-01 - OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: <https://www.npmjs.com/package/@openai/codex-security>
* [worktrunk](https://github.com/max-sixty/worktrunk) ⭐ 12,867 | 🐛 47 | 🌐 Rust | 📅 2026-12-01 - Worktrunk is a CLI for Git worktree management, designed for parallel AI agent workflows
* [code-context](https://github.com/zilliztech/code-context) ⭐ 12,748 | 🐛 147 | 🌐 TypeScript | 📅 2026-11-24 - MCP for code search, build for Claude Code, Gemini CLI or any code agents.
* [claude-context](https://github.com/zilliztech/claude-context) ⭐ 12,748 | 🐛 147 | 🌐 TypeScript | 📅 2026-11-24 - MCP for code search, build for Claude Code, Gemini CLI or any code agents.
* [shell\_gpt](https://github.com/ther1d/shell_gpt) ⭐ 12,331 | 🐛 124 | 🌐 Python | 📅 2026-07-02 - A command-line productivity tool powered by ChatGPT, will help you accomplish your tasks faster and more efficiently.
* [rust-anything](https://github.com/erkamyaman/rust-anything) ⭐ 12,281 | 🐛 33 | 🌐 Rust | 📅 2026-12-01 - Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
* [codeburn](https://github.com/getagentseal/codeburn) ⭐ 11,960 | 🐛 48 | 🌐 TypeScript | 📅 2026-12-01 - See where your AI coding tokens go. Interactive TUI dashboard for Claude Code, Codex, and Cursor cost observability.
* [pal-mcp-server](https://github.com/beehiveinnovations/pal-mcp-server) ⭐ 11,868 | 🐛 155 | 🌐 Python | 📅 2026-11-23 - All Of The Above] working as one.
* [Graft](https://github.com/trailhq/graft) ⭐ 11,565 | 🐛 283 | 🌐 TypeScript | 📅 2026-11-30 - Turbocharge Claude Code, Cursor, Codex, Gemini & every coding agent: faster, cheaper, with contextual understanding specific to your codebase.
* [chathub](https://github.com/chathub-dev/chathub) ⭐ 10,663 | 🐛 16 | 🌐 TypeScript | 📅 2026-10-20 - All-in-one chatbot client
* [aichat](https://github.com/sigoden/aichat) ⭐ 10,621 | 🐛 112 | 🌐 Rust | 📅 2026-02-23 - Using ChatGPT/GPT-3.5/GPT-4 in the terminal.
* [claurst](https://github.com/kuberwastaken/claurst) ⭐ 10,356 | 🐛 28 | 🌐 Rust | 📅 2026-11-22 - Agentic Coding for Builders who Ship
* [aicommits](https://github.com/nutlope/aicommits) ⭐ 9,131 | 🐛 10 | 🌐 TypeScript | 📅 2026-10-27 - A CLI that writes your git commit messages for you with AI
* [AIClient-2-API](https://github.com/justlovemaki/aiclient-2-api) ⭐ 9,023 | 🐛 6 | 🌐 JavaScript | 📅 2026-12-01 - AIClient2API：模拟Gemini CLI和Kiro 客户端请求，兼容OpenAI API。可每日千次Gemini模型请求， 免费使用Kiro内置Claude模型。通过API轻松接入任何客户端，让AI开发更高效！
* [openrig](https://github.com/mvschwarz/openrig) ⭐ 9,020 | 🐛 262 | 🌐 TypeScript | 📅 2026-12-01 - Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work.
* [Chat2DB](https://github.com/alibaba/chat2db) ⚠️ Archived - 🔥 🔥 🔥 An intelligent and versatile general-purpose SQL client and reporting tool for databases which integrates ChatGPT capabilities.(智能的通用数据库SQL客户端和报表工具)
* [forge](https://github.com/antinomyhq/forge) ⭐ 7,640 | 🐛 36 | 🌐 Rust | 📅 2026-12-01 - AI enabled pair programmer for Claude, GPT, O Series, Grok, Deepseek, Gemini and 300+ models
* [forgecode](https://github.com/antinomyhq/forgecode) ⭐ 7,640 | 🐛 36 | 🌐 Rust | 📅 2026-12-01 - AI enabled pair programmer for Claude, GPT, O Series, Grok, Deepseek, Gemini and 300+ models
* [forgecode](https://github.com/tailcallhq/forgecode) ⭐ 7,640 | 🐛 36 | 🌐 Rust | 📅 2026-12-01 - AI enabled pair programmer for Claude, GPT, O Series, Grok, Deepseek, Gemini and 300+ models
* [opencommit](https://github.com/di-sukharev/opencommit) ⭐ 7,554 | 🐛 128 | 🌐 JavaScript | 📅 2026-12-01 - GPT CLI to auto-generate impressive commits in 1 second 🤯🔫
* [coucou](https://github.com/louis-cfm/coucou) ⭐ 7,529 | 🐛 486 | 🌐 Swift | 📅 2026-12-01 - A tiny friend that lives in your notch (macOS) or at the top of your screen (Windows, Linux) and keeps an eye on your coding agents: Claude Code, Codex, Cursor, Gemini CLI, Antigravity and more.
* [apfel](https://github.com/arthur-ficial/apfel) ⭐ 6,630 | 🐛 2 | 🌐 Swift | 📅 2026-11-24 - The free AI already on your Mac. CLI tool, OpenAI-compatible server, and interactive chat — all on-device via Apple Intelligence. No API keys, no cloud, no downloads.
* [ChatGPT-Midjourney](https://github.com/licoy/chatgpt-midjourney) ⭐ 6,463 | 🐛 12 | 🌐 TypeScript | 📅 2026-04-02 - 🎨 一键拥有你自己的 ChatGPT+Midjourney 网页服务 \ Own your own ChatGPT+Midjourney web service with one click
* [ChatGPTs](https://github.com/licoy/chatgpts) ⭐ 6,463 | 🐛 12 | 🌐 TypeScript | 📅 2026-04-02 - 🍭 一键拥有你自己的ChatGPT+众多AI网页服务 | One click access to your own ChatGPT+numerous AI web services
* [ChatAny](https://github.com/licoy/chatany) ⭐ 6,463 | 🐛 12 | 🌐 TypeScript | 📅 2026-04-02 - 🌻 一键拥有你自己的 ChatGPT+众多AI 网页服务 | One click access to your own ChatGPT+Many AI web services
* [ChatAny](https://github.com/chatanyteam/chatany) ⭐ 6,463 | 🐛 12 | 🌐 TypeScript | 📅 2026-04-02 - 🌻 一键拥有你自己的 ChatGPT+众多AI 网页服务 | One click access to your own ChatGPT+Many AI web services
* [ouroboros](https://github.com/q00/ouroboros) ⭐ 6,395 | 🐛 123 | 🌐 Python | 📅 2026-12-01 - Agent OS: the agent gets smarter on its own. We just hold the line: Interview-gated, staged evaluation, budgeted evolution loop. MCP server, 14 runtimes: Claude Code, Codex CLI, Gemini CLI, OpenCode, Copilot, Kiro and more.
* [emdash](https://github.com/generalaction/emdash) ⭐ 6,326 | 🐛 95 | 🌐 TypeScript | 📅 2026-12-01 - Emdash is an orchestration layer for running multiple coding agents in parallel in isolated Git worktrees
* [BibiGPT-v1](https://github.com/jimmylv/bibigpt-v1) ⭐ 6,296 | 🐛 42 | 🌐 TypeScript | 📅 2026-11-04 - BibiGPT v1 · one-Click AI Summary for Audio/Video & Chat with Learning Content: Bilibili | YouTube | Tweet丨TikTok丨Dropbox丨Google Drive丨Local files | Websites丨Podcasts | Meetings | Lectures, etc. 音视频内容 AI 一键总结 & 对话：哔哩哔哩丨YouTube丨推特丨小红书丨抖音丨快手丨百度网盘丨阿里云盘丨网页丨播客丨会议丨本地文件等 (原 BiliGPT 省流神器 & AI课代表)
* [tokscale](https://github.com/junhoyeo/tokscale) ⭐ 5,929 | 🐛 110 | 🌐 Rust | 📅 2026-11-26 - 🛰️ Track token usage across AI coding agents from your terminal. 🏅 Global leaderboard with trillions of tokens tracked.
* [sqlchat](https://github.com/sqlchat/sqlchat) ⭐ 5,852 | 🐛 26 | 🌐 TypeScript | 📅 2026-10-21 - Chat-based SQL Client and Editor for the next decade
* [client](https://github.com/openai-php/client) ⭐ 5,836 | 🐛 22 | 🌐 PHP | 📅 2026-11-28 - ⚡️ OpenAI PHP is a supercharged community-maintained PHP API client that allows you to interact with OpenAI API.
* [PasteMD](https://github.com/richqaq/pastemd) ⭐ 5,465 | 🐛 31 | 🌐 Python | 📅 2026-11-12 - 一键将 Markdown 和网页 AI 对话（ChatGPT/DeepSeek等）完美粘贴到 Word、WPS 和 Excel 的效率工具 | One-click paste Markdown and AI responses (ChatGPT/DeepSeek) into Word, WPS, and Excel perfectly.
* [ai-shell](https://github.com/builderio/ai-shell) ⭐ 5,311 | 🐛 80 | 🌐 TypeScript | 📅 2026-01-05 - A CLI that converts natural language to shell commands.
* [agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) ⭐ 5,232 | 🐛 411 | 🌐 Rust | 📅 2026-12-01 - Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
* [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) ⭐ 4,787 | 🐛 5 | 🌐 Python | 📅 2026-11-29 - Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.
* [codeg](https://github.com/xintaofei/codeg) ⭐ 4,782 | 🐛 494 | 🌐 Rust | 📅 2026-12-01 - Collaborative multi-agent AI coding workspace: aggregate sessions from Claude Code, Codex, Gemini CLI, etc. Desktop app, self-hosted server, or Docker.
* [openai-java](https://github.com/theokanning/openai-java) ⚠️ Archived - OpenAI GPT-3 Api Client in Java
* [gptme](https://github.com/gptme/gptme) ⭐ 4,498 | 🐛 93 | 🌐 Python | 📅 2026-12-01 - Your agent in your terminal, equipped with local tools: writes code, uses the terminal, browses the web, vision.
* [gptme](https://github.com/erikbjare/gptme) ⭐ 4,498 | 🐛 93 | 🌐 Python | 📅 2026-12-01 - Chat with LLMs equipped with local tools: executes python and bash, edits local files, browses the web.
* [petdex](https://github.com/crafter-station/petdex) ⭐ 4,388 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-27 - The public gallery of animated pet for Codex, Claude Code, OpenCode y Gemini CLI
* [PyChatGPT](https://github.com/rawandahmad698/pychatgpt) ⭐ 4,177 | 🐛 35 | 🌐 Python | 📅 2026-07-19 - ⚡️ Python client for the unofficial ChatGPT API with auto token regeneration, conversation tracking, proxy support and more.
* [Observal](https://github.com/blazeup-ai/observal) ⭐ 4,163 | 🐛 284 | 🌐 Python | 📅 2026-11-15 - Observal is a unified agent registry and analytics platform.
* [node-chatgpt-api](https://github.com/waylaidwanderer/node-chatgpt-api) ⭐ 4,140 | 🐛 60 | 🌐 JavaScript | 📅 2024-01-27 - A client implementation for ChatGPT and Bing AI. Available as a Node.js module, REST API server, and CLI app.
* [CPA-Manager-Plus](https://github.com/seakee/cpa-manager-plus) ⭐ 4,116 | 🐛 63 | 🌐 Go | 📅 2026-12-01 - CLIProxyAPI management panel and AI gateway observability dashboard for requests, usage, cost, quota, failures, and account health.
* [every-chatgpt-gui](https://github.com/billmei/every-chatgpt-gui) ⭐ 4,028 | 🐛 22 | 📅 2026-11-22 - Every front-end GUI client for ChatGPT
* [lean-ctx](https://github.com/yvgude/lean-ctx) ⭐ 3,968 | 🐛 18 | 🌐 Rust | 📅 2026-12-01 - The Context OS for AI Development. Reduce token waste in Cursor, Claude Code, Copilot, Windsurf, Codex, Gemini & more by 60–95% (up to 99% on cached reads) Shell Hook + MCP Server · 49 tools · 10 read modes · 90+ patterns · Single Rust binary
* [atmosphere](https://github.com/atmosphere/atmosphere) ⭐ 3,843 | 🐛 7 | 🌐 Java | 📅 2026-11-30 - Real-time transport layer for Java AI agents. Build once with @Agent — deliver over WebSocket, SSE, gRPC, MCP, A2A, AG-UI, or any transport. Works with Spring AI, LangChain4j, Google ADK, Embabel, Koog or the built-in OpenAI-compatible client.
* [laravel](https://github.com/openai-php/laravel) ⭐ 3,765 | 🐛 14 | 🌐 PHP | 📅 2026-10-31 - ⚡️ OpenAI PHP for Laravel is a supercharged PHP API client that allows you to interact with OpenAI API
* [llm-wiki-agent](https://github.com/samuraigpt/llm-wiki-agent) ⭐ 3,741 | 🐛 8 | 🌐 Python | 📅 2026-11-30 - A personal knowledge base that builds and maintains itself. Drop in sources — Claude (or Codex/Gemini) reads them, extracts knowledge, and maintains a persistent interlinked wiki. Works with Claude Code, Codex, OpenCode, Gemini CLI. No API key needed.
* [chatgpt-wrapper](https://github.com/mmabrouk/chatgpt-wrapper) ⭐ 3,717 | 🐛 4 | 🌐 Python | 📅 2026-11-23 - API for interacting with ChatGPT and GPT4 using Python and from Shell.
* [llm-workflow-engine](https://github.com/llm-workflow-engine/llm-workflow-engine) ⭐ 3,717 | 🐛 4 | 🌐 Python | 📅 2026-11-23 - Power CLI and Workflow manager for LLMs (core package)
* [EchoBird](https://github.com/edison7009/echobird) ⭐ 3,606 | 🐛 401 | 🌐 TypeScript | 📅 2026-12-01 - One-click install + model switch:Claude Code,Codex CLI (OpenAI), Grok Build (xAI), Kimi Code (Moonshot) ,Qwen Code,Aider,OpenCode,MiMo Code (Xiaomi),ZCode (Z.AI),OpenClaw,Pi,OpenScience,Vibe-Trading,Claude Desktop (3P profile),ChatGPT desktop,OpenCode Desktop,WorkBuddy (Tencent CodeBuddy).
* [google\_workspace\_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) ⭐ 3,605 | 🐛 102 | 🌐 Python | 📅 2026-11-29 - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search & Drive with AI - Comprehensive Google Workspace MCP Server & CLI Tool
* [gptel](https://github.com/karthink/gptel) ⭐ 3,574 | 🐛 207 | 🌐 Emacs Lisp | 📅 2026-11-30 - A simple LLM client for Emacs
* [dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard) ⭐ 3,547 | 🐛 36 | 🌐 JavaScript | 📅 2026-11-27 - 现代化可灵活嵌入的任务面板，支持 Codex、DeepSeek Harness
* [skillshare](https://github.com/runkids/skillshare) ⭐ 3,503 | 🐛 38 | 🌐 Go | 📅 2026-12-01 - 📚 Your AI coding setup, everywhere. Manage skills, agents, rules, MCP connections and hooks in one place and simplify team sharing with the desktop app or CLI.
* [chatgpt-java](https://github.com/grt1228/chatgpt-java) ⭐ 3,403 | 🐛 73 | 🌐 Java | 📅 2024-08-08 - ChatGPT Java SDK支持流式输出、Gpt插件、联网。支持OpenAI官方所有接口。ChatGPT的Java客户端。OpenAI GPT-3.5-Turb GPT-4  Api Client for Java
* [claude-tap](https://github.com/liaohch3/claude-tap) ⭐ 3,379 | 🐛 42 | 🌐 Python | 📅 2026-12-01 - Intercept and inspect Coding Agent API traffic from Claude Code, Codex CLI, Gemini CLI, Cursor CLI, OpenCode, Kimi, Pi, and Hermes in a local trace viewer.
* [tgpt](https://github.com/aandrew-me/tgpt) ⭐ 3,307 | 🐛 3 | 🌐 Go | 📅 2026-11-26 - ChatGPT in terminal without needing API keys
* [nexu](https://github.com/nexu-io/nexu) ⚠️ Archived - The simplest desktop client for OpenClaw 🦞 — bridge your Agent to WeChat, Feishu, Slack & Discord in one click. Works with Claude Code, Codex & any LLM. BYOK, Oauth, local-first, chat from your phone 24/7.
* [Codex-Manager](https://github.com/qxcnm/codex-manager) ⭐ 3,039 | 🐛 19 | 🌐 Rust | 📅 2026-11-29 - 一个Codex cli 账号管理与切换工具。为 Codex cli提供本地网关转发。
* [README-AI](https://github.com/eli64s/readme-ai) ⭐ 3,016 | 🐛 61 | 🌐 Python | 📅 2026-11-11 - 🚀 CLI tool that generates beautiful and informative README Markdown files. Powered by OpenAI's GPT APIs 💫
* [Queryable](https://github.com/mazzzystar/queryable) ⭐ 3,001 | 🐛 17 | 🌐 Swift | 📅 2026-10-31 - Run OpenAI's CLIP and Apple's MobileCLIP model on iOS to search photos.
* [lumen](https://github.com/jnsahaj/lumen) ⭐ 2,928 | 🐛 83 | 🌐 Rust | 📅 2026-09-17 - Instant AI Git Commit message, Git changes summary from the CLI (no API key required)
* [gonzo](https://github.com/control-theory/gonzo) ⭐ 2,803 | 🐛 22 | 🌐 Go | 📅 2026-11-26 - Gonzo! The Go based TUI log analysis tool
* [nanocoder](https://github.com/mote-software/nanocoder) ⭐ 2,592 | 🐛 222 | 🌐 TypeScript | 📅 2026-12-01 - A beautiful local-first coding agent running in your terminal - built by the community for the community ⚒
* [nanocoder](https://github.com/nano-collective/nanocoder) ⭐ 2,592 | 🐛 222 | 🌐 TypeScript | 📅 2026-12-01 - A beautiful local-first coding agent running in your terminal - built by the community for the community ⚒
* [chatblade](https://github.com/npiv/chatblade) ⚠️ Archived - A CLI Swiss Army Knife for ChatGPT
* [story-flicks](https://github.com/alecm20/story-flicks) ⭐ 2,556 | 🐛 23 | 🌐 Python | 📅 2025-03-12 - 使用AI大模型，一键生成高清故事短视频。Generate high-definition story short videos with one click using AI large models.
* [elia](https://github.com/darrenburns/elia) ⭐ 2,481 | 🐛 27 | 🌐 Python | 📅 2024-10-10 - A terminal ChatGPT client built with Textual
* [gptcommit](https://github.com/zurawiki/gptcommit) ⭐ 2,411 | 🐛 9 | 🌐 Rust | 📅 2026-11-01 - A git prepare-commit-msg hook for authoring commit messages with GPT-3.
* [muxy](https://github.com/muxy-app/muxy) ⭐ 2,400 | 🐛 10 | 🌐 Rust | 📅 2026-11-29 - Lightweight and Memory efficient terminal for Mac built with SwiftUI and libghostty
* [ainovel-cli](https://github.com/voocel/ainovel-cli) ⭐ 2,399 | 🐛 27 | 🌐 Go | 📅 2026-11-28 - ✨多agent实现全自动AI小说生成
* [autodoc](https://github.com/context-labs/autodoc) ⭐ 2,374 | 🐛 24 | 🌐 TypeScript | 📅 2024-08-12 - Experimental toolkit for auto-generating codebase documentation using LLMs
* [happier](https://github.com/happier-dev/happier) ⭐ 2,337 | 🐛 344 | 🌐 TypeScript | 📅 2026-12-01 - Web, Desktop & Mobile client for Codex, Claude Code, OpenCode, Kimi, Augment Code, Qwen, fully end-to-end encrypted
* [TokenTracker](https://github.com/mm7894215/tokentracker) ⭐ 2,318 | 🐛 70 | 🌐 JavaScript | 📅 2026-12-01 - Track token usage across 25 AI coding tools — Claude Code, Codex, Cursor, Gemini, Kiro, OpenCode, Antigravity, Copilot, Kimi, CodeBuddy, WorkBuddy, Grok, Kilo, Roo, Zed, Goose, Mimo, ZCode & more — local-first, zero-config, with a dashboard, macOS menu bar app, and desktop widgets.
* [zeroshot](https://github.com/covibes/zeroshot) ⭐ 2,256 | 🐛 11 | 🌐 Rust | 📅 2026-12-01 - Your autonomous engineering team in a CLI. Point Zeroshot at a GitHub issue, walk away, and return to production-grade code. Supports Claude Code, OpenAI Codex, and Gemini CLI.
* [deepseek-ocr.rs](https://github.com/timmyovo/deepseek-ocr.rs) ⭐ 2,184 | 🐛 16 | 🌐 Rust | 📅 2026-02-21 - Rust implementation of DeepSeek-OCR with OpenAI-compatible server. & CLI No Python environment needed - just download and run.
* [OpenOmniBot](https://github.com/omnimind-ai/openomnibot) ⭐ 2,171 | 🐛 17 | 🌐 Dart | 📅 2026-11-29 - Your on-device AI assistant, capable of operating terminals and performing a wide range of tasks in the Android world || 你的端侧 AI 助手，她可以操作终端，也可以完成 Android 世界的广泛任务
* [engshell](https://github.com/emcf/engshell) ⭐ 2,145 | 🐛 4 | 🌐 Python | 📅 2026-02-07 - An English-language shell for any OS, powered by LLMs
* [ai-renamer](https://github.com/ozgrozer/ai-renamer) ⭐ 2,135 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-29 - A Node.js CLI that uses Ollama and LM Studio models (Llava, Gemma, Llama etc.) to intelligently rename files by their contents
* [agent-shell](https://github.com/xenodium/agent-shell) ⭐ 2,121 | 🐛 16 | 🌐 Emacs Lisp | 📅 2026-11-30 - A native Emacs buffer to interact with LLM agents powered by ACP
* [open-vibe-island](https://github.com/octane0411/open-vibe-island) ⭐ 2,111 | 🐛 220 | 🌐 Swift | 📅 2026-11-19 - The open-source alternative to vibe-island, designed for heavy code agent users, supporting cc/codex/opencode, terminal/ghostty/cmux/kaku/iterm. 开源的vibe-island替代品，为重度code agent用户设计，支持cc/codex/opencode, terminal/ghostty/cmux/kaku/iterm
* [claude-code-tools](https://github.com/pchalasani/claude-code-tools) ⭐ 2,042 | 🐛 24 | 🌐 Python | 📅 2026-12-01 - Practical productivity tools for Claude Code, Codex-CLI, and similar CLI coding agents.
* [chatgpt.js](https://github.com/chatgptjs/chatgpt.js) ⚠️ Archived - 🤖 A powerful client-side JavaScript library for ChatGPT
* [free-chatgpt-client-pub](https://github.com/akl7777777/free-chatgpt-client-pub) ⭐ 2,010 | 🐛 6 | 🌐 JavaScript | 📅 2025-06-13 - **A free chatgpt client, now Supported online search.no need for a key, no need to log in.Multi-node automatic speed measurement switch,Long text translation with no word limit, AI graphics.免费的chatgpt客户端，已支持联网搜索,无需密钥，无需登录,多节点自动测速切换,长文翻译不限字数,AI出图**
* [ShellGPT](https://github.com/akl7777777/shellgpt) ⭐ 2,010 | 🐛 6 | 🌐 JavaScript | 📅 2025-06-13 - **ShellGPT is a free chatgpt client, now Supported online search.no need for a key, no need to log in.Multi-node automatic speed measurement switch,Long text translation with no word limit, AI graphics.免费的chatgpt客户端，已支持联网搜索,无需密钥，无需登录,多节点自动测速切换,长文翻译不限字数,AI出图**
* [tmuxai](https://github.com/alvinunreal/tmuxai) ⭐ 1,986 | 🐛 3 | 🌐 Go | 📅 2026-11-27 - AI-Powered, Non-Intrusive Terminal Assistant
* [snapai](https://github.com/betomoedano/snapai) ⭐ 1,953 | 🐛 2 | 🌐 TypeScript | 📅 2026-07-20 - AI-powered icon generation CLI for React Native & Expo developers. Generate stunning app icons in seconds using OpenAI's latest models.
* [openai-kotlin](https://github.com/aallam/openai-kotlin) ⭐ 1,850 | 🐛 79 | 🌐 Kotlin | 📅 2026-10-31 - OpenAI API client for Kotlin with multiplatform and coroutines capabilities.
* [zero](https://github.com/gitlawb/zero) ⭐ 1,787 | 🐛 69 | 🌐 Go | 📅 2026-11-30 - The coding agent that answers to you, your model, your machine, your rules.
* [subsai](https://github.com/absadiki/subsai) ⭐ 1,683 | 🐛 77 | 🌐 Python | 📅 2026-04-20 - 🎞️ Subtitles generation tool (Web-UI + CLI + Python package) powered by OpenAI's Whisper and its variants 🎞️
* [xiaozhi-android-client](https://github.com/tom88812/xiaozhi-android-client) ⭐ 1,681 | 🐛 7 | 🌐 Dart | 📅 2026-09-18 - 一个基于小智、xiaozhi-server的Android、IOS语音对话应用,支持实时语音交互和文字对话。现在是flutter版本，打通IOS、Android端。请同志们动动小手，点点小星星，予以鼓励。
* [opencove](https://github.com/deadwavewave/opencove) ⭐ 1,656 | 🐛 27 | 🌐 TypeScript | 📅 2026-12-01 - Your infinite canvas workspace for agents, tasks, knowledge, and research. An infinite canvas for Claude Code, Codex, terminals, tasks, and notes.
* [chatgpt-ui](https://github.com/wongsaang/chatgpt-ui) ⭐ 1,623 | 🐛 102 | 🌐 Vue | 📅 2026-10-23 - A ChatGPT web client that supports multiple users, multiple database connections for persistent data storage, supports i18n. Provides Docker images and quick deployment scripts.
* [plz-cli](https://github.com/m1guelpf/plz-cli) ⭐ 1,587 | 🐛 12 | 🌐 Rust | 📅 2024-01-19 - Copilot for your terminal
* [cz-git](https://github.com/zhengqbbb/cz-git) ⭐ 1,543 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-28 - cz-git | czg  🛠️ DX first and more engineered, lightweight, customizable, standard output format Commitizen adapter and CLI
* [CodeGPT](https://github.com/appleboy/codegpt) ⭐ 1,502 | 🐛 10 | 🌐 Go | 📅 2026-09-29 - A CLI written in Go language that writes git commit messages or do a code review brief for you using ChatGPT AI (gpt-4, gpt-3.5-turbo model) and automatically installs a git prepare-commit-msg hook.
* [whisper-ctranslate2](https://github.com/softcatala/whisper-ctranslate2) ⭐ 1,377 | 🐛 13 | 🌐 Python | 📅 2026-11-22 - Whisper command line client compatible with original OpenAI client based on CTranslate2.
* [antigravity-workspace-template](https://github.com/study8677/antigravity-workspace-template) ⭐ 1,362 | 🐛 4 | 🌐 Python | 📅 2026-11-26 - Give Claude Code, Cursor, Codex CLI a ChatGPT for your codebase. Multi-agent knowledge engine, grounded Q\&A with file paths and line numbers. Works in any AI IDE.
* [agent-deck](https://github.com/asheshgoplani/agent-deck) ⭐ 1,342 | 🐛 56 | 🌐 Go | 📅 2026-12-01 - Terminal session manager for AI coding agents. One TUI for Claude, Gemini, OpenCode, Codex, and more.
* [gpt\_mobile](https://github.com/taewan-p/gpt_mobile) ⭐ 1,285 | 🐛 13 | 🌐 Kotlin | 📅 2026-11-18 - Chat app for Android that supports answers from multiple LLMs at once. Bring your own API key AI client. Supports OpenAI, Anthropic, Google, and Ollama. Designed with Material3 & Compose.
* [uform](https://github.com/unum-cloud/uform) ⭐ 1,257 | 🐛 3 | 🌐 Cuda | 📅 2026-12-01 - Pocket-Sized Multimodal AI for content understanding and generation across multilingual texts, images, and 🔜 video, up to 5x faster than OpenAI CLIP and LLaVA 🖼️ & 🖋️
* [coding\_agent\_session\_search](https://github.com/dicklesworthstone/coding_agent_session_search) ⭐ 1,241 | 🐛 30 | 🌐 Rust | 📅 2026-12-01 - Unified TUI and CLI to index and search your local coding agent session history across 11+ providers (Codex, Claude, Gemini, Cursor, Aider, etc.)
* [chatGPT-shell-cli](https://github.com/0xacx/chatgpt-shell-cli) ⭐ 1,237 | 🐛 50 | 🌐 Shell | 📅 2024-06-19 - Simple shell script to use OpenAI's ChatGPT and DALL-E from the terminal. No Python or JS required.
* [bernstein](https://github.com/sipyourdrink-ltd/bernstein) ⭐ 1,232 | 🐛 193 | 🌐 Python | 📅 2026-12-01 - Open-source governance layer for AI agents. Deterministic scheduling, git worktree isolation, HMAC audit trail, MCP server mode.
* [chatgpt-shell](https://github.com/xenodium/chatgpt-shell) ⭐ 1,210 | 🐛 60 | 🌐 Emacs Lisp | 📅 2026-09-18 - Minimal ChatGPT and DALL-E Emacs shells
* [bing-chat](https://github.com/transitive-bullshit/bing-chat) ⚠️ Archived - Node.js client for Bing's new AI-powered search. It's like ChatGPT on steroids 🔥
* [better-chatbot](https://github.com/cgoinglove/better-chatbot) ⭐ 1,197 | 🐛 58 | 🌐 TypeScript | 📅 2026-11-06 - Just a Better Chatbot. Powered by MCP Client & Workflows.
* [agents-radar](https://github.com/duanyytop/agents-radar) ⭐ 1,166 | 🐛 151 | 🌐 TypeScript | 📅 2026-12-01 - Tracks Claude Code, Codex, Gemini CLI, OpenClaw ecosystem, GitHub AI trending, and Anthropic/OpenAI updates. Daily Chinese digests via GitHub Actions.
* [ai-cli](https://github.com/abhagsain/ai-cli) ⭐ 1,165 | 🐛 10 | 🌐 TypeScript | 📅 2024-01-27 - Get answers for CLI commands from GPT3 right from your terminal
* [Ai-Agent-Skills](https://github.com/moizibnyousaf/ai-agent-skills) ⭐ 1,163 | 🐛 11 | 🌐 JavaScript | 📅 2026-09-21 - my curated agent skills library
* [shell-ai](https://github.com/ricklamers/shell-ai) ⭐ 1,161 | 🐛 3 | 🌐 Python | 📅 2025-09-17 - LangChain powered shell command generator and runner CLI
* [ccpocket](https://github.com/k9i-0/ccpocket) ⭐ 1,120 | 🐛 9 | 🌐 Dart | 📅 2026-12-01 - Mobile client for Codex and Claude — control coding agents from your phone via WebSocket bridge
* [arcade-ai](https://github.com/arcadeai/arcade-ai) ⭐ 1,112 | 🐛 69 | 🌐 Python | 📅 2026-12-01 - Arcade Python SDK, CLI, and toolkits
* [arcade-mcp](https://github.com/arcadeai/arcade-mcp) ⭐ 1,112 | 🐛 69 | 🌐 Python | 📅 2026-12-01 - Arcade Tool Development Kit (TDK), Worker, Evals, and CLI
* [snow-cli](https://github.com/mayday-wpf/snow-cli) ⭐ 1,071 | 🐛 10 | 🌐 TypeScript | 📅 2026-11-30 - Agentic coding in your terminal,Simultaneously compatible with OpenAI, Gemini, and Claude.
* [CliRelay](https://github.com/kittors/clirelay) ⭐ 1,071 | 🐛 20 | 🌐 Go | 📅 2026-12-01 - Wrap Gemini CLI, Antigravity, ChatGPT Codex, Claude Code, Qwen Code, iFlow as an OpenAI/Gemini/Claude/Codex compatible API service, allowing you to enjoy the free Gemini 2.5 Pro, GPT 5, Claude, Qwen model through API
* [terminalGPT](https://github.com/jucasoliveira/terminalgpt) ⭐ 1,021 | 🐛 3 | 🌐 TypeScript | 📅 2025-02-26 - Get GPT like chatGPT on your terminal
* [contoso-real-estate](https://github.com/azure-samples/contoso-real-estate) ⚠️ Archived - Intelligent enterprise-grade reference architecture for JavaScript, featuring OpenAI integration, Azure Developer CLI template and Playwright tests.
* [chatgpt-cli](https://github.com/kardolus/chatgpt-cli) ⭐ 969 | 🐛 0 | 🌐 Go | 📅 2026-11-13 - ChatGPT CLI is an advanced command-line interface for OpenAI's ChatGPT, offering streaming, query mode, and history tracking for seamless and context-aware conversations. Ideal for both users and developers, it provides advanced configuration and easy setup options to ensure a tailored conversational experience with the GPT model.
* [rust-genai](https://github.com/jeremychone/rust-genai) ⭐ 957 | 🐛 48 | 🌐 Rust | 📅 2026-11-28 - Rust multiprovider generative AI client (Ollama, OpenAi, Anthropic, Gemini, DeepSeek, xAI/Grok, Groq,Cohere, ...)
* [pocketpaw](https://github.com/pocketpaw/pocketpaw) ⭐ 938 | 🐛 120 | 🌐 Python | 📅 2026-11-30 - Your AI agent in 30 seconds. Not 30 hours. Self-hosted, open-source personal AI with desktop installer, multi-agent Command Center(Deep Work), and 7-layer security. Anthropic, OpenAI, or Ollama.
* [gemini-cli-openai](https://github.com/gewoonjaap/gemini-cli-openai) ⭐ 895 | 🐛 5 | 🌐 TypeScript | 📅 2026-11-09 - Expose Gemini CLI endpoints as OpenAI API with Cloudflare Workers
* [yai](https://github.com/ekkinox/yai) ⚠️ Archived - Your AI powered terminal assistant.
* [argo](https://github.com/xark-argo/argo) ⭐ 840 | 🐛 4 | 🌐 Python | 📅 2026-01-06 - ARGO is an open-source AI Agent platform that brings Local Manus to your desktop. With one-click model downloads, seamless closed LLM integration, and offline-first RAG knowledge bases, ARGO becomes a DeepResearch powerhouse for autonomous thinking, task planning, and 100% of your data stays locally. Support Win/Mac/Docker.
* [chatAir](https://github.com/flyun/chatair) ⭐ 828 | 🐛 58 | 🌐 Java | 📅 2025-10-13 - ☁️A native Android client for OpenAI and Gemini ☁️OpenAI 和 Gemini 的原生安卓客户端
* [scira-mcp-chat](https://github.com/zaidmukaddam/scira-mcp-chat) ⭐ 826 | 🐛 10 | 🌐 TypeScript | 📅 2025-12-11 - A minimalistic MCP client with a good feature set.
* [chatgpt-cli](https://github.com/j178/chatgpt-cli) ⭐ 777 | 🐛 11 | 🌐 Go | 📅 2026-08-29 - fanfou bots
* [Apt](https://github.com/rnchg/apt) ⭐ 767 | 🐛 12 | 🌐 C# | 📅 2025-12-13 - AI Productivity Tool - Free and open-source, enhancing user productivity while ensuring privacy and data security. It provides efficient and convenient AI solutions, including but not limited to: built-in exclusive ChatGPT, one-click batch intelligent processing of images and videos, and more.
* [OpenAI-DotNet](https://github.com/rageagainstthepixel/openai-dotnet) ⭐ 755 | 🐛 10 | 🌐 C# | 📅 2026-01-24 - A Non-Official OpenAI RESTful API Client for DotNet
* [openagent](https://github.com/haohao-end/openagent) ⭐ 755 | 🐛 19 | 🌐 Python | 📅 2026-12-01 - AI Agent Development Platform - Supports multiple models (OpenAI/DeepSeek/Wenxin/Tongyi), knowledge base management, workflow automation, and enterprise-grade security. Built with Flask + Vue3 + LangChain, featuring one-click Docker deployment.
* [nextcrm-app](https://github.com/pdovhomilja/nextcrm-app) ⭐ 747 | 🐛 20 | 🌐 TypeScript | 📅 2026-12-01 - NextCRM — Open-source CRM built with Next.js 16, React 19, PostgreSQL, Prisma 7, and shadcn/ui. CRM, projects, invoicing, documents, email client & AI features.
* [mlx-omni-server](https://github.com/madroidmaq/mlx-omni-server) ⭐ 744 | 🐛 25 | 🌐 Python | 📅 2026-05-09 - MLX Omni Server is a local inference server powered by Apple's MLX framework, specifically designed for Apple Silicon (M-series) chips. It implements OpenAI-compatible API endpoints, enabling seamless integration with existing OpenAI SDK clients while leveraging the power of local ML inference.
* [yutu](https://github.com/eat-pray-ai/yutu) ⭐ 740 | 🐛 5 | 🌐 Go | 📅 2026-11-29 - A fully functional MCP server and CLI for YouTube
* [codemap](https://github.com/jordancoin/codemap) ⭐ 722 | 🐛 31 | 🌐 Go | 📅 2026-11-21 - a project brain for your AI. Give LLMs instant architectural context without burning tokens
* [gpt-cli](https://github.com/kharvd/gpt-cli) ⭐ 721 | 🐛 35 | 🌐 Python | 📅 2025-04-21 - Command-line interface for ChatGPT, Claude and Bard
* [clickclickclick](https://github.com/bandarlabs/clickclickclick) ⭐ 717 | 🐛 3 | 🌐 Python | 📅 2026-03-17 - A framework to enable autonomous android and computer use using any LLM (local or remote)
* [cookiecutter-fastapi](https://github.com/arthurhenrique/cookiecutter-fastapi) ⭐ 712 | 🐛 1 | 🌐 Python | 📅 2025-08-25 - Cookiecutter template for FastAPI projects using: Machine Learning, uv, Github Actions and Pytests
* [tenere](https://github.com/pythops/tenere) ⭐ 687 | 🐛 11 | 🌐 Rust | 📅 2026-05-10 - 🔥 TUI interface for LLMs written in Rust
* [ai-digest](https://github.com/khromov/ai-digest) ⭐ 682 | 🐛 4 | 🌐 TypeScript | 📅 2026-10-15 - A CLI tool to aggregate your codebase into a single Markdown file for use with Claude Projects or custom ChatGPTs.
* [wcgw](https://github.com/rusiaaman/wcgw) ⚠️ Archived - Shell and coding agent on claude desktop app
* [SaaS-Template-GPT](https://github.com/wasp-lang/saas-template-gpt) ⚠️ Archived - 🐝 Wasp- immediately started with a SaaS template that includes social/email login, GPT/Stripe integration, cron jobs, ... → super fast start⚡️- `wasp db` CLI command is also a nice touch, immediately starts a local Postgres db in the background
* [tome](https://github.com/runebookai/tome) ⚠️ Archived - a magical LLM desktop client that makes it easy for *anyone* to use LLMs and MCP
* [json-translator](https://github.com/mololab/json-translator) ⭐ 613 | 🐛 25 | 🌐 TypeScript | 📅 2025-09-24 - Argos
* [GPT\_Vuln-analyzer](https://github.com/morpheuslord/gpt_vuln-analyzer) ⭐ 597 | 🐛 0 | 🌐 Python | 📅 2026-11-23 - Uses ChatGPT API, Python-Nmap, DNS Recon modules and uses the GPT3 model to create vulnerability reports based on Nmap scan data, and DNS scan information. It can also perform subdomain enumeration to a great extent
* [com.openai.unity](https://github.com/rageagainstthepixel/com.openai.unity) ⭐ 597 | 🐛 4 | 🌐 C# | 📅 2026-11-01 - A Non-Official OpenAI Rest Client for Unity (UPM)
* [react-native-chatgpt](https://github.com/rgommezz/react-native-chatgpt) ⭐ 582 | 🐛 5 | 🌐 TypeScript | 📅 2023-01-31 - A React Native wrapper around ChatGPT to seamlessly integrate it with your applications. It handles authentication, streamed responses, and keeping track of conversations. 100% client-side :robot:
* [zap-gpt](https://github.com/marcusgoncalvess/zap-gpt) ⭐ 581 | 🐛 13 | 🌐 TypeScript | 📅 2024-12-07 - Este projeto explora a integração do ChatGPT com o WhatsApp, transformando o chatbot em um assistente virtual capaz de realizar tarefas como falar com amigos, responder a perguntas de clientes, e muito mais, com um toque de humanização nas conversas.
* [zap-gpt-free](https://github.com/marcusgoncalvess/zap-gpt-free) ⭐ 581 | 🐛 13 | 🌐 TypeScript | 📅 2024-12-07 - Este projeto explora a integração do ChatGPT com o WhatsApp, transformando o chatbot em um assistente virtual capaz de realizar tarefas como falar com amigos, responder a perguntas de clientes, e muito mais, com um toque de humanização nas conversas.
* [aicommit2](https://github.com/tak-bro/aicommit2) ⭐ 530 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-28 - A Reactive CLI that generates commit messages for Git and Jujutsu with Ollama, ChatGPT, Gemini, Claude, Mistral and other AI
* [parllama](https://github.com/paulrobello/parllama) ⭐ 498 | 🐛 1 | 🌐 Python | 📅 2026-10-16 - TUI for Ollama and other LLM providers
* [openai-api-rs](https://github.com/dongri/openai-api-rs) ⭐ 485 | 🐛 7 | 🌐 Rust | 📅 2026-10-03 - OpenAI API client library for Rust (unofficial)
* [llm-code-interpreter](https://github.com/e2b-dev/llm-code-interpreter) ⚠️ Archived - Powered by AI Playgrounds by E2B. Code interpreter on steroids for ChatGPT. Run any language, any terminal process, use filesystem freely. All with access to the internet.
* [Conversation-Knowledge-Mining-Solution-Accelerator](https://github.com/microsoft/conversation-knowledge-mining-solution-accelerator) ⭐ 481 | 🐛 16 | 🌐 Python | 📅 2026-12-01 - ⚡ Microsoft Fabric CLI
* [shell-genie](https://github.com/dylanjcastillo/shell-genie) ⚠️ Archived - Your wishes are my commands
* [solon-ai](https://github.com/opensolon/solon-ai) ⭐ 475 | 🐛 4 | 🌐 Java | 📅 2026-12-01 - Java AI（智能体） 全场景应用开发框架（LLM，Function Call，RAG，Embedding，Reranking，Flow，MCP Server，Mcp Client，Mcp Proxy）。同时兼容 java8 \~ java25。也可嵌入到 SpringBoot2、jFinal、Vert.x 等框架中使用。。支持 MCP\_2025\_06\_18（mcp streamable）
* [chatgpt-cli](https://github.com/marcolardera/chatgpt-cli) ⭐ 473 | 🐛 15 | 🌐 Python | 📅 2025-11-02 - Simple yet effective command line client for chatting with ChatGPT using the official API
* [slickgpt](https://github.com/shipbit/slickgpt) ⭐ 469 | 🐛 25 | 🌐 Svelte | 📅 2026-10-23 - SlickGPT is a light-weight "use-your-own-API-key" web client for the OpenAI API written in Svelte. It offers GPT-4 integration, a userless share feature and other superpowers.
* [Gemini](https://github.com/kyegomez/gemini) ⭐ 468 | 🐛 5 | 🌐 Python | 📅 2026-11-23 - The open source implementation of Gemini, the model that will "eclipse ChatGPT" by Google
* [sgpt](https://github.com/tbckr/sgpt) ⭐ 462 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - SGPT is a command-line tool that provides a convenient way to interact with OpenAI models, enabling users to run queries, generate shell commands and produce code directly from the terminal.
* [AIProxySwift](https://github.com/lzell/aiproxyswift) ⭐ 449 | 🐛 20 | 🌐 Swift | 📅 2026-11-25 - Swift client for AI providers. Can make requests straight to the provider or proxied through our API key protection backend
* [redis-vl-python](https://github.com/redis/redis-vl-python) ⭐ 435 | 🐛 46 | 🌐 Python | 📅 2026-11-27 - Redis Vector Library (RedisVL) -- the AI-native Python client for Redis.
* [lobe-commit](https://github.com/lobehub/lobe-commit) ⭐ 421 | 🐛 38 | 🌐 TypeScript | 📅 2026-11-22 - 💌 Lobe Commit is a CLI tool that uses Langchain/ChatGPT to generate Gitmoji-based commit messages
* [lobe-cli-toolbox](https://github.com/lobehub/lobe-cli-toolbox) ⭐ 421 | 🐛 38 | 🌐 TypeScript | 📅 2026-11-22 - 🪀 Lobe CLI Toolbox - AI CLI Toolbox, enhancing git commit and i18n workflow efficiency
* [Clippy](https://github.com/firecubestudios/clippy) ⭐ 417 | 🐛 14 | 🌐 C# | 📅 2025-08-21 - Clippy by FireCube.
* [TermGPT](https://github.com/sentdex/termgpt) ⭐ 411 | 🐛 7 | 🌐 Jupyter Notebook | 📅 2023-07-20 - Giving LLMs like GPT-4 the ability to plan and execute terminal commands
* [Nexior](https://github.com/acedatacloud/nexior) ⭐ 404 | 🐛 16 | 🌐 Vue | 📅 2026-12-01 - One click to deploy your own AI Application Web UI, including GPT, Midjourney, ChatDoc, QrArt and easily earn profits.
* [chatgpt-subtitle-translator](https://github.com/cerlancism/chatgpt-subtitle-translator) ⭐ 391 | 🐛 3 | 🌐 JavaScript | 📅 2026-11-01 - Efficient translation tool based on ChatGPT API
* [Alice](https://github.com/greshake/alice) ⭐ 374 | 🐛 3 | 🌐 Python | 📅 2024-04-13 - Giving ChatGPT access to a real terminal
* [codai](https://github.com/meysamhadeli/codai) ⭐ 374 | 🐛 4 | 🌐 C# | 📅 2026-11-13 - AI coding agent for your terminal.
* [paperify](https://github.com/jstrieb/paperify) ⭐ 372 | 🐛 0 | 🌐 Shell | 📅 2023-09-06 - Transform any document, web page, or eBook into a research paper (ChatGPT not required)
* [auto-copilot-cli](https://github.com/rsaryev/auto-copilot-cli) ⭐ 370 | 🐛 1 | 🌐 Rust | 📅 2026-11-30 - Auto Copilot is a CLI tool that uses OpenAI models to generate commands for the terminal and file system operations to achieve a goal.
* [openai4j](https://github.com/lambdua/openai4j) ⭐ 370 | 🐛 6 | 🌐 Java | 📅 2025-06-07 - Java client library for OpenAI API.Full support for all OpenAI API models including Completions, Chat, Edits, Embeddings, Audio, Files, Assistants-v2, Images, Moderations, Batch, and Fine-tuning.
* [ShellOracle](https://github.com/djcopley/shelloracle) ⭐ 353 | 🐛 0 | 🌐 Python | 📅 2026-09-13 - A terminal utility for intelligent shell command generation
* [ChatGPTCLIBot](https://github.com/lagpixellol/chatgptclibot) ⭐ 336 | 🐛 0 | 🌐 C++ | 📅 2024-07-22 - ChatGPT Bot in CLI with long term memory support using Embeddings.
* [rusty](https://github.com/zahidkhawaja/rusty) ⭐ 330 | 🐛 4 | 🌐 Rust | 📅 2024-07-06 - GPT-3 powered CLI tool to help you remember bash commands.
* [DelphiOpenAI](https://github.com/hemulgm/delphiopenai) ⭐ 320 | 🐛 1 | 🌐 Pascal | 📅 2026-11-29 - OpenAI API client for Delphi. Use ChatGPT, DALL-E and other products.
* [chatgpt-md-translator](https://github.com/smikitky/chatgpt-md-translator) ⭐ 318 | 🐛 2 | 🌐 TypeScript | 📅 2025-03-19 - CLI to translate Markdown docs using ChatGPT API
* [datasetGPT](https://github.com/radi-cho/datasetgpt) ⭐ 300 | 🐛 4 | 🌐 Python | 📅 2023-08-25 - A command-line interface to generate textual and conversational datasets with LLMs.
* [openaigo](https://github.com/otiai10/openaigo) ⚠️ Archived - OpenAI GPT3/3.5 ChatGPT API Client Library for Go, simple, less dependencies, and well-tested
* [ata](https://github.com/rikhuijzer/ata) ⭐ 283 | 🐛 9 | 🌐 Rust | 📅 2025-04-01 - Ask the Terminal Anything (ATA): ChatGPT in the terminal
* [chatgpt-backup](https://github.com/abacaj/chatgpt-backup) ⭐ 278 | 🐛 6 | 🌐 HTML | 📅 2024-07-28 - Single client side script to backup your entire ChatGPT conversation history
* [daan](https://github.com/pluveto/daan) ⭐ 278 | 🐛 8 | 🌐 TypeScript | 📅 2025-11-25 - ✨Lightweight LLM Client with MCP 🔌 & Characters 👤
* [PSAI](https://github.com/dfinke/psai) ⭐ 276 | 🐛 2 | 🌐 PowerShell | 📅 2026-03-22 - PowerShell AI module. Think ChatGPT meets PowerShell - Includes Autonomous Agents
* [openai-scala-client](https://github.com/cequence-io/openai-scala-client) ⭐ 258 | 🐛 9 | 🌐 Scala | 📅 2026-11-23 - Scala client for OpenAI API
* [yarepl.nvim](https://github.com/milanglacier/yarepl.nvim) ⭐ 252 | 🐛 2 | 🌐 Lua | 📅 2026-11-04 - Versatile REPL/CLI manager. Multiple sending modes with parallel sessions, buffer attachments, and cross-language support. AI CLI integration for Aider  and OpenAI Codex. Picker support, project-level configs, code cell text objects, and native dot-repeat.
* [gpt-web-terminal](https://github.com/ltyzzzxxx/gpt-web-terminal) ⭐ 243 | 🐛 1 | 🌐 TypeScript | 📅 2023-08-03 - ✨ Open ChatGPT with Programmer's Approach! GPT Terminal is a platform that allows you to communicate with GPT in a terminal.
* [a](https://github.com/ddddddeon/a) ⭐ 240 | 🐛 5 | 🌐 Rust | 📅 2025-01-07 - CLI tool to generate code from GPT3
* [matrix-chatgpt-bot](https://github.com/matrixgpt/matrix-chatgpt-bot) ⚠️ Archived - Talk to ChatGPT via any Matrix client!
* [doschgpt](https://github.com/yeokm1/doschgpt) ⭐ 237 | 🐛 0 | 🌐 C++ | 📅 2025-08-19 - A proof-of-concept ChatGPT client for DOS.
* [openai-cli](https://github.com/janlay/openai-cli) ⭐ 229 | 🐛 1 | 🌐 Shell | 📅 2026-05-20 - A universal cli for OpenAI, written in BASH.
* [web-mirai-panel](https://github.com/zmh-program/web-mirai-panel) ⚠️ Archived - 🍉 Web UI 一键配置 ChatGPT Mirai QQ Bot 机器人，支持多实例管理，配置编辑，文件提交，健康检查，终端执行，支持密码访问。 🍉 Web UI of ChatGPT Mirai QQ Bot robot, support for multi-instance management, configuration editing, file submission, health check, terminal execution, support for password access.
* [symfony](https://github.com/openai-php/symfony) ⭐ 222 | 🐛 3 | 🌐 PHP | 📅 2026-10-13 - ⚡️ OpenAI PHP for Symfony is a supercharged PHP API client that allows you to interact with OpenAI API
* [higlabo](https://github.com/higty/higlabo) ⭐ 204 | 🐛 8 | 🌐 C# | 📅 2026-11-27 - HigLabo library provide 1.AI client library(OpenAI, Anthoripic, Groq) 2.Object Mapper(fastest in the world) 3.DbSharp(DAL generator) 4.Other.(Mail, Ftp, Utility...etc)
* [codex-profiles](https://github.com/ducksss/codex-profiles) ⭐ 198 | 🐛 1 | 🌐 Shell | 📅 2026-11-06 - Named CODEX\_HOME profiles and ChatGPT Desktop windows with separate local state, without copying tokens
* [neurolink](https://github.com/juspay/neurolink) ⭐ 169 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-01 - Universal AI Development Platform with MCP server integration, multi-provider support, and professional CLI. Build, test, and deploy AI applications with multiple ai providers.
* [duet-gpt](https://github.com/kristoferlund/duet-gpt) ⭐ 168 | 🐛 1 | 🌐 TypeScript | 📅 2023-06-19 - A conversational semi-autonomous developer assistant. AI pair programming without the copypasta.
* [agenttrace](https://github.com/luoyuctl/agenttrace) ⭐ 159 | 🐛 5 | 🌐 Rust | 📅 2026-11-30 - TUI observability for AI coding agents: trace cost, tokens, tool failures, latency, anomalies, health, diffs, and CI gates across Claude Code, Codex CLI, Gemini CLI, Aider, Cursor exports, and more.
* [aih](https://github.com/databingo/aih) ⭐ 155 | 🐛 1 | 🌐 Go | 📅 2024-01-25 - Talk to AI modes in terminal. Bard|GPT3.5|Claude2|Llama2|Falcon180
* [chatgpt-web](https://github.com/dqzboy/chatgpt-web) ⚠️ Archived - ChatGPT Web One-click deployment
* [GPT-Shell](https://github.com/firtoz/gpt-shell) ⭐ 150 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-21 - GPT-Shell is an OpenAI based chat-bot that is similar to OpenAI's ChatGPT. Also allows creating Dalle2 images.
* [Reptyl](https://github.com/0ut0flin3/reptyl) ⭐ 144 | 🐛 1 | 🌐 Python | 📅 2023-04-12 - Cross-platform command line shell that supports execution of commands in natural language
* [wanna](https://github.com/hirokidaichi/wanna) ⭐ 142 | 🐛 1 | 🌐 Python | 📅 2023-04-02 - Shell command launcher with natural language
* [gptsh](https://github.com/shorwood/gptsh) ⭐ 124 | 🐛 9 | 🌐 JavaScript | 📅 2023-03-05 - GPT.sh is a CLI tool built with NodeJs and powered by Open AI's GPT-3. It's main purpose is to translate natural language questions and requests into shell commands.
* [future-os](https://github.com/futuregene/future-os) ⭐ 119 | 🐛 0 | 🌐 Rust | 📅 2026-12-01 - One AI agent, everywhere you work — terminal, desktop, mobile, and your chat apps. Rust core.
* [unit-runtime](https://github.com/unit-mesh/unit-runtime) ⭐ 117 | 🐛 2 | 🌐 Kotlin | 📅 2023-09-06 - Unit Runtime 是一个 ChatGPT 等 AI 代码的运行环境，可一键启动并实时交互，帮助您快速构建和测试 AI 代码。Unit Runtime is an efficient and user-friendly AI code execution environment that allows for one-click startup and real-time interaction, helping you quickly build and test AI code.
* [nika](https://github.com/supernovae-st/nika) ⭐ 101 | 🐛 54 | 🌐 Rust | 📅 2026-11-30 - Intent as Code | the workflow language for AI. One file, 4 verbs, one Rust binary. Local-first, any model, AGPL-3.0. 🦋
* [hfuzz](https://github.com/thehlopster/hfuzz) ⭐ 99 | 🐛 0 | 📅 2025-11-06 - Wordlist for web fuzzing, made from a variety of reliable sources including: result from my pentests, git.rip, ChatGPT, Lex, nuclei templates, web-scanners, seclist, bo0m, and more.
* [sparrow](https://github.com/soulteary/sparrow) ⭐ 95 | 🐛 8 | 🌐 Go | 📅 2024-04-29 - ChatGPT Style client-compatible Backend Server, open source implementation.
* [GPTalk](https://github.com/0ut0flin3/gptalk) ⭐ 89 | 🐛 1 | 🌐 Python | 📅 2023-03-28 - GPT-3 client for Windows and Unix with memories management that supports both text and speech in any language.
* [Sense](https://github.com/f0x1d/sense) ⭐ 89 | 🐛 2 | 🌐 Kotlin | 📅 2024-06-25 - OpenAI client for Android with ChatGPT support
* [termGPT](https://github.com/tcapelle/termgpt) ⭐ 81 | 🐛 0 | 🌐 Python | 📅 2025-02-17 - A simple wrapper to call openAI's chatGPT on the terminal written in Python
* [llm-wiki-cli](https://github.com/janyork/llm-wiki-cli) ⭐ 75 | 🐛 0 | 🌐 Rust | 📅 2026-11-30 - Agent-driven proactive memory CLI for AI agents — autonomously recall, maintain, and evolve persistent, source-grounded knowledge across sessions.
* [cherry-studio](https://github.com/kangfenmao/cherry-studio) ⭐ 69 | 🐛 2 | 🌐 TypeScript | 📅 2026-09-11 - 🍒 Cherry Studio is a desktop client that supports for multiple LLM providers
* [DirectAI](https://github.com/ustayready/directai) ⭐ 61 | 🐛 0 | 🌐 Python | 📅 2023-02-14 - ChatGPT queries via OpenAI API in your terminal
* [supercli](https://github.com/javimosch/supercli) ⭐ 58 | 🐛 6 | 🌐 JavaScript | 📅 2026-12-01 - 7,000+ tools. One CLI. Zero configuration
* [chat-gpt-cli](https://github.com/jseguillon/chat-gpt-cli) ⭐ 53 | 🐛 3 | 🌐 Go | 📅 2023-03-02 - PhantomJS QUnit testrunner which export results to JUnit XML format and coverage to Cobertura XML format to use with CI tools like Jenkins.
* [acli](https://github.com/jseguillon/acli) ⭐ 53 | 🐛 3 | 🌐 Go | 📅 2023-03-02 - Assisted command line, powered by Open AI's API
* [search](https://github.com/visualbasic6/search) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2023-08-02 - a cli google client written by ai (chatgpt) that bypasses captcha and rate limiting by using the google alerts "preview" feature
* [cli](https://github.com/bashsenpai/cli) ⭐ 46 | 🐛 1 | 🌐 Python | 📅 2023-09-13 - BashSenpai is a terminal assistant powered by ChatGPT.
* [llm-toolbox](https://github.com/sderev/llm-toolbox) ⭐ 41 | 🐛 1 | 🌐 Python | 📅 2026-11-14 - LLM-Toolbox is a versatile collection of command-line interface (CLI) tools that utilize AI to perform various tasks, including proofreading, identifying appropriate shell commands, generating automatic commit messages, and more.
* [chatgpt-gsheets](https://github.com/amrrs/chatgpt-gsheets) ⭐ 31 | 🐛 0 | 🌐 JavaScript | 📅 2023-03-04 - \[new] #chatgpt in sheets! 🤯integrate the #chatgpt #api in @googlesheets in a few clicks, @1littlecoder shows you how!use cases: #seo, #socialmedia, #marketing, you name it! 🔥- tutorial:  code:  cost: $2/million tokens! 🙃
* [openclaw-easy-desktop](https://github.com/openclaw-easy/openclaw-easy-desktop) ⭐ 29 | 🐛 22 | 🌐 TypeScript | 📅 2026-11-27 - OpenClaw Desktop App — No Terminal, No Coding. One-click installer for macOS & Windows.
* [command-ai](https://github.com/amachino/command-ai) ⭐ 22 | 🐛 0 | 🌐 Python | 📅 2023-11-11 - AI chatbot in your terminal, powered by OpenAI API
* [minion](https://github.com/mikaelvesavuori/minion) ⭐ 19 | 🐛 0 | 🌐 Shell | 📅 2024-08-15 - The easiest and most lightweight way for developers to use ChatGPT in a CLI.
* [II-Commons-Skills](https://github.com/intelligent-internet/ii-commons-skills) ⭐ 17 | 🐛 1 | 🌐 JavaScript | 📅 2026-07-08 - Fast, daily-updated skill and CLI for arXiv, PubMed, PMC, and policy retrieval
* [commit-assist](https://github.com/dejorrit/commit-assist) ⚠️ Archived - Auto generate commit messages using ChatGPT
* [openai-powershell-samples](https://github.com/dfinke/openai-powershell-samples) ⭐ 14 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-08-10 - 🚀 Launched my @OpenAI/@Azure PowerShell Samples! With the PowerShellAI module, you'll have the power of ChatGPT at your fingertips. Explore the samples in Polyglot Interactive Notebooks. Let's redefine what's possible with AI! 👇  #PowerShell #MSBuild
* [OpenAIR](https://github.com/umatter/openair) ⭐ 14 | 🐛 3 | 🌐 R | 📅 2026-10-28 - OpenAI R client
* [SuperSummarizeAI](https://github.com/alexandrevl/supersummarizeai) ⭐ 13 | 🐛 3 | 🌐 Python | 📅 2023-09-09 - Unleash the power of AI with SuperSummarizeAI! Effortlessly extract, condense, and clip content from webpages and YouTube videos using ChatGPT. Turning endless streams of content into digestible summaries.
* [chai-ruby](https://github.com/rogueocelot/chai-ruby) ⭐ 8 | 🐛 0 | 🌐 Ruby | 📅 2023-08-24 - cd into the directory open in GNOME Files with a terminal emulator of your choice
* [cligpt](https://github.com/schneiderfelipe/cligpt) ⭐ 7 | 🐛 3 | 🌐 Rust | 📅 2023-04-04 - cligpt is a command-line interface for interacting with the ChatGPT API from OpenAI.
* [cligpt](https://github.com/paij0se/cligpt) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2024-02-27 - ChatGPT but in the terminal
* [codex-multiple-env](https://github.com/masakaai/codex-multiple-env) ⭐ 2 | 🐛 4 | 🌐 JavaScript | 📅 2026-11-24 - Switch between multiple isolated Codex accounts and ChatGPT workspaces without repeated logout/login.
* [PowerShellAI](https://github.com/dfinke/powershellai) - PowerShell AI module for OpenAI GPT-3 and DALL-E
* [gcli2api](https://github.com/su-kaka/gcli2api) - 将 GeminiCLI 转换为 OpenAI 和 GEMINI API 接口
* [burnrate](https://github.com/burnrate-dev/burnrate) - Homebrew tap for BurnRate — AI usage analytics CLI
* [openrelay](https://github.com/romgx/openrelay) - 几百个免费 AI 模型配额，一键接入本地项目。| Hundreds of free AI model quotas, one-click access to local projects.
* [shob](https://github.com/shobcoder/shob) - Shob – an AI agent that delivers high-quality coding & automation work

## Reimplementations

* [GenAI\_Agents](https://github.com/nirdiamant/genai_agents) ⭐ 25,167 | 🐛 22 | 🌐 Jupyter Notebook | 📅 2026-11-24 - This repository provides tutorials and implementations for various Generative AI Agent techniques, from basic to advanced. It serves as a comprehensive guide for building intelligent, interactive AI systems.
* [minGPT](https://github.com/karpathy/mingpt) ⭐ 25,069 | 🐛 83 | 🌐 Python | 📅 2024-08-15 - A minimal PyTorch re-implementation of the OpenAI GPT (Generative Pretrained Transformer) training
* [deep-research](https://github.com/dzhng/deep-research) ⭐ 19,952 | 🐛 92 | 🌐 TypeScript | 📅 2026-04-11 - My own open source implementation of OpenAI's new Deep Research agent. Get the same capability without paying $200.  You can even tweak the behavior of the agent with adjustable breadth and depth.  Run it for 5 min or 5 hours, it'll auto adjust.
* [stable-baselines3](https://github.com/dlr-rm/stable-baselines3) ⭐ 14,086 | 🐛 92 | 🌐 Python | 📅 2026-11-28 - PyTorch version of Stable Baselines, reliable implementations of reinforcement learning algorithms.
* [lit-parrot](https://github.com/lightning-ai/lit-parrot) ⭐ 13,769 | 🐛 375 | 🌐 Python | 📅 2026-12-01 - Implementation of the StableLM/Pythia/INCITE language models based on nanoGPT. Supports flash attention, LLaMA-Adapter fine-tuning, pre-training. Apache 2.0-licensed.
* [lit-gpt](https://github.com/lightning-ai/lit-gpt) ⭐ 13,769 | 🐛 375 | 🌐 Python | 📅 2026-12-01 - Hackable implementation of state-of-the-art open-source LLMs based on nanoGPT. Supports flash attention, Int8 and GPTQ 4bit quantization, LoRA and LLaMA-Adapter fine-tuning, pre-training. Apache 2.0-licensed.
* [PaLM-rlhf-pytorch](https://github.com/lucidrains/palm-rlhf-pytorch) ⭐ 7,859 | 🐛 20 | 🌐 Python | 📅 2026-09-20 - Implementation of RLHF (Reinforcement Learning with Human Feedback) on top of the PaLM architecture. Basically ChatGPT but with PaLM
* [gpt-neox](https://github.com/eleutherai/gpt-neox) ⭐ 7,474 | 🐛 132 | 🌐 Python | 📅 2026-11-30 - An implementation of model parallel autoregressive transformers on GPUs, based on the DeepSpeed library.
* [lit-llama](https://github.com/lightning-ai/lit-llama) ⭐ 6,080 | 🐛 106 | 🌐 Python | 📅 2025-07-01 - Implementation of the LLaMA language model based on nanoGPT. Supports flash attention, Int8 and GPTQ 4bit quantization, LoRA and LLaMA-Adapter fine-tuning, pre-training. Apache 2.0-licensed.
* [DragGAN](https://github.com/zeqiang-lai/draggan) ⭐ 4,922 | 🐛 63 | 🌐 Python | 📅 2023-07-17 - Online Demo and Implementation of DragGAN - "Drag Your GAN: Interactive Point-based Manipulation on the Generative Image Manifold"
* [WhisperLive](https://github.com/collabora/whisperlive) ⭐ 4,370 | 🐛 13 | 🌐 Python | 📅 2026-11-30 - A nearly-live implementation of OpenAI's Whisper.
* [mm-cot](https://github.com/amazon-science/mm-cot) ⭐ 3,982 | 🐛 53 | 🌐 Python | 📅 2024-06-12 - Official implementation for "Multimodal Chain-of-Thought Reasoning in Language Models" (stay tuned and more will be updated)
* [codeinterpreter-api](https://github.com/shroominic/codeinterpreter-api) ⭐ 3,836 | 🐛 71 | 🌐 Python | 📅 2024-11-07 - Open source implementation of the ChatGPT Code Interpreter 👾
* [gpt-code-ui](https://github.com/ricklamers/gpt-code-ui) ⭐ 3,525 | 🐛 10 | 🌐 Python | 📅 2024-03-20 - An open source implementation of OpenAI's ChatGPT Code interpreter
* [picoGPT](https://github.com/jaymody/picogpt) ⭐ 3,489 | 🐛 15 | 🌐 Python | 📅 2023-04-24 - An unnecessarily tiny implementation of GPT-2 in NumPy.
* [exllama](https://github.com/turboderp/exllama) ⭐ 2,944 | 🐛 64 | 🌐 Python | 📅 2023-09-30 - A more memory-efficient rewrite of the HF transformers implementation of Llama for use with quantized weights.
* [ml-ane-transformers](https://github.com/apple/ml-ane-transformers) ⭐ 2,751 | 🐛 5 | 🌐 Python | 📅 2026-09-11 - Reference implementation of the Transformer architecture optimized for Apple Neural Engine (ANE)
* [vall-e](https://github.com/lifeiteng/vall-e) ⭐ 2,218 | 🐛 32 | 🌐 Python | 📅 2025-09-10 - PyTorch implementation of VALL-E(Zero-Shot Text-To-Speech), Reproduced Demo <https://lifeiteng.github.io/valle/index.html>
* [all-rl-algorithms](https://github.com/fareedkhan-dev/all-rl-algorithms) ⭐ 2,004 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-11-16 - Implementation of all RL algorithms in a simpler way
* [swift-coreml-transformers](https://github.com/huggingface/swift-coreml-transformers) ⚠️ Archived - Swift Core ML 3 implementations of GPT-2, DistilGPT-2, BERT, and DistilBERT for Question answering. Other Transformers coming soon!
* [langchain](https://github.com/brainlid/langchain) ⭐ 1,219 | 🐛 23 | 🌐 Elixir | 📅 2026-11-30 - Elixir implementation of a LangChain style framework.
* [ShareGPT4Video](https://github.com/sharegpt4omni/sharegpt4video) ⭐ 1,096 | 🐛 29 | 🌐 Python | 📅 2024-10-09 - An official implementation of ShareGPT4Video: Improving Video Understanding and Generation with Better Captions
* [textgen](https://github.com/shibing624/textgen) ⭐ 975 | 🐛 20 | 🌐 Python | 📅 2024-09-14 - TextGen: Implementation of Text Generation models, include LLaMA, BLOOM, GPT2, BART, T5, SongNet and so on. 文本生成模型，实现了包括LLaMA，ChatGLM，BLOOM，GPT2，Seq2Seq，BART，T5，UDA等模型的训练和预测，开箱即用。
* [femtoGPT](https://github.com/keyvank/femtogpt) ⭐ 936 | 🐛 10 | 🌐 Rust | 📅 2025-10-21 - Pure Rust implementation of a minimal Generative Pretrained Transformer
* [SpikeGPT](https://github.com/ridgerchu/spikegpt) ⚠️ Archived - Implementation of "SpikeGPT: Generative Pre-trained Language Model with Spiking Neural Networks"
* [bloomz.cpp](https://github.com/nouamanetazi/bloomz.cpp) ⭐ 808 | 🐛 20 | 🌐 C | 📅 2023-05-13 - C++ implementation for BLOOM
* [agents-deep-research](https://github.com/qx-labs/agents-deep-research) ⭐ 799 | 🐛 18 | 🌐 Python | 📅 2025-12-27 - An implementation of iterative deep research using the OpenAI Agents SDK
* [T2M-GPT](https://github.com/mael-zys/t2m-gpt) ⭐ 785 | 🐛 19 | 🌐 Python | 📅 2024-09-17 - (CVPR 2023) Pytorch implementation of “T2M-GPT: Generating Human Motion from Textual Descriptions with Discrete Representations”
* [kan-gpt](https://github.com/adityang/kan-gpt) ⭐ 723 | 🐛 6 | 🌐 Python | 📅 2024-11-25 - The PyTorch implementation of Generative Pre-trained Transformers (GPTs) using Kolmogorov-Arnold Networks (KANs) for language modeling
* [memorizing-transformers-pytorch](https://github.com/lucidrains/memorizing-transformers-pytorch) ⭐ 645 | 🐛 10 | 🌐 Python | 📅 2023-07-17 - Implementation of Memorizing Transformers (ICLR 2022), attention net augmented with indexing and retrieval of memories using approximate nearest neighbors, in Pytorch
* [GPTZero](https://github.com/burhanultayyab/gptzero) ⭐ 613 | 🐛 6 | 🌐 Python | 📅 2026-05-04 - An open-source implementation of GPTZero
* [TextRL](https://github.com/voidful/textrl) ⭐ 564 | 🐛 5 | 🌐 Python | 📅 2026-11-22 - Implementation of ChatGPT RLHF (Reinforcement Learning with Human Feedback) on any generation model in huggingface's transformer (blommz-176B/bloom/gpt/bart/T5/MetaICL)
* [TokenDagger](https://github.com/m4thyou/tokendagger) ⭐ 474 | 🐛 4 | 🌐 C++ | 📅 2025-07-03 - High-Performance Implementation of OpenAI's TikToken.
* [LaMDA-rlhf-pytorch](https://github.com/conceptofmind/lamda-rlhf-pytorch) ⚠️ Archived - Open-source pre-training implementation of Google's LaMDA in PyTorch. Adding RLHF similar to ChatGPT.
* [GPT2](https://github.com/affjljoo3581/gpt2) ⭐ 364 | 🐛 0 | 🌐 Python | 📅 2024-07-04 - PyTorch Implementation of OpenAI GPT-2
* [Local-Code-Interpreter](https://github.com/mrgreyfun/local-code-interpreter) ⭐ 307 | 🐛 24 | 🌐 Python | 📅 2024-08-20 - A local implementation of OpenAI's ChatGPT Code Interpreter.
* [ChatPiXiu](https://github.com/openllmai/chatpixiu) ⭐ 268 | 🐛 6 | 📅 2024-12-10 - ChatPiXiu: Docs of OpenLLMAI. Survey, reproduction and domain/task adaptation of open source chatgpt alternatives/implementations. PiXiu-貔貅 means fortune.
* [LiteCommands](https://github.com/rollczi/litecommands) ⭐ 208 | 🐛 32 | 🌐 Java | 📅 2026-08-16 - ☄️ LiteCommands - Command framework for Velocity, Bukkit, Paper, BungeeCord, Minestom, Sponge, Fabric, JDA and future implementations.
* [AStarNet](https://github.com/deepgraphlearning/astarnet) ⭐ 157 | 🐛 5 | 🌐 Python | 📅 2023-08-12 - Official implementation of A\* Networks
* [large-model-parallelism](https://github.com/hundredblocks/large-model-parallelism) ⭐ 95 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-02-21 - Functional local implementations of main model parallelism approaches
* [chatllama](https://github.com/juncongmoo/chatllama) - ChatLLaMA 📢 Open source implementation for LLaMA-based ChatGPT runnable in a single GPU. 15x faster training process than ChatGPT
* [all-rag-techniques](https://github.com/fareedkhan-dev/all-rag-techniques) - Implementation of all RAG techniques in a simpler way

## Tutorials

* [Hello-Python](https://github.com/mouredev/hello-python) ⭐ 38,160 | 🐛 66 | 🌐 Python | 📅 2025-08-11 - Curso para aprender el lenguaje de programación Python desde cero y para principiantes. Más de 30 clases, 25 horas en vídeo, código y grupo de chat. Desde sus fundamentos hasta la creación de un API Backend con base de datos y más...
* [RAG\_Techniques](https://github.com/nirdiamant/rag_techniques) ⭐ 30,594 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2026-11-02 - This repository showcases various advanced techniques for Retrieval-Augmented Generation (RAG) systems. Each technique has a detailed notebook tutorial.
* [easy-vibe](https://github.com/datawhalechina/easy-vibe) ⭐ 20,556 | 🐛 15 | 🌐 JavaScript | 📅 2026-11-27 - Learn vibe coding from 0 to 1 | 实战中从零学会 AI 编程｜产品思维、前后端开发
* [leedl-tutorial](https://github.com/datawhalechina/leedl-tutorial) ⭐ 16,890 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-10-23 - 《李宏毅深度学习教程》，PDF下载地址：<https://github.com/datawhalechina/leedl-tutorial/releases> ⭐ 16,890 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-10-23
* [ai-cookbook](https://github.com/daveebbelaar/ai-cookbook) ⭐ 4,733 | 🐛 0 | 🌐 Python | 📅 2026-09-21 - Examples and tutorials to help developers build AI systems
* [bpf-developer-tutorial](https://github.com/eunomia-bpf/bpf-developer-tutorial) ⭐ 4,349 | 🐛 19 | 🌐 C | 📅 2026-11-29 - Learn eBPF by examples | eBPF 开发者教程与知识库：通过小工具和示例一步步学习 eBPF，包含性能、网络、安全等多种应用场景
* [qxresearch-event-1](https://github.com/qxresearch/qxresearch-event-1) ⭐ 3,047 | 🐛 42 | 🌐 Python | 📅 2026-11-12 - Python hands on tutorial with 50+ Python Application (10 lines of code) @xiaowuc2
* [openai-quickstart-node](https://github.com/openai/openai-quickstart-node) ⭐ 2,643 | 🐛 6 | 🌐 JavaScript | 📅 2025-09-24 - Node.js example app from the OpenAI API quickstart tutorial
* [rag-cookbooks](https://github.com/athina-ai/rag-cookbooks) ⭐ 2,583 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2025-02-17 - This repository contains various advanced techniques for Retrieval-Augmented Generation (RAG) systems.
* [langchain-kr](https://github.com/teddylee777/langchain-kr) ⭐ 2,059 | 🐛 6 | 🌐 Jupyter Notebook | 📅 2025-08-18 - LangChain 공식 Document, Cookbook, 그 밖의 실용 예제를 바탕으로 작성한 한국어 튜토리얼입니다. 본 튜토리얼을 통해 LangChain을 더 쉽고 효과적으로 사용하는 방법을 배울 수 있습니다.
* [e2b-cookbook](https://github.com/e2b-dev/e2b-cookbook) ⭐ 1,431 | 🐛 48 | 🌐 TypeScript | 📅 2026-11-27 - Examples of using E2B
* [X-Decoder](https://github.com/microsoft/x-decoder) ⭐ 1,343 | 🐛 19 | 🌐 Python | 📅 2023-10-05 - Tutorials and programming exercises for learning Q# and quantum computing
* [zero\_to\_gpt](https://github.com/vikparuchuri/zero_to_gpt) ⭐ 1,310 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2024-05-30 - Go from no deep learning knowledge to implementing GPT.
* [notebooks](https://github.com/dataflowr/notebooks) ⭐ 1,267 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-05-29 - code for deep learning courses
* [llm-python](https://github.com/onlyphantom/llm-python) ⭐ 932 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-11-13 - Large Language Models (LLMs) tutorials & sample scripts, ft. langchain, openai, llamaindex, gpt, chromadb & pinecone
* [tensorflow-nlp-tutorial](https://github.com/ukairia777/tensorflow-nlp-tutorial) ⭐ 580 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2026-06-05 - tensorflow를 사용하여 텍스트 전처리부터, Topic Models, BERT, GPT, LLM과 같은 최신 모델의 다운스트림 태스크들을 정리한 Deep Learning NLP 저장소입니다.
* [alexa-gpt](https://github.com/k4l1sh/alexa-gpt) ⭐ 358 | 🐛 11 | 🌐 Python | 📅 2025-12-11 - A tutorial on how to use ChatGPT in Alexa
* [AI-Powered-Video-Tutorial-Generator](https://github.com/akshitireddy/ai-powered-video-tutorial-generator) ⭐ 322 | 🐛 1 | 🌐 Python | 📅 2026-09-21 - Create AI-Generated Video Tutorials with Character Animation and Slides!
* [semantic-kernel-rag-chat](https://github.com/azure-samples/semantic-kernel-rag-chat) ⚠️ Archived - Tutorial for ChatGPT + Enterprise Data with Semantic Kernel, OpenAI, and Azure Cognitive Search
* [gpt4all-colab](https://github.com/camenduru/gpt4all-colab) ⭐ 103 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-07-25 - 🔥gpt4all (the best chatgpt clone) running locally and on colab tutorial -  -  to @camenduru's colab -
* [Play-with-LLMs](https://github.com/evilpsycho/play-with-llms) - Tutorial on training, evaluating LLM, as well as utilizing RAG, Agent, Chain to build entertaining applications with LLMs.分享如何训练、评估LLMs，如何基于RAG、Agent、Chain构建有趣的LLMs应用。

## NLP

* [everything-claude-code](https://github.com/affaan-m/everything-claude-code) ⭐ 313,939 | 🐛 254 | 🌐 JavaScript | 📅 2026-11-30 - The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.
* [ECC](https://github.com/affaan-m/ecc) ⭐ 313,939 | 🐛 254 | 🌐 JavaScript | 📅 2026-11-30 - The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.
* [hermes-agent](https://github.com/nousresearch/hermes-agent) ⭐ 267,387 | 🐛 54,168 | 🌐 Python | 📅 2026-12-01 - The agent that grows with you
* [transformers](https://github.com/huggingface/transformers) ⭐ 169,456 | 🐛 1,247 | 🌐 Python | 📅 2026-12-01 - 🤗 Transformers: State-of-the-art Machine Learning for Pytorch, TensorFlow, and JAX.
* [claude-mem](https://github.com/thedotmack/claude-mem) ⭐ 121,012 | 🐛 102 | 🌐 TypeScript | 📅 2026-11-30 - Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More
* [LLMs-from-scratch](https://github.com/rasbt/llms-from-scratch) ⭐ 109,373 | 🐛 11 | 🌐 Jupyter Notebook | 📅 2026-11-26 - Implementing a ChatGPT-like LLM from scratch, step by step
* [archify](https://github.com/tt-a1i/archify) ⭐ 101,963 | 🐛 354 | 🌐 JavaScript | 📅 2026-12-01 - Turn any idea, plan, or codebase into a beautiful interactive diagram. An agent skill for Claude Code, Codex, and more.
* [OmniRoute](https://github.com/diegosouzapw/omniroute) ⭐ 91,530 | 🐛 1,073 | 🌐 TypeScript | 📅 2026-12-01 - OmniRoute is an AI gateway for multi-provider LLMs: an OpenAI-compatible endpoint with smart routing, load balancing, retries, and fallbacks. Add policies, rate limits, caching, and observability for reliable, cost-aware inference.
* [MetaGPT](https://github.com/geekan/metagpt) ⭐ 71,538 | 🐛 169 | 🌐 Python | 📅 2026-01-21 - The Multi-Agent Meta Programming Framework: Given one line Requirement, return PRD, Design, Tasks, Repo | 多智能体元编程框架：给定老板需求，输出产品文档、架构设计、任务列表、代码
* [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) ⭐ 71,238 | 🐛 2,934 | 🌐 TypeScript | 📅 2026-12-01 - ASYNC SUBAGENTS (YES LIKE CLAUDE CODE) · Curated agents with proper models · Crafted tools like LSP/AST included · Curated MCPs · Claude Code Compatible Layer — Steroids for your OpenCode. The Best LLM Agent Experience is Here. OmO (Pronounced as Oh-Mo)
* [mem0](https://github.com/mem0ai/mem0) ⭐ 69,832 | 🐛 1,049 | 🌐 Python | 📅 2026-11-27 - Long-term memory for LLMs
* [open-interpreter](https://github.com/openinterpreter/open-interpreter) ⭐ 69,013 | 🐛 33 | 🌐 Rust | 📅 2026-11-28 - A natural language interface for computers
* [privateGPT](https://github.com/imartinez/privategpt) ⭐ 57,670 | 🐛 36 | 🌐 Python | 📅 2026-12-01 - Interact privately with your documents using the power of GPT, 100% privately, no data leaks
* [privateGPT](https://github.com/imartinez/privategpt?utm_source=tldrnewsletter) ⭐ 57,670 | 🐛 36 | 🌐 Python | 📅 2026-12-01 - Interact privately with your documents using the power of GPT, 100% privately, no data leaks
* [private-gpt](https://github.com/zylon-ai/private-gpt) ⭐ 57,670 | 🐛 36 | 🌐 Python | 📅 2026-12-01 - Interact with your documents using the power of GPT, 100% privately, no data leaks
* [open-code-review](https://github.com/alibaba/open-code-review) ⭐ 57,588 | 🐛 341 | 🌐 Go | 📅 2026-12-01 - Fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.
* [new-api](https://github.com/quantumnous/new-api) ⭐ 52,819 | 🐛 1,528 | 🌐 Go | 📅 2026-12-01 - AI模型接口管理与分发系统，支持将多种大模型转为统一格式调用，支持OpenAI、Claude等格式，可供个人或者企业内部管理与分发渠道使用，本项目基于One API二次开发。🍥 The next-generation LLM gateway and AI asset management system supports multiple languages.
* [codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp) ⭐ 49,412 | 🐛 581 | 🌐 C | 📅 2026-11-29 - High-performance code intelligence MCP server. Indexes codebases into a persistent knowledge graph — average repo in milliseconds. 158 languages, sub-ms queries, 99% fewer tokens. Single static binary, zero dependencies.
* [CowAgent](https://github.com/zhayujie/cowagent) ⭐ 48,157 | 🐛 64 | 🌐 Python | 📅 2026-12-01 - CowAgent (chatgpt-on-wechat) 是基于大模型的超级AI助理，能主动思考和任务规划、访问操作系统和外部资源、创造和执行Skills、通过长期记忆和知识库不断成长，比OpenClaw更轻量和便捷。同时支持微信、飞书、钉钉、企微、QQ、公众号、网页等接入，可选择OpenAI/Claude/Gemini/DeepSeek/ Qwen/GLM/Kimi/LinkAI，能处理文本、语音、图片和文件，可快速搭建个人AI助理和企业数字员工。
* [magpie](https://github.com/yetone/magpie) ⭐ 44,019 | 🐛 5,664 | 🌐 Go | 📅 2026-12-01 - Every agent's model. One place. Codex on DeepSeek, Claude Code on Kimi, from the menu bar.
* [ChatGLM-6B](https://github.com/thudm/chatglm-6b) ⭐ 40,826 | 🐛 608 | 🌐 Python | 📅 2024-06-27 - ChatGLM-6B：开源双语对话语言模型  | An Open Bilingual Dialogue Language Model
* [ChatTTS](https://github.com/2noise/chattts) ⭐ 40,052 | 🐛 60 | 🌐 Python | 📅 2026-04-10 - A generative speech model for daily dialogue.
* [dsp](https://github.com/stanfordnlp/dsp) ⭐ 39,327 | 🐛 870 | 🌐 Python | 📅 2026-11-29 - 𝗗𝗦𝗣: Demonstrate-Search-Predict. A framework for composing retrieval and language models for knowledge-intensive NLP.
* [tesseract.js](https://github.com/naptha/tesseract.js) ⭐ 38,880 | 🐛 67 | 🌐 JavaScript | 📅 2026-05-17 - Pure Javascript OCR for more than 100 Languages 📖🎉🖥
* [khoj](https://github.com/khoj-ai/khoj) ⭐ 38,308 | 🐛 181 | 🌐 Python | 📅 2026-08-02 - An AI copilot for your second brain. Search and chat with your personal knowledge base, online or offline
* [one-api](https://github.com/songquanpeng/one-api) ⭐ 37,497 | 🐛 1,043 | 🌐 JavaScript | 📅 2026-01-09 - OpenAI 接口管理 & 分发系统，支持 Azure、Anthropic Claude、Google PaLM 2、智谱 ChatGLM、百度文心一言、讯飞星火认知、阿里通义千问、360 智脑以及腾讯混元，可用于二次分发管理 key，仅单可执行文件，已打包好 Docker 镜像，一键部署，开箱即用. OpenAI key management & redistribution system, using a single API for all LLMs, and features an English UI.
* [SillyTavern](https://github.com/sillytavern/sillytavern) ⭐ 36,271 | 🐛 570 | 🌐 JavaScript | 📅 2026-11-22 - LLM Frontend for Power Users.
* [context-mode](https://github.com/mksglu/context-mode) ⭐ 34,646 | 🐛 13 | 🌐 JavaScript | 📅 2026-12-01 - Context window optimization for AI coding agents. Sandboxes tool output, 98% reduction. 15 platforms
* [openai-python](https://github.com/openai/openai-python) ⭐ 32,289 | 🐛 53 | 🌐 Python | 📅 2026-12-01 - The OpenAI Python library provides convenient access to the OpenAI API from applications written in the Python language.
* [openai-agents-python](https://github.com/openai/openai-agents-python) ⭐ 30,965 | 🐛 42 | 🌐 Python | 📅 2026-12-01 - A lightweight, powerful framework for multi-agent workflows
* [stanford\_alpaca](https://github.com/tatsu-lab/stanford_alpaca) ⭐ 30,213 | 🐛 186 | 🌐 Python | 📅 2024-07-17 - Code and documentation to train Stanford's Alpaca models, and generate the data.
* [stanford\_alpaca](https://github.com/tatsu-lab/stanford_alpaca#fine-tuning) ⭐ 30,213 | 🐛 186 | 🌐 Python | 📅 2024-07-17 - Code and documentation to train Stanford's Alpaca models, and generate the data.
* [FastGPT](https://github.com/labring/fastgpt) ⭐ 30,128 | 🐛 104 | 🌐 TypeScript | 📅 2026-12-01 - FastGPT is a knowledge-based platform built on the LLMs, offers a comprehensive suite of out-of-the-box capabilities such as data processing, RAG retrieval, and visual AI workflow orchestration, letting you easily develop and deploy complex question-answering systems without the need for extensive setup or configuration.
* [semantic-kernel](https://github.com/microsoft/semantic-kernel) ⭐ 28,820 | 🐛 424 | 🌐 C# | 📅 2026-12-01 - Integrate cutting-edge LLM technology quickly and easily into your apps
* [ai](https://github.com/vercel/ai) ⭐ 28,303 | 🐛 1,818 | 🌐 TypeScript | 📅 2026-12-01 - Build AI-powered applications with React, Svelte, Vue, and Solid
* [faster-whisper](https://github.com/systran/faster-whisper) ⭐ 27,145 | 🐛 34 | 🌐 Python | 📅 2026-11-25 - Faster Whisper transcription with CTranslate2
* [haystack](https://github.com/deepset-ai/haystack) ⭐ 27,141 | 🐛 185 | 🌐 Python | 📅 2026-12-01 - :mag: Haystack is an open source NLP framework to interact with your data using Transformer models and LLMs (GPT-4, ChatGPT and alike). Haystack offers production-ready tools to quickly build complex question answering, semantic search, text generation applications, and more.
* [gpt-2](https://github.com/openai/gpt-2) ⚠️ Archived - Code for the paper "Language Models are Unsupervised Multitask Learners"
* [opik](https://github.com/comet-ml/opik/) ⭐ 23,533 | 🐛 234 | 🌐 Java | 📅 2026-12-01 - Open-source end-to-end LLM Development Platform
* [MaxKB](https://github.com/1panel-dev/maxkb) ⭐ 23,238 | 🐛 25 | 🌐 Python | 📅 2026-12-01 - 🚀 基于大语言模型和 RAG 的知识库问答系统。开箱即用、模型中立、灵活编排，支持快速嵌入到第三方业务系统。
* [buzz](https://github.com/chidiwilliams/buzz) ⭐ 23,209 | 🐛 24 | 🌐 Python | 📅 2026-11-29 - Buzz transcribes and translates audio offline on your personal computer. Powered by OpenAI's Whisper.
* [screenpipe](https://github.com/screenpipe/screenpipe) ⭐ 22,619 | 🐛 28 | 🌐 Rust | 📅 2026-12-01 - YC (S26) | Record your screen 24/7 and plug into your agents. Local, private, secure. Connect to OpenClaw, Hermes agent and 100+ apps
* [dyad](https://github.com/dyad-sh/dyad) ⭐ 22,494 | 🐛 380 | 🌐 TypeScript | 📅 2026-12-01 - Bolt alternative 🌟 Star if you like it!
* [unilm](https://github.com/microsoft/unilm) ⭐ 22,251 | 🐛 691 | 🌐 Python | 📅 2026-09-21 - Large-scale Self-supervised Pre-training Across Tasks, Languages, and Modalities
* [localGPT](https://github.com/promtengineer/localgpt) ⭐ 22,185 | 🐛 22 | 🌐 Python | 📅 2026-08-26 - Chat with your documents on your local device using GPT models. No data leaves your device and 100% private.
* [guidance](https://github.com/microsoft/guidance) ⭐ 21,831 | 🐛 358 | 🌐 Jupyter Notebook | 📅 2026-05-21 - A guidance language for controlling large language models.
* [gpt-oss](https://github.com/openai/gpt-oss) ⭐ 20,574 | 🐛 177 | 🌐 Python | 📅 2026-10-29 - gpt-oss-120b and gpt-oss-20b are two open-weight language models by OpenAI
* [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/auto-claude-code-research-in-sleep) ⭐ 20,234 | 🐛 77 | 🌐 Python | 📅 2026-12-01 - ARIS ⚔️ (Auto-Research-In-Sleep) — Claude Code skills for autonomous ML research: cross-model review loops, idea discovery, and experiment automation via Codex MCP
* [ChatPaper](https://github.com/kaixindelele/chatpaper) ⭐ 20,041 | 🐛 84 | 🌐 Python | 📅 2026-03-02 - Use ChatGPT to summarize the arXiv papers. 全流程加速科研，利用chatgpt进行论文总结+润色+审稿+审稿回复
* [trl](https://github.com/lvwerra/trl) ⭐ 19,876 | 🐛 291 | 🌐 Python | 📅 2026-12-01 - Train transformer language models with reinforcement learning.
* [deepeval](https://github.com/confident-ai/deepeval) ⭐ 19,788 | 🐛 954 | 🌐 Python | 📅 2026-12-01 - The Evaluation Framework for LLMs
* [parlant](https://github.com/emcie-co/parlant) ⭐ 18,363 | 🐛 20 | 🌐 Python | 📅 2026-11-24 - The heavy-duty guidance framework for customer-facing LLM agents
* [rowboat](https://github.com/rowboatlabs/rowboat) ⭐ 18,339 | 🐛 248 | 🌐 TypeScript | 📅 2026-12-01 - AI-powered multi-agent builder
* [camel](https://github.com/lightaime/camel) ⭐ 18,086 | 🐛 695 | 🌐 Python | 📅 2026-11-30 - CAMEL: Communicative Agents for “Mind” Exploration of Large Scale Language Model Society
* [camel](https://github.com/lightaime/camel#data-hosted-on-hugging-face) ⭐ 18,086 | 🐛 695 | 🌐 Python | 📅 2026-11-30 - 🐫 CAMEL: Communicative Agents for “Mind” Exploration of Large Scale Language Model Society
* [agentic](https://github.com/transitive-bullshit/agentic) ⚠️ Archived - AI agent stdlib that works with any LLM and TypeScript AI SDK.
* [memori](https://github.com/gibsonai/memori) ⭐ 17,838 | 🐛 62 | 🌐 Python | 📅 2026-10-03 - Open-Source Memory Engine for LLMs, AI Agents & Multi-Agent Systems
* [SuperAGI](https://github.com/transformeroptimus/superagi) ⭐ 17,755 | 🐛 271 | 🌐 Python | 📅 2025-01-22 - <⚡️> SuperAGI - A dev-first open source autonomous AI agent framework. Enabling developers to build, manage & run useful autonomous agents quickly and reliably.
* [PentestGPT](https://github.com/greydgl/pentestgpt) ⭐ 16,692 | 🐛 109 | 🌐 Python | 📅 2026-07-14 - A GPT-empowered penetration testing tool
* [gpt-3](https://github.com/openai/gpt-3) ⚠️ Archived - GPT-3: Language Models are Few-Shot Learners
* [Easydict](https://github.com/tisfeng/easydict) ⭐ 15,494 | 🐛 215 | 🌐 Swift | 📅 2026-11-30 - 一个简洁优雅的词典翻译 macOS App。开箱即用，支持离线 OCR 识别，支持有道词典，🍎 苹果系统词典，🍎 苹果系统翻译，ChatGPT，DeepL，Google，Bing，百度和火山翻译。A concise and elegant Dictionary and Translator macOS App for looking up words and translating text.
* [E2B](https://github.com/e2b-dev/e2b) ⭐ 15,085 | 🐛 136 | 🌐 Python | 📅 2026-11-30 - Secure open source cloud runtime for AI apps & AI agents
* [RWKV-LM](https://github.com/blinkdl/rwkv-lm) ⭐ 14,795 | 🐛 159 | 🌐 Python | 📅 2026-11-04 - RWKV is an RNN with transformer-level LLM performance. It can be directly trained like a GPT (parallelizable). So it's combining the best of RNN and transformer - great performance, fast inference, saves VRAM, fast training, "infinite" ctx\_len, and free sentence embedding.
* [instructor](https://github.com/jxnl/instructor) ⭐ 14,158 | 🐛 101 | 🌐 Python | 📅 2026-11-30 - structured outputs for llms
* [instructor](https://github.com/instructor-ai/instructor) ⭐ 14,158 | 🐛 101 | 🌐 Python | 📅 2026-11-30 - structured outputs for llms
* [instructor](https://github.com/567-labs/instructor) ⭐ 14,158 | 🐛 101 | 🌐 Python | 📅 2026-11-30 - structured outputs for llms
* [EverOS](https://github.com/evermind-ai/everos) ⭐ 14,035 | 🐛 58 | 🌐 Python | 📅 2026-12-01 - Self-evolving memory across Agent and platform. The one portable memory layer for every agent they use - Claude Code, Codex, OpenClaw, Hermes, and more
* [gorilla](https://github.com/shishirpatil/gorilla) ⭐ 13,086 | 🐛 312 | 🌐 Python | 📅 2026-10-17 - Gorilla: An API store for LLMs
* [llm](https://github.com/simonw/llm) ⭐ 12,874 | 🐛 834 | 🌐 Python | 📅 2026-11-25 - Access large language models from the command-line
* [OpenLLM](https://github.com/bentoml/openllm) ⭐ 12,617 | 🐛 26 | 🌐 Python | 📅 2026-11-23 - Operating LLMs in production
* [MemOS](https://github.com/memtensor/memos) ⭐ 12,551 | 🐛 110 | 🌐 TypeScript | 📅 2026-12-01 - Self-evolving memory OS for LLM & AI Agents: ultra-persistent memory, hybrid-retrieval, and cross-task skill reuse, with 35.24% token savings
* [LLMSurvey](https://github.com/rucaibox/llmsurvey) ⭐ 12,235 | 🐛 30 | 🌐 Python | 📅 2025-03-11 - The official GitHub page for the survey paper "A Survey of Large Language Models".
* [developer](https://github.com/smol-ai/developer) ⭐ 12,162 | 🐛 90 | 🌐 Python | 📅 2024-04-07 - with 100k context windows on the way, it's now feasible for every dev to have their own smol developer
* [MiniCPM](https://github.com/openbmb/minicpm) ⭐ 11,951 | 🐛 25 | 🌐 Jupyter Notebook | 📅 2026-11-09 - MiniCPM3-4B：An edge-side LLM that surpasses GPT-3.5-Turbo.
* [h2ogpt](https://github.com/h2oai/h2ogpt) ⚠️ Archived - Come join the movement to make the world's best open source GPT led by H2O.ai
* [Transformers-Tutorials](https://github.com/nielsrogge/transformers-tutorials) ⭐ 11,789 | 🐛 314 | 🌐 Jupyter Notebook | 📅 2026-09-17 - This repository contains demos I made with the Transformers library by HuggingFace.
* [omnigent](https://github.com/omnigent-ai/omnigent) ⭐ 11,619 | 🐛 2,619 | 🌐 Python | 📅 2026-12-01 - Omnigent is an open-source AI agent framework and meta-harness: orchestrate Claude Code, Codex, Cursor, Pi, and custom agents — swap harnesses without rewriting, enforce policies and sandboxing, and collaborate in real time from any device.
* [open-swe](https://github.com/langchain-ai/open-swe) ⭐ 11,278 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - An Open-Source Asynchronous Coding Agent
* [LAVIS](https://github.com/salesforce/lavis) ⚠️ Archived - LAVIS - A One-stop Library for Language-Vision Intelligence
* [TEN-Agent](https://github.com/ten-framework/ten-agent) ⭐ 11,250 | 🐛 276 | 🌐 Python | 📅 2026-11-30 - TEN Agent is the world’s first real-time multimodal agent integrated with the OpenAI Realtime API, RTC, and features weather checks, web search, vision, and RAG capabilities.
* [qlora](https://github.com/artidoro/qlora) ⭐ 11,077 | 🐛 210 | 🌐 Jupyter Notebook | 📅 2024-06-10 - QLoRA: Efficient Finetuning of Quantized LLMs
* [voltagent](https://github.com/voltagent/voltagent) ⭐ 11,028 | 🐛 201 | 🌐 TypeScript | 📅 2026-11-06 - Open Source TypeScript AI Agent Framework with built-in LLM Observability
* [cindy](https://github.com/makecindy/cindy) ⭐ 10,858 | 🐛 4,376 | 🌐 TypeScript | 📅 2026-12-01 - Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
* [petals](https://github.com/bigscience-workshop/petals) ⭐ 10,738 | 🐛 115 | 🌐 Python | 📅 2024-09-07 - 🌸 Run 100B+ language models at home, BitTorrent-style. Fine-tuning and inference up to 10x faster than offloading
* [failproofai](https://github.com/failproofai/failproofai) ⭐ 10,484 | 🐛 77 | 🌐 TypeScript | 📅 2026-12-01 - Observability and enforcement for AI agent harnesses. Capture every run and runtime reliability with policy enforcement.
* [InternVL](https://github.com/opengvlab/internvl) ⭐ 10,172 | 🐛 319 | 🌐 Python | 📅 2025-09-22 - \[CVPR 2024 Oral] InternVL Family: A Pioneering Open-Source Alternative to GPT-4V.  接近GPT-4V表现的可商用开源模型
* [bifrost](https://github.com/maximhq/bifrost) ⭐ 10,135 | 🐛 1,683 | 🌐 Go | 📅 2026-12-01 - Open-source, high-performance AI gateway that works as your LLM gateway, MCP gateway and agent gateway. One OpenAI-compatible API for 10,000+ models, with failover, load balancing, semantic caching, virtual keys, budgets and MCP Code Mode. Works with any SDK or agent and adds under 200µs of overhead at 5k RPS.
* [alpaca.cpp](https://github.com/antimatter15/alpaca.cpp) ⭐ 10,092 | 🐛 133 | 🌐 C | 📅 2023-04-19 - Locally run an Instruction-Tuned Chat-Style LLM
* [bilingual\_book\_maker](https://github.com/yihong0618/bilingual_book_maker) ⭐ 9,964 | 🐛 109 | 🌐 Python | 📅 2026-11-27 - Make bilingual epub books Using AI translate
* [Bob](https://github.com/ripperhe/bob) ⭐ 9,762 | 🐛 108 | 📅 2025-12-30 - Bob 是一款 macOS 平台的翻译和 OCR 软件。
* [gentle-ai](https://github.com/gentleman-programming/gentle-ai) ⭐ 9,689 | 🐛 300 | 🌐 Go | 📅 2026-12-01 - Gentle-AI configures the AI coding agents you already use: Claude Code, Cursor, OpenCode, Codex, Pi, and more. Choose persistent memory, Spec-Driven Development, curated skills, MCP servers, personas, and optional bounded review. Open source, no agent lock-in.
* [inference](https://github.com/xorbitsai/inference) ⭐ 9,686 | 🐛 45 | 🌐 Python | 📅 2026-12-01 - Replace OpenAI GPT with another LLM in your app by changing a single line of code. Xinference gives you the freedom to use any LLM you need. With Xinference, you're empowered to run inference with any open-source language models, speech recognition models, and multimodal models, whether in the cloud, on-premises, or even on your laptop.
* [phonebox](https://github.com/ersinkoc/phonebox) ⭐ 9,641 | 🐛 28 | 🌐 JavaScript | 📅 2026-12-01 - Turn an old Android phone into a customizable desk panel and touch control deck for Windows, Linux and macOS. 124 widgets and 30 templates for system stats, AI coding, media and automation, in 13 languages. USB or paired Wi-Fi. No cloud required.
* [WizardLM](https://github.com/nlpxucan/wizardlm) ⭐ 9,470 | 🐛 167 | 🌐 Python | 📅 2025-06-07 - Family of instruction-following LLMs powered by Evol-Instruct: WizardLM, WizardCoder
* [chatnio](https://github.com/zmh-program/chatnio) ⭐ 9,341 | 🐛 49 | 🌐 TypeScript | 📅 2026-03-12 - 📚 document of Zh-Website project (using vitepress)
* [FlexGen](https://github.com/fminference/flexgen) ⚠️ Archived - Running large language models on a single GPU for throughput-oriented scenarios.
* [rikkahub](https://github.com/rikkahub/rikkahub) ⭐ 9,319 | 🐛 309 | 🌐 Kotlin | 📅 2026-12-01 - RikkaHub is a Android APP that supports for multiple LLM providers.
* [jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) ⭐ 8,560 | 🐛 33 | 🌐 Kotlin | 📅 2026-11-05 - 飞书里读懂对方、给出候选回复、一键填入输入框，发不发由你。非侵入，只读屏幕，不 hook 不改包。
* [deep-searcher](https://github.com/zilliztech/deep-searcher) ⭐ 8,409 | 🐛 66 | 🌐 Python | 📅 2026-09-22 - Deep Research Alternative to Reason on Private Data in Python
* [osaurus](https://github.com/osaurus-ai/osaurus) ⭐ 8,233 | 🐛 242 | 🌐 Swift | 📅 2026-12-01 - AI edge infrastructure for macOS. Run local or cloud models, share tools across apps via MCP, and power AI workflows with a native, always-on runtime.
* [azure-search-openai-demo](https://github.com/azure-samples/azure-search-openai-demo) ⭐ 7,813 | 🐛 533 | 🌐 Python | 📅 2026-11-26 - A sample app for the Retrieval-Augmented Generation pattern running in Azure, using Azure Cognitive Search for retrieval and Azure OpenAI large language models  to power ChatGPT-style and Q\&A experiences.
* [guardrails](https://github.com/shreyar/guardrails) ⭐ 7,657 | 🐛 61 | 🌐 Python | 📅 2026-12-01 - Adding guardrails to large language models.
* [guardrails](https://github.com/guardrails-ai/guardrails) ⭐ 7,657 | 🐛 61 | 🌐 Python | 📅 2026-12-01 - Adding guardrails to large language models.
* [GLM-130B](https://github.com/thudm/glm-130b) ⭐ 7,643 | 🐛 123 | 🌐 Python | 📅 2023-07-25 - GLM-130B: An Open Bilingual Pre-Trained Model (ICLR 2023)
* [Dayflow](https://github.com/jerryzliu/dayflow) ⭐ 7,521 | 🐛 118 | 🌐 Swift | 📅 2026-11-23 - Generate a timeline of your day, automatically
* [Voyager](https://github.com/minedojo/voyager) ⭐ 7,353 | 🐛 7 | 🌐 JavaScript | 📅 2024-04-03 - An Open-Ended Embodied Agent with Large Language Models
* [open-multi-agent](https://github.com/jackchen-me/open-multi-agent) ⭐ 7,089 | 🐛 24 | 🌐 TypeScript | 📅 2026-11-27 - TypeScript multi-agent framework — one runTeam() call from goal to result. Auto task decomposition, parallel execution. 3 dependencies, deploys anywhere Node.js runs.
* [open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) ⭐ 7,089 | 🐛 24 | 🌐 TypeScript | 📅 2026-11-27 - Self-hosted TypeScript agent runtime with durable approvals and verifiable run records. Own it, approve it, audit it.
* [gpt-migrate](https://github.com/0xpayne/gpt-migrate) ⭐ 6,961 | 🐛 25 | 🌐 Python | 📅 2024-09-17 - Easily migrate your codebase from one framework or language to another.
* [AppAgent](https://github.com/mnotgod96/appagent) ⭐ 6,927 | 🐛 103 | 🌐 Python | 📅 2025-03-19 - AppAgent: Multimodal Agents as Smartphone Users, an LLM-based multimodal agent framework designed to operate smartphone apps.
* [AppAgent](https://github.com/tencentqqgylab/appagent) ⭐ 6,927 | 🐛 103 | 🌐 Python | 📅 2025-03-19 - AppAgent: Multimodal Agents as Smartphone Users, an LLM-based multimodal agent framework designed to operate smartphone apps.
* [superagent](https://github.com/superagent-ai/superagent) ⭐ 6,897 | 🐛 21 | 🌐 TypeScript | 📅 2026-08-25 - The runtime firewall for AI, blocks LLM vulnerabilities in real time.
* [ClawRouter](https://github.com/blockrunai/clawrouter) ⭐ 6,672 | 🐛 7 | 🌐 TypeScript | 📅 2026-12-01 - Smart LLM router — save 78% on inference costs. 30+ models, one wallet, x402 micropayments.
* [AiNiee-chatgpt](https://github.com/nekoparapa/ainiee-chatgpt) ⭐ 6,561 | 🐛 24 | 🌐 Python | 📅 2026-11-17 - 一款基于【mtool】或【Translator++】，chatgpt自动批量翻译工具，主要是用来翻译各种RPG游戏。
* [chinese-llm-benchmark](https://github.com/jeinlee1991/chinese-llm-benchmark) ⭐ 6,538 | 🐛 18 | 📅 2026-11-27 - chatglm6b 等开源大模型，多维度能力评测。不仅提供能力评分排行榜，也提供所有模型的原始输出结果！
* [RWKV-Runner](https://github.com/josstorer/rwkv-runner) ⭐ 6,506 | 🐛 182 | 🌐 TypeScript | 📅 2026-11-02 - A RWKV management and startup tool, full automation, only 8MB. And provides an interface compatible with the OpenAI API. RWKV is a large language model that is fully open source and available for commercial use.
* [FasterTransformer](https://github.com/nvidia/fastertransformer) ⭐ 6,461 | 🐛 288 | 🌐 C++ | 📅 2024-03-27 - Transformer related optimization, including BERT, GPT
* [Raven](https://github.com/evermind-ai/raven) ⭐ 6,383 | 🐛 61 | 🌐 Python | 📅 2026-12-01 - The memory-first, self-improving agent harness built on EverOS, with MiroThinker-powered deep research and reasoning.
* [atomic-agents](https://github.com/brainblend-ai/atomic-agents) ⭐ 6,350 | 🐛 24 | 🌐 Python | 📅 2026-11-22 - Building AI agents, atomically
* [PySpur](https://github.com/pyspur-dev/pyspur) ⭐ 5,808 | 🐛 45 | 🌐 TypeScript | 📅 2026-06-29 - Graph-Based Editor for LLM Workflows
* [ToolBench](https://github.com/openbmb/toolbench) ⭐ 5,775 | 🐛 170 | 🌐 Python | 📅 2025-05-21 - An open platform for training, serving, and evaluating large language model for tool learning.
* [UltraRAG](https://github.com/openbmb/ultrarag) ⭐ 5,761 | 🐛 29 | 🌐 Python | 📅 2026-12-01 - #Less Code, #Lower Barrier, #Faster Deployment！MCP-based low-code RAG framework, enabling researchers to build complex pipelines to creative innovation.
* [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) ⭐ 5,725 | 🐛 22 | 🌐 Swift | 📅 2026-12-01 - Let an AI model use a real iPhone with a $7 ESP32: AirPlay eyes, USB HID hands, any OpenAI-compatible vision model. No Mac, no developer account, no jailbreak.
* [llm-viz](https://github.com/bbycroft/llm-viz) ⭐ 5,605 | 🐛 14 | 🌐 TypeScript | 📅 2026-08-10 - 3D Visualization of an GPT-style LLM
* [MineContext](https://github.com/volcengine/minecontext) ⭐ 5,558 | 🐛 135 | 🌐 Python | 📅 2026-05-07 - MineContext is your proactive context-aware AI partner（Context-Engineering+ChatGPT Pulse）
* [openchat](https://github.com/imoneoi/openchat) ⭐ 5,475 | 🐛 137 | 🌐 Python | 📅 2024-09-13 - OpenChat: Less is More for Open-source Models
* [sparrow](https://github.com/katanaml/sparrow) ⭐ 5,234 | 🐛 0 | 🌐 Python | 📅 2026-11-26 - Data extraction from documents with ML
* [h2o-llmstudio](https://github.com/h2oai/h2o-llmstudio) ⭐ 5,203 | 🐛 29 | 🌐 Python | 📅 2026-11-23 - H2O LLM Studio - a framework and no-code GUI for fine-tuning LLMs
* [CodeGen](https://github.com/salesforce/codegen) ⭐ 5,182 | 🐛 48 | 🌐 Python | 📅 2026-06-02 - CodeGen is a family of open-source model for program synthesis. Trained on TPU-v4. Competitive with OpenAI Codex.
* [AutoGPTQ](https://github.com/panqiwei/autogptq) ⚠️ Archived - An easy-to-use LLMs quantization package with user-friendly apis, based on GPTQ algorithm.
* [marqo](https://github.com/marqo-ai/marqo) ⚠️ Archived - Vector search for humans. Also available on cloud - cloud.marqo.ai
* [trlx](https://github.com/carperai/trlx) ⭐ 4,755 | 🐛 102 | 🌐 Python | 📅 2024-01-08 - A repo for distributed training of language models with Reinforcement Learning via Human Feedback (RLHF)
* [rivet](https://github.com/ironclad/rivet) ⭐ 4,740 | 🐛 111 | 🌐 TypeScript | 📅 2026-08-26 - The open-source visual AI programming environment and TypeScript library
* [deep-research](https://github.com/u14app/deep-research) ⭐ 4,689 | 🐛 45 | 🌐 JavaScript | 📅 2026-06-18 - Use any LLMs (Large Language Models) for Deep Research.
* [self-instruct](https://github.com/yizhongw/self-instruct) ⭐ 4,617 | 🐛 13 | 🌐 Python | 📅 2023-03-27 - Aligning pretrained language models with instruction data generated by themselves.
* [OpenMemory](https://github.com/caviraoss/openmemory) ⭐ 4,603 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-01 - Add long-term memory to any AI in minutes. Self-hosted, open, and framework-free.
* [ruby\_llm](https://github.com/crmne/ruby_llm) ⭐ 4,526 | 🐛 68 | 🌐 Ruby | 📅 2026-12-01 - A delightful Ruby way to work with AI. No configuration madness, no complex callbacks, no handler hell – just beautiful, expressive Ruby code.
* [VLMEvalKit](https://github.com/open-compass/vlmevalkit) ⭐ 4,511 | 🐛 350 | 🌐 Python | 📅 2026-11-30 - Open-source evaluation toolkit of large vision-language models (LVLMs), support GPT-4v, Gemini, QwenVLPlus, 30+ HF models, 15+ benchmarks
* [BioGPT](https://github.com/microsoft/biogpt) ⚠️ Archived - microsoft research has released biogpt, a large language model trained on biomedical research literature. the model achieves better-than-human performance on answering questions from the biomedical literature, as evaluated on pubmedqa. the code for the …
* [Data-Science-Roadmap](https://github.com/moataz-elmesmary/data-science-roadmap) ⭐ 4,436 | 🐛 2 | 📅 2025-12-06 - Data Science Roadmap from A to Z
* [GraphGPT](https://github.com/varunshenoy/graphgpt) ⭐ 4,421 | 🐛 24 | 🌐 JavaScript | 📅 2024-05-10 - Extrapolating knowledge graphs from unstructured text using GPT-3 🕵️‍♂️
* [GPT-4-LLM](https://github.com/instruction-tuning-with-gpt-4/gpt-4-llm) ⭐ 4,329 | 🐛 13 | 🌐 HTML | 📅 2023-06-11 - nice summary of our "instruction tuning with gpt-4!" @omarsar0  generated instruction-following & feedback data is released, leading to superior self-instruct llms. stay tuned while we are pushing more into the github repo.
* [MNBVC](https://github.com/esbatmop/mnbvc) ⭐ 4,318 | 🐛 22 | 📅 2026-10-25 - MNBVC(Massive Never-ending BT Vast Chinese corpus)超大规模中文语料集。对标chatGPT训练的40T数据。MNBVC数据集不但包括主流文化，也包括各个小众文化甚至火星文的数据。MNBVC数据集包括新闻、作文、小说、书籍、杂志、论文、台词、帖子、wiki、古诗、歌词、商品介绍、笑话、糗事、聊天记录等一切形式的纯文本中文数据。
* [llm-numbers](https://github.com/ray-project/llm-numbers) ⭐ 4,312 | 🐛 10 | 📅 2024-01-16 - Numbers every LLM developer should know
* [lmql](https://github.com/eth-sri/lmql) ⭐ 4,229 | 🐛 122 | 🌐 Python | 📅 2025-05-22 - A language for constraint-guided and efficient LLM programming.
* [ai-code-translator](https://github.com/mckaywrigley/ai-code-translator) ⭐ 4,157 | 🐛 24 | 🌐 TypeScript | 📅 2023-12-21 - Use AI to translate code from one language to another.
* [TransformerLens](https://github.com/neelnanda-io/transformerlens) ⭐ 4,120 | 🐛 21 | 🌐 Python | 📅 2026-11-30 - A library for mechanistic interpretability of GPT-style language models
* [TransformerLens](https://github.com/transformerlensorg/transformerlens) ⭐ 4,120 | 🐛 21 | 🌐 Python | 📅 2026-11-30 - A library for mechanistic interpretability of GPT-style language models
* [oracle](https://github.com/steipete/oracle) ⭐ 4,080 | 🐛 12 | 🌐 TypeScript | 📅 2026-11-27 - Ask the oracle when you're stuck. Invoke GPT-5 Pro with a custom context and files.
* [Baichuan2](https://github.com/baichuan-inc/baichuan2) ⭐ 4,068 | 🐛 282 | 🌐 Python | 📅 2024-11-08 - A series of large language models developed by Baichuan Intelligent Technology
* [nixtla](https://github.com/nixtla/nixtla) ⭐ 4,053 | 🐛 71 | 🌐 Jupyter Notebook | 📅 2026-12-01 - TimeGPT-1: production ready pre-trained Time Series Foundation Model  for forecasting and anomaly detection. Generative pretrained transformer for time series trained on over 100B data points. It's capable of accurately predicting various domains such as retail, electricity, finance, and IoT with just a few lines of code 🚀.
* [cascadeflow](https://github.com/lemony-ai/cascadeflow) ⭐ 3,920 | 🐛 17 | 🌐 Python | 📅 2026-09-25 - Smart AI model cascading for cost optimization
* [ClaraVerse](https://github.com/claraverse-space/claraverse) ⭐ 3,896 | 🐛 10 | 🌐 TypeScript | 📅 2026-08-03 - Claraverse is a opesource privacy focused ecosystem to replace ChatGPT, Claude, N8N, ImageGen with your own hosted llm, keys and compute. With desktop, IOS, Android Apps.
* [AgentBench](https://github.com/thudm/agentbench) ⭐ 3,837 | 🐛 81 | 🌐 Python | 📅 2026-02-08 - A Comprehensive Benchmark to Evaluate LLMs as Agents
* [Switchyard](https://github.com/nvidia-nemo/switchyard) ⭐ 3,800 | 🐛 145 | 🌐 Rust | 📅 2026-12-01 - Switchyard lets LLM applications route traffic across models and providers while preserving native OpenAI and Anthropic API compatibility - enabling flexible model selection, benchmarking, and cost/performance optimization.
* [FastDeploy](https://github.com/paddlepaddle/fastdeploy) ⭐ 3,727 | 🐛 590 | 🌐 Python | 📅 2026-09-24 - High-performance Inference and Deployment Toolkit for LLMs and VLMs based on PaddlePaddle
* [Acontext](https://github.com/memodb-io/acontext) ⚠️ Archived - One Place for Agents to Store, Observe, and Learn. Context Data Platform for Self-learning Agents, designed to simplify context engineering and improve agent reliability and task success rates.
* [llm-for-zotero](https://github.com/yilewang/llm-for-zotero) ⭐ 3,676 | 🐛 229 | 🌐 TypeScript | 📅 2026-11-30 - A research agent system deeply rooted in your own Zotero library.
* [document.ai](https://github.com/ganymedenil/document.ai) ⭐ 3,664 | 🐛 0 | 🌐 Python | 📅 2026-11-16 - 基于向量数据库与GPT3.5的通用本地知识库方案(A universal local knowledge base solution based on vector database and GPT3.5)
* [surf](https://github.com/deta/surf) ⭐ 3,659 | 🐛 37 | 🌐 TypeScript | 📅 2026-08-24 - Personal AI Notebooks. Organize files & webpages and generate notes from them. Open source, local & open data, open model choice (incl. local).
* [NExT-GPT](https://github.com/next-gpt/next-gpt) ⭐ 3,630 | 🐛 81 | 🌐 Python | 📅 2025-05-13 - Code and models for NExT-GPT: Any-to-Any Multimodal Large Language Model
* [chart-gpt](https://github.com/whoiskatrin/chart-gpt) ⭐ 3,573 | 🐛 12 | 🌐 TypeScript | 📅 2025-06-16 - AI tool to build charts based on text input
* [scikit-llm](https://github.com/iryna-kondr/scikit-llm) ⭐ 3,543 | 🐛 20 | 🌐 Python | 📅 2026-11-01 - Seamlessly integrate powerful language models like ChatGPT into scikit-learn for enhanced text analysis tasks.
* [scikit-llm](https://github.com/beastbyteai/scikit-llm) ⭐ 3,543 | 🐛 20 | 🌐 Python | 📅 2026-11-01 - Seamlessly integrate LLMs into scikit-learn.
* [refact](https://github.com/smallcloudai/refact) ⚠️ Archived - WebUI for Fine-Tuning and Self-hosting of Open-Source Large Language Models for Coding
* [chatgpt-clone](https://github.com/xtekky/chatgpt-clone) ⭐ 3,489 | 🐛 63 | 🌐 Python | 📅 2024-05-22 - ChatGPT interface with better UI
* [Otter](https://github.com/luodian/otter) ⭐ 3,439 | 🐛 65 | 🌐 Python | 📅 2024-03-05 - 🦦 Otter, a multi-modal model based on OpenFlamingo (open-sourced version of DeepMind's Flamingo), trained on MIMIC-IT and showcasing improved instruction-following and in-context learning ability.
* [vault-ai](https://github.com/pashpashpash/vault-ai) ⭐ 3,382 | 🐛 49 | 🌐 JavaScript | 📅 2025-07-08 - OP Vault ChatGPT: Give ChatGPT long-term memory using the OP Stack (OpenAI + Pinecone Vector Database). Upload your own custom knowledge base files (PDF, txt, etc) using a simple React frontend.
* [manga-translator-ui](https://github.com/hgmzhn/manga-translator-ui) ⭐ 3,346 | 🐛 23 | 🌐 Python | 📅 2026-11-26 - 一款开源的漫画翻译工具，基于 manga-image-translator 核心引擎开发。支持日漫、韩漫、美漫的自动翻译，提供 5 种翻译引擎（包括 OpenAI、Gemini 等 AI 翻译），内置可视化编辑器可自由调整文本框和样式。一键安装脚本支持自动配置环境和更新，打包版本开箱即用。如果这个项目对你有帮助，欢迎给个 ⭐ Star 支持！
* [cortex](https://github.com/cortex-docs/cortex) ⭐ 3,284 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-06 - Cortex - Generates interactive API documentation, typed SDKs, and MCP servers from OpenAPI, AsyncAPI, GraphQL, gRPC, OpenRPC, and Markdown.
* [gptscript](https://github.com/gptscript-ai/gptscript) ⚠️ Archived - Natural Language Programming
* [BIG-bench](https://github.com/google/big-bench) ⚠️ Archived - Beyond the Imitation Game collaborative benchmark for measuring and extrapolating the capabilities of language models
* [Auto-Company](https://github.com/maxmiksa/auto-company) ⭐ 3,225 | 🐛 0 | 🌐 Python | 📅 2026-11-30 - An auto-company works for 24/7 on your own PC - Windows/Linux/macOS.
* [deepwiki-rs](https://github.com/sopaco/deepwiki-rs) ⭐ 3,179 | 🐛 2 | 🌐 Rust | 📅 2026-11-15 - ​AI-Powered open-source deepwiki generator​ built with Rust – Transform your codebase into professional architecture documentation in minutes
* [DeepCamera](https://github.com/sharpai/deepcamera) ⭐ 3,151 | 🐛 18 | 🌐 JavaScript | 📅 2026-09-17 - Open-Source AI Camera Skills Platform, AI NVR & CCTV Surveillance. Local VLM video analysis with Qwen, DeepSeek, SmolVLM, LLaVA, MiniMax. LLM-powered agentic security camera agent — watches, understands, remembers & guards your home via Telegram, Discord or Slack. Pluggable AI skills. OpenAI, Google, Anthropic or local AI. Runs on Mac Mini & AI PC.
* [langui](https://github.com/langbaseinc/langui) ⭐ 3,143 | 🐛 6 | 🌐 HTML | 📅 2024-07-10 - UI for your AI. Open Source Tailwind components tailored for your GPT, generative AI, and LLM projects.
* [rust-bert](https://github.com/guillaume-be/rust-bert) ⭐ 3,095 | 🐛 75 | 🌐 Rust | 📅 2026-01-13 - Rust native ready-to-use NLP pipelines and transformer-based models (BERT, DistilBERT, GPT2,...)
* [markstream-vue](https://github.com/simon-he95/markstream-vue) ⭐ 3,063 | 🐛 0 | 🌐 Vue | 📅 2026-11-27 - Multi-framework streaming Markdown renderers for AI apps: Vue/Nuxt, React/Next.js, Svelte, and Angular, with Mermaid, KaTeX, Shiki, Monaco, safe HTML, and low-jitter updates.
* [VideoPipe](https://github.com/sherlockchou86/videopipe) ⭐ 3,001 | 🐛 5 | 🌐 C++ | 📅 2026-02-25 - A cross-platform video structuring (video analysis) framework. If you find it helpful, please give it a star: )  跨平台的视频结构化（视频分析）框架，觉得有帮助的请给个星星 : )
* [minds](https://github.com/dosco/minds) ⭐ 2,999 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-01 - MindsJS - Build AI powered workflows easily
* [ax](https://github.com/ax-llm/ax) ⭐ 2,999 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-01 - The unofficial DSPy framework. Build LLM powered Agents and "Agentic workflows" based on the Stanford DSP paper.
* [databerry](https://github.com/gmpetrov/databerry) ⭐ 2,954 | 🐛 164 | 📅 2024-06-17 - The no-code platform for building custom LLM Agents
* [LLMZoo](https://github.com/freedomintelligence/llmzoo) ⭐ 2,932 | 🐛 26 | 🌐 Python | 📅 2023-11-26 - ⚡LLM Zoo is a project that provides data, models, and evaluation benchmark for large language models.⚡
* [backend-GPT](https://github.com/theappletucker/backend-gpt) ⭐ 2,932 | 🐛 7 | 🌐 JavaScript | 📅 2023-06-26 - 6/ "gpt is all you need for the backend" : use an llm to help you write a backendwired: llm is the backendinspiring project from a recent scale hackathon. the llm backend takes state as json blob and modifies it based on... english description.
* [paperless-gpt](https://github.com/icereed/paperless-gpt) ⭐ 2,863 | 🐛 224 | 🌐 Go | 📅 2026-11-30 - Use LLMs and LLM Vision (OCR) to handle paperless-ngx - Document Digitalization powered by AI
* [datachain](https://github.com/datachain-ai/datachain) ⭐ 2,832 | 🐛 141 | 🌐 Python | 📅 2026-12-01 - Data Memory: the operational data context layer for AI agents - typed, versioned datasets over images, video, docs and tables
* [SalesGPT](https://github.com/filip-michalsky/salesgpt) ⭐ 2,831 | 🐛 60 | 🌐 HTML | 📅 2024-09-17 - Context-aware AI Sales Agent to automate sales outreach.
* [FreedomGPT](https://github.com/ohmplatform/freedomgpt) ⭐ 2,676 | 🐛 76 | 🌐 TypeScript | 📅 2024-06-13 - This codebase is for a React and Electron-based app that executes the FreedomGPT LLM locally (offline and private) on Mac and Windows using a chat-based interface (based on Alpaca Lora)
* [hcaptcha-challenger](https://github.com/qin2dim/hcaptcha-challenger) ⭐ 2,597 | 🐛 43 | 🌐 Python | 📅 2026-11-17 - 🥂 Gracefully face hCaptcha challenge with multimodal large language model.
* [griptape](https://github.com/griptape-ai/griptape) ⭐ 2,593 | 🐛 156 | 🌐 Python | 📅 2026-11-30 - Modular Python framework for AI agents and workflows with chain-of-thought reasoning, tools, and memory.
* [agent-teams-ai](https://github.com/777genius/agent-teams-ai) ⭐ 2,593 | 🐛 52 | 🌐 TypeScript | 📅 2026-12-01 - You're the CTO, agents are your team. They handle tasks on their own, message each other, and review each other's work. You just watch the kanban board and give high-level commands. Codex/Claude/OpenCode(200+ models). Build your AI company.
* [ossinsight](https://github.com/pingcap/ossinsight) ⭐ 2,535 | 🐛 52 | 🌐 TypeScript | 📅 2026-11-29 - Analysis, Comparison, Trends, Rankings of Open Source Software, you can also get insight from more than 7 billion with natural language (powered by OpenAI). Follow us on Twitter: <https://twitter.com/ossinsight>
* [lamini](https://github.com/lamini-ai/lamini) ⭐ 2,526 | 🐛 6 | 🌐 Python | 📅 2025-04-07 - Today:🎉Hosted data generator for training LLMs like ChatGPT 🎉An open-source LLM, trained on the generated data with the Lamini engine 👉Early access waitlist to full training, incl. enterprise VPC etc.
* [agency-orchestrator](https://github.com/jnmetacode/agency-orchestrator) ⭐ 2,517 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-01 - 🚀 One sentence → multi-AI-role collaboration → complete plan in minutes. Built on the agency-agents role library (216+ experts), zero-code YAML, web Studio + desktop app, 10 LLM providers (7 free). 基于 agency-agents 专家库，一句话调度多个 AI 专家自动协作，几分钟交付完整方案。
* [code-interpreter](https://github.com/e2b-dev/code-interpreter) ⭐ 2,433 | 🐛 25 | 🌐 Python | 📅 2026-11-25 - Python & JS/TS SDK for running AI-generated code/code interpreting in your AI app
* [prism](https://github.com/echolabsdev/prism) ⭐ 2,430 | 🐛 82 | 🌐 PHP | 📅 2026-11-07 - A unified interface for working with LLMs in Laravel
* [prism](https://github.com/prism-php/prism) ⭐ 2,430 | 🐛 82 | 🌐 PHP | 📅 2026-11-07 - A unified interface for working with LLMs in Laravel
* [OpenAGI](https://github.com/agiresearch/openagi) ⭐ 2,291 | 🐛 10 | 🌐 Python | 📅 2024-11-28 - OpenAGI: When LLM Meets Domain Experts
* [any-llm](https://github.com/mozilla-ai/any-llm) ⭐ 2,269 | 🐛 47 | 🌐 Python | 📅 2026-12-01 - Communicate with an LLM provider using a single interface
* [openai-edge-tts](https://github.com/travisvn/openai-edge-tts) ⭐ 2,187 | 🐛 16 | 🌐 Python | 📅 2025-07-01 - Free, high-quality text-to-speech API endpoint to replace OpenAI, Azure, or ElevenLabs
* [Atomic-Chat](https://github.com/atomicbot-ai/atomic-chat) ⭐ 2,165 | 🐛 108 | 🌐 TypeScript | 📅 2026-11-30 - Local AI app and inference engine for agents. Run open-weight LLMs locally — private, 100% offline on your computer. Join our Discord: <https://discord.com/invite/8wGSsvmg4V>
* [llm-security](https://github.com/greshake/llm-security) ⭐ 2,155 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2025-07-17 - New ways of breaking app-integrated LLMs
* [loushang](https://github.com/zhnt/loushang) ⭐ 2,108 | 🐛 47 | 🌐 Python | 📅 2026-12-01 - AI-native agent harness for coding workflows by python: multi-model LLM orchestration, stateful sessions, tool governance,   traceable delivery, and provider routing for GPT, Claude, DeepSeek, Qwen, Kimi, GLM, and MiniMax.
* [DB-GPT-Hub](https://github.com/eosphoros-ai/db-gpt-hub) ⭐ 2,014 | 🐛 73 | 🌐 Python | 📅 2025-07-02 - A repository that contains models, datasets, and fine-tuning techniques for DB-GPT, with the purpose of enhancing model performance  in Text-to-SQL
* [MotionGPT](https://github.com/openmotionlab/motiongpt) ⭐ 2,007 | 🐛 72 | 🌐 Python | 📅 2025-07-01 - \[NeurIPS 2023] MotionGPT: Human Motion as a Foreign Language, a unified motion-language generation model using LLMs
* [tokencost](https://github.com/agentops-ai/tokencost) ⭐ 2,006 | 🐛 32 | 🌐 Python | 📅 2025-09-05 - Easy token price estimates for 400+ LLMs. TokenOps.
* [HealthGPT](https://github.com/stanfordbdhg/healthgpt) ⭐ 1,964 | 🐛 12 | 🌐 Swift | 📅 2026-07-14 - Query your Apple Health data with natural language 💬 🩺
* [OpenAdapt](https://github.com/openadaptai/openadapt) ⭐ 1,907 | 🐛 59 | 🌐 Python | 📅 2026-12-01 - Visual Language (VLMs)) Models
* [AI-Codereview-Gitlab](https://github.com/sunmh207/ai-codereview-gitlab) ⭐ 1,883 | 🐛 60 | 🌐 Python | 📅 2026-10-08 - 基于大模型(DeepSeek,OpenAI等)的 GitLab 自动代码审查工具；支持钉钉/企业微信/飞书推送消息和生成日报；支持Docker部署；可视化 Dashboard。
* [evalplus](https://github.com/evalplus/evalplus) ⭐ 1,845 | 🐛 96 | 🌐 Python | 📅 2025-10-02 - EvalPlus for rigourous evaluation of LLM-synthesized code
* [repo2txt](https://github.com/abinthomasonline/repo2txt) ⭐ 1,844 | 🐛 6 | 🌐 TypeScript | 📅 2026-10-22 - Web-based tool converts GitHub repository contents into a single formatted text file
* [AIaW](https://github.com/nitrorcr/aiaw) ⭐ 1,837 | 🐛 59 | 🌐 TypeScript | 📅 2026-05-18 - AI as Workspace - 精心设计的 AI (LLM) 客户端。 全功能，轻量级；支持多工作区、插件系统、跨平台、本地优先+实时云同步、Artifacts
* [bailing](https://github.com/wwbin2017/bailing) ⭐ 1,797 | 🐛 63 | 🌐 Python | 📅 2026-04-06 - 百聆 是一个类似GPT-4o的语音对话机器人，通过ASR+LLM+TTS实现，集成DeepSeek R1等优秀大模型，时延低至800ms，低配置也可运行，支持打断
* [anyquery](https://github.com/julien040/anyquery) ⭐ 1,795 | 🐛 5 | 🌐 Go | 📅 2026-10-08 - Query anything (CSV, GitHub, etc.) with SQL and let LLMs (ChatGPT, Claude) connect to these apps
* [OpenCodeInterpreter](https://github.com/opencodeinterpreter/opencodeinterpreter) ⭐ 1,780 | 🐛 13 | 🌐 Python | 📅 2024-05-07 - OpenCodeInterpreter is a suite of open-source code generation systems aimed at bridging the gap between large language models and sophisticated proprietary systems like the GPT-4 Code Interpreter. It significantly enhances code generation capabilities by integrating execution and iterative refinement functionalities.
* [aidea-server](https://github.com/mylxsw/aidea-server) ⭐ 1,769 | 🐛 10 | 🌐 Go | 📅 2026-10-22 - AIdea 是一款支持 GPT  以及国产大语言模型通义千问、文心一言等，支持 Stable Diffusion 文生图、图生图、 SDXL1.0、超分辨率、图片上色的全能型 APP。
* [llmgateway](https://github.com/theopenco/llmgateway) ⭐ 1,768 | 🐛 85 | 🌐 TypeScript | 📅 2026-12-01 - Route, manage, and analyze your LLM requests across multiple providers with a unified API interface.
* [supermemory-mcp](https://github.com/supermemoryai/supermemory-mcp) ⭐ 1,736 | 🐛 13 | 🌐 TypeScript | 📅 2026-10-02 - Your memories are in ChatGPT... But nowhere else. Universal Memory MCP makes your memories available to every single LLM. No logins or paywall. One command to set it up.
* [ebook-GPT-translator](https://github.com/jesselau76/ebook-gpt-translator) ⭐ 1,735 | 🐛 2 | 🌐 Python | 📅 2026-03-15 - Enjoy reading with your favorite style.
* [pdf-epub-GPT-translator](https://github.com/jesselau76/pdf-epub-gpt-translator) ⭐ 1,735 | 🐛 2 | 🌐 Python | 📅 2026-03-15 - learn python + flask
* [subtitle-translator-electron](https://github.com/gnehs/subtitle-translator-electron) ⭐ 1,689 | 🐛 7 | 🌐 TypeScript | 📅 2026-10-17 - ↔️ Translate subtitle using ChatGPT
* [knowledge\_gpt](https://github.com/mmz-001/knowledge_gpt) ⚠️ Archived - Accurate answers and instant citations for your documents.
* [wuphf](https://github.com/nex-crm/wuphf) ⭐ 1,598 | 🐛 73 | 🌐 Go | 📅 2026-11-01 - WUPHF is a collaborative office of AI employees who build and maintain their own knowledge base to never lose context for the tasks you give them. Supports Claude Code, Codex, OpenClaw and local LLMs via OpenCode.
* [WebGLM](https://github.com/thudm/webglm) ⭐ 1,597 | 🐛 52 | 🌐 Python | 📅 2025-03-25 - WebGLM: An Efficient Web-enhanced Question Answering System (KDD 2023)
* [Director](https://github.com/video-db/director) ⭐ 1,593 | 🐛 36 | 🌐 Python | 📅 2026-11-18 - AI video agents framework for next-gen video interactions and workflows.
* [chatarena](https://github.com/farama-foundation/chatarena) ⭐ 1,573 | 🐛 7 | 🌐 Python | 📅 2025-08-11 - ChatArena (or Chat Arena) is a Multi-Agent Language Game Environments for LLMs. The goal is to develop communication and collaboration capabilities of AIs.
* [spacy-transformers](https://github.com/explosion/spacy-transformers) ⭐ 1,412 | 🐛 2 | 🌐 Python | 📅 2026-11-03 - 🛸 Use pretrained transformers like BERT, XLNet and GPT-2 in spaCy
* [CodeWebChat](https://github.com/robertpiosik/codewebchat) ⭐ 1,408 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-01 - Initialize any web chat with your code
* [SuggestArr](https://github.com/giuseppe99barchetta/suggestarr) ⭐ 1,402 | 🐛 6 | 🌐 Python | 📅 2026-11-30 - Effortlessly request recommended movies, TV shows and anime to Jellyseer/Overseer based on your recently watched content on Jellyfin, Plex or Emby—let SuggestArr handle it all automatically, keeping your library fresh with new and exciting content!
* [AutoPR](https://github.com/irgolic/autopr) ⚠️ Archived - Fix issues with AI-generated pull requests, powered by ChatGPT
* [auto-novel](https://github.com/fishhawk/auto-novel) ⭐ 1,374 | 🐛 100 | 🌐 TypeScript | 📅 2026-11-27 - 轻小说机翻网站，支持网络小说/文库小说/本地小说
* [auto-novel](https://github.com/auto-novel/auto-novel) ⭐ 1,374 | 🐛 100 | 🌐 TypeScript | 📅 2026-11-27 - 轻小说机翻网站，支持网络小说/文库小说/本地小说
* [sudolang-llm-support](https://github.com/paralleldrive/sudolang-llm-support) ⭐ 1,363 | 🐛 7 | 🌐 TypeScript | 📅 2026-01-15 - SudoLang LLM Support for VSCode
* [llm-paper-daily](https://github.com/xianshang33/llm-paper-daily) ⭐ 1,345 | 🐛 7 | 🌐 Python | 📅 2026-11-30 - Daily updated LLM papers.        每日更新 LLM 相关的论文，欢迎订阅 👏   喜欢的话动动你的小手 🌟 一个
* [MetaScreener](https://github.com/chaokunhong/metascreener) ⭐ 1,345 | 🐛 7 | 🌐 Python | 📅 2026-06-11 - AI-powered tool for efficient abstract and PDF screening in systematic reviews.
* [EmbedAnything](https://github.com/starlightsearch/embedanything) ⭐ 1,343 | 🐛 19 | 🌐 Rust | 📅 2026-11-18 - Production-ready Inference, Ingestion and Indexing built in Rust 🦀
* [HuatuoGPT](https://github.com/freedomintelligence/huatuogpt) ⭐ 1,334 | 🐛 3 | 🌐 Python | 📅 2024-12-16 - HuatuoGPT, Towards Taming Language Models To Be a Doctor. (An Open Medical GPT)
* [nerve](https://github.com/evilsocket/nerve) ⚠️ Archived - Create LLM agents without writing code.
* [nerve](https://github.com/dreadnode/nerve) ⚠️ Archived - Create LLM agents without writing code.
* [uni-api](https://github.com/yym68686/uni-api) ⭐ 1,275 | 🐛 16 | 🌐 Rust | 📅 2026-11-30 - This is a project that unifies the management of LLM APIs. It can call multiple backend services through a unified API interface, convert them to the OpenAI format uniformly, and support load balancing. Currently supported backend services include: OpenAI, AI/ML API, Anthropic, DeepBricks, OpenRouter, Gemini, Vertex, etc.
* [chatgpt-tool-hub](https://github.com/goldfishh/chatgpt-tool-hub) ⭐ 1,261 | 🐛 45 | 🌐 Python | 📅 2024-01-17 - An open-source chatgpt tool ecosystem where you can combine tools with chatgpt and use natural language to do anything.
* [LightAgent](https://github.com/wanxingai/lightagent) ⭐ 1,253 | 🐛 6 | 🌐 Python | 📅 2026-11-15 - LightAgent: Lightweight AI agent framework with memory, tools & tree-of-thought. Supports multi-agent collaboration, self-learning, and major LLMs (OpenAI/DeepSeek/Qwen). Open-source with MCP/SSE protocol integration.
* [BricksLLM](https://github.com/bricks-cloud/bricksllm) ⭐ 1,232 | 🐛 22 | 🌐 Go | 📅 2025-01-05 - 🔒 Enterprise-grade API gateway that helps you monitor and impose cost or rate limits per API key. Get fine-grained access control and monitoring per user, application, or environment. Supports OpenAI, Azure OpenAI, Anthropic, vLLM, and open-source LLMs.
* [minichain](https://github.com/srush/minichain) ⭐ 1,228 | 🐛 12 | 🌐 Python | 📅 2024-07-10 - Sequence-to-sequence model with LSTM encoder/decoders and attention
* [GPT-RAG](https://github.com/azure/gpt-rag) ⭐ 1,204 | 🐛 25 | 🌐 Python | 📅 2026-12-01 - Sharing the learning along the way we been gathering to enable Azure OpenAI at scale in a secure manner. GPT-RAG core is a Retrieval-Augmented Generation pattern running in Azure, using Azure Cognitive Search for retrieval and Azure OpenAI large language models to power ChatGPT-style and Q\&A experiences.
* [KwaiAgents](https://github.com/kwaikeg/kwaiagents) ⭐ 1,202 | 🐛 14 | 🌐 Python | 📅 2024-06-19 - A generalized information-seeking agent system with Large Language Models (LLMs).
* [chat-with-your-data-solution-accelerator](https://github.com/azure-samples/chat-with-your-data-solution-accelerator) ⭐ 1,186 | 🐛 36 | 🌐 Python | 📅 2026-11-30 - A Solution Accelerator for the RAG pattern running in Azure, using Azure Cognitive Search for retrieval and Azure OpenAI large language models to power ChatGPT-style and Q\&A experiences. This includes most common requirements and best practices.
* [visual-openllm](https://github.com/visual-openllm/visual-openllm) ⭐ 1,178 | 🐛 33 | 🌐 Python | 📅 2024-02-24 - something like visual-chatgpt, 文心一言的开源版
* [mario-gpt](https://github.com/shyamsn97/mario-gpt) ⭐ 1,155 | 🐛 6 | 🌐 Python | 📅 2024-07-22 - Generating Mario Levels with GPT2. Code for the paper "MarioGPT: Open-Ended Text2Level Generation through Large Language Models" <https://arxiv.org/abs/2302.05981>
* [chameleon-llm](https://github.com/lupantech/chameleon-llm) ⭐ 1,143 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2023-12-23 - Codes for "Chameleon: Plug-and-Play Compositional Reasoning with Large Language Models".
* [SWE-AF](https://github.com/agent-field/swe-af) ⭐ 1,143 | 🐛 18 | 🌐 Go | 📅 2026-11-23 - Autonomous software engineering fleet of AI agents for production-grade PRs on AgentField: plan, code, test, and ship.
* [cdxgen](https://github.com/cyclonedx/cdxgen) ⭐ 1,134 | 🐛 397 | 🌐 JavaScript | 📅 2026-12-01 - Creates CycloneDX Bill of Materials (BOM) for your projects from source and container images. Supports many languages and package managers. Integrate in your CI/CD pipeline with automatic submission to Dependency Track server. GPT: <https://chatgpt.com/g/g-673bfeb4037481919be8a2cd1bf868d2-cdxgen>
* [ontogpt](https://github.com/monarch-initiative/ontogpt) ⭐ 1,113 | 🐛 83 | 🌐 Jupyter Notebook | 📅 2026-11-23 - GPT-based ontological extraction tools, including SPIRES
* [agent](https://github.com/xataio/agent) ⚠️ Archived - AI agent expert in PostgreSQL
* [automated-interpretability](https://github.com/openai/automated-interpretability) ⚠️ Archived - LLMs Can Explain Neurons in Other LLMsExplain GPT-2 neuron’s behavior by showing GPT-4 (token, activation) pairsSimulate neuron's activations based on explanation w/ GPT-4Score explanation based on how well simulated activations match real activations
* [GPTSwarm](https://github.com/metauto-ai/gptswarm) ⭐ 1,075 | 🐛 4 | 🌐 Python | 📅 2026-02-05 - 🐝 GPTSwarm: LLM agents as (Optimizable) Graphs
* [SearChat](https://github.com/sear-chat/searchat) ⭐ 1,064 | 🐛 2 | 🌐 TypeScript | 📅 2026-09-01 - Search + Chat = SearChat(AI Chat with Search), Support OpenAI/Anthropic/VertexAI/Gemini, DeepResearch, SearXNG, Docker.  AI对话式搜索引擎，支持DeepResearch, 支持OpenAI/Anthropic/VertexAI/Gemini接口、聚合搜索引擎SearXNG，支持Docker一键部署。
* [openai-forward](https://github.com/beidongjiedeguang/openai-forward) ⚠️ Archived - 🚀 一个专为大型语言模型设计的转发服务 ·  一键部署你的私人AI代理 · LLM Proxy · OpenAI API Reverse Proxy
* [openai-forward](https://github.com/kenyony/openai-forward) ⚠️ Archived - 🚀  大语言模型高效转发服务  · An efficient forwarding service designed for LLMs. ·  OpenAI API Reverse Proxy
* [imcodes](https://github.com/im4codes/imcodes) ⭐ 965 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-01 - The IM for agents. Shared Agent Context & Memory, supervised execution, and cross-agent audit across AI providers.
* [pipelex](https://github.com/pipelex/pipelex) ⭐ 950 | 🐛 18 | 🌐 Python | 📅 2026-12-01 - Pipelex: open-source language for AI Agents to create and run repeatable AI workflows
* [factool](https://github.com/gair-nlp/factool) ⭐ 938 | 🐛 24 | 🌐 Python | 📅 2024-08-19 - FacTool: Factuality Detection in Generative AI
* [aidermacs](https://github.com/matthewzmd/aidermacs) ⭐ 936 | 🐛 16 | 🌐 Emacs Lisp | 📅 2026-11-20 - AI Pair Programming in Emacs with Aider
* [chatWeb](https://github.com/skywalkerdarren/chatweb) ⭐ 914 | 🐛 7 | 🌐 Python | 📅 2026-05-25 - ChatWeb can crawl web pages, read PDF, DOCX, TXT, and extract the main content, then answer your questions based on the content, or summarize the key points.
* [coderunner](https://github.com/instavm/coderunner) ⭐ 903 | 🐛 13 | 🌐 Python | 📅 2026-12-01 - A secure local sandbox to run LLM-generated code using Apple containers
* [flux](https://github.com/transmissions11/flux) ⭐ 902 | 🐛 25 | 🌐 TypeScript | 📅 2025-02-27 - LLM Power Tool
* [convoviz](https://github.com/mohamed-chs/convoviz) ⭐ 901 | 🐛 0 | 🌐 Python | 📅 2026-11-29 - Convert your ChatGPT export (ZIP) into clean Markdown text files with inline media, and generate data visualizations like word clouds and usage graphs.
* [AnkiAIUtils](https://github.com/thiswillbeyourgithub/ankiaiutils) ⭐ 897 | 🐛 4 | 🌐 Python | 📅 2026-06-01 - AI-powered tools to enhance Anki flashcards with explanations, mnemonics, illustrations, and adaptive learning for medical school and beyond
* [surf](https://github.com/e2b-dev/surf) ⭐ 882 | 🐛 9 | 🌐 TypeScript | 📅 2026-10-13 - Surf is a computer use AI agent powered by OpenAI that interacts with a E2B's virtual desktop environment through natural language instructions
* [sgpt](https://github.com/muennighoff/sgpt) ⭐ 869 | 🐛 28 | 🌐 Jupyter Notebook | 📅 2024-02-17 - SGPT: GPT Sentence Embeddings for Semantic Search
* [NeumAI](https://github.com/neumtry/neumai) ⭐ 868 | 🐛 10 | 🌐 Python | 📅 2024-01-15 - Neum AI is a best-in-class framework to manage the creation and synchronization of vector embeddings at large scale.
* [ChatIE](https://github.com/cocacola-lab/chatie) ⭐ 852 | 🐛 14 | 🌐 Python | 📅 2024-05-28 - The online version is temporarily unavailable because we cannot afford the key. You can clone and run it locally. Note: we set defaul openai key. If keys exceed plan and are invalid, please tell us. The response speed depends on openai. ( sometimes, the official is too crowded and slow)
* [azure-open-ai-embeddings-qna](https://github.com/ruoccofabrizio/azure-open-ai-embeddings-qna) ⭐ 849 | 🐛 33 | 🌐 Python | 📅 2024-03-20 - A simple web application for a OpenAI-enabled document search. This repo uses Azure OpenAI Service for creating embeddings vectors from documents. For answering the question of a user, it retrieves the most relevant document and then uses GPT-3, GPT-3.5 or GPT-4 to extract the matching answer for the question.
* [pasteguard](https://github.com/sgasser/pasteguard) ⭐ 848 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-30 - Privacy proxy for LLMs - masks PII and secrets before upstream or routes to local LLM. OpenAI API compatible.
* [azure-search-openai-demo-csharp](https://github.com/azure-samples/azure-search-openai-demo-csharp) ⭐ 846 | 🐛 72 | 🌐 C# | 📅 2026-10-28 - A sample app for the Retrieval-Augmented Generation pattern running in Azure, using Azure Cognitive Search for retrieval and Azure OpenAI large language models to power ChatGPT-style and Q\&A experiences.
* [AutoCoder](https://github.com/bin123apple/autocoder) ⭐ 846 | 🐛 6 | 🌐 Python | 📅 2024-07-06 - We introduced a new model designed for the Code generation task. Its test accuracy on the HumanEval base dataset surpasses that of GPT-4 Turbo (April 2024) and GPT-4o.
* [whisper-playground](https://github.com/saharmor/whisper-playground) ⭐ 836 | 🐛 16 | 🌐 Python | 📅 2025-09-12 - Build real time speech2text web apps using OpenAI's Whisper <https://openai.com/blog/whisper/>
* [agent-qa](https://github.com/vostride/agent-qa) ⭐ 829 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-24 - The self-improving QA agent for software teams. A test harness with memory. Write tests in natural language for web and mobile. agent-qa learns from every run, adapts to UI changes, and catches regressions before you ship.
* [bonito](https://github.com/batsresearch/bonito) ⭐ 828 | 🐛 6 | 🌐 Python | 📅 2025-07-15 - A lightweight library for generating synthetic instruction tuning datasets for your data without GPT.
* [pyllms](https://github.com/kagisearch/pyllms) ⚠️ Archived - Minimal Python library to connect to LLMs (OpenAI, Anthropic, AI21, Cohere, Aleph Alpha, HuggingfaceHub, Google PaLM2, with a built-in model performance benchmark.
* [chatgpt-i18n](https://github.com/observedobserver/chatgpt-i18n) ⭐ 804 | 🐛 17 | 🌐 TypeScript | 📅 2026-10-16 - Translate your locale json files with AI assistance.
* [SwiftLM](https://github.com/sharpai/swiftlm) ⭐ 801 | 🐛 3 | 🌐 Swift | 📅 2026-11-26 - ⚡ Native MLX Swift LLM inference server for Apple Silicon. OpenAI-compatible API, SSD streaming for 100B+ MoE models, TurboQuant KV cache compression, MACOS + iOS iPhone app.
* [BriefGPT](https://github.com/e-johnstonn/briefgpt) ⭐ 794 | 🐛 5 | 🌐 Python | 📅 2023-08-01 - Locally hosted tool that connects documents to LLMs for summarization and querying, with a simple GUI.
* [llm-apps-java-spring-ai](https://github.com/thomasvitale/llm-apps-java-spring-ai) ⭐ 790 | 🐛 6 | 🌐 Java | 📅 2026-11-22 - Samples showing how to build Java applications powered by Generative AI and LLMs using Spring AI and Spring Boot.
* [pearai-master](https://github.com/trypear/pearai-master) ⭐ 774 | 🐛 28 | 🌐 Shell | 📅 2026-06-19 - Master Repo For PearAI
* [dingo](https://github.com/migoxlab/dingo) ⭐ 770 | 🐛 8 | 🌐 Python | 📅 2026-12-01 - Dingo: A Comprehensive AI Data Quality Evaluation Tool
* [Azure-OpenAI-demos](https://github.com/retkowsky/azure-openai-demos) ⭐ 759 | 🐛 13 | 🌐 Jupyter Notebook | 📅 2026-10-27 - Azure Open AI (demos, documentation, accelerators).
* [Azure-AIGEN-demos](https://github.com/retkowsky/azure-aigen-demos) ⭐ 759 | 🐛 13 | 🌐 Jupyter Notebook | 📅 2026-10-27 - Azure AI Foundry (demos, documentation, accelerators).
* [hacker-news-digest](https://github.com/polyrabbit/hacker-news-digest) ⭐ 754 | 🐛 12 | 🌐 Python | 📅 2026-12-01 - :newspaper: Let ChatGPT Summarize Hacker News for You
* [candle-vllm](https://github.com/ericlbuehler/candle-vllm) ⭐ 747 | 🐛 38 | 🌐 Rust | 📅 2026-10-18 - Efficent platform for inference and serving local LLMs including an OpenAI compatible API server.
* [infiniteGPT](https://github.com/emmethalm/infinitegpt) ⭐ 737 | 🐛 12 | 🌐 Python | 📅 2024-01-07 - InfiniteGPT is a Python script that lets you input an unlimited size text into the OpenAI API. No more tedious copy & pasting. Long live multithreading!
* [searchGPT](https://github.com/michaelthwan/searchgpt) ⭐ 710 | 🐛 18 | 🌐 Python | 📅 2026-09-22 - OpenAI API. It supports web search, file content search etc.
* [xyne](https://github.com/xynehq/xyne) ⭐ 697 | 🐛 228 | 🌐 TypeScript | 📅 2026-11-29 - AI-first Search & Answer Engine for work. Open-source alternative to Glean.
* [sdk-typescript](https://github.com/strands-agents/sdk-typescript) ⚠️ Archived - A model-driven approach to building AI agents in just a few lines of code.
* [long\_stable\_diffusion](https://github.com/sharonzhou/long_stable_diffusion) ⭐ 689 | 🐛 2 | 🌐 Python | 📅 2022-10-30 - Long-form text-to-images generation, using a pipeline of deep generative models (GPT-3 and Stable Diffusion)
* [Rankify](https://github.com/datascienceuibk/rankify) ⭐ 683 | 🐛 8 | 🌐 Python | 📅 2026-11-21 - 🔥 Rankify: A Comprehensive Python Toolkit for Retrieval, Re-Ranking, and Retrieval-Augmented Generation 🔥. Our toolkit integrates 40 pre-retrieved benchmark datasets and supports 7+ retrieval techniques, 24+ state-of-the-art Reranking models, and multiple RAG methods.
* [PdfGptIndexer](https://github.com/raghavan/pdfgptindexer) ⭐ 677 | 🐛 0 | 🌐 Python | 📅 2025-11-02 - An efficient tool for indexing and searching PDF text data using OpenAI's GPT-2 model and FAISS (Facebook AI Similarity Search) index, designed for rapid information retrieval and superior search accuracy.
* [nodetool](https://github.com/nodetool-ai/nodetool) ⭐ 673 | 🐛 77 | 🌐 TypeScript | 📅 2026-12-01 - Visual Builder for AI Workflows and Agents
* [RAGLight](https://github.com/bessouat40/raglight) ⭐ 671 | 🐛 13 | 🌐 Python | 📅 2026-10-16 - RAGLight is a modular framework for Retrieval-Augmented Generation (RAG). It makes it easy to plug in different LLMs, embeddings, and vector stores, and now includes seamless MCP integration to connect external tools and data sources.
* [gpt-subtrans](https://github.com/machinewrapped/gpt-subtrans) ⭐ 670 | 🐛 7 | 🌐 Python | 📅 2026-11-28 - Project using OpenAI/ChatGPT to translate subtitle files
* [RankGPT](https://github.com/sunnweiwei/rankgpt) ⭐ 666 | 🐛 5 | 🌐 Python | 📅 2024-03-10 - Is ChatGPT Good at Search? LLMs as Re-Ranking Agent
* [mLLMCelltype](https://github.com/cafferychen777/mllmcelltype) ⭐ 663 | 🐛 9 | 🌐 Python | 📅 2026-11-09 - An iterative multi-LLM consensus framework for accurate cell type annotation in single-cell RNA-seq data
* [obsidian-ava](https://github.com/different-ai/obsidian-ava) ⭐ 656 | 🐛 26 | 🌐 TypeScript | 📅 2024-04-17 - Quickly format your notes with ChatGPT in Obsidian
* [BetterOCR](https://github.com/junhoyeo/betterocr) ⭐ 645 | 🐛 9 | 🌐 Python | 📅 2025-06-10 - 🔍 Better text detection by combining multiple OCR engines (EasyOCR, Tesseract, and Pororo) with 🧠 LLM.
* [CipherChat](https://github.com/robustnlp/cipherchat) ⭐ 626 | 🐛 0 | 🌐 Python | 📅 2025-10-09 - A framework to evaluate the generalization capability of safety alignment for LLMs
* [ai00\_rwkv\_server](https://github.com/cgisky1980/ai00_rwkv_server) ⭐ 624 | 🐛 18 | 🌐 Rust | 📅 2026-06-09 - A localized open-source AI server that is better than ChatGPT.
* [ai00\_server](https://github.com/ai00-x/ai00_server) ⭐ 624 | 🐛 18 | 🌐 Rust | 📅 2026-06-09 - A localized open-source AI server that is better than ChatGPT.
* [Github-Ranking-AI](https://github.com/yuxiaopeng/github-ranking-ai) ⭐ 621 | 🐛 3 | 🌐 Python | 📅 2026-11-08 - A list of the most popular AI Topic repositories on GitHub based on the number of stars they have received.| AI相关主题Github仓库排名，每日自动更新。
* [viz-gpt](https://github.com/observedobserver/viz-gpt) ⭐ 620 | 🐛 10 | 🌐 TypeScript | 📅 2025-07-03 - Make contextual data visualization with Chat Interface from tabular datasets. AI data visualization.
* [cloudflare-rag](https://github.com/rafalwilinski/cloudflare-rag) ⭐ 609 | 🐛 7 | 🌐 TypeScript | 📅 2024-09-05 - Fullstack "Chat with your PDFs" RAG (Retrieval Augmented Generation) app built fully on Cloudflare
* [autopilot](https://github.com/fjrdomingues/autopilot) ⭐ 608 | 🐛 32 | 🌐 JavaScript | 📅 2024-04-23 - Code Autopilot, a tool that uses GPT to read a codebase, create context and solve tasks.
* [embedJs](https://github.com/llm-tools/embedjs) ⭐ 601 | 🐛 18 | 🌐 TypeScript | 📅 2026-06-26 - A NodeJS RAG framework to easily work with LLMs and embeddings
* [dreamGPT](https://github.com/divergentai/dreamgpt) ⭐ 595 | 🐛 3 | 🌐 Python | 📅 2024-05-07 - Leverage hallucinations from Large Language Models (LLMs) for novelty-driven explorations.
* [RepoToText](https://github.com/jeremiahpetersen/repototext) ⭐ 580 | 🐛 7 | 🌐 Python | 📅 2024-05-29 - Turn an entire GitHub Repo into a single organized .txt file to use with LLM's (GPT-4, Claude Opus, Gemini, etc)
* [ghostwriter](https://github.com/awwaiid/ghostwriter) ⭐ 573 | 🐛 7 | 🌐 Rust | 📅 2026-11-12 - Use the reMarkable2 as an interface to vision-LLMs (ChatGPT, Claude, Gemini). Ghost in the machine!
* [gpt-commit-summarizer](https://github.com/kanhari/gpt-commit-summarizer) ⭐ 563 | 🐛 9 | 🌐 JavaScript | 📅 2023-10-24 - gpt based tool that writes the commit message for you
* [2txt](https://github.com/ai-ng/2txt) ⭐ 554 | 🐛 0 | 🌐 TypeScript | 📅 2026-07-30 - Image to text, fast.
* [OpenArc](https://github.com/searchsavior/openarc) ⭐ 553 | 🐛 24 | 🌐 Python | 📅 2026-12-01 - Inference engine for Intel devices. Serve LLMs, VLMs, Whisper, Kokoro-TTS, Embedding and Rerank models over OpenAI endpoints.
* [gateway](https://github.com/centralmind/gateway) ⭐ 549 | 🐛 17 | 🌐 Go | 📅 2025-07-18 - Universal MCP-Server for your Databases optimized for LLMs and AI-Agents.
* [echo](https://github.com/merit-systems/echo) ⭐ 548 | 🐛 98 | 🌐 TypeScript | 📅 2026-06-26 - Echo is a billing in a box solution for all AI APIs
* [selefra](https://github.com/selefra/selefra) ⭐ 544 | 🐛 0 | 🌐 Go | 📅 2023-08-30 - The open-source policy-as-code software that provides analysis for Multi-Cloud and SaaS environments, you can get insight with natural language (powered by OpenAI).
* [smile](https://github.com/qiuhuachuan/smile) ⭐ 538 | 🐛 2 | 🌐 Python | 📅 2024-11-17 - SMILE: Single-turn to Multi-turn Inclusive Language Expansion via ChatGPT for Mental Health Support
* [rag-gpt](https://github.com/gpt-open/rag-gpt) ⭐ 535 | 🐛 21 | 🌐 TypeScript | 📅 2026-12-01 - RAG-GPT, leveraging LLM and RAG technology, learns from user-customized knowledge bases to provide contextually relevant answers for a wide range of queries, ensuring rapid and accurate information retrieval.
* [talk2arxiv](https://github.com/evanhu1/talk2arxiv) ⭐ 531 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-28 - Talk to any ArXiv paper using ChatGPT
* [XrayGPT](https://github.com/mbzuai-oryx/xraygpt) ⭐ 530 | 🐛 23 | 🌐 Python | 📅 2024-08-08 - XrayGPT: Chest Radiographs Summarization using Medical Vision-Language Models.
* [mcp-hub](https://github.com/ravitemer/mcp-hub) ⭐ 527 | 🐛 22 | 🌐 JavaScript | 📅 2025-10-24 - A centralized manager for Model Context Protocol (MCP) servers with dynamic server management and monitoring
* [edsl](https://github.com/expectedparrot/edsl) ⭐ 523 | 🐛 38 | 🌐 Python | 📅 2026-12-01 - Design, conduct and analyze results of AI-powered surveys and experiments. Simulate social science and market research with large numbers of AI agents and LLMs.
* [chatgpt-your-files](https://github.com/supabase-community/chatgpt-your-files) ⭐ 518 | 🐛 14 | 🌐 TypeScript | 📅 2026-05-12 - Production-ready MVP for securely chatting with your documents using pgvector
* [bigcodebench](https://github.com/bigcode-project/bigcodebench) ⚠️ Archived - BigCodeBench: Benchmarking Code Generation Towards AGI
* [agency](https://github.com/neurocult/agency) ⭐ 516 | 🐛 6 | 🌐 Go | 📅 2025-01-08 - 🕵️‍♂️ Library designed for developers eager to explore the potential of Large Language Models (LLMs) and other generative AI through a clean, effective, and Go-idiomatic approach.
* [llmgraph](https://github.com/dylanhogg/llmgraph) ⭐ 508 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2025-10-11 - Create knowledge graphs with LLMs
* [StreamRAG](https://github.com/video-db/streamrag) ⭐ 506 | 🐛 2 | 🌐 Python | 📅 2026-11-18 - Video Search and Streaming Agent 🕵️‍♂️
* [zeno-build](https://github.com/zeno-ml/zeno-build) ⭐ 489 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2024-01-16 - Build, evaluate, analyze, and understand LLM-based apps
* [llm.nvim](https://github.com/kurama622/llm.nvim) ⭐ 483 | 🐛 0 | 🌐 Lua | 📅 2026-06-20 - Free large language model (LLM) support for Neovim, provides commands to interact with LLM (like ChatGPT, ChatGLM, kimi, deepseek, openrouter and local llms). Support Github models.
* [Sunsimiao](https://github.com/x-d-lab/sunsimiao) ⭐ 469 | 🐛 6 | 🌐 Python | 📅 2024-09-13 - 🌿孙思邈中文医疗大模型(Sunsimiao)：提供安全、可靠、普惠的中文医疗大模型
* [flutter\_chatgpt](https://github.com/wewehao/flutter_chatgpt) ⚠️ Archived - Flutter ChatGPT APP. The chatgpt chat app implemented by flutter supports custom modes and contextual continuous dialogue. In addition, it supports admob advertisement configuration, accessing open screen advertisements, interstitial advertisements, Banner advertisements, etc.
* [EvaluationPapers4ChatGPT](https://github.com/thu-keg/evaluationpapers4chatgpt) ⭐ 455 | 🐛 1 | 📅 2024-03-21 - Resource, Evaluation and Detection Papers for ChatGPT
* [AI-Vtuber](https://github.com/whoiswennie/ai-vtuber) ⭐ 455 | 🐛 11 | 🌐 Python | 📅 2024-09-22 - 一个端到端的AI主播定制模块，当前支持对接b站直播间，支持本地chatglm3和智谱api语言模型，支持so-vits-svc、gpt-sovits和bert-vits2语音模型。
* [ocular](https://github.com/ocularengineering/ocular) ⭐ 444 | 🐛 5 | 🌐 TypeScript | 📅 2024-09-03 - AI Powered Search and Chat for Orgs - Think ChatGpt meets Google Search but powered by your data.
* [ChatARKit](https://github.com/trzy/chatarkit) ⭐ 443 | 🐛 1 | 🌐 C | 📅 2023-03-31 - Using ChatGPT to create AR experiences with natural language.
* [AlignBench](https://github.com/thudm/alignbench) ⭐ 433 | 🐛 16 | 🌐 Python | 📅 2025-10-25 - 大模型多维度中文对齐评测基准 (ACL 2024)
* [ai-llm-comparison](https://github.com/ahmet-dedeler/ai-llm-comparison) ⭐ 430 | 🐛 6 | 🌐 TypeScript | 📅 2026-09-30 - A website where you can compare every AI Model ✨
* [Selective\_Context](https://github.com/liyucheng09/selective_context) ⭐ 426 | 🐛 12 | 🌐 Python | 📅 2024-02-12 - Compress your input to ChatGPT or other LLMs, to let them process 2x more content and save 40% memory and GPU time.
* [HuatuoGPT-II](https://github.com/freedomintelligence/huatuogpt-ii) ⭐ 418 | 🐛 32 | 🌐 Python | 📅 2024-08-30 - HuatuoGPT2, One-stage Training for Medical Adaption of LLMs. (An Open Medical GPT)
* [StructGPT](https://github.com/rucaibox/structgpt) ⭐ 414 | 🐛 0 | 🌐 Python | 📅 2023-11-28 - The code and data for "StructGPT: A general framework for Large Language Model to Reason on Structured Data"
* [INSIGHT](https://github.com/oneil512/insight) ⭐ 413 | 🐛 1 | 🌐 Python | 📅 2023-10-21 - INSIGHT is an autonomous AI that can do medical research!
* [XianTu](https://github.com/qianye60/xiantu) ⭐ 408 | 🐛 19 | 🌐 TypeScript | 📅 2026-10-19 - "Immortal Path" AI-driven immersive cultivation text adventure game, based on Vue 3 + TypeScript + Fastapi, supports multiple AI models such as Gemini/Claude/OpenAI
* [quick-start-guide-to-llms](https://github.com/sinanuozdemir/quick-start-guide-to-llms) ⭐ 400 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2025-10-07 - The Official Repo for "Quick Start Guide to Large Language Models"
* [openai-translator](https://github.com/lancemoe/openai-translator) ⭐ 398 | 🐛 6 | 🌐 TypeScript | 📅 2026-10-08 - A translator that uses OpanAI.
* [JamesGPT](https://github.com/jconorgrogan/jamesgpt) ⭐ 396 | 🐛 0 | 📅 2023-11-18 - Jailbreak for ChatGPT: Predict the future, opine on politics and controversial topics, and assess what is true. May help us understand more about LLM Bias
* [Webscout](https://github.com/pyscout/webscout) ⭐ 386 | 🐛 6 | 🌐 Python | 📅 2026-11-03 - Webscout is the all-in-one search and AI toolkit you need. Discover insights with Yep.com, DuckDuckGo, and Phind; access cutting-edge AI models; transcribe YouTube videos; generate temporary emails and phone numbers; perform text-to-speech conversions; and much more!
* [gpt4-playground](https://github.com/nashex/gpt4-playground) ⭐ 380 | 🐛 19 | 🌐 TypeScript | 📅 2024-05-29 - Clone of OpenAI's ChatGPT and Playground environments to enable experimenting with API keys.
* [tree-of-thought-puzzle-solver](https://github.com/jieyilong/tree-of-thought-puzzle-solver) ⭐ 379 | 🐛 1 | 🌐 Python | 📅 2024-08-23 - The Tree of Thoughts (ToT) framework for solving complex reasoning tasks using LLMs
* [spring-ai-summary](https://github.com/java-ai-tech/spring-ai-summary) ⭐ 376 | 🐛 9 | 🌐 Java | 📅 2026-03-12 - SpringAI，LLM，MCP，Embedding
* [chatgpt-universe](https://github.com/cedrickchee/chatgpt-universe) ⭐ 372 | 🐛 1 | 📅 2024-09-14 - ChatGPT Universe is fleeting notes on ChatGPT, GPT, and large language models (LLMs)
* [Recommendation-Systems-without-Explicit-ID-Features-A-Literature-Review](https://github.com/westlake-repl/recommendation-systems-without-explicit-id-features-a-literature-review) ⭐ 371 | 🐛 0 | 📅 2024-08-12 - Paper List of Pre-trained Foundation Recommender Models
* [Auto-i18n](https://github.com/linyuxuanlin/auto-i18n) ⭐ 370 | 🐛 2 | 🌐 Python | 📅 2024-07-16 - 使用 ChatGPT 自动将 Markdown 文件批量翻译为多语言 | Auto translate Markdown files to multi languages using ChatGPT
* [subtitle-translator](https://github.com/gnehs/subtitle-translator) ⭐ 369 | 🐛 7 | 🌐 JavaScript | 📅 2023-11-25 - Translate subtitle using ChatGPT
* [hlb-gpt](https://github.com/tysam-code/hlb-gpt) ⭐ 359 | 🐛 4 | 🌐 Python | 📅 2024-07-29 - Minimalistic, fast, and experimentation-friendly researcher's toolbench for GPT-like models in \~<365 lines of code. Reaches <3.8 validation loss on wikitext-103 on a single A100 in \~138 seconds.
* [go-translate](https://github.com/lorniu/go-translate) ⭐ 357 | 🐛 14 | 🌐 Emacs Lisp | 📅 2025-07-27 - Translator on Emacs.  Supports multiple engines such as Google, Bing, deepL, ChatGPT, StarDict, Youdao and so on.
* [RSS-GPT](https://github.com/yinan-c/rss-gpt) ⭐ 356 | 🐛 4 | 🌐 Python | 📅 2025-09-08 - Using ChatGPT to summarize your personalized RSS feeds
* [HallusionBench](https://github.com/tianyi-lab/hallusionbench) ⭐ 346 | 🐛 4 | 🌐 Python | 📅 2025-10-14 - \[CVPR'24] HallusionBench: You See What You Think? Or You Think What You See? An Image-Context Reasoning Benchmark Challenging for GPT-4V(ision), LLaVA-1.5, and Other Multi-modality Models
* [GPT-Fathom](https://github.com/gpt-fathom/gpt-fathom) ⭐ 345 | 🐛 0 | 🌐 Python | 📅 2024-04-10 - GPT-Fathom is an open-source and reproducible LLM evaluation suite, benchmarking 10+ leading open-source and closed-source LLMs as well as OpenAI's earlier models on 20+ curated benchmarks under aligned settings.
* [gptlang](https://github.com/forrestchang/gptlang) ⭐ 344 | 🐛 1 | 🌐 Python | 📅 2023-03-15 - A new programming language implemented by GPT-4.
* [SQL-AI-samples](https://github.com/azure-samples/sql-ai-samples) ⭐ 335 | 🐛 28 | 🌐 HTML | 📅 2026-06-03 - Samples using AI and Azure SQL DB
* [zypher-agent](https://github.com/corespeed-io/zypher-agent) ⭐ 334 | 🐛 10 | 🌐 TypeScript | 📅 2026-07-30 - A minimal yet powerful framework for creating AI agents with full control over tools, providers, and execution flow.
* [llms-tools](https://github.com/petroivaniuk/llms-tools) ⭐ 331 | 🐛 4 | 📅 2026-11-28 - A list of LLMs Tools & Projects
* [self-ask](https://github.com/ofirpress/self-ask) ⭐ 325 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2023-12-28 - Code and data for "Measuring and Narrowing the Compositionality Gap in Language Models"
* [LLMPapers](https://github.com/kseseu/llmpapers) ⭐ 313 | 🐛 2 | 🌐 TeX | 📅 2025-11-15 - Papers & Works for large languange models (ChatGPT, GPT-3, Codex etc.).
* [fastapi](https://github.com/iimeta/fastapi) ⭐ 305 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - 智元 Fast API 是一站式API管理系统，将各类LLM API进行统一格式、统一规范、统一管理，使其在功能、性能和用户体验上达到极致。
* [gtt](https://github.com/eeexun/gtt) ⭐ 304 | 🐛 1 | 🌐 Go | 📅 2026-09-25 - Google Translate TUI (Originally). Now support Apertium, Argos, Bing, ChatGPT, DeepL, DeepLX, Google, Reverso.
* [BurstGPT](https://github.com/hpmll/burstgpt) ⭐ 301 | 🐛 6 | 🌐 Python | 📅 2026-06-30 - A ChatGPT(GPT-3.5) & GPT-4 Workload Trace to Optimize LLM Serving Systems
* [gpttools](https://github.com/jameshwade/gpttools) ⭐ 298 | 🐛 7 | 🌐 R | 📅 2026-11-02 - gpttools extends gptstudio for package development to help you document code, write tests, or even explain code
* [vizra-adk](https://github.com/vizra-ai/vizra-adk) ⭐ 295 | 🐛 3 | 🌐 PHP | 📅 2026-10-09 - Build, test, and deploy intelligent AI agents the Laravel way
* [DocTranslator](https://github.com/mingchen666/doctranslator) ⭐ 287 | 🐛 19 | 🌐 Python | 📅 2026-09-30 - DocTranslator is a powerful document AI translation tool that supports multiple file formats, OpenAI APIs, batch operations, multi-threading, and Docker deployment for efficient translation tasks! DocTranslator 是一款强大的文档 AI 翻译工具，支持多种文件格式、OpenAI格式、批量操作、多线程和 Docker 部署，以实现高效的翻译任务！🚀
* [Q-Bench](https://github.com/q-future/q-bench) ⭐ 285 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2024-08-12 - ①\[ICLR2024 Spotlight] (GPT-4V/Gemini-Pro/Qwen-VL-Plus+16 OS MLLMs) A benchmark for multi-modality LLMs (MLLMs) on low-level vision and visual quality assessment.
* [lowcode-vscode](https://github.com/lowcoding/lowcode-vscode) ⭐ 282 | 🐛 2 | 🌐 TypeScript | 📅 2025-02-13 - lowcode tool, support ChatGPT and other LLM
* [chat2plot](https://github.com/nyanp/chat2plot) ⭐ 279 | 🐛 9 | 🌐 Python | 📅 2023-11-19 - chat to visualization with LLM
* [openai-agents-go](https://github.com/nlpodyssey/openai-agents-go) ⭐ 279 | 🐛 8 | 🌐 Go | 📅 2026-11-28 - A lightweight, powerful framework for multi-agent workflows in Go
* [nlp-resume-parser](https://github.com/hxu296/nlp-resume-parser) ⭐ 275 | 🐛 4 | 🌐 Python | 📅 2023-06-17 - NLP-powered, GPT-3 enabled Resume Parser from PDF to JSON.
* [alpaca.cpp](https://github.com/rupeshs/alpaca.cpp) ⭐ 262 | 🐛 4 | 🌐 C | 📅 2023-04-05 - Locally run an Instruction-Tuned Chat-Style LLM (Android/Linux/Windows/Mac)
* [auto-redteam](https://github.com/traghav/auto-redteam) ⭐ 255 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-03-27 - Redteaming LLMs using other LLMs
* [hn\_summary](https://github.com/jiggy-ai/hn_summary) ⭐ 250 | 🐛 7 | 🌐 Python | 📅 2024-05-15 - Summarizes top stories from Hacker News using a large language model and post them to a Telegram channel.
* [gpt-jargon](https://github.com/jbrukh/gpt-jargon) ⭐ 238 | 🐛 2 | 🌐 Python | 📅 2023-08-03 - Jargon is a natural language programming language specified and executed by LLMs like GPT-4.
* [AmadeusGPT](https://github.com/adaptivemotorcontrollab/amadeusgpt) ⭐ 237 | 🐛 4 | 🌐 Jupyter Notebook | 📅 2025-06-30 - \[NeurIPS 2023] We turn natural language descriptions of behaviors into machine-executable code
* [autotranslate](https://github.com/lewangdev/autotranslate) ⭐ 233 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2024-04-13 - Videos Transcription and Translation with Faster Whisper and ChatGPT
* [github-pr-summary](https://github.com/flows-network/github-pr-summary) ⭐ 229 | 🐛 0 | 🌐 Rust | 📅 2024-08-05 - Use ChatGPT to summarize & review GitHub Pull Requests
* [haltt4llm](https://github.com/manyoso/haltt4llm) ⭐ 223 | 🐛 3 | 🌐 Python | 📅 2023-04-06 - This project is an attempt to create a common metric to test LLM's for progress in eliminating hallucinations which is the most serious current problem in widespread adoption of LLM's for many real purposes.
* [empower-functions](https://github.com/empower-ai/empower-functions) ⭐ 216 | 🐛 1 | 🌐 Python | 📅 2024-10-05 - GPT-4 level function calling models for real-world tool using use cases
* [GPT-Bargaining](https://github.com/franxyao/gpt-bargaining) ⭐ 210 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-05-24 - Code for Arxiv 2023: Improving Language Model Negociation with Self-Play and In-Context Learning from AI Feedback
* [nextlint](https://github.com/sveltor/nextlint) ⭐ 205 | 🐛 8 | 🌐 Svelte | 📅 2026-03-13 - A rich text editor,  notion like Editor, build with svelte + tiptap. Enhance writing experiences with ChatGPT
* [datasloth](https://github.com/ibestvina/datasloth) ⭐ 200 | 🐛 4 | 🌐 Python | 📅 2024-04-13 - Natural language Pandas queries and data generation powered by GPT-3
* [ChatGPT-vs.-BERT](https://github.com/whu-zqh/chatgpt-vs.-bert) ⭐ 191 | 🐛 1 | 🌐 Python | 📅 2023-04-17 - 🎁\[ChatGPT4NLU] A Comparative  Study on ChatGPT and Fine-tuned BERT
* [tenetlang](https://github.com/tenetlang/tenetlang) ⚠️ Archived - A GPT-Designed Language Built for Humans
* [LoopTroop](https://github.com/looptroop-ai/looptroop) ⭐ 183 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-30 - LLM councils plan it. Ralph loops perfect it. OpenCode worktrees ship it.
* [olm-datasets](https://github.com/huggingface/olm-datasets) ⚠️ Archived - Pipeline for pulling and processing online language model pretraining data from the web
* [chie](https://github.com/chieapp/chie) ⭐ 180 | 🐛 21 | 🌐 TypeScript | 📅 2023-08-27 - An extensive desktop app for ChatGPT and other LLMs.
* [practical-llms](https://github.com/aggregate-intellect/practical-llms) ⭐ 177 | 🐛 30 | 🌐 Python | 📅 2026-11-10 - #aiscllmworkshopa quick way to go from zero to dangerous (like, be able to confidently bullshit like chatgpt, but also quickly ramp up on how to go from idea to product with the latest & greatest in llm, with 9 continuous hours of hour-long presentations!
* [platform](https://github.com/cognosisai/platform) ⭐ 176 | 🐛 3 | 🌐 TypeScript | 📅 2023-02-04 - @erikschluntz when i initially played with gpt-3 agents in the summer of last year (you can see an example here:  whereby you can give a gpt-3 agent with access to a javascript repl a goal to accomplish), that's where i ended up, and i didn't think it was that…
* [llm-lobbyist](https://github.com/johnnay/llm-lobbyist) ⭐ 174 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-01-13 - Code for the paper: "Large Language Models as Corporate Lobbyists" (2023).
* [C3SQL](https://github.com/bigbigwatermalon/c3sql) ⭐ 167 | 🐛 4 | 🌐 Python | 📅 2024-08-06 - The code for the paper C3: Zero-shot Text-to-SQL with ChatGPT
* [aigne-doc-smith](https://github.com/aigne-io/aigne-doc-smith) ⭐ 165 | 🐛 21 | 🌐 JavaScript | 📅 2026-02-11 - AIGNE DocSmith is a powerful, AI-driven documentation generation tool built on the AIGNE Framework. It automates the creation of detailed, structured, and multi-language documentation directly from your source code.
* [LLMforDialogDataGenerate](https://github.com/threecolorfr/llmfordialogdatagenerate) ⭐ 164 | 🐛 5 | 🌐 Python | 📅 2023-10-25 - Generate dialog data from documents using LLM like ChatGLM2 or ChatGPT;利用ChatGLM2,ChatGPT等大模型根据文档生成对话数据集
* [SiriGPT](https://github.com/nicolodiamante/sirigpt) ⭐ 162 | 🐛 6 | 📅 2024-08-06 - Unleash the power of SiriGPT: the intersection of ChatGPT’s intelligence, DALL·E's creativity, and Whisper's precise audio transcription for your Apple devices with support of 20 languages.
* [FairEval](https://github.com/i-eval/faireval) ⭐ 150 | 🐛 0 | 🌐 Python | 📅 2023-09-10 - Large Language Models are not Fair Evaluators- A bias in the evaluation of adopting LLMs, e.g., GPT-4, as a referee to score- Successfully mitigates the bias, resulting in closer alignment with human judgmentsrepo:
* [srt-gpt-translator](https://github.com/jesselau76/srt-gpt-translator) ⭐ 146 | 🐛 10 | 🌐 Python | 📅 2023-04-05 - Subtitle translator
* [Chat-with-Document-s-using-ChatGPT-API-and-Text-Embedding](https://github.com/appointat/chat-with-document-s-using-chatgpt-api-and-text-embedding) ⭐ 144 | 🐛 1 | 🌐 Python | 📅 2024-08-04 - Chat with Document(s) using ChatGPT API and Text Embedding
* [ai-relay](https://github.com/moyufamily/ai-relay) ⭐ 131 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-30 - Cloudflare 推送即部署 · 多 Provider 路由 · Key 轮换 · 故障转移 · OpenAI 兼容
* [TavernAI](https://github.com/tavernai/tavernai) ⭐ 124 | 🐛 4 | 📅 2026-10-30 - Atmospheric adventure chat for AI language models (KoboldAI, NovelAI, Pygmalion, OpenAI chatgpt, gpt-4)
* [chatgpt-document-extraction](https://github.com/brandonrobertz/chatgpt-document-extraction) ⚠️ Archived - A proof of concept tool for using ChatGPT to transform messy text documents into structured JSON
* [GPTSAN](https://github.com/tanreinama/gptsan) ⭐ 119 | 🐛 2 | 🌐 Python | 📅 2023-09-13 - General-purpose Swich transformer based Japanese language model
* [lqae](https://github.com/lhao499/lqae) ⭐ 114 | 🐛 3 | 🌐 Python | 📅 2023-02-07 - Language Quantized AutoEncoders
* [chatgpt-api-python-sales](https://github.com/boburmirzo/chatgpt-api-python-sales) ⭐ 92 | 🐛 3 | 🌐 Python | 📅 2023-10-14 - Find real-time sales with AI-powered Python API using ChatGPT and LLM (Large Language Model) App.
* [CodeDroidAI](https://github.com/fmxexpress/codedroidai) ⭐ 91 | 🐛 2 | 🌐 Pascal | 📅 2026-03-11 - Generate code and forms with AI for Delphi Object Pascal and C++Builder using LLMs like ChatGPT and Vicuna-13b.
* [ChatGPT-AutoHotkey-Utility](https://github.com/kdalanon/chatgpt-autohotkey-utility) ⚠️ Archived - An AutoHotkey script that uses ChatGPT API to process text.
* [CoCoGen](https://github.com/madaan/cocogen) ⭐ 85 | 🐛 2 | 🌐 Python | 📅 2023-03-20 - there are nlp tasks in which codex performs better than gpt-3 and t5,if you convert the nl problem into pseudo-python!:  appear in #emnlp2022)work led by @aman\_madaan , with @shuyanzhxyc yiming yang @gneubig and me
* [pdf2md](https://github.com/eiaserinnys/pdf2md) ⭐ 80 | 🐛 5 | 🌐 Python | 📅 2024-03-13 - This project, pdf2md, transforms academic paper PDF files into digestible text files. By analyzing the layout of the PDF file, the application restructures paragraphs and translates desired content. The final result is a conveniently exported text file.
* [github-summarizer](https://github.com/stevebauman/github-summarizer) ⚠️ Archived - A PHP GitHub summarizer using Chat GPT.
* [SmartPilot](https://github.com/jaredkirby/smartpilot) ⭐ 45 | 🐛 0 | 🌐 Python | 📅 2026-02-10 - A Python program leveraging OpenAI's language models to generate, analyze, and select the best answer to a given question.
* [pubmed-gpt](https://github.com/arokem/pubmed-gpt) ⭐ 40 | 🐛 0 | 🌐 Python | 📅 2023-03-26 - Use gpt to summarize abstracts for a pubmed query
* [ALGO](https://github.com/zkx06111/algo) ⭐ 36 | 🐛 0 | 🌐 Python | 📅 2023-05-25 - 🚀Introducing ALGO, a code synthesis framework guided by LLM-generated oracles. Integrated with ALGO, Codex is 8x better and ChatGPT 1.3x better at contest-level problems. Plus, ALGO verifies your solution before submission!🧵📜:🔗:
* [api-docs](https://github.com/aimlapi/api-docs) ⭐ 30 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2026-11-30 - AI/ML API Documentation Repo
* [fib](https://github.com/r-three/fib) ⭐ 27 | 🐛 0 | 🌐 Python | 📅 2022-11-21 - are bloom, opt-175b, t0, and gpt-neox "factually consistent"? new preprint! we introduce fib - the factual inconsistency benchmark - and evaluate 23 llms. work done with @anisham197 @byryuer @mohitban47 @colinraffel📄 💾 🧵 ⬇️
* [shandu](https://github.com/jolovicdev/shandu) ⭐ 27 | 🐛 0 | 🌐 Python | 📅 2026-11-30 - OpenAI DeepResearch alternative, An AI-driven research system that performs comprehensive, iterative research on any topic using multiple search engines and LLMs.
* [gpt3-contextual](https://github.com/uezo/gpt3-contextual) ⭐ 25 | 🐛 0 | 🌐 Python | 📅 2023-03-14 - Contextual chat with GPT-3 model of OpenAI API
* [jekyll-chatgpt-translate](https://github.com/yegor256/jekyll-chatgpt-translate) ⭐ 19 | 🐛 2 | 🌐 Ruby | 📅 2026-11-29 - Automated translating of Jekyll pages via ChatGPT: all you need is just an OpenAI API key
* [sat-reading](https://github.com/jquesnelle/sat-reading) ⭐ 18 | 🐛 0 | 🌐 Python | 📅 2023-02-20 - new blog: language models vs. the sat reading test! they score \~90%, and flan-t5 does as well as gpt-3.5! finetuning even better!all the deets:  available here, including a new huggingface dataset with questions (+models):
* [LSL-snippets](https://github.com/panterapolnocy/lsl-snippets) ⭐ 18 | 🐛 0 | 🌐 LSL | 📅 2026-11-16 - Small scripts written (or modified) by me, in Linden Scripting Language (LSL), for Second Life.
* [happycommit](https://github.com/jackbackes/happycommit) ⭐ 15 | 🐛 4 | 🌐 Rust | 📅 2023-05-04 - HappyCommit is a delightful tool that harnesses the power of OpenAI's GPT-3.5 Turbo language model to generate meaningful and descriptive Git commit messages for you.
* [dakera-mcp](https://github.com/dakera-ai/dakera-mcp) ⭐ 9 | 🐛 12 | 🌐 Rust | 📅 2026-11-04 - Self-hosted MCP server for AI agent memory — 83 tools, 87.8% LoCoMo. Works with Claude, Cursor, Windsurf.
* [siri-chatgpt](https://github.com/liujch1998/siri-chatgpt) ⭐ 8 | 🐛 0 | 📅 2023-03-03 - now you can transform siri into the real #chatgpt! simply download this shortcut (link in repo ⬇️) to your iphone, edit its script in the shortcuts app (i.e. paste your api key into the text box), and say, "hey siri, chatgpt". ask your favorite question!
* [AIGenPipeline](https://github.com/stoerr/aigenpipeline) ⭐ 5 | 🐛 5 | 🌐 Java | 📅 2025-10-01 - AI based code generation pipeline: command line tool and framework for systematic code generation using AI in a build process
* [lnchat](https://github.com/litch/lnchat) ⭐ 3 | 🐛 1 | 🌐 Python | 📅 2023-05-16 - So I built a thing - LNChat.  You hook this app up to your node and then you can ask it plaintext questions like, "what is my newest channel", "show me a channel summary". ChatGPT bridges the gap.  It's pretty fun, but not super useful.  Yet.
* [superhighway-examples](https://github.com/patwalls/superhighway-examples) ⚠️ Archived - Runnable examples for the Superhighway web search API — search, news, images, scrape, research for AI agents
* [emailGPT](https://github.com/lucasmccabe/emailgpt) - a quick and easy interface to generate emails with ChatGPT
* [paper-qa](https://github.com/whitead/paper-qa) - LLM Chain for answering questions from documents with citations
* [brainrot.js](https://github.com/brainrotjs/brainrot.js) - Text to video generator in the brainrot form. Learn about any topic from your favorite personalities 😼.
* [anon-kode](https://github.com/dnakov/anon-kode) - koding with any LLMs
* [unify](https://github.com/unifyai/unify) - Notion for AI Observability 📊
* [open-computer-use](https://github.com/llmhub-dev/open-computer-use) - The Open Framework for autonomous virtual computer agents at scale, fully open-source, safe, auditable, and production-ready.
* [IIMS-By-AI](https://github.com/aitenry/iims-by-ai) - AI-Powered Intelligent Information Management Platform
* [open-computer-use](https://github.com/coasty-ai/open-computer-use) - The Open Framework for autonomous virtual computer agents at scale, fully open-source, safe, auditable, and production-ready.

## Langchain

* [markitdown](https://github.com/microsoft/markitdown) ⭐ 199,212 | 🐛 848 | 🌐 Python | 📅 2026-11-07 - Python tool for converting files and office documents to Markdown.
* [ollama](https://github.com/ollama/ollama) ⭐ 188,689 | 🐛 4,888 | 🌐 Go | 📅 2026-12-01 - Get up and running with OpenAI gpt-oss, DeepSeek-R1, Gemma 3 and other models.
* [open-webui](https://github.com/open-webui/open-webui) ⭐ 159,934 | 🐛 219 | 🌐 Svelte | 📅 2026-12-01 - ChatGPT-Style WebUI for Ollama (Formerly Ollama WebUI)
* [langflow](https://github.com/logspace-ai/langflow) ⭐ 157,053 | 🐛 1,382 | 🌐 Python | 📅 2026-12-01 - ⛓️ LangFlow is a UI for LangChain, designed with react-flow to provide an effortless way to experiment and prototype flows.
* [langflow](https://github.com/langflow-ai/langflow) ⭐ 157,053 | 🐛 1,382 | 🌐 Python | 📅 2026-12-01 - ⛓️ Langflow is a dynamic graph where each node is an executable unit. Its modular and interactive design fosters rapid experimentation and prototyping, pushing hard on the limits of creativity.
* [langchain](https://github.com/hwchase17/langchain) ⭐ 150,223 | 🐛 808 | 🌐 Python | 📅 2026-12-01 - ⚡ Building applications with LLMs through composability ⚡
* [langchain](https://github.com/langchain-ai/langchain) ⭐ 150,223 | 🐛 808 | 🌐 Python | 📅 2026-12-01 - 🦜🔗 Build context-aware reasoning applications
* [llama.cpp](https://github.com/ggerganov/llama.cpp) ⭐ 136,857 | 🐛 2,721 | 🌐 C++ | 📅 2026-12-01 - Port of Facebook's LLaMA model in C/C++
* [headroom](https://github.com/chopratejas/headroom) ⭐ 81,221 | 🐛 346 | 🌐 Python | 📅 2026-12-01 - The Context Optimization Layer for LLM Applications
* [gpt\_academic](https://github.com/binary-husky/gpt_academic) ⭐ 71,746 | 🐛 331 | 🌐 Python | 📅 2026-01-25 - 为ChatGPT/GLM提供实用化交互界面，特别优化论文阅读/润色/写作体验，模块化设计，支持自定义快捷按钮&函数插件，支持Python和C++等项目剖析&自译解功能，PDF/LaTex论文翻译&总结功能，支持并行问询多种LLM模型，支持chatglm2等本地模型。兼容文心一言, moss, llama2, rwkv, claude2, 通义千问, 书生, 讯飞星火等。
* [litellm](https://github.com/berriai/litellm) ⭐ 64,233 | 🐛 5,747 | 🌐 Python | 📅 2026-12-01 - lightweight package to simplify LLM API calls - Azure, OpenAI, Cohere, Anthropic, Replicate. Manages input/output translation
* [llama](https://github.com/facebookresearch/llama) ⭐ 59,646 | 🐛 537 | 🌐 Python | 📅 2025-01-26 - Inference code for LLaMA models
* [Flowise](https://github.com/flowiseai/flowise) ⚠️ Archived - Drag & drop UI to build your customized LLM flow using LangchainJS
* [llama\_index](https://github.com/jerryjliu/llama_index) ⭐ 53,089 | 🐛 1,637 | 🌐 Python | 📅 2026-12-01 - LlamaIndex (GPT Index) is a project that provides a central interface to connect your LLM's with external data.
* [llama\_index](https://github.com/run-llama/llama_index) ⭐ 53,089 | 🐛 1,637 | 🌐 Python | 📅 2026-12-01 - LlamaIndex (formerly GPT Index) is a data framework for your LLM applications
* [text-generation-webui](https://github.com/oobabooga/text-generation-webui) ⭐ 47,755 | 🐛 873 | 🌐 Python | 📅 2026-08-17 - A gradio web UI for running Large Language Models like LLaMA, llama.cpp, GPT-J, OPT, and GALACTICA.
* [LibreChat](https://github.com/librechat-ai/librechat) ⭐ 47,714 | 🐛 1,101 | 🌐 TypeScript | 📅 2026-12-01 - Enhanced ChatGPT Clone: Features Agents, MCP, Skills, DeepSeek, Anthropic, AWS, OpenAI, Responses API, Azure, Groq, o1, GPT-5, Mistral, OpenRouter, Vertex AI, Gemini, Artifacts, AI model switching, message search, Code Interpreter, langchain, DALL-E-3, OpenAPI Actions, Functions, Secure Multi-User Auth, Presets, open-source for self-hosting. Active
* [sglang](https://github.com/sgl-project/sglang) ⭐ 39,247 | 🐛 7,609 | 🌐 Python | 📅 2026-12-01 - SGLang is a fast serving framework for large language models and vision language models.
* [MiniCPM-V](https://github.com/openbmb/minicpm-v) ⭐ 27,219 | 🐛 66 | 🌐 Python | 📅 2026-11-27 - MiniCPM-Llama3-V 2.5: A GPT-4V Level MLLM on Your Phone
* [ai-guide](https://github.com/liyupi/ai-guide) ⭐ 22,556 | 🐛 6 | 🌐 JavaScript | 📅 2026-11-25 - 程序员鱼皮的 AI 知识库，汇总热门的 AI 大模型和工具，比如 Deepseek 使用指南、提示词技巧、知识干货、应用场景、AI 变现、行业资讯、教程资源等一系列内容，帮助你快速掌握 AI 技术，走在时代前沿。涉及大模型 ChatGPT、Claude、Gemini、Deepseek、Deepseek-r1、QWEN、GROK 等；涉及技术 Spring AI、LangChain、RAG、MCP、A2A 等；涉及 Cursor 等工具。本项目为开源文档版本，网站已升级为编程导航 AI 板块
* [DB-GPT](https://github.com/csunny/db-gpt) ⭐ 20,352 | 🐛 552 | 🌐 Python | 📅 2026-11-30 - Interact your data and environment using the local GPT,  no data leaks, 100% privately, 100% security
* [alpaca-lora](https://github.com/tloen/alpaca-lora) ⭐ 18,873 | 🐛 364 | 🌐 Jupyter Notebook | 📅 2024-07-29 - Instruct-tune LLaMA on consumer hardware
* [langchain4j](https://github.com/langchain4j/langchain4j) ⭐ 13,462 | 🐛 1,240 | 🌐 Java | 📅 2026-11-30 - Java version of LangChain
* [dalai](https://github.com/cocktailpeanut/dalai) ⭐ 12,854 | 🐛 332 | 🌐 CSS | 📅 2024-06-18 - The simplest way to run LLaMA on your local machine
* [chainlit](https://github.com/chainlit/chainlit) ⚠️ Archived - Build Python LLM apps in minutes ⚡️
* [zen-mcp-server](https://github.com/beehiveinnovations/zen-mcp-server) ⭐ 11,868 | 🐛 155 | 🌐 Python | 📅 2026-11-23 - All Of The Above] working as one.
* [tensorzero](https://github.com/tensorzero/tensorzero) ⚠️ Archived - TensorZero creates a feedback loop for optimizing LLM applications — turning production data into smarter, faster, and cheaper models.
* [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) ⭐ 10,707 | 🐛 747 | 🌐 Python | 📅 2026-11-23 - Python bindings for llama.cpp
* [local-deep-research](https://github.com/learningcircuit/local-deep-research) ⭐ 9,702 | 🐛 2,489 | 🌐 Python | 📅 2026-12-01 - Local Deep Research achieves \~95% on SimpleQA benchmark (tested with GPT-4.1-mini). Supports local and cloud LLMs (Ollama, Google, Anthropic, ...). Searches 10+ sources - arXiv, PubMed, web, and your private documents. Everything Local.
* [sdk-python](https://github.com/strands-agents/sdk-python) ⭐ 9,329 | 🐛 1,419 | 🌐 TypeScript | 📅 2026-12-01 - A model-driven approach to building AI agents in just a few lines of code.
* [harness-sdk](https://github.com/strands-agents/harness-sdk) ⭐ 9,329 | 🐛 1,419 | 🌐 TypeScript | 📅 2026-12-01 - A model-driven approach to building AI agents in just a few lines of code.
* [LangChain-Chinese-Getting-Started-Guide](https://github.com/liaokongvfx/langchain-chinese-getting-started-guide) ⭐ 9,145 | 🐛 2 | 📅 2026-04-22 - LangChain 的中文入门教程
* [nexa-sdk](https://github.com/nexaai/nexa-sdk) ⭐ 8,567 | 🐛 99 | 🌐 Go | 📅 2026-11-30 - Run the latest LLMs and VLMs across GPU, NPU, and CPU with bindings for Python, Android Java, and iOS Swift, getting up and running quickly with OpenAI gpt-oss, Gemma 3, Qwen3, and more.
* [reor](https://github.com/reorproject/reor) ⚠️ Archived - Private & local AI personal knowledge management app for high entropy people.
* [honcho](https://github.com/plastic-labs/honcho) ⭐ 8,354 | 🐛 210 | 🌐 Python | 📅 2026-11-30 - Memory library for building stateful agents
* [go-stock](https://github.com/arvinlovegood/go-stock) ⭐ 8,320 | 🐛 25 | 🌐 Go | 📅 2026-11-30 - 🦄🦄🦄AI赋能股票分析：自选股行情获取，成本盈亏展示，涨跌报警推送，市场整体/个股情绪分析，K线技术指标分析等。数据全部保留在本地。支持DeepSeek，OpenAI， Ollama，LMStudio，AnythingLLM，硅基流动，火山方舟，阿里云百炼等平台或模型。
* [Yuxi-Know](https://github.com/xerrors/yuxi-know) ⭐ 7,761 | 🐛 61 | 🌐 Python | 📅 2026-12-01 - 基于大模型 RAG 知识库的知识图谱问答系统。Llamaindex + VueJS + Flask + Neo4j。大模型适配 OpenAI、国内主流大模型平台的模型调用、本地 vllm 部署。支持推理模型DeepSeek-R1、联网检索。
* [opencompass](https://github.com/internlm/opencompass) ⭐ 7,658 | 🐛 350 | 🌐 Python | 📅 2026-12-01 - OpenCompass is an LLM evaluation platform, supporting a wide range of models (LLaMA, LLaMa2, ChatGLM2, ChatGPT, Claude, etc) over 50+ datasets.
* [opencompass](https://github.com/open-compass/opencompass) ⭐ 7,658 | 🐛 350 | 🌐 Python | 📅 2026-12-01 - OpenCompass is an LLM evaluation platform, supporting a wide range of models (LLaMA, LLaMa2, ChatGLM2, ChatGPT, Claude, etc) over 50+ datasets.
* [open\_llama](https://github.com/openlm-research/open_llama) ⭐ 7,515 | 🐛 40 | 📅 2023-07-16 - OpenLLama - a permissively licensed open source reproduction of Meta AI's LLaMA. 🦙 „OpenLLaMA exhibits comparable performance to the original LLaMA and GPT-J across a majority of tasks, and outperforms them in some tasks.“ 👀
* [llama-swap](https://github.com/mostlygeek/llama-swap) ⭐ 6,360 | 🐛 116 | 🌐 Go | 📅 2026-12-01 - Model swapping for llama.cpp (or any local OpenAPI compatible server)
* [video-subtitle-master](https://github.com/buxuku/video-subtitle-master) ⭐ 6,228 | 🐛 73 | 🌐 TypeScript | 📅 2026-11-25 - 批量为视频或者音频生成字幕，并可批量将字幕翻译成其它语言。这是一个客户端工具, 跨平台支持 mac 和 windows 系统, 支持百度，火山，deeplx, openai, deepseek, ollama 等多个翻译服务
* [SmartSub](https://github.com/buxuku/smartsub) ⭐ 6,228 | 🐛 73 | 🌐 TypeScript | 📅 2026-11-25 - 「妙幕」是一款跨平台客户端工具，可以批量为视频或者音频生成字幕文件，并支持对字幕进行翻译，支持百度、火山、openai、ollama、deepseek 等多家翻译
* [paperless-ai](https://github.com/clusterzx/paperless-ai) ⭐ 6,191 | 🐛 7 | 🌐 TypeScript | 📅 2026-11-30 - An automated document analyzer for Paperless-ngx using OpenAI API and Ollama (Mistral, llama, phi 3, gemma 2) to automatically analyze and tag your documents.
* [gpustack](https://github.com/gpustack/gpustack) ⭐ 6,145 | 🐛 848 | 🌐 Python | 📅 2026-12-01 - Manage GPU clusters for running AI models
* [LaWGPT](https://github.com/pengxiao-song/lawgpt) ⭐ 6,051 | 🐛 86 | 🌐 Python | 📅 2024-06-11 - 🎉 Repo for LaWGPT, Chinese-Llama tuned with Chinese Legal knowledge. 基于中文法律知识的大语言模型
* [shimmy](https://github.com/michael-a-kuykendall/shimmy) ⭐ 6,041 | 🐛 9 | 🌐 Rust | 📅 2026-11-12 - ⚡ Python-free Rust inference server — OpenAI-API compatible. GGUF + SafeTensors, hot model swap, auto-discovery, single binary. FREE now, FREE forever.
* [agentops](https://github.com/agentops-ai/agentops) ⭐ 5,979 | 🐛 208 | 🌐 Python | 📅 2026-06-25 - Python SDK for AI agent monitoring, LLM cost tracking, benchmarking, and more. Integrates with most LLMs and agent frameworks like CrewAI, Langchain, and Autogen
* [MedicalGPT](https://github.com/shibing624/medicalgpt) ⭐ 5,906 | 🐛 6 | 🌐 Python | 📅 2026-09-15 - MedicalGPT: Training Your Own Medical GPT Model with ChatGPT Training Pipeline. 训练医疗大模型，实现包括二次预训练、有监督微调、奖励建模、强化学习训练。
* [coze-loop](https://github.com/coze-dev/coze-loop) ⭐ 5,803 | 🐛 103 | 🌐 Go | 📅 2026-11-17 - Next-generation AI Agent Optimization Platform: Cozeloop addresses challenges in AI agent development by providing full-lifecycle management capabilities from development, debugging, and evaluation to monitoring.
* [switch](https://github.com/sandbox-quantum/switch) ⭐ 4,965 | 🐛 609 | 🌐 Python | 📅 2026-12-01 - Open-source AI teammates in Slack, Teams, Discord, Telegram and Mattermost. Bring Claude Code, Codex, Gemini (Antigravity), Cursor, GitHub Copilot or your own agent on any model, and connect them to GitHub, Jira, Notion, Linear, Google Workspace and more. Self-hosted multi-agent orchestration with MCP.
* [locally-uncensored](https://github.com/purpledoubled/locally-uncensored) ⭐ 4,825 | 🐛 27 | 🌐 TypeScript | 📅 2026-11-24 - All-in-one local AI app. Uncensored chat, image generation, and video creation — offline, private, beautiful. Powered by Ollama & ComfyUI.
* [langroid](https://github.com/langroid/langroid) ⭐ 4,155 | 🐛 51 | 🌐 Python | 📅 2026-11-28 - Harness LLMs with Multi-Agent Programming
* [Ask-Anything](https://github.com/opengvlab/ask-anything) ⭐ 3,359 | 🐛 74 | 🌐 Python | 📅 2026-07-17 - ChatGPT with video understanding! And many more supported LMs such as miniGPT4, StableLM, and MOSS.
* [CyberScraper-2077](https://github.com/itsowen/cyberscraper-2077) ⭐ 3,310 | 🐛 2 | 🌐 Python | 📅 2026-10-12 - A Powerful web scraper powered by LLM | OpenAI, Gemini & Ollama
* [lsp-ai](https://github.com/silasmarvin/lsp-ai) ⭐ 3,222 | 🐛 46 | 🌐 Rust | 📅 2025-01-07 - LSP-AI is an open-source language server that serves as a backend for AI-powered functionality, designed to assist and empower software engineers, not replace them.
* [InternGPT](https://github.com/opengvlab/interngpt) ⭐ 3,201 | 🐛 21 | 🌐 Python | 📅 2024-08-20 - InternGPT (iGPT) is an open source demo platform where you can easily showcase your AI models. Now it supports DragGAN, ChatGPT, ImageBind, multimodal chat like GPT-4, SAM, interactive image editing, etc. Try it at igpt.opengvlab.com
* [LLaMA-Omni](https://github.com/ictnlp/llama-omni) ⭐ 3,146 | 🐛 53 | 🌐 Python | 📅 2025-05-19 - LLaMA-Omni is a low-latency and high-quality end-to-end speech interaction model built upon Llama-3.1-8B-Instruct, aiming to achieve speech capabilities at the GPT-4o level.
* [GPTQ-for-LLaMa](https://github.com/qwopqwop200/gptq-for-llama) ⭐ 3,069 | 🐛 63 | 🌐 Python | 📅 2024-07-13 - 4 bits quantization of LLaMA using GPTQ
* [EasyEdit](https://github.com/zjunlp/easyedit) ⭐ 2,950 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2026-11-07 - An Easy-to-use Knowledge Editing Framework for LLMs.
* [deep-eye](https://github.com/zakirkun/deep-eye) ⭐ 2,832 | 🐛 14 | 🌐 Python | 📅 2026-10-30 - An advanced AI-driven vulnerability scanner and penetration testing tool that integrates multiple AI providers (OpenAI, Grok, OLLAMA, Claude) with comprehensive security testing modules for automated bug hunting, intelligent payload generation, and professional reporting.
* [Alpaca-CoT](https://github.com/phoebussi/alpaca-cot) ⭐ 2,785 | 🐛 35 | 🌐 Jupyter Notebook | 📅 2023-12-12 - We unified the interfaces of instruction-tuning data (e.g., CoT data), multiple LLMs and parameter-efficient methods (e.g., lora, p-tuning) together for easy use. We welcome open-source enthusiasts to initiate any meaningful PR on this repo and integrate as many LLM related technologies as possible. 我们打造了方便研究人员上手和使用大模型等微调平台，我们欢迎开源爱好者发起任何有意义的pr！
* [papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero) ⭐ 2,723 | 🐛 77 | 🌐 JavaScript | 📅 2026-11-28 - Zotero chat PDF with GPT, ChatGPT, Claude, Gemini, DeepSeek
* [xturing](https://github.com/stochasticai/xturing) ⭐ 2,681 | 🐛 11 | 🌐 Python | 📅 2026-11-05 - Build and control your own LLMs
* [generative-ai](https://github.com/genieincodebottle/generative-ai) ⭐ 2,681 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-11-28 - Comprehensive resources on Generative AI, including a detailed roadmap, projects, use cases, interview preparation, and coding preparation.
* [eva](https://github.com/georgia-tech-db/eva) ⚠️ Archived - Database system for building simpler and faster AI-powered applications
* [evadb](https://github.com/georgia-tech-db/evadb) ⚠️ Archived - Database system for AI-powered apps
* [TranslateBookWithLLM](https://github.com/hydropix/translatebookwithllm) ⭐ 2,640 | 🐛 11 | 🌐 Python | 📅 2026-11-27 - A python script designed to translate large amounts of text with an LLM, Ollama, OpenAI, Gemini and OpenRouter API
* [TranslateBooksWithLLMs](https://github.com/hydropix/translatebookswithllms) ⭐ 2,640 | 🐛 11 | 🌐 Python | 📅 2026-11-27 - Translate full-length books and documents with Ollama, OpenAI (comptabible), Gemini, Mistral, Poe or OpenRouter. Preserves formatting. Resumes where you left off. No file size limits.
* [code-review-gpt](https://github.com/mattzcarey/code-review-gpt) ⭐ 2,540 | 🐛 32 | 🌐 TypeScript | 📅 2026-10-21 - Your personal code reviewer powered by LLMs (OpenAI GPT-3.5/4, Llama2, Azure AI) & Embeddings ⚡️ Improve code quality and catch bugs before you break production 🚀
* [api-for-open-llm](https://github.com/xusenlinzy/api-for-open-llm) ⭐ 2,453 | 🐛 23 | 🌐 Python | 📅 2024-09-26 - openai style api for open large language models, using LLMs just as chatgpt! 开源大模型的统一后端接口
* [autolabel](https://github.com/refuel-ai/autolabel) ⭐ 2,329 | 🐛 80 | 🌐 Python | 📅 2025-03-05 - Label, clean and enrich text datasets with LLMs.
* [company-research-agent](https://github.com/pogjester/company-research-agent) ⭐ 2,324 | 🐛 2 | 🌐 Python | 📅 2026-11-03 - An agentic company research tool powered by LangGraph and Tavily that conducts deep diligence on companies using a multi-agent framework. It leverages Google's Gemini 2.0 Flash and OpenAI's GPT-4.1 on the backend for inference.
* [company-research-agent](https://github.com/guy-hartstein/company-research-agent) ⭐ 2,324 | 🐛 2 | 🌐 Python | 📅 2026-11-03 - An agentic company research tool powered by LangGraph and Tavily that conducts deep diligence on companies using a multi-agent framework. It leverages Google's Gemini 2.0 Flash and OpenAI's GPT-4.1 on the backend for inference.
* [FindTheChatGPTer](https://github.com/chenking2020/findthechatgpter) ⭐ 2,005 | 🐛 8 | 📅 2023-08-14 - ChatGPT爆火，开启了通往AGI的关键一步，本项目旨在汇总那些ChatGPT的开源平替们，包括文本大模型、多模态大模型等，为大家提供一些便利
* [kubewall](https://github.com/kubewall/kubewall) ⭐ 1,949 | 🐛 29 | 🌐 TypeScript | 📅 2026-11-25 - LMStudio)
* [agentkit](https://github.com/bcg-x-official/agentkit) ⚠️ Archived - Starter-kit to build constrained agents with Nextjs, FastAPI and Langchain
* [openai-quickstart](https://github.com/djangopeng/openai-quickstart) ⭐ 1,788 | 🐛 35 | 🌐 Jupyter Notebook | 📅 2025-03-08 - A comprehensive guide to understanding and implementing large language models with hands-on examples using LangChain for GenAI applications.
* [llm-ui](https://github.com/llm-ui-kit/llm-ui) ⭐ 1,749 | 🐛 18 | 🌐 TypeScript | 📅 2026-09-29 - The React library for LLMs
* [llm-ui](https://github.com/richardgill/llm-ui) ⭐ 1,749 | 🐛 18 | 🌐 TypeScript | 📅 2026-09-29 - The React library for LLMs
* [LLPhant](https://github.com/theodo-group/llphant) ⭐ 1,719 | 🐛 44 | 🌐 PHP | 📅 2026-11-30 - LLPhant - A comprehensive PHP Generative AI Framework using OpenAI GPT 4. Inspired by Langchain and LLamaIndex
* [LLPhant](https://github.com/llphant/llphant) ⭐ 1,719 | 🐛 44 | 🌐 PHP | 📅 2026-11-30 - LLPhant - A comprehensive PHP Generative AI Framework using OpenAI GPT 4. Inspired by Langchain
* [vllm-mlx](https://github.com/waybarrios/vllm-mlx) ⭐ 1,660 | 🐛 105 | 🌐 Python | 📅 2026-12-01 - OpenAI and Anthropic compatible server for Apple Silicon. Run LLMs and vision-language models (Llama, Qwen-VL, LLaVA) with continuous batching, MCP tool calling, and multimodal support. Native MLX backend, 400+ tok/s. Works with Claude Code.
* [Controllable-RAG-Agent](https://github.com/nirdiamant/controllable-rag-agent) ⭐ 1,637 | 🐛 6 | 🌐 Jupyter Notebook | 📅 2026-11-01 - This repository provides an advanced Retrieval-Augmented Generation (RAG) solution for complex question answering. It uses sophisticated graph based algorithm to handle the tasks.
* [ExtractThinker](https://github.com/enoch3712/extractthinker) ⭐ 1,609 | 🐛 5 | 🌐 Python | 📅 2026-09-16 - ExtractThinker is a Document Intelligence library for LLMs, offering ORM-style interaction for flexible and powerful document workflows.
* [llm-chain](https://github.com/sobelio/llm-chain) ⭐ 1,602 | 🐛 42 | 🌐 Rust | 📅 2024-10-31 - `llm-chain` is a powerful rust crate for building chains in large language models allowing you to summarise text and complete complex tasks
* [rag-stack](https://github.com/psychic-api/rag-stack) ⭐ 1,581 | 🐛 27 | 🌐 TypeScript | 📅 2026-10-12 - 🤖 Deploy a private ChatGPT alternative hosted within your VPC. 🔮 Connect it to your organization's knowledge base and use it as a corporate oracle. Supports open-source LLMs like Llama 2, Falcon, and GPT4All.
* [MLE-agent](https://github.com/mlsysops/mle-agent) ⭐ 1,578 | 🐛 33 | 🌐 Python | 📅 2026-07-10 - 🤖 MLE-Agent: Your intelligent companion for seamless AI engineering and research. 🔍 Integrate with arxiv and paper with code to provide better code/research plans 🧰 OpenAI, Anthropic, Ollama, etc supported. :fireworks: Code RAG
* [KoAlpaca](https://github.com/beomi/koalpaca) ⭐ 1,570 | 🐛 10 | 🌐 Jupyter Notebook | 📅 2024-10-25 - KoAlpaca: Korean Alpaca Model based on Stanford Alpaca (feat. LLAMA and Polyglot-ko)
* [Multimodal-GPT](https://github.com/open-mmlab/multimodal-gpt) ⭐ 1,515 | 🐛 22 | 🌐 Python | 📅 2023-06-04 - Multimodal-GPT
* [llama-lab](https://github.com/run-llama/llama-lab) ⚠️ Archived - if you build a space with @gpt\_index, just fill out this form here!  credits for llama agi go to logan, who helped to pioneer this from scratch:
* [rocketnotes](https://github.com/fynnfluegge/rocketnotes) ⭐ 1,496 | 🐛 60 | 🌐 TypeScript | 📅 2026-04-23 - AI-powered Markdown note taking app - Leverage vector embeddings and LLMs with your personal notes - 100% local or in the cloud
* [minuet-ai.nvim](https://github.com/milanglacier/minuet-ai.nvim) ⭐ 1,468 | 🐛 13 | 🌐 Lua | 📅 2026-11-30 - 💃 Dance with Intelligence in Your Code. Minuet offers code completion as-you-type from popular LLMs including OpenAI, Gemini, Claude, Ollama, Llama.cpp, Codestral, and more.
* [generative\_ai\_with\_langchain](https://github.com/benman1/generative_ai_with_langchain) ⭐ 1,462 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-09-26 - Build large language model (LLM) apps with Python, ChatGPT and other models. This is the companion repository for the book on generative AI with LangChain.
* [llama.go](https://github.com/gotzmann/llama.go) ⭐ 1,402 | 🐛 16 | 🌐 Go | 📅 2024-09-20 - llama.go is like llama.cpp in pure Golang!
* [langchat](https://github.com/tycoding/langchat) ⭐ 1,371 | 🐛 2 | 🌐 Vue | 📅 2026-09-27 - Claude 等大模型), Java生态下AI大模型产品解决方案，快速构建企业级AI知识库、AI机器人应用
* [langchain-rust](https://github.com/abraxas-365/langchain-rust) ⭐ 1,366 | 🐛 11 | 🌐 Rust | 📅 2026-11-23 - 🦜️🔗LangChain for Rust, the easiest way to write LLM-based programs in Rust
* [tools](https://github.com/strands-agents/tools) ⚠️ Archived - A set of tools that gives agents powerful capabilities.
* [openinference](https://github.com/arize-ai/openinference) ⭐ 1,346 | 🐛 311 | 🌐 Python | 📅 2026-11-28 - OpenTelemetry Instrumentation for AI Observability
* [GoModel](https://github.com/enterpilot/gomodel) ⭐ 1,341 | 🐛 166 | 🌐 Go | 📅 2026-11-30 - AI gateway written in Go. Lightweight unified OpenAI-compatible API for OpenAI, Anthropic, Gemini, Groq, xAI & Ollama. LiteLLM alternative with observability, guardrails, streaming, costs and usage tracking.
* [azure-openai-proxy](https://github.com/stulzq/azure-openai-proxy) ⭐ 1,331 | 🐛 18 | 🌐 Go | 📅 2024-06-25 - Azure OpenAI Service Proxy. Convert OpenAI official API request to Azure OpenAI API request. Support GPT-4,Embeddings,Langchain. Adapter from OpenAI to Azure OpenAI.
* [Jlama](https://github.com/tjake/jlama) ⭐ 1,313 | 🐛 53 | 🌐 Java | 📅 2025-10-12 - Jlama is a modern LLM inference engine for Java
* [sre](https://github.com/smythos/sre) ⭐ 1,309 | 🐛 36 | 🌐 TypeScript | 📅 2026-04-03 - The Operating System for Agents
* [alpaca-electron](https://github.com/itspi3141/alpaca-electron) ⭐ 1,300 | 🐛 33 | 🌐 JavaScript | 📅 2024-04-04 - An even simpler way to run Alpaca
* [search2ai](https://github.com/fatwang2/search2ai) ⭐ 1,289 | 🐛 15 | 🌐 TypeScript | 📅 2026-11-17 - Help your LLMs online
* [basaran](https://github.com/hyperonym/basaran) ⚠️ Archived - Basaran is an open-source alternative to the OpenAI text completion API. It provides a compatible streaming API for your Hugging Face Transformers-based text generation models.
* [sage](https://github.com/storia-ai/sage) ⚠️ Archived - Chat with any codebase in under two minutes | Fully local or via third-party APIs
* [Automodel](https://github.com/nvidia-nemo/automodel) ⭐ 1,111 | 🐛 568 | 🌐 Python | 📅 2026-12-01 - Pytorch Distributed native training library for LLMs/VLMs with OOTB Hugging Face support
* [search\_with\_ai](https://github.com/yokingma/search_with_ai) ⭐ 1,064 | 🐛 2 | 🌐 TypeScript | 📅 2026-09-01 - 🤖 Free Search with AI, 💡 Open-Source Perplexity, 📍 Support Ollama/SearXNG, Support Docker deployment.  让AI大模型和搜索引擎回答你的问题，支持本地大模型(Ollama)、聚合搜索引擎SearXNG，支持Docker一键部署。
* [RepoAgent](https://github.com/openbmb/repoagent) ⭐ 1,061 | 🐛 13 | 🌐 Python | 📅 2024-12-23 - An LLM-powered repository agent designed to assist developers and teams in generating documentation and understanding repositories quickly.
* [llama-int8](https://github.com/tloen/llama-int8) ⭐ 1,029 | 🐛 16 | 🌐 Python | 📅 2023-03-17 - Quantized inference code for LLaMA models
* [pyllamacpp](https://github.com/nomic-ai/pyllamacpp) ⚠️ Archived - Official supported Python bindings for llama.cpp + gpt4all
* [CareGPT](https://github.com/wangrongsheng/caregpt) ⚠️ Archived - 🌞 CareGPT (关怀GPT)是一个医疗大语言模型，同时它集合了数十个公开可用的医疗微调数据集和开放可用的医疗大语言模型，包含LLM的训练、测评、部署等以促进医疗LLM快速发展。Medical LLM, Open Source Driven for a Healthy Future.
* [vectordb-recipes](https://github.com/lancedb/vectordb-recipes) ⭐ 995 | 🐛 9 | 🌐 Jupyter Notebook | 📅 2026-11-04 - High quality resources & applications for LLMs, multi-modal models and VectorDBs
* [samples](https://github.com/strands-agents/samples) ⭐ 952 | 🐛 60 | 🌐 Python | 📅 2026-11-30 - Agent samples built using the Strands Agents SDK.
* [GenAI\_LLM\_timeline](https://github.com/hollobit/genai_llm_timeline) ⭐ 945 | 🐛 6 | 📅 2024-05-19 - ChatGPT, GenerativeAI and LLMs Timeline
* [auto-news](https://github.com/finaldie/auto-news) ⭐ 915 | 🐛 4 | 🌐 Python | 📅 2025-07-19 - A personal news aggregator to pull information from multi-sources + LLM (ChatGPT via LangChain) to help us reading efficiently with less noises, the sources including: Tweets, RSS, YouTube, Web Articles, Reddit, and personal Journal notes.
* [PIXIU](https://github.com/chancefocus/pixiu) ⭐ 896 | 🐛 13 | 🌐 Jupyter Notebook | 📅 2026-10-08 - This repository introduces PIXIU, an open-source resource featuring the first financial large language models (LLMs), instruction tuning data, and evaluation benchmarks to holistically assess financial LLMs. Our goal is to continually push forward the open-source development of financial artificial intelligence (AI).
* [PIXIU](https://github.com/the-finai/pixiu) ⭐ 896 | 🐛 13 | 🌐 Jupyter Notebook | 📅 2026-10-08 - This repository introduces PIXIU, an open-source resource featuring the first financial large language models (LLMs), instruction tuning data, and evaluation benchmarks to holistically assess financial LLMs. Our goal is to continually push forward the open-source development of financial artificial intelligence (AI).
* [kronk](https://github.com/ardanlabs/kronk) ⭐ 877 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Your personal engine for running open source models locally. Use Go for hardware accelerated local inference with llama.cpp directly integrated into your Go applications via the yzma module. Kronk provides a high-level API that feels similar to using an OpenAI compatible API. Kronk also provides a model server to run local work
* [entaoai](https://github.com/akshata29/entaoai) ⭐ 865 | 🐛 13 | 🌐 TypeScript | 📅 2025-01-02 - Chat and Ask on your own data.  Accelerator to quickly upload your own enterprise data and use OpenAI services to chat to that uploaded data and ask questions
* [helix](https://github.com/helixml/helix) ⭐ 835 | 🐛 161 | 🌐 Go | 📅 2026-12-01 - ♾️ Helix is a private GenAI stack for building AI applications with declarative pipelines, knowledge (RAG), API bindings, and first-class testing.
* [llama3.java](https://github.com/mukel/llama3.java) ⭐ 820 | 🐛 18 | 🌐 Java | 📅 2026-11-26 - Practical Llama 3 inference in Java
* [ai-gateway](https://github.com/langdb/ai-gateway) ⭐ 811 | 🐛 30 | 🌐 Rust | 📅 2026-06-30 - Govern, Secure, and Optimize your AI Traffic. AI Gateway provides unified interface to all LLMs using OpenAI API format with a focus on performance and reliability. Built in Rust.
* [vllora](https://github.com/vllora/vllora) ⭐ 811 | 🐛 30 | 🌐 Rust | 📅 2026-06-30 - Debug your AI agents
* [QiZhenGPT](https://github.com/cmkrg/qizhengpt) ⭐ 783 | 🐛 8 | 🌐 Python | 📅 2024-08-09 - QiZhenGPT: An Open Source Chinese Medical Large Language Model｜一个开源的中文医疗大语言模型
* [llm-books](https://github.com/morsoli/llm-books) ⭐ 761 | 🐛 6 | 🌐 Python | 📅 2024-11-29 - 利用LLM构建应用实践笔记
* [semantic-search-nextjs-pinecone-langchain-chatgpt](https://github.com/dabit3/semantic-search-nextjs-pinecone-langchain-chatgpt) ⭐ 760 | 🐛 1 | 🌐 TypeScript | 📅 2026-02-26 - Embeds text files into vectors, stores them on Pinecone, and enables semantic search using GPT3 and Langchain in a Next.js UI
* [swarmclaw](https://github.com/swarmclawai/swarmclaw) ⭐ 719 | 🐛 25 | 🌐 TypeScript | 📅 2026-06-30 - Self-hosted multi-agent AI runtime with MCP server support. Build, orchestrate, and run autonomous agents with memory, skills, schedules, and 23+ LLM providers (Claude, GPT, Gemini, OpenRouter, Ollama).
* [openyak](https://github.com/openyak/openyak) ⭐ 695 | 🐛 9 | 🌐 TypeScript | 📅 2026-09-05 - OpenYak — open-source local AI agent for Windows, macOS, and Linux. A private, BYOK alternative to Claude Code, Claude for Work, and OpenAI Codex with 20+ tools, 100+ models via OpenRouter, MCP, and Ollama. Free, MIT-licensed, no telemetry.
* [obsidian-local-gpt](https://github.com/pfrankov/obsidian-local-gpt) ⭐ 678 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-26 - Local Ollama and OpenAI-like GPT's assistance for maximum privacy and offline access
* [LangChain-Tutorials](https://github.com/sugarforever/langchain-tutorials) ⭐ 659 | 🐛 4 | 🌐 Jupyter Notebook | 📅 2024-09-30 - 挺好奇ChatGPT那种流式输出，费了牛劲，堆砌出了基于Python LangChain的实现，涵盖控制台和Web3应用的异步流式输出。Python异步编程还需深入学习🧐代码👇视频分享👇bilibili:   #LangChain #ChatGPT #OpenAI
* [LlmTornado](https://github.com/lofcz/llmtornado) ⭐ 656 | 🐛 7 | 🌐 C# | 📅 2026-11-25 - The .NET library to build AI systems with 100+ LLM APIs: Anthropic, Azure, Cohere, DeepInfra, DeepSeek, Google, Groq, Mistral, MoonshotAI, Ollama, OpenAI, OpenRouter, Perplexity, vLLM, Voyage, xAI, and many more!
* [llama\_index\_starter\_pack](https://github.com/logan-markewich/llama_index_starter_pack) ⭐ 632 | 🐛 4 | 🌐 Python | 📅 2024-08-28 - This repository provides very basic flask, streamlit, and docker examples for the llama\_index (fka gpt\_index) package
* [chats](https://github.com/sdcb/chats) ⭐ 624 | 🐛 15 | 🌐 C# | 📅 2026-11-22 - User-friendly Enterprise Ready AI Interface (Supports Ollama, OpenAI API, DeepSeek...)
* [LLamaTuner](https://github.com/jianzhnie/llamatuner) ⭐ 622 | 🐛 18 | 🌐 Python | 📅 2025-01-24 - Easy and Efficient Finetuning  LLMs. (Supported LLama, LLama2, LLama3, Qwen,  Baichuan, GLM , Falcon) 大模型高效量化训练+部署.
* [kani](https://github.com/zhudotexe/kani) ⭐ 618 | 🐛 7 | 🌐 Python | 📅 2026-10-29 - kani (カニ) is a highly hackable microframework for chat-based language models with tool use/function calling. (NLP-OSS @ EMNLP 2023)
* [agentchain](https://github.com/jina-ai/agentchain) ⭐ 612 | 🐛 7 | 🌐 Python | 📅 2023-04-11 - Chain together LLMs for reasoning & orchestrate multiple large models for accomplishing complex tasks
* [GPT-Actions](https://github.com/anil-matcha/gpt-actions) ⭐ 601 | 🐛 2 | 🌐 Python | 📅 2026-11-30 - GPT Auth provides a user-friendly solution to quickly setup oauth for your custom GPT and self-host it.
* [dr-doc-search](https://github.com/namuan/dr-doc-search) ⭐ 597 | 🐛 6 | 🌐 Python | 📅 2024-10-01 - Converse with book - Built with GPT-3
* [VLog](https://github.com/showlab/vlog) ⭐ 588 | 🐛 9 | 🌐 Python | 📅 2025-03-13 - Transform Video as a Document with ChatGPT, CLIP, BLIP2, GRIT, Whisper, LangChain.
* [godot-dodo](https://github.com/minosvasilias/godot-dodo) ⭐ 573 | 🐛 7 | 🌐 Python | 📅 2023-05-26 - Finetuning large language models for GDScript generation.
* [snowChat](https://github.com/kaarthik108/snowchat) ⭐ 551 | 🐛 9 | 🌐 Python | 📅 2025-02-16 - Chat on you're snowflake database - Text to SQL
* [aikit](https://github.com/sozercan/aikit) ⭐ 544 | 🐛 37 | 🌐 Go | 📅 2026-11-30 - 🏗️ Fine-tune, build, and deploy open-source LLMs easily!
* [aikit](https://github.com/kaito-project/aikit) ⭐ 544 | 🐛 37 | 🌐 Go | 📅 2026-11-30 - 🏗️ Fine-tune, build, and deploy open-source LLMs easily!
* [ai-agents](https://github.com/huangjia2019/ai-agents) ⭐ 534 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2025-11-05 - 异步图书：《大模型应用开发 动手做AI Agent》 - 这是一些非常简单的入门示例，重在引导新手入门，目前LLM开发领域发展很快，本书只是一个提纲挈领。更多的示例和代码大家可以去OpenAI Cookbook, LangChain Example中去挖掘。
* [restai](https://github.com/apocas/restai) ⭐ 519 | 🐛 59 | 🌐 Python | 📅 2026-11-24 - RESTai is an AIaaS (AI as a Service) open-source platform. Built on top of LlamaIndex & Langchain. Supports any public LLM supported by LlamaIndex and any local LLM suported by Ollama/vLLM/etc. Precise embeddings usage and tuning. Built-in image generation (Dall-E, SD, Flux) and dynamic loading generators.
* [talk-codebase](https://github.com/rsaryev/talk-codebase) ⚠️ Archived - Tool for chatting with your codebase and docs using OpenAI, LlamaCpp, and GPT-4-All
* [WorkflowAI](https://github.com/workflowai/workflowai) ⚠️ Archived - WorkflowAI is an open-source platform where product and engineering teams  collaborate to build and iterate on AI features.
* [boxcars](https://github.com/boxcarsai/boxcars) ⭐ 461 | 🐛 11 | 🌐 Ruby | 📅 2026-11-14 - Building applications with composability using Boxcars with LLM's. Inspired by LangChain.
* [GPTRouter](https://github.com/writesonic/gptrouter) ⭐ 452 | 🐛 10 | 🌐 TypeScript | 📅 2024-04-10 - Smoothly Manage Multiple LLMs (OpenAI, Anthropic, Azure) and Image Models (Dall-E, SDXL), Speed Up Responses, and Ensure Non-Stop Reliability.
* [ChatLLM](https://github.com/yuanjie-ai/chatllm) ⭐ 444 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2024-09-24 - 轻松玩转LLM兼容openai\&langchain，支持文心一言、讯飞星火、腾讯混元、智谱ChatGLM等
* [langchain-swift](https://github.com/buhe/langchain-swift) ⚠️ Archived - 🚀 LangChain for Swift. Optimized for iOS, macOS, watchOS (part) and visionOS.(beta)
* [dialog](https://github.com/talkdai/dialog) ⭐ 427 | 🐛 24 | 🌐 Python | 📅 2024-12-18 - RAG LLM Ops App for easy deployment and testing
* [llm-strategy](https://github.com/blackhc/llm-strategy) ⭐ 402 | 🐛 5 | 🌐 Python | 📅 2025-03-03 - Directly Connecting Python to LLMs - Dataclasses & Interfaces <-> LLMs
* [Zhongjing](https://github.com/suprityoung/zhongjing) ⭐ 402 | 🐛 13 | 🌐 Python | 📅 2023-12-12 - A Chinese medical ChatGPT based on LLaMa, training from large-scale pretrain corpus and multi-turn dialogue dataset.
* [gpt4all-ts](https://github.com/nomic-ai/gpt4all-ts) ⭐ 397 | 🐛 16 | 🌐 TypeScript | 📅 2024-03-16 - gpt4all and llama typescript bindings
* [point-alpaca](https://github.com/pointnetwork/point-alpaca) ⭐ 396 | 🐛 12 | 🌐 Python | 📅 2023-03-22 - we release our weights from recreated stanford alpaca 7b - llama finetuned on synthetic instruction dataset. it's surprisingly good:(keep in mind, the following results is just from the smallest 7b model; gpt-3 is 175b)
* [Auto-Llama-cpp](https://github.com/rhohndorf/auto-llama-cpp) ⭐ 380 | 🐛 5 | 🌐 Python | 📅 2024-04-08 - Uses Auto-GPT with Llama.cpp
* [azure-search-openai-javascript](https://github.com/azure-samples/azure-search-openai-javascript) ⭐ 327 | 🐛 2 | 🌐 TypeScript | 📅 2026-11-06 - A TypeScript sample app for the Retrieval Augmented Generation pattern running on Azure, using Azure AI Search for retrieval and Azure OpenAI and LangChain large language models (LLMs) to power ChatGPT-style and Q\&A experiences.
* [BayLing](https://github.com/ictnlp/bayling) ⭐ 318 | 🐛 13 | 🌐 Python | 📅 2024-12-03 - “百聆”是一个基于LLaMA的语言对齐增强的英语/中文大语言模型，具有优越的英语/中文能力，在多语言和通用任务等多项测试中取得ChatGPT 90%的性能。BayLing is an English/Chinese LLM equipped with advanced language alignment, showing superior capability in English/Chinese generation, instruction following and multi-turn interaction.
* [langtorch](https://github.com/li2109/langtorch) ⭐ 306 | 🐛 16 | 🌐 Java | 📅 2024-08-08 - 🔥 Building composable LLM applications & workflow with Java.
* [text2text](https://github.com/artitw/text2text) ⭐ 305 | 🐛 28 | 🌐 Python | 📅 2025-01-14 - Text2Text: Crosslingual NLP/G toolkit
* [knowledge-gpt](https://github.com/geeks-of-data/knowledge-gpt) ⭐ 293 | 🐛 8 | 🌐 Python | 📅 2023-04-25 - Extract knowledge from all information sources using gpt and other language models. Index and make Q\&A session with information sources.
* [dolphin](https://github.com/kaleido-lab/dolphin) ⭐ 257 | 🐛 0 | 🌐 Python | 📅 2023-07-26 - General video interaction platform based on LLMs, including Video ChatGPT
* [llms-with-matlab](https://github.com/matlab-deep-learning/llms-with-matlab) ⭐ 241 | 🐛 6 | 🌐 MATLAB | 📅 2026-09-11 - Connect MATLAB to LLM APIs, including OpenAI® Chat Completions, Azure® OpenAI Services, and Ollama™
* [ClassGPT](https://github.com/benthecoder/classgpt) ⭐ 207 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-07-30 - ChatGPT for lecture slides
* [ai-playground](https://github.com/mklarqvist/ai-playground) ⭐ 187 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2023-05-09 - i was playing around with perplexityai and wanted to figure out how it worked. so i wrote a simple open-source clone with @openai gpt-3.5turbo, @langchainai, @trychroma and with documentation.  check it out.
* [pyCodeAGI](https://github.com/chakkaradeep/pycodeagi) ⭐ 184 | 🐛 3 | 🌐 Python | 📅 2023-05-04 - My current exploration: PyCodeAGI, an @LangChainAI #AIAgent that builds a Python console app given an objective, just got superpowers with @OpenAI #GPT4:  asked it to build a 'magic app' - it built something creative. There was not even a single error in…
* [novice-ChatGPT](https://github.com/aiplaybookin/novice-chatgpt) ⭐ 122 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2024-08-16 - ChatGPT API Usage using LangChain, LlamaIndex, Guardrails, AutoGPT and more
* [Real\_time\_fallacy\_detection](https://github.com/latent-variable/real_time_fallacy_detection) ⭐ 120 | 🐛 0 | 🌐 Python | 📅 2026-04-21 - Real-time Fallacy Detection using OpenAI whisper and ChatGPT/LLaMA/Mistral
* [redpajama.cpp](https://github.com/togethercomputer/redpajama.cpp) ⭐ 117 | 🐛 3 | 🌐 C | 📅 2024-09-03 - Extend the original llama.cpp repo to support redpajama model.
* [OgbujiPT](https://github.com/uogbuji/ogbujipt) ⭐ 115 | 🐛 1 | 🌐 Python | 📅 2026-06-24 - Toolkit for using self-hosted large language models, through langchain & other means
* [gptuber-by-langchain](https://github.com/karakuri-ai/gptuber-by-langchain) ⭐ 63 | 🐛 0 | 🌐 Python | 📅 2023-12-15 - GPTがYouTuberをやります
* [osaurus](https://github.com/dinoki-ai/osaurus) ⭐ 40 | 🐛 1 | 🌐 HTML | 📅 2026-02-24 - Native, Apple Silicon–only local LLM server. Similar to Ollama, but built on Apple's MLX for maximum performance on M‑series chips. SwiftUI app + SwiftNIO server with OpenAI‑compatible endpoints.
* [gradioGPT](https://github.com/francescosaveriozuppichini/gradiogpt) ⭐ 37 | 🐛 1 | 🌐 Python | 📅 2023-08-28 - Easy to hack template for your next chatGPT app with Gradio and Langchain
* [chat-efficient](https://github.com/coefficientsystems/chat-efficient) ⭐ 34 | 🐛 10 | 🌐 Jupyter Notebook | 📅 2024-06-27 - DIY ChatGPT using Streamlit, LangChain and open-source LLMs
* [gpt-producer](https://github.com/juankysoriano/gpt-producer) ⭐ 32 | 🐛 0 | 🌐 Python | 📅 2023-06-21 - Introducing "GPT-Producer"Bring your Digital Piano, your @OpenAI API key, and your #GPU and become an artist! #musicgen #audiocraft #gpt  @LangChainAI @MetaAI for the tools that made this possible!
* [intelgpt](https://github.com/phishing-hunter/intelgpt) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2023-01-16 - IntelGPT is a command line tool that allows you to examine specific input such as URLs, file hashes, domain names, and IP addresses using GPT3.
* [AtomGPT](https://github.com/atomecho/atomgpt) - 中英文预训练大模型，目标与ChatGPT的水平一致
* [free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources) - A list of free LLM inference resources accessible via API.
* [autoview](https://github.com/wrtnlabs/autoview) - Automatic view component renderer by AI agent

## Unity

* [open-saas](https://github.com/wasp-lang/open-saas) ⭐ 16,518 | 🐛 103 | 🌐 MDX | 📅 2026-11-25 - A free, open-source SaaS app starter for React & Node.js with superpowers. Production-ready. Community-driven.
* [gptcache](https://github.com/zilliztech/gptcache) ⭐ 8,234 | 🐛 104 | 🌐 Python | 📅 2026-09-22 - @ferret\_db @ossinsight @milvusio we'd love to get a ferretdb backend for gptcache. we'll add it to the todo list.and on behalf of milvus developers and the broader community, thanks for the shout-out!
* [AICommand](https://github.com/keijiro/aicommand) ⭐ 4,097 | 🐛 6 | 🌐 C# | 📅 2023-12-05 - ChatGPT integration with Unity Editor
* [llama-hub](https://github.com/emptycrown/llama-hub) ⚠️ Archived - A library of data loaders for LLMs made by the community -- to be used with GPT Index and/or LangChain
* [OpenAI](https://github.com/macpaw/openai) ⭐ 2,974 | 🐛 64 | 🌐 Swift | 📅 2026-11-24 - Swift community driven package for OpenAI public API
* [AIShader](https://github.com/keijiro/aishader) ⭐ 2,380 | 🐛 0 | 🌐 C# | 📅 2023-12-05 - ChatGPT-powered shader generator for Unity
* [open-ai](https://github.com/orhanerday/open-ai) ⭐ 2,357 | 🐛 0 | 🌐 PHP | 📅 2026-10-21 - OpenAI PHP SDK : Most downloaded, forked, contributed, huge community supported, and used PHP (Laravel , Symfony, Yii, Cake PHP or any PHP framework) SDK for OpenAI GPT-3 and DALL-E. It also supports chatGPT-like streaming. (ChatGPT AI is supported)
* [Unity-Skills](https://github.com/besty0728/unity-skills) ⭐ 1,980 | 🐛 0 | 🌐 C# | 📅 2026-11-30 - AI automation skills specifically designed for Unity
* [OpenAI-Unity](https://github.com/srcnalt/openai-unity) ⭐ 842 | 🐛 30 | 🌐 C# | 📅 2026-11-30 - An unofficial OpenAI Unity Package that aims to help you use OpenAI API directly in Unity Game engine.
* [unity-AI-Chat-Toolkit](https://github.com/zhangliwei7758/unity-ai-chat-toolkit) ⭐ 764 | 🐛 25 | 📅 2025-07-01 - 使用unity实现AI聊天相关功能。目前这个库包含了对chatgpt、chatglm等大语言模型的api调用的代码实现以及实现了微软Azure以及百度AI的语音服务功能，语音服务均采用web api实现，支持Windows/WebGL/Android等平台
* [openai-kit](https://github.com/dylanshine/openai-kit) ⭐ 727 | 🐛 11 | 🌐 Swift | 📅 2024-08-26 - A community Swift package used to interact with the OpenAI API
* [UnityChatGPT](https://github.com/dilmerv/unitychatgpt) ⭐ 155 | 🐛 3 | 🌐 C# | 📅 2023-04-25 - Few examples with Chat GPT In Unity
* [ChatGPT-API-unity](https://github.com/mochi-neko/chatgpt-api-unity) ⭐ 119 | 🐛 2 | 🌐 C# | 📅 2023-11-07 - Binds ChatGPT chat completion API to pure C# on Unity.
* [ChatAI](https://github.com/diegocambiaso/chatai) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2023-04-21 - Mozilla community directory -- A centralized directory of all Mozilla contributors!
* [betterscan-ce](https://github.com/marcinguy/betterscan-ce) - Code Scanning/SAST/Static Analysis/Linting using many tools/Scanners + OpenAI GPT with One Report (Code, IaC) - Betterscan Community Edition (CE)
* [betterscan-ce](https://github.com/topcodersonline-solutions/betterscan-ce) - Code Scanning/SAST/Static Analysis/Linting using many tools/Scanners + OpenAI GPT with One Report (Code, IaC) - Betterscan Community Edition (CE)
* [betterscan-ce](https://github.com/tcosolutions/betterscan-ce) - Code Scanning/SAST/Static Analysis/Linting using many tools/Scanners + OpenAI GPT with One Report (Code, IaC) - Betterscan Community Edition (CE)

## Openai

* [Auto-GPT](https://github.com/torantulino/auto-gpt) ⭐ 188,239 | 🐛 829 | 🌐 Python | 📅 2026-12-01 - An experimental open-source attempt to make GPT-4 fully autonomous.
* [Auto-GPT](https://github.com/significant-gravitas/auto-gpt) ⭐ 188,239 | 🐛 829 | 🌐 Python | 📅 2026-12-01 - An experimental open-source attempt to make GPT-4 fully autonomous.
* [AutoGPT](https://github.com/significant-gravitas/autogpt) ⭐ 188,239 | 🐛 829 | 🌐 Python | 📅 2026-12-01 - AutoGPT is the vision of accessible AI for everyone, to use and to build on. Our mission is to provide the tools, so that you can focus on what matters.
* [lobehub](https://github.com/lobehub/lobehub) ⭐ 86,317 | 🐛 1,357 | 🌐 TypeScript | 📅 2026-12-01 - The ultimate space for work and life — to find, build, and collaborate with agent teammates that grow with you. We are taking agent harness to the next level — enabling multi-agent collaboration, effortless agent team design, and introducing agents as the unit of work interaction.
* [openai-cookbook](https://github.com/openai/openai-cookbook) ⭐ 77,583 | 🐛 382 | 🌐 Jupyter Notebook | 📅 2026-12-01 - Examples and guides for using the OpenAI API
* [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) ⭐ 71,238 | 🐛 2,934 | 🌐 TypeScript | 📅 2026-12-01 - omo; the best agent harness - previously oh-my-opencode
* [whisper.cpp](https://github.com/ggerganov/whisper.cpp) ⭐ 55,732 | 🐛 372 | 🌐 C++ | 📅 2026-12-01 - Port of OpenAI's Whisper model in C/C++
* [whisper.cpp](https://github.com/ggml-org/whisper.cpp) ⭐ 55,732 | 🐛 372 | 🌐 C++ | 📅 2026-12-01 - Port of OpenAI's Whisper model in C/C++
* [ChatGPT](https://github.com/lencx/chatgpt) ⭐ 54,690 | 🐛 966 | 🌐 Rust | 📅 2024-08-29 - 🔮 ChatGPT Desktop Application (Mac, Windows and Linux)
* [new-api](https://github.com/calcium-ion/new-api) ⭐ 52,819 | 🐛 1,528 | 🌐 Go | 📅 2026-12-01 - AI模型接口管理与分发系统，支持将多种大模型转为OpenAI格式调用、支持Midjourney Proxy、Suno、Rerank，兼容易支付协议，仅供个人或者企业内部管理与分发渠道使用，请勿用于商业用途，本项目基于One API二次开发。
* [siyuan](https://github.com/siyuan-note/siyuan) ⭐ 47,487 | 🐛 7 | 🌐 TypeScript | 📅 2026-12-01 - A privacy-first, self-hosted, fully open source personal knowledge management software, written in typescript and golang.
* [ToolJet](https://github.com/tooljet/tooljet) ⭐ 41,335 | 🐛 980 | 🌐 HTML | 📅 2026-12-01 - Low-code platform for building business applications. Connect to databases, cloud storages, GraphQL, API endpoints, Airtable, Google sheets, OpenAI, etc and build apps using drag and drop application builder. Built using JavaScript/TypeScript. 🚀
* [pentagi](https://github.com/vxcontrol/pentagi) ⭐ 35,368 | 🐛 82 | 🌐 Go | 📅 2026-11-13 - ✨ Fully autonomous AI Agents system capable of performing complex penetration testing tasks
* [cognee](https://github.com/topoteretes/cognee) ⭐ 33,769 | 🐛 1,157 | 🌐 Python | 📅 2026-12-01 - Memory management for the AI Applications and AI Agents
* [9router](https://github.com/decolua/9router) ⭐ 33,043 | 🐛 2,922 | 🌐 JavaScript | 📅 2026-11-23 - Universal AI Proxy for Claude Code, Codex, Cursor | OpenAI, Claude, Gemini, Copilot
* [watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) ⭐ 29,339 | 🐛 69 | 🌐 Python | 📅 2026-11-23 - A privacy-first app that strips AI watermarks from content you own.
* [CodexBar](https://github.com/steipete/codexbar) ⭐ 23,500 | 🐛 112 | 🌐 Swift | 📅 2026-11-21 - Show usage stats for OpenAI Codex.
* [swarm](https://github.com/openai/swarm) ⭐ 22,188 | 🐛 40 | 🌐 Python | 📅 2026-04-15 - Educational framework exploring ergonomic, lightweight multi-agent orchestration. Managed by OpenAI Solution team.
* [ai-goofish-monitor](https://github.com/usagi-org/ai-goofish-monitor) ⭐ 21,381 | 🐛 72 | 🌐 Python | 📅 2026-11-29 - 基于 Playwright 和AI实现的闲鱼多任务实时/定时监控与智能分析系统，配备了功能完善的后台管理UI。帮助用户从闲鱼海量商品中，找到心仪产品。
* [FunASR](https://github.com/modelscope/funasr) ⭐ 21,184 | 🐛 76 | 🌐 Python | 📅 2026-12-01 - Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.
* [evals](https://github.com/openai/evals) ⭐ 19,822 | 🐛 357 | 🌐 Python | 📅 2026-04-14 - Evals is a framework for evaluating OpenAI models and an open-source registry of benchmarks.
* [tiktoken](https://github.com/openai/tiktoken) ⭐ 19,752 | 🐛 172 | 🌐 Python | 📅 2026-11-08 - tiktoken is a fast BPE tokeniser for use with OpenAI's models.
* [QChatGPT](https://github.com/rockchinq/qchatgpt) ⭐ 19,308 | 🐛 101 | 🌐 Python | 📅 2026-12-01 - 😎高稳定性、🧩支持插件、🌏实时联网的 ChatGPT QQ 机器人🤖 | 支持 ChatGPT、New Bing、Claude、Google Bard、gpt4free、One API 的 QQ 机器人平台
* [deepwiki-open](https://github.com/asyncfuncai/deepwiki-open) ⭐ 18,529 | 🐛 291 | 🌐 Python | 📅 2026-11-26 - Open Source DeepWiki: AI-Powered Wiki Generator for GitHub/Gitlab/Bitbucket Repositories. Join the discord: <https://discord.gg/gMwThUMeme>
* [hydra](https://github.com/ory/hydra) ⭐ 17,691 | 🐛 91 | 🌐 Go | 📅 2026-07-29 - The only web-scale, fully customizable OpenID Certified™ OpenID Connect and OAuth2 Provider in the world. Become an OpenID Connect and OAuth2 Provider over night. Written in Go, cloud native, headless, API-first. Available as a service on Ory Network and for self-hosters. Relied upon by OpenAI and others for web-scale security.
* [carrot](https://github.com/xx025/carrot) ⭐ 17,242 | 🐛 11 | 📅 2026-11-30 - Free ChatGPT Site List 这儿为你准备了众多免费好用的ChatGPT镜像站点，当前100+站点
* [pr-agent](https://github.com/codium-ai/pr-agent) ⭐ 16,777 | 🐛 64 | 🌐 Python | 📅 2026-11-30 - 🚀CodiumAI PR-Agent: An AI-Powered 🤖 Tool for Automated Pull Request Analysis, Feedback, Suggestions and More! 💻🔍
* [pr-agent](https://github.com/qodo-ai/pr-agent) ⭐ 16,777 | 🐛 64 | 🌐 Python | 📅 2026-11-30 - 🚀 PR-Agent (Qodo Merge open-source): An AI-Powered 🤖 Tool for Automated Pull Request Analysis, Feedback, Suggestions and More! 💻🔍
* [pr-agent](https://github.com/the-pr-agent/pr-agent) ⭐ 16,777 | 🐛 64 | 🌐 Python | 📅 2026-11-30 - 🚀 PR Agent: The Original Open-Source PR Reviewer. This project is not the Qodo free tier.
* [novel](https://github.com/steven-tey/novel) ⭐ 16,469 | 🐛 119 | 🌐 TypeScript | 📅 2025-01-18 - Notion-style WYSIWYG editor with AI-powered autocompletion.
* [casdoor](https://github.com/casdoor/casdoor) ⭐ 14,996 | 🐛 90 | 🌐 Go | 📅 2026-12-01 - Single-Sign-On (SSO) platform powered by Casbin and AI gateway with web UI supporting OAuth 2.0, OIDC, SAML and OpenAI ChatGPT
* [KeepChatGPT](https://github.com/xcanwin/keepchatgpt#%e5%ae%89%e8%a3%85%e6%b8%a0%e9%81%93) ⭐ 14,884 | 🐛 123 | 🌐 JavaScript | 📅 2026-11-11 - ChatGPT畅聊插件。解决所有报错，让我们的AI体验无比顺畅、丝滑、高效。并且持续更新更多的增强功能，包括取消审计、克隆对话、净化首页等等。
* [KeepChatGPT](https://github.com/xcanwin/keepchatgpt#%e5%85%b3%e4%ba%8e-%e5%8f%96%e6%b6%88%e5%ae%a1%e8%ae%a1-%e5%8a%9f%e8%83%bd) ⭐ 14,884 | 🐛 123 | 🌐 JavaScript | 📅 2026-11-11 - 这是一个ChatGPT的畅聊与增强插件。开源免费。不仅能解决所有报错不再刷新，还有保持活跃、取消审计、克隆对话、净化首页、展示大屏、展示全屏、言无不尽、拦截跟踪、日新月异等多个高级功能。让我们的AI体验无比顺畅、丝滑、高效、简洁。
* [Fay](https://github.com/xszyou/fay) ⭐ 13,666 | 🐛 131 | 🌐 Python | 📅 2026-09-21 - fay是一个帮助数字人（2.5d、3d、移动、pc、网页）或大语言模型（openai兼容、deepseek）连通业务系统的agent框架。
* [draw-a-ui](https://github.com/sawyerhood/draw-a-ui) ⭐ 13,561 | 🐛 51 | 🌐 TypeScript | 📅 2025-07-26 - Draw a mockup and generate html for it
* [inbox-zero](https://github.com/elie222/inbox-zero) ⭐ 13,179 | 🐛 146 | 🌐 TypeScript | 📅 2026-11-30 - Open source email app to reach inbox zero fast.
* [note-gen](https://github.com/codexu/note-gen) ⭐ 13,081 | 🐛 99 | 🌐 TypeScript | 📅 2026-11-29 - 一款专注于记录和写作的跨端 AI 笔记
* [claude-relay-service](https://github.com/wei-shaw/claude-relay-service) ⭐ 12,849 | 🐛 379 | 🌐 JavaScript | 📅 2026-12-01 - 自建Claude code镜像服务，支持多账户切换、自定义API密钥、Claude API、OPENAI兼容格式、能有效规避封号，OAuth集成可快捷添加账号池。
* [scira](https://github.com/zaidmukaddam/scira) ⭐ 11,965 | 🐛 30 | 🌐 TypeScript | 📅 2026-08-12 - Scira (Formerly MiniPerplx) is a minimalistic AI-powered search engine that helps you find information on the internet and cites it too. Powered by Vercel AI SDK! Search with models like xAI's Grok 3.
* [openai-node](https://github.com/openai/openai-node) ⭐ 11,293 | 🐛 8 | 🌐 TypeScript | 📅 2026-12-01 - Node.js library for the OpenAI API
* [blinko](https://github.com/blinko-space/blinko) ⭐ 11,267 | 🐛 446 | 🌐 TypeScript | 📅 2026-11-26 - An open-source, self-hosted personal note tool prioritizing privacy, built using TypeScript .
* [blinko](https://github.com/blinkospace/blinko) ⭐ 11,267 | 🐛 446 | 🌐 TypeScript | 📅 2026-11-26 - An open-source, self-hosted personal AI note tool prioritizing privacy, built using TypeScript .
* [go-openai](https://github.com/sashabaranov/go-openai) ⭐ 10,810 | 🐛 228 | 🌐 Go | 📅 2026-11-23 - OpenAI ChatGPT, GPT-3, GPT-4, DALL·E, Whisper API wrapper for Go
* [self-operating-computer](https://github.com/othersideai/self-operating-computer) ⭐ 10,320 | 🐛 109 | 🌐 Python | 📅 2026-10-19 - A framework to enable multimodal models to operate a computer.
* [coai](https://github.com/coaidev/coai) ⭐ 9,341 | 🐛 49 | 🌐 TypeScript | 📅 2026-03-12 - 🚀 Next Generation AI One-Stop Internationalization Solution. 🚀 下一代 AI 一站式 B/C 端解决方案，支持 OpenAI，Midjourney，Claude，讯飞星火，Stable Diffusion，DALL·E，ChatGLM，通义千问，腾讯混元，360 智脑，百川 AI，火山方舟，新必应，Gemini，Moonshot 等模型，支持对话分享，自定义预设，云端同步，模型市场，支持弹性计费和订阅计划模式，支持图片解析，支持联网搜索，支持模型缓存，丰富美观的后台管理与仪表盘数据统计。
* [OpenChatKit](https://github.com/togethercomputer/openchatkit) ⭐ 8,968 | 🐛 91 | 🌐 Python | 📅 2024-04-09 - #openchatkit is the first #opensource alternative to #chatgpt! 🤯it's a 20b param. model built by ex-\@openai folks (@togethercompute) and fine-tuned using @aieleuther's gpt-neox-20b!🔗 demo: 🐙 gh: 📽️ video: @itakgol ↓
* [STranslate](https://github.com/zggsong/stranslate) ⭐ 8,785 | 🐛 43 | 🌐 C# | 📅 2026-12-01 - A ready-to-use, ready-to-go translation ocr tool developed by WPF/WPF 开发的一款即开即用、即用即走的翻译、OCR工具
* [k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) ⭐ 8,363 | 🐛 66 | 🌐 Go | 📅 2026-12-01 - Giving Kubernetes SRE superpowers to everyone
* [vibe](https://github.com/thewh1teagle/vibe) ⭐ 8,294 | 🐛 204 | 🌐 TypeScript | 📅 2026-11-21 - Transcribe on your own!
* [ShortGPT](https://github.com/rayventura/shortgpt) ⭐ 8,225 | 🐛 86 | 🌐 Python | 📅 2025-02-10 - tiktok channel automation
* [chatgpt-demo](https://github.com/ddiu8081/chatgpt-demo) ⭐ 7,902 | 🐛 49 | 🌐 TypeScript | 📅 2023-12-27 - A demo repo based on OpenAI API.
* [chatgpt-demo](https://github.com/anse-app/chatgpt-demo) ⭐ 7,902 | 🐛 49 | 🌐 TypeScript | 📅 2023-12-27 - Minimal web UI for ChatGPT.
* [disco-diffusion](https://github.com/alembics/disco-diffusion) ⭐ 7,378 | 🐛 71 | 🌐 Jupyter Notebook | 📅 2023-07-09 - openai开发的ai模型目前比较知名的有： #chatgpt、#midjourney、#stablediffusionchat 今天为大家更新5个好用的ai算法模型学习渠道1、神力中文ai算法市场:、disco-diffusion型:、百度文心 ernie-vilg:
* [gpt-load](https://github.com/tbphp/gpt-load) ⭐ 7,249 | 🐛 20 | 🌐 Go | 📅 2026-11-29 - 一个高性能的OpenAI格式API多密钥轮询代理服务器，支持负载均衡，使用 Go 语言开发。A high-performance OpenAI-compatible API proxy server with multi-key rotation and load balancing, built with Go.
* [chatgpt2api](https://github.com/basketikun/chatgpt2api) ⭐ 7,039 | 🐛 3 | 🌐 Go | 📅 2026-11-22 - ChatGPT官网接口纯协议的逆向实现，支持注册机维持号池额度，支持GPT-Image-2模型、文本模型，兼容多OpenAI接口协议，在线批量生成图像，号池管理，支持导入CPA、sub2api号池 、支持接入Cherry  Studio、New Api 等软件
* [openai-realtime-agents](https://github.com/openai/openai-realtime-agents) ⭐ 7,021 | 🐛 36 | 🌐 TypeScript | 📅 2026-01-07 - This is a simple demonstration of more advanced, agentic patterns built on top of the Realtime API.
* [ArcReel](https://github.com/arcreel/arcreel) ⭐ 6,953 | 🐛 80 | 🌐 Python | 📅 2026-12-01 - OpenAI
* [chatgpt-mac](https://github.com/vincelwt/chatgpt-mac) ⚠️ Archived - ChatGPT for Mac, living in your menubar.
* [whisper-diarization](https://github.com/mahmoudashraf97/whisper-diarization) ⭐ 5,676 | 🐛 42 | 🌐 Jupyter Notebook | 📅 2026-08-15 - Automatic Speech Recognition with Speaker Diarization based on OpenAI Whisper
* [feishu-chatgpt](https://github.com/leizhenpeng/feishu-chatgpt) ⭐ 5,615 | 🐛 89 | 🌐 Go | 📅 2025-07-08 - 🎒飞书  ×（GPT-3.5 + DALL·E + Whisper）=  飞一般的工作体验  🚀 语音对话、角色扮演、多话题讨论、图片创作、表格分析、文档导出 🚀
* [feishu-openai](https://github.com/connectai-e/feishu-openai) ⭐ 5,615 | 🐛 89 | 🌐 Go | 📅 2025-07-08 - 🎒 飞书  ×（GPT-4 + DALL·E-3 + Whisper）=  飞一般的工作体验  🚀 语音对话、角色扮演、多话题讨论、图片创作、表格分析、文档导出 🚀
* [obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) ⭐ 5,591 | 🐛 498 | 🌐 JavaScript | 📅 2026-11-30 - Chat with your notes in Obsidian! Plus, see what's most relevant in real-time! Interact and stay organized. Powered by OpenAI ChatGPT, GPT-4 & Embeddings.
* [ai-data-science-team](https://github.com/business-science/ai-data-science-team) ⭐ 5,523 | 🐛 41 | 🌐 Python | 📅 2026-01-28 - An AI-powered data science team of agents to help you perform common data science tasks 10X faster.
* [axonhub](https://github.com/looplj/axonhub) ⭐ 5,506 | 🐛 92 | 🌐 Go | 📅 2026-12-01 - AxonHub is a modern AI gateway system that provides a unified OpenAI, Anthropic, and AI SDK compatible API
* [node-DeepResearch](https://github.com/jina-ai/node-deepresearch) ⭐ 5,261 | 🐛 57 | 🌐 TypeScript | 📅 2026-11-13 - Keep searching, reading webpages, reasoning until it finds the answer (or exceeding the token budget)
* [whodb](https://github.com/clidey/whodb) ⭐ 5,073 | 🐛 27 | 🌐 Go | 📅 2026-12-01 - A lightweight next-gen data explorer - Postgres, MySQL, SQLite, MongoDB, Redis, MariaDB & Elastic Search with Chat interface
* [wolverine](https://github.com/biobootloader/wolverine) ⭐ 5,052 | 🐛 28 | 🌐 Python | 📅 2024-03-08 - @denfromufa @openai nice tool!  but i meant a tool to chat with gpt-4 in my terminal, i.e., something like
* [BlenderGPT](https://github.com/gd3kr/blendergpt) ⭐ 5,009 | 🐛 69 | 🌐 Python | 📅 2024-06-05 - Use commands in English to control Blender with OpenAI's GPT-4
* [chatgpt-plus](https://github.com/yangjian102621/chatgpt-plus) ⭐ 4,727 | 🐛 33 | 🌐 Vue | 📅 2026-09-13 - 基于 OpenAI API 实现的 ChatGPT Web 应用，包括通用版和角色版。自带管理后台，采用 Go + Vue3 + element-plus 实现。
* [DashPlayer](https://github.com/solidspoon/dashplayer) ⭐ 4,709 | 🐛 61 | 🌐 TypeScript | 📅 2026-11-29 - 为英语学习者量身打造的视频播放器，助你通过观看视频、沉浸真实语境，轻松提升英语水平。#美剧 #播放器 #听力
* [auto-subs](https://github.com/tmoroney/auto-subs) ⭐ 4,642 | 🐛 176 | 🌐 TypeScript | 📅 2026-12-01 - Generate Subtitles & Diarize Speakers in Davinci Resolve using AI.
* [logfire](https://github.com/pydantic/logfire) ⭐ 4,574 | 🐛 259 | 🌐 Python | 📅 2026-11-30 - Uncomplicated Observability for Python and beyond! 🪵🔥
* [archestra](https://github.com/archestra-ai/archestra) ⭐ 4,465 | 🐛 61 | 🌐 TypeScript | 📅 2026-12-01 - Secure platform for enterprise agents with MCP, guardrails, local agent, and more!
* [interview-coder](https://github.com/ibttf/interview-coder) ⭐ 4,439 | 🐛 5 | 📅 2025-09-23 - An open-source invisible desktop application to help you pass your technical interviews.
* [learn-agentic-ai](https://github.com/panaversity/learn-agentic-ai) ⭐ 4,411 | 🐛 59 | 🌐 Jupyter Notebook | 📅 2025-10-26 - Learn Agentic AI using OpenAI Agents SDK, Autogen, CrewAI, LangGraph, and Knowledge Graphs.
* [cheetah](https://github.com/leetcode-mafia/cheetah) ⭐ 4,246 | 🐛 20 | 🌐 Swift | 📅 2025-01-14 - Whisper & GPT-based app for passing remote SWE interviews
* [gpt\_image\_playground](https://github.com/cooksleep/gpt_image_playground) ⭐ 4,169 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-28 - 基于 OpenAI gpt-image-2 API 的图片生成与编辑工具
* [copilot-api](https://github.com/ericc-ch/copilot-api) ⭐ 4,157 | 🐛 139 | 🌐 TypeScript | 📅 2025-11-10 - Turn GitHub Copilot into OpenAI/Anthropic API compatible server. Usable with Claude Code!
* [AI-Media2Doc](https://github.com/hanshuaikang/ai-media2doc) ⭐ 4,110 | 🐛 14 | 🌐 Vue | 📅 2026-02-05 - 一键将视频和音频转化为小红书/公众号/知识笔记/思维导图等各种风格的文档。
* [codex-desktop-linux](https://github.com/ilysenko/codex-desktop-linux) ⭐ 3,943 | 🐛 5 | 🌐 JavaScript | 📅 2026-11-30 - Run OpenAI Codex Desktop on Linux - automated installer
* [OpenGpt](https://github.com/futantan/opengpt) ⭐ 3,882 | 🐛 19 | 🌐 TypeScript | 📅 2025-06-07 - Create your own ChatGPT App in seconds.
* [chat2api](https://github.com/lanqian528/chat2api) ⭐ 3,841 | 🐛 40 | 🌐 Python | 📅 2025-05-17 - A service that can convert ChatGPT on the web to OpenAI API format.
* [aiac](https://github.com/gofireflyio/aiac) ⭐ 3,781 | 🐛 3 | 🌐 Go | 📅 2026-03-24 - Artificial Intelligence Infrastructure-as-Code Generator.
* [openai-realtime-console](https://github.com/openai/openai-realtime-console) ⭐ 3,616 | 🐛 54 | 🌐 JavaScript | 📅 2025-08-28 - React app for inspecting, building and debugging with the Realtime API
* [openai-go](https://github.com/openai/openai-go) ⭐ 3,558 | 🐛 101 | 🌐 Go | 📅 2026-12-01 - The official Go library for the OpenAI API
* [codex-lb](https://github.com/soju06/codex-lb) ⭐ 3,464 | 🐛 262 | 🌐 Python | 📅 2026-12-01 - Codex/ChatGPT multiple account load balancer & proxy with usage tracking, dashboard, and OpenCode-compatible endpoints
* [vscode-chatgpt](https://github.com/gencay/vscode-chatgpt) ⭐ 3,441 | 🐛 3 | 🌐 TypeScript | 📅 2023-04-18 - An unofficial Visual Studio Code - OpenAI ChatGPT integration
* [whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice) ⭐ 3,374 | 🐛 37 | 🌐 Python | 📅 2026-11-30 - OpenAI Whisper ASR Webservice API
* [fastembed](https://github.com/qdrant/fastembed) ⭐ 3,315 | 🐛 128 | 🌐 Python | 📅 2026-11-30 - Fast, Accurate, Lightweight Python library to make State of the Art Embedding
* [ruby-openai](https://github.com/alexrudall/ruby-openai) ⭐ 3,216 | 🐛 56 | 🌐 Ruby | 📅 2026-05-01 - OpenAI API + Ruby! 🤖❤️ Now with ChatGPT and Whisper...
* [chatgpt-vercel](https://github.com/ourongxing/chatgpt-vercel) ⚠️ Archived - Elegant and Powerfull. Powered by OpenAI and Vercel.
* [MiroFlow](https://github.com/miromindai/miroflow) ⭐ 3,161 | 🐛 2 | 🌐 Python | 📅 2026-07-06 - 🏆 Top-1 on 5+ benchmarks | Web UI | Supports MiroThinker, Claude, Kimi, OpenAI
* [WindsurfAPI](https://github.com/dwgx/windsurfapi) ⭐ 3,158 | 🐛 7 | 🌐 JavaScript | 📅 2026-12-01 - Windsurf-to-OpenAI compatible API proxy
* [chatgpt](https://github.com/dirk1983/chatgpt) ⭐ 3,092 | 🐛 3 | 🌐 JavaScript | 📅 2025-07-24 - 全网最易部署，响应速度最快的ChatGPT环境。PHP版调用OpenAI接口进行问答和画图，采用Stream流模式通信，一边生成一边输出。前端采用EventSource，支持Markdown格式解析，支持公式显示，代码有着色处理，支持画图。页面UI简洁，支持上下文连续会话。源码只有几个文件，没用任何框架，支持所有PHP版本，全部开源，极易二开。保姆级教程，全部周边资源，欢迎进群交流，一切全免费。
* [openai](https://github.com/betalgo/openai) ⭐ 3,020 | 🐛 22 | 🌐 C# | 📅 2026-03-21 - OpenAI .NET sdk - ChatGPT, Whisper, GPT-3, GPT-4, Azure OpenAI and DALL-E
* [faster-whisper-GUI](https://github.com/cheshirecc/faster-whisper-gui) ⭐ 2,998 | 🐛 125 | 🌐 Python | 📅 2026-08-25 - faster\_whisper GUI with PySide6
* [VirtualWife](https://github.com/yakami129/virtualwife) ⭐ 2,946 | 🐛 43 | 🌐 Python | 📅 2024-10-27 - VirtualWife是一个虚拟数字人项目，项目还处于孵化阶段，有很多需要优化的地方，作者想打造一个拥有自己“灵魂”的虚拟数字人，你可以像朋友一样和她相识，作者希望虚拟数字人融入人类生活，作为恋爱导师，心理咨询师，解决人类的情感需求。
* [whisper\_real\_time](https://github.com/davabase/whisper_real_time) ⭐ 2,933 | 🐛 50 | 🌐 Python | 📅 2025-04-15 - Real time transcription with OpenAI Whisper.
* [DeepClaude](https://github.com/erlichliu/deepclaude) ⭐ 2,926 | 🐛 24 | 🌐 Python | 📅 2026-02-23 - DeepSeek r1 and Claude 3.5 Sonnet achieve the best combination, fully unleashing the power of the strongest models. Supports OpenAI streaming output and can run on your favorite ChatBox!
* [ChatGPT\_JCM](https://github.com/202252197/chatgpt_jcm) ⭐ 2,906 | 🐛 37 | 🌐 Vue | 📅 2025-01-18 - OpenAI管理界面，聚合了OpenAI的所有接口进行界面操作(所有模型、图片、音频、微调、文件)等，支持Markdown格式(公式、图表，表格)等，后期会一点一点的将OpenAI接口进行接入大家支持一下，右上角点个Star，我会一直更新下去，大家一起学习，一起加油，一起努力，一起成长。
* [one-api](https://github.com/martialbe/one-api) ⭐ 2,900 | 🐛 142 | 🌐 Go | 📅 2026-02-19 - OpenAI 接口管理 & 分发系统，改自songquanpeng/one-api。支持更多模型，加入统计页面，完善非openai模型的函数调用。
* [one-hub](https://github.com/martialbe/one-hub) ⭐ 2,900 | 🐛 142 | 🌐 Go | 📅 2026-02-19 - OpenAI 接口管理 & 分发系统，改自songquanpeng/one-api。支持更多模型，加入统计页面，完善非openai模型的函数调用。
* [o1-engineer](https://github.com/doriandarko/o1-engineer) ⭐ 2,824 | 🐛 15 | 🌐 Python | 📅 2024-12-16 - o1-engineer is a command-line tool designed to assist developers in managing and interacting with their projects efficiently. Leveraging the power of OpenAI's API, this tool provides functionalities such as code generation, file editing, and project planning to streamline your development workflow.
* [claude-code-proxy](https://github.com/fuergaosi233/claude-code-proxy) ⭐ 2,798 | 🐛 27 | 🌐 Python | 📅 2026-03-12 - Claude Code to OpenAI API Proxy
* [mindforger](https://github.com/dvorka/mindforger) ⭐ 2,733 | 🐛 606 | 🌐 C++ | 📅 2026-10-28 - Thinking notebook and Markdown editor.
* [openai-dotnet](https://github.com/openai/openai-dotnet) ⭐ 2,728 | 🐛 101 | 🌐 C# | 📅 2026-12-01 - The official .NET library for the OpenAI API
* [openai-openapi](https://github.com/openai/openai-openapi) ⭐ 2,593 | 🐛 58 | 📅 2026-11-30 - OpenAPI specification for the OpenAI API
* [polyglot](https://github.com/liou666/polyglot) ⭐ 2,587 | 🐛 3 | 🌐 TypeScript | 📅 2025-09-03 - 🤖️ 桌面端AI语言练习应用
* [shippie](https://github.com/mattzcarey/shippie) ⭐ 2,540 | 🐛 32 | 🌐 TypeScript | 📅 2026-10-21 - an extensible code review agent 🚢
* [AIstudioProxyAPI](https://github.com/cjackhwang/aistudioproxyapi) ⭐ 2,534 | 🐛 23 | 🌐 Python | 📅 2026-04-22 - 一个基于 Python + FastAPI + Playwright + Camoufox 的代理服务器，兼容 OpenAI API ，将请求转发到 Google AI Studio 网页版的对话，并同样按照标准格式返回输出的工具。课余时间有限，随缘更新。
* [openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) ⭐ 2,405 | 🐛 159 | 🌐 TypeScript | 📅 2026-04-15 - Example apps for the Apps SDK
* [Shannon](https://github.com/kocoro-lab/shannon) ⭐ 2,347 | 🐛 10 | 🌐 Go | 📅 2026-09-05 - Open-source AI agent orchestrator with enterprise-grade security, cost controls, and vendor flexibility. An alternative to OpenAI AgentKit
* [simple-one-api](https://github.com/fruitbars/simple-one-api) ⭐ 2,338 | 🐛 48 | 🌐 Go | 📅 2026-09-29 - OpenAI 接口接入适配，支持千帆大模型平台、讯飞星火大模型、腾讯混元以及MiniMax、Deep-Seek，等兼容OpenAI接口，仅单可执行文件，配置超级简单，一键部署，开箱即用.  Seamlessly integrate with OpenAI and compatible APIs using a single executable for quick setup and deployment.
* [stable-ts](https://github.com/jianfch/stable-ts) ⚠️ Archived - Transcription, forced alignment, and audio indexing with OpenAI's Whisper
* [ai-beehive](https://github.com/hncboy/ai-beehive) ⭐ 2,208 | 🐛 15 | 🌐 Java | 📅 2026-04-13 - AI 蜂巢，基于 Java 使用 Spring Boot 3 和 JDK 17，支持的功能有 ChatGPT、OpenAi Image、Midjourney、NewBing 等等
* [WAAS](https://github.com/schibsted/waas) ⭐ 2,072 | 🐛 39 | 🌐 JavaScript | 📅 2026-11-28 - Whisper as a Service (GUI and API with queuing for OpenAI Whisper)
* [async-openai](https://github.com/64bit/async-openai) ⭐ 2,040 | 🐛 26 | 🌐 Rust | 📅 2026-11-17 - Rust library for OpenAI
* [LocalAGI](https://github.com/mudler/localagi) ⭐ 2,019 | 🐛 68 | 🌐 Go | 📅 2026-11-01 - LocalAGI is a powerful, self-hostable AI Agent platform designed for maximum privacy and flexibility. A complete drop-in replacement for OpenAI's Responses APIs with advanced agentic capabilities. No clouds. No data leaks. Just pure local AI that works on consumer-grade hardware (CPU and GPU).
* [chatgpt-web](https://github.com/niek/chatgpt-web) ⭐ 2,000 | 🐛 32 | 🌐 Svelte | 📅 2026-11-30 - ChatGPT web interface using the OpenAI API
* [chat-ai-desktop](https://github.com/sonnylazuardi/chat-ai-desktop) ⭐ 1,995 | 🐛 39 | 🌐 Rust | 📅 2023-12-23 - Unofficial ChatGPT desktop app for Mac & Windows menubar using Tauri & Rust
* [FinRL-Meta](https://github.com/ai4finance-foundation/finrl-meta) ⭐ 1,969 | 🐛 82 | 🌐 Python | 📅 2026-11-22 - FinRL­-Meta: Dynamic datasets and market environments for FinRL.
* [anse](https://github.com/anse-app/anse) ⭐ 1,965 | 🐛 41 | 🌐 TypeScript | 📅 2025-05-12 - Supercharged experience for ChatGPT, DALL-E and Stable Diffusion.
* [openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) ⭐ 1,937 | 🐛 55 | 🌐 TypeScript | 📅 2026-10-19 - Learn how to use CUA (our Computer Using Agent) via the API on multiple computer environments.
* [yomo](https://github.com/yomorun/yomo) ⭐ 1,932 | 🐛 1 | 🌐 Rust | 📅 2026-11-24 - 🦖 Stateful Serverless Framework for building Geo-distributed Edge AI Infra
* [OpenAI-API-dotnet](https://github.com/okgodoit/openai-api-dotnet) ⭐ 1,888 | 🐛 123 | 🌐 C# | 📅 2024-08-07 - An unofficial C#/.NET SDK for accessing the OpenAI GPT-3 API
* [cursor2api](https://github.com/7836246/cursor2api) ⚠️ Archived - 将 Cursor API 转换为 OpenAI/Anthropic 兼容格式的代理服务。提供 Claude Code工具及图片支持。
* [chatgpt-web](https://github.com/chatgpt-web-dev/chatgpt-web) ⭐ 1,864 | 🐛 161 | 🌐 Vue | 📅 2026-03-04 - 用 Express 和  Vue3 搭建的 ChatGPT  此项目 Fork 自  Chanzhaoyu/chatgpt-web 新增了多租户管理以及云端消息同步功能  基于 MIT 协议，免费且作为开源学习使用
* [APIPark](https://github.com/apiparklab/apipark) ⭐ 1,826 | 🐛 58 | 🌐 TypeScript | 📅 2026-10-27 - 🦄APIPark is the #1 open-source AI Gateway and Developer Portal, enabling you to easily manage, integrate, and deploy AI and API services. APIPark seamlessly connects with various large AI models and packages these AI capabilities into APIs for easy invocation.
* [tiktokenizer](https://github.com/dqbd/tiktokenizer) ⭐ 1,732 | 🐛 21 | 🌐 TypeScript | 📅 2025-04-24 - Online playground for OpenAPI tokenizers
* [nextjs-openai-doc-search](https://github.com/supabase-community/nextjs-openai-doc-search?og=v2) ⭐ 1,724 | 🐛 12 | 🌐 TypeScript | 📅 2026-05-12 - Template for building your own custom ChatGPT style doc search powered by Next.js, OpenAI, and Supabase.
* [nextjs-openai-doc-search](https://github.com/supabase-community/nextjs-openai-doc-search) ⭐ 1,724 | 🐛 12 | 🌐 TypeScript | 📅 2026-05-12 - Template for building your own custom ChatGPT style doc search powered by Next.js, OpenAI, and Supabase.
* [zenfeed](https://github.com/glidea/zenfeed) ⭐ 1,723 | 🐛 15 | 🌐 Go | 📅 2026-07-10 - Make RSS 📰 great again with AI 🧠✨!!
* [OpenAISwift](https://github.com/adamrushy/openaiswift) ⭐ 1,699 | 🐛 45 | 🌐 Swift | 📅 2025-02-12 - This is a wrapper library around the ChatGPT and OpenAI HTTP API
* [opengpt](https://github.com/gngpp/opengpt) ⚠️ Archived - A reverse engineered unofficial ChatGPT proxy (bypass Cloudflare 403 Access Denied)
* [ninja](https://github.com/gngpp/ninja) ⚠️ Archived - Reverse engineered ChatGPT proxy
* [ninja](https://github.com/0x676e67/ninja) ⚠️ Archived - Reverse engineered ChatGPT proxy
* [agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) ⭐ 1,611 | 🐛 153 | 🌐 JavaScript | 📅 2026-07-18 - The Agentic Commerce Protocol (ACP) is an interaction model and open standard for connecting buyers, their AI agents, and businesses to complete purchases seamlessly. The specification is currently maintained by OpenAI and Stripe.
* [cf-openai-azure-proxy](https://github.com/haibbo/cf-openai-azure-proxy) ⭐ 1,593 | 🐛 17 | 🌐 JavaScript | 📅 2024-01-16 - A Cloudflare worker script to proxy OpenAI‘s request to Azure OpenAI Service
* [openai-realtime-embedded-sdk](https://github.com/openai/openai-realtime-embedded-sdk) ⭐ 1,581 | 🐛 15 | 📅 2025-03-25 - A SDK to using the Realtime API with Microcontrollers like the ESP32
* [openai-java](https://github.com/openai/openai-java) ⭐ 1,571 | 🐛 54 | 🌐 Kotlin | 📅 2026-12-01 - The official Java library for the OpenAI API
* [ChatMock](https://github.com/raybytes/chatmock) ⭐ 1,566 | 🐛 12 | 🌐 Python | 📅 2026-11-03 - Access OpenAI models programmatically through your ChatGPT subscription.
* [paperdebugger](https://github.com/paperdebugger/paperdebugger) ⭐ 1,556 | 🐛 16 | 🌐 TypeScript | 📅 2026-07-03 - Paper Debugger is the best overleaf companion
* [NagaAgent](https://github.com/xxiii8322766509/nagaagent) ⭐ 1,544 | 🐛 4 | 🌐 Python | 📅 2026-11-01 - 娜迦本地智能体，基于多智能体与多MCP兼容架构的通用型 AI 助手
* [openai-gpt-dev-notes-for-cn-developer](https://github.com/easychen/openai-gpt-dev-notes-for-cn-developer) ⭐ 1,537 | 🐛 4 | 🌐 Shell | 📅 2023-05-14 - 如何快速开发一个OpenAI/GPT应用：国内开发者笔记
* [subgen](https://github.com/mcclouds/subgen) ⭐ 1,525 | 🐛 1 | 🌐 Python | 📅 2026-11-30 - Autogenerate subtitles using OpenAI Whisper Model via Jellyfin, Plex, Emby, Tautulli, or Bazarr
* [chatpad](https://github.com/deiucanta/chatpad) ⭐ 1,490 | 🐛 76 | 🌐 TypeScript | 📅 2024-06-13 - Not just another ChatGPT user-interface!
* [AI-Fullstack-SaaS-Boilerplate](https://github.com/alan345/ai-fullstack-saas-boilerplate) ⭐ 1,438 | 🐛 5 | 🌐 TypeScript | 📅 2026-12-01 - Fullstack SaaS Boilerplate built with tRPC, Fastify and React
* [scrapeghost](https://github.com/jamesturk/scrapeghost) ⭐ 1,437 | 🐛 7 | 🌐 Python | 📅 2026-01-14 - 👻 Experimental library for scraping websites using OpenAI's GPT API.
* [hello-ai](https://github.com/xxxily/hello-ai) ⭐ 1,416 | 🐛 2 | 🌐 JavaScript | 📅 2026-10-30 - 抢走你工作的不是AI，而是掌握使用AI工具的人。 降维打击最为致命：毁灭你，与你何干《三体》
* [codedb](https://github.com/justrach/codedb) ⭐ 1,410 | 🐛 17 | 🌐 Zig | 📅 2026-11-30 - Zig code intelligence server and MCP toolset for AI agents. Fast tree, outline, symbol, search, read, edit, deps, snapshot, and remote GitHub repo queries.
* [openai](https://github.com/azure-samples/openai) ⭐ 1,360 | 🐛 65 | 🌐 Jupyter Notebook | 📅 2026-08-20 - The repository for all Azure OpenAI Samples complementing the OpenAI cookbook.
* [preparedness](https://github.com/openai/preparedness) ⭐ 1,347 | 🐛 78 | 🌐 Python | 📅 2026-10-12 - Releases from OpenAI Preparedness
* [pyChatGPT](https://github.com/terry3041/pychatgpt) ⚠️ Archived - An unofficial Python wrapper for OpenAI's ChatGPT API
* [gemini-business2api](https://github.com/dreamy-rain/gemini-business2api) ⭐ 1,333 | 🐛 37 | 🌐 Python | 📅 2026-05-21 - OpenAI-compatible API for Gemini Business with multi-account load balancing and image generation | 将 Gemini Business 转为 OpenAI 兼容接口，支持多账户负载均衡与图像生成
* [ChatGPT-Proxy-V4](https://github.com/acheong08/chatgpt-proxy-v4) ⚠️ Archived - Cloudflare Bypass for OpenAI based on `puid`
* [NeuroGPT](https://github.com/neurogen-dev/neurogpt) ⭐ 1,317 | 🐛 7 | 🌐 PowerShell | 📅 2026-10-03 - ChatGPT API
* [myosuite](https://github.com/myohub/myosuite) ⭐ 1,307 | 🐛 121 | 🌐 Python | 📅 2026-12-01 - MyoSuite is a collection of environments/tasks to be solved by musculoskeletal models simulated with the MuJoCo physics engine and wrapped in the OpenAI gym API.
* [claude-to-chatgpt](https://github.com/jtsang4/claude-to-chatgpt) ⭐ 1,298 | 🐛 13 | 🌐 Python | 📅 2024-08-18 - This project converts the API of Anthropic's Claude model to the OpenAI Chat API format.
* [BaseAI](https://github.com/langbaseinc/baseai) ⭐ 1,294 | 🐛 11 | 🌐 TypeScript | 📅 2026-05-16 - BaseAI — The Web AI Framework. The easiest way to build serverless autonomous AI agents with memory. Start building local-first, agentic pipes, tools, and memory. Deploy serverless with one command.
* [ai](https://github.com/laravel/ai) ⭐ 1,282 | 🐛 45 | 🌐 PHP | 📅 2026-11-27 - The Laravel AI SDK provides a unified, expressive API for interacting with AI providers such as OpenAI, Anthropic, Gemini, and more.
* [ChatChat](https://github.com/okisdev/chatchat) ⭐ 1,268 | 🐛 23 | 🌐 TypeScript | 📅 2026-12-01 - Chat Chat, your own unified chat and search to AI platform, with a simple and easy to use interface.
* [chatgpt-adapter](https://github.com/bincooo/chatgpt-adapter) ⭐ 1,247 | 🐛 24 | 🌐 Go | 📅 2026-06-24 - 集成了openai-api、bing、gemini、coze、绘画 多款AI的聊天接口适配到 OpenAI API 标准接口服务端。
* [chatgpt-mirror](https://github.com/yuezk/chatgpt-mirror) ⚠️ Archived - A mirror of ChatGPT based on the gpt-3.5-turbo model.
* [ai-tools-mng](https://github.com/cubezhao/ai-tools-mng) ⭐ 1,175 | 🐛 4 | 🌐 Rust | 📅 2026-10-23 - 基于 Tauri 的跨平台桌面应用，用于管理多平台 AI 账号 Augment、Antigravity、Windsurf、Cursor、OpenAI（Codex、API）、Claude Code 与 API 账号，以及订阅、书签管理与邮箱管理。A Tauri-based cross-platform desktop app for managing multi-platform AI accounts (Augment, Antigravity, Windsurf, Cursor, OpenAI Codex/API, Claude Code and API), plus subscriptions, bookmarks, and email management.
* [Mysti](https://github.com/deepmyst/mysti) ⭐ 1,163 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-10 - AI coding dream team of agents for VS Code. Claude Code + openai Codex collaborate in brainstorm mode, debate solutions, and synthesize the best approach for your code.
* [stride-gpt](https://github.com/mrwadams/stride-gpt) ⭐ 1,158 | 🐛 20 | 🌐 Python | 📅 2026-11-30 - An AI-powered threat modeling tool that leverages OpenAI's GPT models to generate threat models for a given application based on the STRIDE methodology.
* [copilot-api](https://github.com/caozhiyuan/copilot-api) ⭐ 1,141 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-30 - Turn GitHub Copilot into OpenAI/Anthropic API compatible server. Usable with Claude Code Or Codex Or Opencode! Please read README.md completely before use!
* [ChatGPT-API-Scanner](https://github.com/junyi-99/chatgpt-api-scanner) ⭐ 1,140 | 🐛 7 | 🌐 Python | 📅 2026-04-17 - Scan GitHub for available OpenAI API Keys
* [pydantic-deepagents](https://github.com/vstorm-co/pydantic-deepagents) ⭐ 1,129 | 🐛 2 | 🌐 Python | 📅 2026-11-29 - Python Deep Agent framework built on top of Pydantic-AI, designed to help you quickly build production-grade autonomous AI agents with planning, filesystem operations, subagent delegation, skills, and structured outputs—in just 10 lines of code.
* [VoAPI](https://github.com/voapi/voapi) ⭐ 1,089 | 🐛 0 | 🌐 Go | 📅 2026-01-27 - 全新的高颜值/高性能的AI模型接口管理与分发系统，仅供个人学习使用，请勿用于任何商业用途，本项目基于NewAPI开发。A brand new high aesthetic/high-performance AI model interface management and distribution system is only for personal or internal management and distribution channels of enterprises. Please do not use it for commercial purposes.
* [ai-codereviewer](https://github.com/freeedcom/ai-codereviewer) ⭐ 1,051 | 🐛 46 | 🌐 TypeScript | 📅 2024-08-19 - AI Code Reviewer: Enhance your GitHub workflow with AI-powered code review! Get intelligent feedback and suggestions on pull requests using OpenAI's GPT-4 API, improving code quality and saving developers time.
* [Local-NotebookLM](https://github.com/goekdeniz-guelmez/local-notebooklm) ⭐ 1,051 | 🐛 0 | 🌐 Python | 📅 2026-05-08 - Googles NotebookLM but local
* [tersa](https://github.com/haydenbleasel/tersa) ⭐ 1,047 | 🐛 12 | 🌐 TypeScript | 📅 2026-05-01 - Tersa is an open source canvas for building AI workflows.
* [ix](https://github.com/kreneskyp/ix) ⭐ 1,042 | 🐛 16 | 🌐 Python | 📅 2026-10-10 - Autonomous GPT-4 agent platform
* [BestGPTs](https://github.com/agentops-ai/bestgpts) ⭐ 1,020 | 🐛 6 | 📅 2025-07-18 - Top ranked OpenAI GPTs
* [AI-Gateway](https://github.com/azure-samples/ai-gateway) ⭐ 1,016 | 🐛 87 | 🌐 Jupyter Notebook | 📅 2026-11-16 - APIM ❤️ AI - This repo contains experiments on Azure API Management's AI capabilities, integrating with Azure OpenAI, AI Foundry, and much more 🚀
* [springboot-openai-chatgpt](https://github.com/274056675/springboot-openai-chatgpt) ⭐ 1,012 | 🐛 4 | 🌐 Java | 📅 2025-04-03 - 超级AI大脑一个基于Spring Boot架构，支持web，Android，IOS，H5多端应用，使用了OpenAI的ChatGPT模型实现了智能聊天机器人。用户可以在界面上与聊天机器人进行对话，聊天机器人会根据用户的输入自动生成回复。同时也支持画图，用户输入文本，便可以自动制作文生文生图。未来会接入：文心一言、通义千问、MOSS等国产AI大模型，持续更新中，更多功能等着你来解锁
* [bedrock-access-gateway](https://github.com/aws-samples/bedrock-access-gateway) ⚠️ Archived - OpenAI-Compatible RESTful APIs for Amazon Bedrock
* [chatgpt-web](https://github.com/xqdoo00o/chatgpt-web) ⭐ 999 | 🐛 21 | 🌐 HTML | 📅 2025-02-13 - Pure Javascript ChatGPT demo based on OpenAI API
* [iChatGPT](https://github.com/37ios/ichatgpt) ⚠️ Archived - OpenAI ChatGPT SwiftUI app for iOS, iPadOS, macOS
* [iChatGPT](https://github.com/37mobileteam/ichatgpt) ⚠️ Archived - OpenAI ChatGPT SwiftUI app for iOS, iPadOS, macOS
* [tiktoken-go](https://github.com/pkoukk/tiktoken-go) ⭐ 959 | 🐛 20 | 🌐 Go | 📅 2026-05-12 - go version of tiktoken
* [generative-manim](https://github.com/360macky/generative-manim) ⭐ 945 | 🐛 1 | 🌐 Python | 📅 2026-09-17 - 🎨 GPT for video generation ⚡️
* [generative-manim](https://github.com/marcelo-earth/generative-manim) ⭐ 945 | 🐛 1 | 🌐 Python | 📅 2026-09-17 - 🎨 GPT for video generation ⚡️
* [vector-vein](https://github.com/andersonby/vector-vein) ⭐ 938 | 🐛 9 | 🌐 Python | 📅 2026-11-30 - No-code AI workflow. Drag and drop workflow nodes and use your workflow with your AI agents.
* [AI-Functions](https://github.com/torantulino/ai-functions) ⭐ 936 | 🐛 11 | 🌐 Python | 📅 2024-11-13 - AI-Powered Function Magic: Never code again with GPT models!
* [MCP-Bridge](https://github.com/secretiveshell/mcp-bridge) ⭐ 921 | 🐛 37 | 🌐 Python | 📅 2025-12-08 - A middleware to provide an openAI compatible endpoint that can call MCP tools
* [chat-gpt-ppt](https://github.com/williamfzc/chat-gpt-ppt) ⭐ 916 | 🐛 8 | 🌐 Go | 📅 2023-03-27 - Use ChatGPT (or other backends) to generate PPT automatically, all in one single file.
* [OpenAIWorkshop](https://github.com/microsoft/openaiworkshop) ⭐ 902 | 🐛 100 | 🌐 Python | 📅 2026-11-24 - workshop materials to build intelligent solutions on Open AI
* [chatgpt-history-export-to-md](https://github.com/mohamed-chs/chatgpt-history-export-to-md) ⭐ 901 | 🐛 0 | 🌐 Python | 📅 2026-11-29 - A script to effortlessly extract your entire ChatGPT data export from JSON files to nicely-formatted markdown files.
* [openai-chatkit-starter-app](https://github.com/openai/openai-chatkit-starter-app) ⭐ 899 | 🐛 53 | 🌐 Python | 📅 2026-03-27 - Starter app to build with OpenAI ChatKit + Agent Builder
* [k8m](https://github.com/weibaohui/k8m) ⭐ 898 | 🐛 32 | 🌐 Go | 📅 2026-11-07 - 一款轻量级、跨平台的 Mini Kubernetes AI Dashboard，支持大模型+智能体+MCP(支持设置操作权限)，集成多集群管理、智能分析、实时异常检测等功能，支持多架构并可单文件部署，助力高效集群管理与运维优化。
* [apple-on-device-openai](https://github.com/gety-ai/apple-on-device-openai) ⭐ 892 | 🐛 8 | 🌐 Swift | 📅 2025-10-02 - OpenAI-compatible API server for Apple on-device models
* [openai-responses-starter-app](https://github.com/openai/openai-responses-starter-app) ⭐ 888 | 🐛 8 | 🌐 TypeScript | 📅 2025-12-15 - Starter app to build with the OpenAI Responses API
* [cloudflare-reverse-proxy](https://github.com/gaboolic/cloudflare-reverse-proxy) ⚠️ Archived - cloudflare反向代理|OpenAI/ChatGPT 免翻墙代理|github免翻墙代理|github下载加速|google代理|cloudflare万能代理
* [cloudflare-proxy](https://github.com/barretlee/cloudflare-proxy) ⭐ 876 | 🐛 3 | 🌐 JavaScript | 📅 2023-08-04 - Cloudflare Worker 代理请求 ChatGPT API，支持 Stream 流式输出
* [subvert](https://github.com/aschmelyun/subvert) ⭐ 868 | 🐛 27 | 🌐 PHP | 📅 2026-05-15 - Generate subtitles, summaries, and chapters from videos in seconds
* [gpt-tokenizer](https://github.com/niieani/gpt-tokenizer) ⭐ 861 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-10 - GPT-4. Port of OpenAI's tiktoken with additional features.
* [Friday](https://github.com/thesongzhu/friday) ⭐ 836 | 🐛 10 | 🌐 TypeScript | 📅 2026-07-20 - AI personal operations platform for supervised, evidence-backed automation.
* [aoai-realtime-audio-sdk](https://github.com/azure-samples/aoai-realtime-audio-sdk) ⭐ 829 | 🐛 65 | 🌐 TypeScript | 📅 2025-09-30 - Azure OpenAI code resources for using gpt-4o-realtime capabilities.
* [gitpodcast](https://github.com/bandarlabs/gitpodcast) ⭐ 812 | 🐛 12 | 🌐 TypeScript | 📅 2025-08-30 - Convert any git repository into an engaging podcast
* [memorizz](https://github.com/richmondalake/memorizz) ⭐ 798 | 🐛 3 | 🌐 Python | 📅 2026-11-28 - MemoRizz: A Python library serving as a memory layer for AI applications. Leverages popular databases and storage solutions to optimize memory usage. Provides utility classes and methods for efficient data management, including MongoDB integration and OpenAI embeddings for semantic search capabilities.
* [onWatch](https://github.com/onllm-dev/onwatch) ⭐ 778 | 🐛 13 | 🌐 Go | 📅 2026-11-26 - Track AI API quotas across Synthetic, Z.ai, Anthropic (Claude Code), Codex, GitHub Copilot & Antigravity in real time. Lightweight background daemon (<50MB RAM), SQLite storage, Material Design 3 dashboard. Zero telemetry.
* [ChatGPT-Paper-Reader](https://github.com/talkingwallace/chatgpt-paper-reader) ⭐ 753 | 🐛 16 | 🌐 Python | 📅 2024-02-20 - This repo offers a simple interface that helps you to read\&summerize research papers in pdf format. You can ask some questions after reading. This interface is developed based on openai API and using GPT-3.5-turbo model.
* [deepseek4j](https://github.com/pig-mesh/deepseek4j) ⭐ 751 | 🐛 16 | 🌐 Java | 📅 2026-10-25 - deepseek java sdk
* [stable-baselines3-contrib](https://github.com/stable-baselines-team/stable-baselines3-contrib) ⭐ 746 | 🐛 90 | 🌐 Python | 📅 2026-10-26 - Contrib package for Stable-Baselines3 -  Experimental reinforcement learning (RL) code
* [mcpcan](https://github.com/kymo-mcp/mcpcan) ⭐ 732 | 🐛 6 | 🌐 Go | 📅 2026-04-03 - MCPCAN is a centralized management platform for MCP services. It deploys each MCP service using a container deployment method. The platform supports container monitoring and MCP service token verification, solving security risks and enabling rapid deployment of MCP services. It uses SSE, STDIO, and STEAMABLEHTTP access protocols to deploy MCP。
* [ant-codeAI](https://github.com/sparrow-js/ant-codeai) ⭐ 716 | 🐛 3 | 🌐 TypeScript | 📅 2025-10-15 - AI generate code
* [an-codeAI](https://github.com/sparrow-js/an-codeai) ⭐ 716 | 🐛 3 | 🌐 TypeScript | 📅 2025-10-15 - AI generate code
* [ChatGPTSwift](https://github.com/alfianlosari/chatgptswift) ⭐ 695 | 🐛 20 | 🌐 Swift | 📅 2025-08-10 - Access ChatGPT API using Swift
* [design2code](https://github.com/mostafasadeghi97/design2code) ⭐ 688 | 🐛 3 | 🌐 TypeScript | 📅 2026-07-01 - Convert any web design screenshot to clean HTML/CSS code
* [lux-admin-vuetify3](https://github.com/yangjiakai/lux-admin-vuetify3) ⭐ 680 | 🐛 9 | 🌐 Vue | 📅 2026-10-09 - Create the best admin based on Vue3.2, Vite4.1, TypeScript, Vuetify3, Chat GPT,Firebase etc.
* [lux-ui](https://github.com/yangjiakai/lux-ui) ⭐ 680 | 🐛 9 | 🌐 Vue | 📅 2026-10-09 - Create the best admin based on Vue3.x, Vite5.x, TypeScript, Vuetify3.x, Chat GPT
* [openai-chatkit-advanced-samples](https://github.com/openai/openai-chatkit-advanced-samples) ⭐ 673 | 🐛 14 | 📅 2026-08-01 - Starter app to build with OpenAI ChatKit SDK
* [xsai](https://github.com/moeru-ai/xsai) ⭐ 670 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-27 - 🤖💬 extra-small AI SDK.
* [openai](https://github.com/anasfik/openai) ⭐ 665 | 🐛 0 | 🌐 Dart | 📅 2026-11-23 - Dart/Flutter SDK for ChatGPT and all OpenAI APIs (GPT, Dall-e..)
* [SwiftOpenAI](https://github.com/jamesrochabrun/swiftopenai) ⭐ 664 | 🐛 13 | 🌐 Swift | 📅 2026-10-05 - The most complete open-source Swift package for interacting with OpenAI's public API.
* [chatgpt-ai-template](https://github.com/horizon-ui/chatgpt-ai-template) ⭐ 635 | 🐛 6 | 🌐 TypeScript | 📅 2025-01-22 - 🧠 Horizon AI Template - Trendiest Open-source ChatGPT UI AI Template & Starter Kit for React, NextJS & Chakra UI
* [zod-gpt](https://github.com/dzhng/zod-gpt) ⭐ 624 | 🐛 7 | 🌐 TypeScript | 📅 2024-04-26 - Get structured, fully typed, and validated JSON outputs from OpenAI and Anthropic models.
* [chat-api](https://github.com/ai365vip/chat-api) ⭐ 612 | 🐛 42 | 🌐 JavaScript | 📅 2025-07-15 - OpenAI 接口聚合管理，我们致力于提供优质的API接入服务，让您可以轻松集成先进的AI模型至您的产品和服务。
* [harvester](https://github.com/wzdnzd/harvester) ⭐ 610 | 🐛 7 | 🌐 Python | 📅 2026-06-23 - Intelligent data acquisition framework for GitHub and web sources
* [attorch](https://github.com/bobmcdear/attorch) ⭐ 607 | 🐛 0 | 🌐 Python | 📅 2026-11-18 - A subset of PyTorch's neural network modules, written in Python using OpenAI's Triton.
* [everything-chatgpt](https://github.com/terminalcommandnewsletter/everything-chatgpt) ⭐ 589 | 🐛 2 | 📅 2023-08-16 - :mag: Explore what happens under the hood with the ChatGPT web app (chat.openai.com). And some speculation, of course.
* [multimodal-agents-course](https://github.com/multi-modal-ai/multimodal-agents-course) ⭐ 589 | 🐛 3 | 🌐 Python | 📅 2026-01-05 - An MCP Multimodal AI Agent with eyes and ears!
* [aiproxy](https://github.com/labring/aiproxy) ⭐ 574 | 🐛 15 | 🌐 Go | 📅 2026-12-01 - AI Proxy is a high-performance AI gateway using OpenAI's and Claude protocol as the entry point. It features intelligent error handling, multi-channel management, and comprehensive monitoring. With support for multiple models, rate limiting, and multi-tenant isolation.
* [chat](https://github.com/swuecho/chat) ⭐ 573 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - chat web app for teams, sass with user management and ratelimit, support chatgpt(openai & azure), claude or custom model
* [giselle](https://github.com/giselles-ai/giselle) ⭐ 561 | 🐛 7 | 🌐 TypeScript | 📅 2026-12-01 - Giselle: AI for Agentic Workflows. Human-AI Collaboration. Open Source.
* [chatgpt-python](https://github.com/labteral/chatgpt-python) ⚠️ Archived - Unofficial Python SDK for OpenAI's ChatGPT
* [PatrikZeros-ChatGPT-API-UI](https://github.com/patrikzudel/patrikzeros-chatgpt-api-ui) ⭐ 500 | 🐛 16 | 🌐 Svelte | 📅 2024-01-08 - Static webpage that allows you to use your OpenAI API key for the same experience as you get with ChatGPT!
* [celeris-web](https://github.com/kirklin/celeris-web) ⭐ 493 | 🐛 7 | 🌐 TypeScript | 📅 2025-04-28 - Celeris Web is a highly performant and customizable front-end development template built with Vue 3, Vite, and TypeScript. It features the latest syntax, components and APIs auto importing, state management, Chinese font presets, internationalization, and integration with OpenAI's ChatGPT API.
* [business2api](https://github.com/xxxxteam/business2api) ⭐ 493 | 🐛 5 | 🌐 Go | 📅 2026-06-20 - OpenAI/Gemini 兼容的 Gemini Business API 代理服务
* [k8sgpt-operator](https://github.com/k8sgpt-ai/k8sgpt-operator) ⭐ 491 | 🐛 25 | 🌐 Go | 📅 2026-12-01 - Automatic SRE Superpowers within your Kubernetes cluster
* [is-even-ai](https://github.com/calvin-ll/is-even-ai) ⭐ 486 | 🐛 22 | 🌐 TypeScript | 📅 2025-06-09 - Check if a number is even with the power of ✨AI✨
* [ChatGPT](https://github.com/hemulgm/chatgpt) ⭐ 484 | 🐛 6 | 🌐 Pascal | 📅 2026-11-29 - ChatGPT Native Desktop Application (Windows, Mac, Android, iOS, and Linux)
* [jax-triton](https://github.com/jax-ml/jax-triton) ⭐ 481 | 🐛 15 | 🌐 Python | 📅 2026-11-26 - jax-triton contains integrations between JAX and OpenAI Triton
* [chatgpt-pro](https://github.com/eyucoder/chatgpt-pro) ⭐ 480 | 🐛 5 | 🌐 JavaScript | 📅 2024-07-16 - ChatGPT-Pro is an advanced application that combines the power of ChatGPT and DALL.E.
* [openai-ruby](https://github.com/openai/openai-ruby) ⭐ 480 | 🐛 5 | 🌐 Ruby | 📅 2026-12-01 - code for reproducing some of the diagrams in the paper "Multimodal Neurons in Artificial Neural Networks"
* [liboai](https://github.com/d7ead/liboai) ⚠️ Archived - A C++17 library to access the entire OpenAI API.
* [xpert](https://github.com/xpert-ai/xpert) ⭐ 469 | 🐛 92 | 🌐 TypeScript | 📅 2026-12-01 - Xpert AI is an AI agents and data analysis platform for enterprises to make business decisions.
* [finance](https://github.com/saleem-hadad/finance) ⭐ 462 | 🐛 0 | 🌐 PHP | 📅 2026-11-20 - 💰 Free open-source personal finance tracking web application powered by ChatGPT.
* [hisabi](https://github.com/hisabi-app/hisabi) ⭐ 462 | 🐛 0 | 🌐 PHP | 📅 2026-11-20 - 💰 Free open-source personal finance tracking web application powered by ChatGPT.
* [Pet-GPT](https://github.com/hanzoe/pet-gpt) ⭐ 434 | 🐛 7 | 🌐 Python | 📅 2025-03-21 - Pet-GPT 是一个使用 PyQt 编写的桌面宠物程序，支持调用 OpenAI 的 GPT 进行上下文对话，然后主动找你聊天！
* [bbFuzzing.txt](https://github.com/reewardius/bbfuzzing.txt) ⭐ 431 | 🐛 0 | 🌐 Python | 📅 2026-10-27 - bbfuzzing.txta unique vocabulary that is 70% generated with openai chatgpt.the remaining 30% is a compilation of dictionaries from bo0om, circuit and other bugbounters. #chatgpt
* [ai2apps](https://github.com/avdpro/ai2apps) ⭐ 429 | 🐛 16 | 🌐 Python | 📅 2026-11-28 - Setup AI2Apps at local system so you can use your own OpenAI key or make more back-end features.
* [meta-agent](https://github.com/dannymac180/meta-agent) ⭐ 423 | 🐛 6 | 🌐 TypeScript | 📅 2025-09-22 - An agent that uses OpenAI's Agents SDK to generate new agents
* [python-openai-demos](https://github.com/pamelafox/python-openai-demos) ⚠️ Archived - A series of short examples using the OpenAI SDK
* [AntiHub-ALL](https://github.com/zhongruan0522/antihub-all) ⚠️ Archived - 基于AntiHub二开的2API综合性平台，全代码开源，让 Claude、Openai 、Gemini、AWS(Kiro)的订阅套餐发挥最大价值，原生工具无缝使用。
* [tiktoken-rs](https://github.com/zurawiki/tiktoken-rs) ⭐ 413 | 🐛 13 | 🌐 Rust | 📅 2026-09-24 - Ready-made tokenizer library for working with GPT and tiktoken
* [openai-proxy](https://github.com/unickcheng/openai-proxy) ⚠️ Archived - openai-proxy is a solution provided for Chinese users to address the issue of being unable to make requests to the OpenAI API.
* [chatgpt-clone](https://github.com/amrrs/chatgpt-clone) ⭐ 408 | 🐛 4 | 🌐 Python | 📅 2023-02-13 - Build Yo'own ChatGPT with OpenAI API & Gradio
* [Rodel.Agent](https://github.com/richasy/rodel.agent) ⭐ 396 | 🐛 17 | 🌐 C# | 📅 2025-10-16 - 支持主流在线 AI 服务的应用
* [ai-commit](https://github.com/guanguans/ai-commit) ⭐ 391 | 🐛 0 | 🌐 PHP | 📅 2026-11-03 - Automagically generate conventional git commit messages with AI. - 使用 AI 自动生成约定式 git 提交信息。
* [ChatGPT.Net](https://github.com/pawanosman/chatgpt.net) ⭐ 382 | 🐛 13 | 🌐 C# | 📅 2024-06-29 - C# library for ChatGPT using official OpenAI API
* [Gumroad-Landing-Page-Generator](https://github.com/peterw/gumroad-landing-page-generator) ⭐ 380 | 🐛 3 | 🌐 Python | 📅 2024-05-20 - This project is a Python script that scrapes data from a Gumroad site, generates a colorful and well-designed HTML page using OpenAI's GPT-4 model, and deploys the generated page to Vercel.
* [VulChatGPT](https://github.com/ke0z/vulchatgpt) ⭐ 373 | 🐛 0 | 🌐 Python | 📅 2025-11-10 - Use IDA PRO HexRays decompiler with OpenAI(ChatGPT) to find possible vulnerabilities in binaries
* [sum4all](https://github.com/fatwang2/sum4all) ⭐ 355 | 🐛 44 | 🌐 Python | 📅 2026-11-07 - 网页、视频、图片大模型总结
* [genai](https://github.com/noteable-io/genai) ⭐ 353 | 🐛 6 | 🌐 Python | 📅 2026-03-13 - What if GPT could help you notebook?
* [chat\_gpt\_sdk](https://github.com/redevrx/chat_gpt_sdk) ⭐ 353 | 🐛 23 | 🌐 Dart | 📅 2026-05-20 - Flutter ChatGPT
* [python-ai-agent-frameworks-demos](https://github.com/azure-samples/python-ai-agent-frameworks-demos) ⭐ 341 | 🐛 31 | 🌐 Bicep | 📅 2026-11-14 - A repository of examples using Python AI Agent frameworks that work with GitHub Models and Azure OpenAI.
* [ChatGptNet](https://github.com/marcominerva/chatgptnet) ⚠️ Archived - A ChatGPT integration library for .NET
* [openai-cloudflare](https://github.com/janlay/openai-cloudflare) ⭐ 309 | 🐛 0 | 🌐 JavaScript | 📅 2023-04-17 - An OpenAI API proxy running with Cloudflare worker.
* [PRarena](https://github.com/aavetis/prarena) ⭐ 300 | 🐛 10 | 🌐 HTML | 📅 2026-12-01 - This repo tracks the opened and merged PRs by the top SWE coding agents by OpenAI, GitHub, and others. Updates every 3 hours.
* [denser-retriever](https://github.com/denser-org/denser-retriever) ⭐ 295 | 🐛 4 | 🌐 Python | 📅 2025-06-26 - An enterprise-grade AI retriever designed to streamline AI integration into your applications, ensuring cutting-edge accuracy.
* [PersonalStyleAI-Framework-](https://github.com/whyzhow/personalstyleai-framework-) ⭐ 292 | 🐛 0 | 🌐 Python | 📅 2026-03-21 - Let AI think and express like you. This framework provides a complete assembly line: from the noise processing of original chat records, to the seamless switching of multi-model adaptation layers, to local lightweight fine-tuning (LoRA).
* [jp-azureopenai-samples](https://github.com/azure-samples/jp-azureopenai-samples) ⚠️ Archived - 日本マイクロソフトからGPTのリファレンスアーキテクチャを公開。日本語のシナリオがベースになったサンプル実装が目白押しです！このリポジトリ押さえておけば色々捗りますね。ログとか認証周りまであるの嬉しい。～サンプル一覧～1. コールセンター向けGPTアシスタント…
* [laravel-synth](https://github.com/blinq-dev/laravel-synth) ⭐ 274 | 🐛 3 | 🌐 PHP | 📅 2023-10-09 - Generate Laravel code with ChatGPT
* [gptagent.js](https://github.com/lgrammel/gptagent.js) ⚠️ Archived - Build AI Agents with TS/JS
* [cosmosdb-chatgpt](https://github.com/azure-samples/cosmosdb-chatgpt) ⚠️ Archived - Sample application that combines Azure Cosmos DB with Azure OpenAI ChatGPT service
* [gptproxy](https://github.com/xicilion/gptproxy) ⭐ 265 | 🐛 1 | 🌐 JavaScript | 📅 2023-04-07 - use gitlab api key to proxy openai api.
* [q2api](https://github.com/cassiopeiacode/q2api) ⭐ 264 | 🐛 9 | 🌐 Python | 📅 2026-01-19 - Amazon Q to API Bridge：一个使用 FastAPI 实现的桥接服务，将 Amazon Q Developer 变成兼容 OpenAI Chat Completions 和 Claude Messages 的 API，支持多账号管理、随机负载均衡和流式响应。
* [gpt-commit](https://github.com/markuswt/gpt-commit) ⚠️ Archived - Generate commit messages using ChatGPT
* [onyx](https://github.com/rmourey26/onyx) ⭐ 257 | 🐛 5 | 🌐 TypeScript | 📅 2026-11-20 - NextJS 14 + Supabase SSR Auth & PostgreSQL DB + Shadcn-UI + TanStack React Query + Rust runtime for Vercel serverless functions ready + React Hook Form + Zod + 'A' Security Headers Score + RBAC + Resend + CRUD operations + admin dashboard + OpenAI playground, and more. Deploy on Vercel and get your scalable MVP running in days.
* [chatgpt-quickstart](https://github.com/azure-samples/chatgpt-quickstart) ⭐ 254 | 🐛 24 | 🌐 Bicep | 📅 2026-11-01 - Build a chat application using Azure OpenAI with ChatGPT.
* [omniai](https://github.com/ksylvest/omniai) ⭐ 254 | 🐛 2 | 🌐 Ruby | 📅 2026-11-30 - OmniAI standardizes the APIs for multiple AI providers like OpenAI's Chat GPT, Mistral's LeChat, Claude's Anthropic, Google's Gemini and DeepSeek's Chat..
* [SwiftOpenAI](https://github.com/swiftbeta/swiftopenai) ⭐ 245 | 🐛 9 | 🌐 Swift | 📅 2024-05-17 - OpenAI API build with Swift ❤️
* [MatGPT](https://github.com/toshiakit/matgpt) ⭐ 239 | 🐛 1 | 🌐 MATLAB | 📅 2026-01-31 - MATLAB app to access ChatGPT API from OpenAI
* [chatgpt-nuxt](https://github.com/lianginx/chatgpt-nuxt) ⭐ 237 | 🐛 9 | 🌐 Vue | 📅 2024-05-31 - 基于 Nuxt.js 框架的 ChatGPT 类项目，支持 OpenAI 和 Azure 两种 API 切换，支持黑暗模式、中英日多语言切换。
* [article-idea-generator](https://github.com/olanetsoft/article-idea-generator) ⭐ 236 | 🐛 17 | 🌐 TypeScript | 📅 2026-08-17 - Generate your next article idea with ease. Powered by AI.
* [OpenGPT-4o](https://github.com/kingnish24/opengpt-4o) ⭐ 216 | 🐛 4 | 🌐 Python | 📅 2024-10-17 - OpenGPT 4o is a free alternative to OpenAI GPT 4o
* [dev-gpt](https://github.com/sampink/dev-gpt) ⭐ 200 | 🐛 3 | 🌐 Python | 📅 2023-10-16 - dev-gpt, an automated python developer
* [openai\_pipe](https://github.com/aesthetikx/openai_pipe) ⭐ 197 | 🐛 4 | 🌐 Ruby | 📅 2025-04-18 - A UNIX-ey interface to OpenAI
* [davinci-functions](https://github.com/odashi/davinci-functions) ⚠️ Archived - Library to ask OpenAI GPT for generating objects on the Python runtime.
* [free-chat](https://github.com/cnseniorious000/free-chat) ⭐ 191 | 🐛 39 | 🌐 TypeScript | 📅 2026-12-01 - forked from @anse-app/chatgpt-demo. Index site at <https://free-chat.asia/>
* [autoblogger](https://github.com/incomestreamsurfer/autoblogger) ⭐ 185 | 🐛 2 | 🌐 Python | 📅 2026-11-14 - This is an autoblogger that uses the ChatGPT API and Stable Diffusion API to create fully optimized blog posts and post them automatically to wordpress
* [forge](https://github.com/tensorblock/forge) ⭐ 171 | 🐛 11 | 🌐 Python | 📅 2026-05-16 - Forge is a self-hosted middleware that unifies access to multiple AI model providers (like OpenAI, Anthropic) via a single API. It supports OpenAI-compatible interfaces, encrypted API key management, and easy integration into existing tools and frontends. Built for security, scalability, and extensibility.
* [M5Unified\_StackChan\_ChatGPT](https://github.com/robo8080/m5unified_stackchan_chatgpt) ⭐ 155 | 🐛 3 | 🌐 C++ | 📅 2023-04-21 - 「ChatGPT API搭載AIｽﾀｯｸﾁｬﾝ」です。
* [openai](https://github.com/samterfa/openai) ⭐ 140 | 🐛 5 | 🌐 R | 📅 2024-10-01 - This R package provides an SDK to the Open AI API
* [chef-gpt](https://github.com/giacomogaglione/chef-gpt) ⭐ 139 | 🐛 0 | 🌐 TypeScript | 📅 2025-01-12 - Customizable recipe generator powered by OpenAI and ChatGPT. Built with Next.Js Tailwind CSS Radix UI Supabase Clerk.
* [Free-ChatGPT-API](https://github.com/mufeng510/free-chatgpt-api) ⭐ 134 | 🐛 1 | 📅 2024-01-15 - 基于pandora的ChatGPT API，实现了pool token的自动更新
* [gptchatteR](https://github.com/isinaltinkaya/gptchatter) ⭐ 130 | 🐛 4 | 🌐 R | 📅 2024-12-04 - An experimental and unofficial wrapper for interacting with OpenAI GPT models in R.
* [gpt4docstrings](https://github.com/michaelistrofficus/gpt4docstrings) ⭐ 128 | 🐛 11 | 🌐 Python | 📅 2024-03-03 - Generating Python docstrings with OpenAI ChatGPT!!
* [7-docs](https://github.com/7-docs/7-docs) ⭐ 127 | 🐛 2 | 🌐 TypeScript | 📅 2023-10-09 - Use any public GitHub repository as a source and ask questions through ChatGPT about it
* [openai-billing-query](https://github.com/woodchen-ink/openai-billing-query) ⭐ 125 | 🐛 0 | 🌐 JavaScript | 📅 2025-07-11 - 单页面项目，批量可视化查询openai(chatgpt)余额，支持显示总量，已使用，剩余量，已用比例，到期时间，GPT-4，是否绑卡。This is a single-page project that enables batch visualization query for openai (chatgpt) balance. It supports displaying total amount, used amount, remaining amount, usage ratio, expiration time, GPT-4, and whether it is bound with a card.
* [openai\_tools](https://github.com/alleninstitute/openai_tools) ⭐ 110 | 🐛 1 | 🌐 HTML | 📅 2023-05-17 - Growing set of scripts to explore pdf publication using ChatGPT API
* [chat](https://github.com/libli/chat) ⭐ 110 | 🐛 0 | 🌐 Go | 📅 2024-07-18 - 有用户管理功能的ChatGPT API透明代理后台
* [chatgpt-ui](https://github.com/dvcrn/chatgpt-ui) ⭐ 101 | 🐛 4 | 🌐 Elixir | 📅 2025-01-04 - ChatGPT UI with auth, targeted towards business-ey usecases, written in Elixir + LiveView
* [chat-with-chatgpt](https://github.com/second-state/chat-with-chatgpt) ⭐ 100 | 🐛 268 | 📅 2023-04-06 - Chat with ChatGPT via GitHub issue comments.
* [nitmgpt](https://github.com/deskbtm/nitmgpt) ⭐ 95 | 🐛 3 | 🌐 Dart | 📅 2026-07-15 - nitmgpt (Notification-in-the-middle GPT). Filter ads or spam notifications via ChatGPT.
* [whetstone.chatgpt](https://github.com/johniwasz/whetstone.chatgpt) ⚠️ Archived - A simple light-weight library that wraps the Open AI API.
* [impressive-chatgpt](https://github.com/sw33tlie/impressive-chatgpt) ⭐ 73 | 🐛 0 | 📅 2022-12-02 - A collection of impressive and useful results from OpenAI's chatgpt
* [CallGPT](https://github.com/dmingod/callgpt) ⭐ 72 | 🐛 1 | 🌐 HTML | 📅 2025-12-29 - A dead simple way to call the ChatGPT API from your machine
* [chatgpt\_ros](https://github.com/koichirokato/chatgpt_ros) ⭐ 60 | 🐛 1 | 🌐 Python | 📅 2023-05-19 - ROS wrapper for ChatGPT API
* [ChatGPTCustomizer](https://github.com/soulhighwing/chatgptcustomizer) ⭐ 57 | 🐛 0 | 🌐 JavaScript | 📅 2023-04-04 - ChatGPTCustomizer helps you personalize your chat experience by using the power of the ChatGPT API
* [askgpt](https://github.com/jbgruber/askgpt) ⭐ 56 | 🐛 0 | 🌐 R | 📅 2024-06-04 - A chat interface build on top of OpenAI's API endpoints
* [chatgpt-nodejs-web](https://github.com/xingxin666/chatgpt-nodejs-web) ⭐ 54 | 🐛 4 | 🌐 TypeScript | 📅 2023-10-10 - chatgpt nodejs服务，集成了ChatGLM、GPT3.5、GPT4、GPT联网、必应、Claude、百度文心一言等模型
* [AIQuotaBar](https://github.com/yagcioglutoprak/aiquotabar) ⭐ 53 | 🐛 16 | 🌐 Python | 📅 2026-10-04 - Claude, ChatGPT, Cursor & Copilot usage limits in your macOS menu bar: reset countdowns, pace warnings, zero setup
* [power-chatgpt](https://github.com/youngle316/power-chatgpt) ⭐ 50 | 🐛 0 | 🌐 TypeScript | 📅 2023-10-27 - A Power Tool For ChatGPT
* [chatserver-api](https://github.com/wooveep/chatserver-api) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2023-09-08 - 基于OPENAI的ChatGPT API开发的AI助手系统 Chatserver-web   支持本地数据向量话提问 基于Golang语言的后端API服务
* [GPTReview](https://github.com/iejmac/gptreview) ⭐ 45 | 🐛 11 | 🌐 Python | 📅 2023-06-09 - Get OpenAI GPT models to review your PR's
* [chatgpt-pre-commit-hooks](https://github.com/dariuszporowski/chatgpt-pre-commit-hooks) ⚠️ Archived - Pre-commit hooks collection that utilizes ChatGPT and OpenAI platform to validate changes made to the codebase.
* [JetChatGPT](https://github.com/thekharche/jetchatgpt) ⭐ 30 | 🐛 0 | 🌐 Kotlin | 📅 2023-05-11 - ChatGPT in Jetpack Compose using OpenAI API
* [Simple-ChatGPT-API-Desktop](https://github.com/cranot/simple-chatgpt-api-desktop) ⭐ 28 | 🐛 0 | 🌐 C# | 📅 2023-03-05 - Simple ChatGPT API for Desktop
* [chatgpt-aoai](https://github.com/karleeov/chatgpt-aoai) ⭐ 22 | 🐛 1 | 🌐 TypeScript | 📅 2023-10-24 - create your own chatgpt portal using azure openai
* [cg](https://github.com/25077667/cg) ⭐ 12 | 🐛 1 | 🌐 Python | 📅 2026-01-08 - The commit GPT using OpenAI's chatGPT for free
* [ts-chatgpt](https://github.com/takagimeow/ts-chatgpt) ⭐ 7 | 🐛 0 | 🌐 TypeScript | 📅 2023-03-19 - A library that is created to receive pure responses that are typed using the official ChatGPT API.
* [Vontigo](https://github.com/vontigo/vontigo) ⭐ 3 | 🐛 18 | 🌐 TypeScript | 📅 2026-05-15 - 🛸 Vontigo is an open-source CMS built with SvelteKit, featuring 🤖 AI-powered (ChatGPT) content generation. With fast page loads and seamless routing, Vontigo offers a user-friendly interface with customizable themes and templates.
* [chatgpt-action](https://github.com/voidly-ai/chatgpt-action) ⭐ 0 | 🐛 1 | 📅 2026-10-07 - OpenAI GPT Action for querying real-time censorship data — 126+ countries, 5,700+ incidents
* [userscripts](https://github.com/adamlui/userscripts) - 🐵 MTurk, ChatGPT and other Greasemonkey userscripts.
* [chatgpt-dingtalk](https://github.com/eryajf/chatgpt-dingtalk) - 🔔 钉钉 & 🤖 GPT-3.5 让你的工作效率直接起飞 🚀 私聊群聊方式、单聊串聊模式、角色扮演、图片创作 🚀
* [reliableGPT](https://github.com/berriai/reliablegpt) - Get 100% uptime, reliability from OpenAI. Handle Rate Limit, Timeout, API, Keys Errors
* [pva-aoai-integration-solution](https://github.com/city-of-kobe/pva-aoai-integration-solution) - 中身は大したことないが自治体の取り組みとして興味深い。Azure OpenAIーーーこのリポジトリは、神戸市役所でのChatGPTの試行利用に向けて作成したフロー等をソリューション化し公開するものです。
* [aks-openai](https://github.com/azure-samples/aks-openai) - Azure Cosmos samples to leverage Bulk capabilities for Graph API accounts
* [function-gpt](https://github.com/atinylittleshell/function-gpt) - This is a typescript library that helps handle function calling with OpenAI's ChatGPT API.
* [Dingtalk-OpenAI](https://github.com/connectai-e/dingtalk-openai) - 🎒 钉钉 & 🤖 GPT-3.5 让你的工作效率直接起飞 🚀 私聊群聊方式、单聊串聊模式、角色扮演、图片创作 🚀
* [copilot-gpt4-service](https://github.com/aaamoon/copilot-gpt4-service) - Convert the Github Copilot request into a ChatGPT request, free to use the GPT-4 model.
* [PureChat](https://github.com/hyk260/purechat) - PureChat 是一个集成 ChatGPT 的聊天应用，基于 Vue3 ，Vite5，Electron开发
* [SMRY](https://github.com/mrmps/smry) - A tool to get summaries and get past paywalls
* [course-builder](https://github.com/badass-courses/course-builder) - 🍄 platform for building Badass Courses
* [LMArenaBridge](https://github.com/lianues/lmarenabridge) - LMArenaBridge 是一个强大的开源工具，它充当一座桥梁，让你能通过任何兼容 OpenAI API 的应用程序（例如各类AI聊天客户端、编程插件等）来使用 [LMArena.ai](https://lmarena.ai/) 网站上提供的海量先进测试大语言模型。

## Others

* [Entrepreneur-GPT](https://github.com/torantulino/entrepreneur-gpt) ⭐ 188,239 | 🐛 829 | 🌐 Python | 📅 2026-12-01 - 2017 GUJAM
* [Auto-GPT.git](https://github.com/torantulino/auto-gpt.git) ⭐ 188,239 | 🐛 829 | 🌐 Python | 📅 2026-12-01 - Advanced Games Engineering Project - Cubic Voxel Game Maker
* [stable-diffusion-webui](https://github.com/automatic1111/stable-diffusion-webui) ⭐ 165,415 | 🐛 2,511 | 🌐 Python | 📅 2026-03-02 - Stable Diffusion web UI
* [whisper](https://github.com/openai/whisper) ⭐ 113,871 | 🐛 194 | 🌐 Python | 📅 2026-08-31 - Robust Speech Recognition via Large-Scale Weak Supervision
* [hyperframes](https://github.com/heygen-com/hyperframes) ⭐ 93,645 | 🐛 326 | 🌐 TypeScript | 📅 2026-12-01 - Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.
* [ChatGPT-Next-Web](https://github.com/chatgptnextwebteam/chatgpt-next-web) ⭐ 88,997 | 🐛 875 | 🌐 TypeScript | 📅 2026-10-20 - MacOS). 一键拥有你自己的跨平台 ChatGPT 应用。
* [ChatGPT-Next-Web](https://github.com/chatgptnextweb/chatgpt-next-web) ⭐ 88,997 | 🐛 875 | 🌐 TypeScript | 📅 2026-10-20 - MacOS). 一键拥有你自己的跨平台 ChatGPT 应用。
* [t3code](https://github.com/pingdotgg/t3code) ⭐ 85,508 | 🐛 3,952 | 🌐 TypeScript | 📅 2026-12-01 - The best way to control Claude Code, Codex and more from any computer or phone
* [codegraph](https://github.com/colbymchenry/codegraph) ⭐ 79,309 | 🐛 243 | 🌐 TypeScript | 📅 2026-12-01 - Pre-indexed code knowledge graph for Claude Code, Codex, Cursor, and OpenCode — fewer tokens, fewer tool calls, 100% local
* [minimind](https://github.com/jingyaogong/minimind) ⭐ 73,991 | 🐛 74 | 🌐 Python | 📅 2026-11-26 - 【大模型】3小时完全从0训练一个仅有26M的小参数GPT，最低仅需2G显卡即可推理训练！
* [chatgpt\_academic](https://github.com/binary-husky/chatgpt_academic) ⭐ 71,746 | 🐛 331 | 🌐 Python | 📅 2026-01-25 - 科研工作专用ChatGPT拓展，特别优化学术Paper润色体验，支持自定义快捷按钮，支持markdown表格显示，Tex公式双显示，代码显示功能完善，新增本地Python工程剖析功能/自我剖析功能
* [nanoGPT](https://github.com/karpathy/nanogpt) ⭐ 65,243 | 🐛 369 | 🌐 Python | 📅 2025-11-12 - The simplest, fastest repository for training/finetuning medium-sized GPTs.
* [nanoGPT](https://github.com/karpathy/nanogpt?utm_source=tldrnewsletter) ⭐ 65,243 | 🐛 369 | 🌐 Python | 📅 2025-11-12 - The simplest, fastest repository for training/finetuning medium-sized GPTs.
* [Pake](https://github.com/tw93/pake) ⭐ 64,144 | 🐛 0 | 🌐 Rust | 📅 2026-12-01 - 🤱🏻 Turn any webpage into a desktop app with Rust.  🤱🏻 很简单的用 Rust 打包网页生成很小的桌面 App
* [nanochat](https://github.com/karpathy/nanochat) ⭐ 61,023 | 🐛 141 | 🌐 Python | 📅 2026-09-07 - The best ChatGPT that $100 can buy.
* [appwrite](https://github.com/appwrite/appwrite) ⭐ 58,699 | 🐛 630 | 🌐 TypeScript | 📅 2026-12-01 - Secure Backend Server for Web, Mobile & Flutter Developers 🚀 AKA the 100% open-source Firebase alternative.
* [leetcode](https://github.com/azl397985856/leetcode) ⭐ 55,700 | 🐛 13 | 🌐 JavaScript | 📅 2026-11-26 - 推荐免费ChatGPT网站：[www.lintcode.com/chat-gpt?utm\_source=tf-github-lucifer](http://www.lintcode.com/chat-gpt?utm_source=tf-github-lucifer)  LeetCode Solutions: A Record of My Problem Solving Journey.( leetcode题解，记录自己的leetcode解题之路。)
* [gpt-engineer](https://github.com/antonosika/gpt-engineer) ⚠️ Archived - Specify what you want it to build, the AI asks for clarification, and then builds it.
* [pdf.js](https://github.com/mozilla/pdf.js) ⭐ 54,209 | 🐛 460 | 🌐 JavaScript | 📅 2026-11-30 - PDF Reader in JavaScript
* [gpt\_index](https://github.com/jerryjliu/gpt_index) ⭐ 53,089 | 🐛 1,637 | 🌐 Python | 📅 2026-12-01 - Tensors and Dynamic neural networks in Python  with strong GPU acceleration
* [jan](https://github.com/janhq/jan) ⭐ 46,314 | 🐛 581 | 🌐 Rust | 📅 2026-11-23 - Jan is an open source alternative to ChatGPT that runs 100% offline on your computer
* [jan](https://github.com/menloresearch/jan) ⭐ 46,314 | 🐛 581 | 🌐 Rust | 📅 2026-11-23 - Jan is an open source alternative to ChatGPT that runs 100% offline on your computer
* [DeepSpeed](https://github.com/microsoft/deepspeed) ⭐ 43,382 | 🐛 1,596 | 🌐 Python | 📅 2026-11-30 - DeepSpeed is a deep learning optimization library that makes distributed training and inference easy, efficient, and effective.
* [WeChatMsg](https://github.com/lc044/wechatmsg) ⭐ 42,379 | 🐛 25 | 📅 2025-12-30 - 提取微信聊天记录，将其导出成HTML、Word、CSV文档永久保存，对聊天记录进行分析生成年度聊天报告
* [ColossalAI](https://github.com/hpcaitech/colossalai) ⭐ 41,427 | 🐛 363 | 🌐 Python | 📅 2026-11-25 - Making large AI models cheaper, faster and more accessible
* [novu](https://github.com/novuhq/novu) ⭐ 40,443 | 🐛 102 | 🌐 TypeScript | 📅 2026-12-01 - The open-source notification infrastructure with fully functional embedded notification center
* [quivr](https://github.com/stangirard/quivr) ⭐ 39,665 | 🐛 20 | 🌐 Go | 📅 2026-12-01 - Dump all your files and thoughts into your GenerativeAI Second Brain and chat with it
* [visual-chatgpt](https://github.com/microsoft/visual-chatgpt) ⭐ 33,873 | 🐛 262 | 🌐 Python | 📅 2024-01-06 - Official repo for the paper: Visual ChatGPT: Talking, Drawing and Editing with Visual Foundation Models
* [onyx](https://github.com/onyx-dot-app/onyx) ⭐ 33,608 | 🐛 664 | 🌐 Python | 📅 2026-12-01 - Gen-AI Chat for Teams - Think ChatGPT if it had access to your team's unique knowledge.
* [XX-Net](https://github.com/xx-net/xx-net) ⭐ 33,488 | 🐛 7,917 | 🌐 Python | 📅 2026-09-30 - A proxy tool to bypass GFW.
* [CodexPlusPlus](https://github.com/bigpizzav3/codexplusplus) ⭐ 33,457 | 🐛 55 | 🌐 Rust | 📅 2026-12-01 - An enhanced tool for CodexApp, striving to make Codex better to use and more comfortable 一个CodexApp的增强工具，努力让Codex和其他 AI Agent变得更好用更舒服
* [serena](https://github.com/oraios/serena) ⭐ 31,866 | 🐛 154 | 🌐 Python | 📅 2026-11-27 - A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities  - the IDE for your agent
* [chatgpt-web](https://github.com/chanzhaoyu/chatgpt-web) ⚠️ Archived - 用 Express 和  Vue3 搭建的 ChatGPT 演示网页
* [gpt-researcher](https://github.com/assafelovic/gpt-researcher) ⭐ 31,012 | 🐛 42 | 🌐 Python | 📅 2026-11-28 - GPT based autonomous agent that does online comprehensive research on any given topic
* [agentmemory](https://github.com/rohitg00/agentmemory) ⭐ 30,705 | 🐛 401 | 🌐 TypeScript | 📅 2026-11-30 - #1 Persistent memory for AI coding agents based on real-world benchmarks
* [skills](https://github.com/openai/skills) ⭐ 29,248 | 🐛 301 | 🌐 Python | 📅 2026-10-28 - Skills Catalog for Codex
* [MiniGPT-4](https://github.com/vision-cair/minigpt-4) ⭐ 25,549 | 🐛 375 | 🌐 Python | 📅 2024-09-02 - @bentossell minigpt-4 does this in their demo.
* [flash-attention](https://github.com/hazyresearch/flash-attention) ⭐ 25,363 | 🐛 1,439 | 🌐 Python | 📅 2026-11-30 - Fast and memory-efficient exact attention
* [gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin) ⭐ 25,171 | 🐛 36 | 🌐 Go | 📅 2026-11-20 - 基于vite+vue3+gin搭建的开发基础平台（支持TS,JS混用），集成jwt鉴权，权限管理，动态路由，显隐可控组件，分页封装，多点登录拦截，资源权限，上传下载，代码生成器，表单生成器,chatGPT自动查表等开发必备功能。
* [nocobase](https://github.com/nocobase/nocobase) ⭐ 25,074 | 🐛 294 | 🌐 TypeScript | 📅 2026-12-01 - NocoBase is the open-source platform for building, running, and evolving business systems with AI. Agents write the code and do the work, NocoBase provides the foundation and governance, and people make the decisions.
* [gpt-crawler](https://github.com/builderio/gpt-crawler) ⭐ 22,408 | 🐛 110 | 🌐 TypeScript | 📅 2025-07-07 - Crawl a site to generate knowledge files to create your own custom GPT from a URL
* [babyagi](https://github.com/yoheinakajima/babyagi) ⭐ 22,361 | 🐛 31 | 🌐 Python | 📅 2026-01-31 - 3 cool projects to play around with autonomous agents:- auto-gpt:  babyagi:  camel:  one is your favorite?
* [SWE-agent](https://github.com/princeton-nlp/swe-agent) ⭐ 20,897 | 🐛 186 | 🌐 Python | 📅 2026-11-23 - SWE-agent takes a GitHub issue and tries to automatically fix it, using GPT-4, or your LM of choice. It solves 12.29% of bugs in the SWE-bench evaluation set and takes just 1.5 minutes to run.
* [openmotion](https://github.com/nexu-io/openmotion) ⭐ 17,979 | 🐛 146 | 🌐 TypeScript | 📅 2026-12-01 - The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy.
* [ChatALL](https://github.com/sunner/chatall) ⚠️ Archived - Concurrently chat with ChatGPT, Bing Chat, bard, Alpaca, Vincuna, Claude, ChatGLM, MOSS, iFlytek Spark, ERNIE and more, discover the best answers
* [ChatALL](https://github.com/ai-shifu/chatall) ⚠️ Archived - Concurrently chat with ChatGPT, Bing Chat, Bard, Alpaca, Vicuna, Claude, ChatGLM, MOSS, 讯飞星火, 文心一言 and more, discover the best answers
* [ggml](https://github.com/ggerganov/ggml) ⭐ 16,267 | 🐛 394 | 🌐 C++ | 📅 2026-11-26 - Tensor library for machine learning
* [eigent](https://github.com/eigent-ai/eigent) ⭐ 15,942 | 🐛 264 | 🌐 TypeScript | 📅 2026-12-01 - Eigent: The Open Source Cowork Desktop - Local and Free Alternative to Claude Cowork and Codex
* [stableLM](https://github.com/stability-ai/stablelm) ⭐ 15,645 | 🐛 27 | 🌐 Jupyter Notebook | 📅 2024-04-08 - SDK for interacting with stability.ai APIs (e.g. stable diffusion inference)
* [agent-orchestrator](https://github.com/untrivial-ai/agent-orchestrator) ⭐ 15,348 | 🐛 1,032 | 🌐 TypeScript | 📅 2026-12-01 - Run and supervise teams of coding agents from planning to merge. Any harness (Claude code, codex, +25 more). Desktop, web, mobile, and cloud agents.
* [agent-orchestrator](https://github.com/orchestratorinc/agent-orchestrator) ⭐ 15,348 | 🐛 1,032 | 🌐 TypeScript | 📅 2026-12-01 - Plan, run and supervise fleets of agents from task to merged PR. Desktop (macOS, Windows, Linux) + iPhone & Android apps.  Supports Claude Code, Codex & 35+ coding agents.
* [Trellis](https://github.com/mindfold-ai/trellis) ⭐ 15,204 | 🐛 96 | 🌐 TypeScript | 📅 2026-09-29 - The best agent harness.
* [MoneyPrinter](https://github.com/fujiwarachoki/moneyprinter) ⭐ 14,267 | 🐛 21 | 🌐 Python | 📅 2026-03-26 - Automate Creation of YouTube Shorts using MoviePy.
* [dnscrypt-proxy](https://github.com/dnscrypt/dnscrypt-proxy) ⭐ 13,899 | 🐛 11 | 🌐 Go | 📅 2026-12-01 - dnscrypt-proxy 2 - A flexible DNS proxy, with support for encrypted DNS protocols.
* [scalene](https://github.com/plasma-umass/scalene) ⭐ 13,566 | 🐛 153 | 🌐 Python | 📅 2026-11-26 - Scalene: a high-performance, high-precision CPU, GPU, and memory profiler for Python with AI-powered optimization proposals
* [wechat-chatgpt](https://github.com/fuergaosi233/wechat-chatgpt) ⭐ 13,224 | 🐛 54 | 🌐 TypeScript | 📅 2024-05-20 - Use ChatGPT On Wechat via wechaty
* [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) ⭐ 13,181 | 🐛 19 | 🌐 Python | 📅 2026-12-01 - Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.
* [haoel.github.io](https://github.com/haoel/haoel.github.io) ⭐ 13,089 | 🐛 179 | 🌐 Shell | 📅 2023-05-11 - 前两天看到耗子哥更新了上网的文档  也来说一下我是怎么解决 chatgpt和 new bing 就算挂了梯子还是无法登录或者使用问题的：gost + cloudflare warp，配置起来也比较简单  (1/n)
* [mi-gpt](https://github.com/idootop/mi-gpt) ⚠️ Archived - 🏠 将小爱音箱接入 ChatGPT 和豆包，改造成你的专属语音助手。
* [zerox](https://github.com/getomni-ai/zerox) ⭐ 12,250 | 🐛 92 | 🌐 TypeScript | 📅 2025-05-20 - Zero shot pdf OCR with gpt-4o-mini
* [miniperplx](https://github.com/zaidmukaddam/miniperplx) ⭐ 11,965 | 🐛 30 | 🌐 TypeScript | 📅 2026-08-12 - A minimalistic AI-powered search engine that helps you find information on the internet. Search with models like GPT-4o mini, Claude 3.5 Sonnet and o1-mini!
* [chat-ui](https://github.com/huggingface/chat-ui) ⭐ 11,070 | 🐛 336 | 🌐 TypeScript | 📅 2026-11-30 - Open source codebase powering the HuggingChat app
* [mcp-use](https://github.com/mcp-use/mcp-use) ⭐ 11,036 | 🐛 147 | 🌐 TypeScript | 📅 2026-12-01 - mcp-use is the easiest way to interact with mcp servers with custom agents
* [go-gpt3](https://github.com/sashabaranov/go-gpt3) ⭐ 10,810 | 🐛 228 | 🌐 Go | 📅 2026-11-23 - Python interface to Amazon Web Services
* [roomGPT](https://github.com/nutlope/roomgpt) ⭐ 10,730 | 🐛 37 | 🌐 TypeScript | 📅 2024-04-20 - Upload a photo of your room to generate your dream room with AI.
* [AudioGPT](https://github.com/aigc-audio/audiogpt) ⭐ 10,169 | 🐛 53 | 🌐 Python | 📅 2024-07-06 - AudioGPT: Understanding and Generating Speech, Music, Sound, and Talking Head
* [hamulete](https://github.com/hoochanlon/hamulete) ⭐ 10,160 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2026-12-01 - 🏔️国立台湾大学、新加坡国立大学、早稻田大学、东京大学，中央研究院（台湾）以及中国重点高校及科研机构，社科、经济、数学、博弈论、哲学、系统工程类学术论文等知识库。
* [bloop](https://github.com/bloopai/bloop) ⚠️ Archived - bloop is a fast code search engine written in Rust.
* [chatnio](https://github.com/deeptrain-community/chatnio) ⭐ 9,341 | 🐛 49 | 🌐 TypeScript | 📅 2026-03-12 - 👋 轻量级 ChatGPT 聊天平台, 实现 ChatGPT 联网功能，多账户均衡负载，缓存，鉴权系统，支持 Stream 实时响应，图像生成，对话记忆功能 👋 Lightweight ChatGPT chat platform, implement ChatGPT online searching service, multi-account load balancing, cache, authentication system, supports stream real-time response, image generation and memory function
* [FlexGen](https://github.com/ying1123/flexgen) ⚠️ Archived - A game for landscape planing
* [atlas](https://github.com/pacifio/atlas) ⭐ 9,105 | 🐛 30 | 🌐 TypeScript | 📅 2026-12-01 - Source control for agents. Use multiple coding agents, track their changes and query them in one place
* [minimind-v](https://github.com/jingyaogong/minimind-v) ⭐ 8,928 | 🐛 21 | 🌐 Python | 📅 2026-10-27 - 🚀 「大模型」3小时从0训练27M参数的视觉多模态VLM！🌏 Train a 27M-parameter VLM from scratch in just 3 hours!
* [BingGPT](https://github.com/dice2o/binggpt) ⭐ 8,839 | 🐛 240 | 🌐 JavaScript | 📅 2024-02-08 - Desktop application of new Bing's AI-powered chat (Windows, macOS and Linux)
* [VAR](https://github.com/foundationvision/var) ⭐ 8,778 | 🐛 62 | 🌐 Jupyter Notebook | 📅 2025-11-10 - \[GPT beats diffusion🔥] \[scaling laws in visual generation📈] Official impl. of "Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction"
* [LMFlow](https://github.com/optimalscale/lmflow) ⭐ 8,482 | 🐛 87 | 🌐 Python | 📅 2026-08-10 - An Extensible Toolkit for Finetuning and Inference of Large Foundation Models. Large Models for All.
* [go-proxy-bingai](https://github.com/adams549659584/go-proxy-bingai) ⭐ 8,378 | 🐛 216 | 🌐 HTML | 📅 2024-03-20 - 用 Vue3 和 Go 搭建的微软 New Bing 演示站点，拥有一致的 UI 体验，支持 ChatGPT 提示词，国内可用。
* [nebullvm](https://github.com/nebuly-ai/nebullvm) ⭐ 8,326 | 🐛 108 | 🌐 Python | 📅 2024-07-22 - Plug and play modules to optimize the performances of your AI systems 🚀
* [obsidian-copilot](https://github.com/logancyang/obsidian-copilot) ⭐ 8,063 | 🐛 300 | 🌐 TypeScript | 📅 2026-12-01 - A ChatGPT Copilot in Obsidian
* [EdgeGPT](https://github.com/acheong08/edgegpt) ⚠️ Archived - Reverse engineered API of Microsoft's Bing Chat AI
* [codex-with-chatgpt](https://github.com/xiaoduoya/codex-with-chatgpt) ⭐ 7,739 | 🐛 22 | 🌐 TypeScript | 📅 2026-10-01 - ChatGPT thinks. Codex works. Use ChatGPT as the planning brain while keeping the Codex harness.
* [manifest](https://github.com/mnfst/manifest) ⭐ 7,666 | 🐛 55 | 🌐 TypeScript | 📅 2026-11-30 - Shadcn/ui components library for building ChatGPT Apps
* [ChatGPT-Micro-Cap-Experiment](https://github.com/luckyone7777/chatgpt-micro-cap-experiment) ⭐ 7,562 | 🐛 7 | 🌐 Python | 📅 2026-06-24 - This repo powers my blog experiment where ChatGPT manages a real-money micro-cap stock portfolio.
* [zotero-gpt](https://github.com/muisedestiny/zotero-gpt) ⭐ 7,547 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-17 - GPT Meet Zotero.
* [next-enterprise](https://github.com/blazity/next-enterprise) ⭐ 7,470 | 🐛 13 | 🌐 TypeScript | 📅 2026-11-30 - 💼 An enterprise-grade Next.js boilerplate for high-performance, maintainable apps. Packed with features like Tailwind CSS, TypeScript, ESLint, Prettier, testing tools, and more to accelerate your development.
* [xiaogpt](https://github.com/yihong0618/xiaogpt) ⭐ 7,103 | 🐛 58 | 🌐 Python | 📅 2026-11-20 - Play ChatGPT with xiaomi AI speaker
* [xiaogpt.git](https://github.com/yihong0618/xiaogpt.git) ⭐ 7,103 | 🐛 58 | 🌐 Python | 📅 2026-11-20 - bilibili后台源码
* [point-e](https://github.com/openai/point-e) ⭐ 6,902 | 🐛 80 | 🌐 Python | 📅 2024-07-04 - Point cloud diffusion for 3D model synthesis
* [clawd-on-desk](https://github.com/rullerzhou-afk/clawd-on-desk) ⭐ 6,849 | 🐛 88 | 🌐 JavaScript | 📅 2026-11-29 - A pixel desktop pet that watches Claude Code, Codex, Cursor & other AI coding agents — so you don't have to.
* [DeepSpeedExamples](https://github.com/microsoft/deepspeedexamples) ⭐ 6,840 | 🐛 333 | 🌐 Python | 📅 2026-12-01 - Example models using DeepSpeed
* [loopx](https://github.com/huangruiteng/loopx) ⭐ 6,782 | 🐛 313 | 🌐 Python | 📅 2026-12-01 - Long-horizon agent control plane for durable, governed work across Codex, Claude Code, and other harnesses.
* [loopx](https://github.com/loopx-project/loopx) ⭐ 6,782 | 🐛 313 | 🌐 Python | 📅 2026-12-01 - A control plane with a durable state kernel for long-horizon agents and teams. Keep work moving and improving across sessions, with less human attention.
* [AI-Youtube-Shorts-Generator](https://github.com/samuraigpt/ai-youtube-shorts-generator) ⭐ 6,658 | 🐛 32 | 🌐 Python | 📅 2026-11-30 - A python tool that uses GPT-4, FFmpeg, and OpenCV to automatically analyze videos, extract the most interesting sections, and crop them for an improved viewing experience.
* [ChatGPT-AutoExpert](https://github.com/spdustin/chatgpt-autoexpert) ⭐ 6,631 | 🐛 0 | 🌐 JavaScript | 📅 2024-01-17 - 🚀🧠💬 Supercharged Custom Instructions for ChatGPT (non-coding) and ChatGPT Advanced Data Analysis (coding).
* [agentsview](https://github.com/wesm/agentsview) ⭐ 6,578 | 🐛 134 | 🌐 Go | 📅 2026-12-01 - Local-first session intelligence and analytics for coding agents, supporting Claude Code, Codex, and 14 other agents. Also: 100x faster replacement for ccusage!
* [agentsview](https://github.com/kenn-io/agentsview) ⭐ 6,578 | 🐛 134 | 🌐 Go | 📅 2026-12-01 - Local-first session search, analytics, insights, and token use statistics for coding agents, supporting Claude Code, Codex, and more than 20 other agents.
* [metaseq](https://github.com/facebookresearch/metaseq) ⚠️ Archived - Repo for external large-scale work
* [slither](https://github.com/crytic/slither) ⭐ 6,423 | 🐛 532 | 🌐 Python | 📅 2026-11-18 - Static Analyzer for Solidity
* [PriceAI](https://github.com/dimthink/priceai) ⭐ 6,359 | 🐛 10 | 🌐 TypeScript | 📅 2026-11-25 - AI 订阅卡网渠道比价工具：聚合100+卡网渠道包含 ChatGPT、Claude、Gemini、Grok 等多渠道报价，展示有货最低价、库存状态和原站购买链接。
* [menubar](https://github.com/smol-ai/menubar) ⭐ 6,256 | 🐛 65 | 🌐 TypeScript | 📅 2024-07-29 - a menubar with Zero latency access to ChatGPT/Bard/Claude! A/B test them, or use them in the background. I use this 20 times a day.
* [oh-my-hermes](https://github.com/rlaope/oh-my-hermes) ⭐ 6,240 | 🐛 53 | 🌐 Python | 📅 2026-12-01 - ⚚ The ultrawork agent with AI coworkers wired into you
* [bb](https://github.com/get-bb/bb) ⭐ 6,237 | 🐛 943 | 🌐 TypeScript | 📅 2026-12-01 - The agent IDE that builds itself
* [TaskWeaver](https://github.com/microsoft/taskweaver) ⚠️ Archived - CMake integration in Visual Studio Code
* [modded-nanogpt](https://github.com/kellerjordan/modded-nanogpt) ⭐ 6,080 | 🐛 93 | 🌐 Python | 📅 2026-09-28 - GPT-2 (124M) quality in 5B tokens
* [lottie](https://github.com/diffusionstudio/lottie) ⭐ 5,849 | 🐛 1 | 🌐 TypeScript | 📅 2026-07-25 - Generate production-ready Lottie animations with Claude Code or Codex
* [gh-aw](https://github.com/github/gh-aw) ⭐ 5,751 | 🐛 390 | 🌐 Go | 📅 2026-12-01 - GitHub Agentic Workflows
* [freegpt-webui](https://github.com/ramonvc/freegpt-webui) ⚠️ Archived - GPT 3.5/4 with a Chat Web UI. No API key required.
* [devspace](https://github.com/waishnav/devspace) ⭐ 5,554 | 🐛 37 | 🌐 TypeScript | 📅 2026-11-01 - Turn ChatGPT into Codex!
* [deep-rl-class](https://github.com/huggingface/deep-rl-class) ⭐ 5,109 | 🐛 156 | 🌐 MDX | 📅 2026-11-17 - This repo contains the syllabus of the Hugging Face Deep Reinforcement Learning Course.
* [ARC](https://github.com/fchollet/arc) ⭐ 4,856 | 🐛 38 | 🌐 JavaScript | 📅 2025-04-04 - The Abstraction and Reasoning Corpus
* [geekai](https://github.com/yangjian102621/geekai) ⭐ 4,727 | 🐛 33 | 🌐 Vue | 📅 2026-09-13 - AI 助手全套开源解决方案，自带运营管理后台，开箱即用。集成了 ChatGPT, Azure, ChatGLM,讯飞星火，文心一言等多个平台的大语言模型。支持 MJ AI 绘画，Stable Diffusion AI  绘画，微博热搜等插件工具。采用 Go + Vue3 + element-plus 实现。
* [openusage](https://github.com/robinebers/openusage) ⭐ 4,661 | 🐛 49 | 🌐 Swift | 📅 2026-11-28 - Burning through your subscriptions too fast? Paying for stuff you never use? Stop guessing. OpenUsage is free and open source.
* [claude-octopus](https://github.com/nyldn/claude-octopus) ⭐ 4,522 | 🐛 3 | 🌐 Shell | 📅 2026-12-01 - Run multiple AI models against the same research, design, or coding task. Surface disagreements before you ship.
* [modelscope-agent](https://github.com/modelscope/modelscope-agent) ⭐ 4,437 | 🐛 92 | 🌐 Python | 📅 2026-11-26 - ModelScope-Agent(开源版GPTs): An agent framework connecting models in ModelScope with the world
* [NotFair](https://github.com/nowork-studio/notfair) ⭐ 4,349 | 🐛 5 | 📅 2026-11-17 - Open-source Claude Code skills for SEO, GEO, Google Ads, Meta Ads
* [chatgpt-web-share](https://github.com/moeakwak/chatgpt-web-share) ⭐ 4,255 | 🐛 33 | 🌐 Vue | 📅 2024-11-01 - A fully-featured multi-user ChatGPT Web system, with Plus account or API as providers.
* [nofwl](https://github.com/lencx/nofwl) ⭐ 4,125 | 🐛 83 | 🌐 Rust | 📅 2024-01-23 - NoFWL Desktop Application
* [ccx](https://github.com/benedictking/ccx) ⭐ 3,981 | 🐛 14 | 🌐 Go | 📅 2026-11-29 - Gemini API Proxy - CCX
* [letta-code](https://github.com/letta-ai/letta-code) ⭐ 3,943 | 🐛 417 | 🌐 TypeScript | 📅 2026-12-01 - Stateful agents that are like people, with memory, identity, and the ability to learn and adapt
* [whatsapp-chatgpt](https://github.com/navopw/whatsapp-chatgpt) ⭐ 3,808 | 🐛 40 | 🌐 TypeScript | 📅 2026-07-12 - Procedural noise-map generator :foggy:
* [ChatGLM-Tuning](https://github.com/mymusise/chatglm-tuning) ⚠️ Archived - 一种平价的chatgpt实现方案,  基于ChatGLM-6B + LoRA
* [adrenaline](https://github.com/shobrook/adrenaline) ⭐ 3,729 | 🐛 0 | 📅 2024-03-08 - Talk to your codebase
* [OpenDeepWiki](https://github.com/aidotnet/opendeepwiki) ⭐ 3,679 | 🐛 21 | 🌐 C# | 📅 2026-10-23 - OpenDeepWiki is the open-source version of the DeepWiki project, aiming to provide a powerful knowledge management and collaboration platform. The project is mainly developed using C# and TypeScript, supporting modular design, and is easy to expand and customize.
* [Maestro](https://github.com/runmaestro/maestro) ⭐ 3,642 | 🐛 96 | 🌐 TypeScript | 📅 2026-12-01 - Agent Orchestration Command Center
* [gptpdf](https://github.com/cosmosshadow/gptpdf) ⭐ 3,552 | 🐛 18 | 🌐 Python | 📅 2025-04-17 - Using GPT to parse PDF
* [simpleaichat](https://github.com/minimaxir/simpleaichat) ⭐ 3,487 | 🐛 57 | 🌐 Python | 📅 2024-07-03 - Python package for easily interfacing with chat apps, with robust features and minimal code complexity.
* [remodex](https://github.com/emanuele-web04/remodex) ⭐ 3,354 | 🐛 75 | 🌐 Swift | 📅 2026-11-03 - Remote Control for Codex.
* [agentheroes](https://github.com/agentheroes/agentheroes) ⭐ 3,344 | 🐛 13 | 🌐 TypeScript | 📅 2025-06-23 - Generate, animate and schedule your AI characters 🤖
* [suno-api](https://github.com/gcui-art/suno-api) ⭐ 3,325 | 🐛 109 | 🌐 TypeScript | 📅 2026-03-06 - Use API to call the music generation AI of suno.ai, and easily integrate it into agents like GPTs.
* [humanify](https://github.com/jehna/humanify) ⭐ 3,316 | 🐛 75 | 🌐 Rust | 📅 2026-11-17 - Un-minify Javascript code using ChatGPT
* [SuperCLUE](https://github.com/cluebenchmark/superclue) ⭐ 3,309 | 🐛 38 | 📅 2026-02-06 - SuperCLUE: 中文通用大模型综合性基准 | A Benchmark for Foundation Models in Chinese
* [FreeGPT35](https://github.com/missuo/freegpt35) ⚠️ Archived - Utilize the unlimited free GPT-3.5-Turbo API service provided by the login-free ChatGPT Web.
* [alldata](https://github.com/alldatacenter/alldata) ⭐ 3,142 | 🐛 0 | 🌐 Java | 📅 2026-10-10 - 🔥🔥 AllData大数据产品是可定义数据中台，以数据平台为底座，以数据中台为桥梁，以机器学习平台，GPT平台为框架，提供全链路数字化解决方案。微信群：<https://docs.qq.com/doc/DVHlkSEtvVXVCdEFo>
* [chatgpt-web](https://github.com/869413421/chatgpt-web) ⭐ 3,110 | 🐛 29 | 🌐 Go | 📅 2024-03-25 - 基于ChatGPT3.5 API实现的私有化web程序
* [whatsapp-gpt](https://github.com/danielgross/whatsapp-gpt) ⭐ 3,050 | 🐛 68 | 🌐 Go | 📅 2024-04-26 - #8 chatgpt for whatsapp and telegramadd chatgpt to your groupchats:• whatsappgpt: • telegramgpt:
* [ruler](https://github.com/intellectronica/ruler) ⭐ 3,006 | 🐛 22 | 🌐 TypeScript | 📅 2026-11-22 - Ruler — apply the same rules to all coding agents
* [reloadium](https://github.com/reloadware/reloadium) ⭐ 2,980 | 🐛 36 | 🌐 Python | 📅 2024-05-24 - Hot Reloading, Profiling and AI debugging for Python
* [memobase](https://github.com/memodb-io/memobase) ⭐ 2,966 | 🐛 39 | 🌐 Python | 📅 2026-01-11 - Profile-Based Long-Term Memory for AI Applications
* [micro-gpt](https://github.com/muellerberndt/micro-gpt) ⭐ 2,928 | 🐛 12 | 🌐 Python | 📅 2026-11-03 - A minimal generic autonomous agent.
* [Memoh](https://github.com/memohai/memoh) ⭐ 2,834 | 🐛 36 | 🌐 Go | 📅 2026-12-01 - ✨ The open-source multi-agent platform. Every agent gets its own computer, desktop, network, and long-term memory.  You can bring your own key, or host your coding agent like Claude Code, Codex and so on.
* [open-chat-video-editor](https://github.com/scutlihaoyu/open-chat-video-editor) ⭐ 2,804 | 🐛 31 | 🌐 Python | 📅 2023-06-20 - Open source short video automatic generation tool
* [gerev](https://github.com/gerevai/gerev) ⭐ 2,800 | 🐛 27 | 🌐 Python | 📅 2023-12-29 - 🧠 AI-powered enterprise search engine 🔎
* [ChatGLM-Finetuning](https://github.com/liucongg/chatglm-finetuning) ⭐ 2,769 | 🐛 77 | 🌐 Python | 📅 2023-12-12 - 基于ChatGLM-6B、ChatGLM2-6B、ChatGLM3-6B模型，进行下游具体任务微调，涉及Freeze、Lora、P-tuning、全参微调等
* [worktool](https://github.com/gallonyin/worktool) ⭐ 2,746 | 🐛 4 | 🌐 Kotlin | 📅 2026-09-17 - 【企业微信】企业微信机器人 聊天机器人、自动加好友、自动拉群、自动群发机器人 免Root零封号 集成ChatGPT
* [galai](https://github.com/paperswithcode/galai) ⭐ 2,740 | 🐛 28 | 🌐 Jupyter Notebook | 📅 2023-03-05 - Model API for GALACTICA
* [GirlfriendGPT](https://github.com/eniascailliau/girlfriendgpt) ⭐ 2,686 | 🐛 20 | 🌐 Python | 📅 2025-12-25 - Girlfriend GPT is a Python project to build your own AI girlfriend using ChatGPT4.0
* [paul-graham-gpt](https://github.com/mckaywrigley/paul-graham-gpt) ⭐ 2,657 | 🐛 7 | 🌐 TypeScript | 📅 2023-07-28 - AI search & chat for all of Paul Graham’s essays.
* [vimGPT](https://github.com/ishan0102/vimgpt) ⭐ 2,635 | 🐛 14 | 🌐 Python | 📅 2024-09-25 - Browse the web with GPT-4V and Vimium
* [gptlink](https://github.com/gptlink/gptlink) ⭐ 2,621 | 🐛 6 | 🌐 PHP | 📅 2026-08-14 - 10分钟搭建自己可免费商用的ChatGPT环境，搭建简单，包含用户，订单，任务，付费等功能
* [Painter](https://github.com/baaivision/painter) ⭐ 2,597 | 🐛 60 | 🌐 Python | 📅 2024-12-06 - Painter & SegGPT Series: Vision Foundation Models from BAAI
* [poe-api](https://github.com/ading2210/poe-api) ⚠️ Archived - A reverse engineered Python API wrapper for Quora's Poe, which provides free access to ChatGPT, GPT-4, and Claude.
* [GalTransl](https://github.com/cx2333-gt/galtransl) ⭐ 2,435 | 🐛 3 | 🌐 Python | 📅 2026-11-30 - 支持GPT-3.5/GPT-4/Newbing/Sakura等大语言模型的Galgame自动化翻译解决方案
* [GalTransl](https://github.com/xd2333/galtransl) ⭐ 2,435 | 🐛 3 | 🌐 Python | 📅 2026-11-30 - 支持GPT-3.5/GPT-4/Newbing/Sakura等大语言模型的Galgame自动化翻译解决方案  Automated translation solution for visual novels supporting GPT-3.5/GPT-4/Newbing/Sakura
* [kube-ovn](https://github.com/kubeovn/kube-ovn) ⭐ 2,426 | 🐛 55 | 🌐 Go | 📅 2026-12-01 - A Bridge between SDN and Cloud Native (Project under CNCF)
* [bionicgpt](https://github.com/purton-tech/bionicgpt) ⭐ 2,413 | 🐛 5 | 🌐 Rust | 📅 2026-11-17 - BionicGPT is an on-premise replacement for ChatGPT, offering the advantages of Generative AI while maintaining strict data confidentiality
* [bionic-gpt](https://github.com/bionic-gpt/bionic-gpt) ⭐ 2,413 | 🐛 5 | 🌐 Rust | 📅 2026-11-17 - BionicGPT is an on-premise replacement for ChatGPT, offering the advantages of Generative AI while maintaining strict data confidentiality
* [codex2api](https://github.com/james-6-23/codex2api) ⭐ 2,409 | 🐛 41 | 🌐 Go | 📅 2026-11-30 - Codex2API 是一个基于 Go + Gin + React/Vite 的 Codex 反向代理与管理后台项目
* [inspector](https://github.com/mcpjam/inspector) ⭐ 2,355 | 🐛 465 | 🌐 TypeScript | 📅 2026-12-01 - Test ChatGPT apps, MCP apps, and MCP servers.
* [skybridge](https://github.com/alpic-ai/skybridge) ⭐ 2,212 | 🐛 40 | 🌐 TypeScript | 📅 2026-11-30 - Skybridge is a framework for building ChatGPT apps
* [codexpro](https://github.com/rebel0789/codexpro) ⭐ 2,106 | 🐛 24 | 🌐 JavaScript | 📅 2026-10-01 - Use ChatGPT Developer Mode as a local coding agent for your repo through MCP.
* [gpt-2-output-dataset](https://github.com/openai/gpt-2-output-dataset) ⚠️ Archived - Dataset of GPT-2 outputs for research in detection, biases, and more
* [chatgpt-desktop](https://github.com/sonnylazuardi/chatgpt-desktop) ⭐ 1,995 | 🐛 39 | 🌐 Rust | 📅 2023-12-23 - Duel with your facebook friends in flappy bird game play
* [open-mercato](https://github.com/open-mercato/open-mercato) ⭐ 1,980 | 🐛 2,121 | 🌐 TypeScript | 📅 2026-12-01 - AI-Engineering Foundation Framework built with AI and designed for AI. Hundreds of architectural and domain decisions (multi-tenancy, RBAC,  event flow, pricing, sales pipeline,CRM/ERP processes) are already made conventions and specs so agents (Cursor, Claude Code, Codex) arch. decisions without reinventing.  Ship production grade with AI Agents.
* [nezha](https://github.com/hanshuaikang/nezha) ⭐ 1,902 | 🐛 51 | 🌐 TypeScript | 📅 2026-09-17 - Code Editor for the AI Agents Era. Run multiple Claude Code and Codex agents across projects on your machine.
* [comfyui-mixlab-nodes](https://github.com/shadowcz007/comfyui-mixlab-nodes) ⭐ 1,870 | 🐛 227 | 🌐 JavaScript | 📅 2026-11-24 - Workflow-to-APP、ScreenShare\&FloatingVideo、GPT & 3D、SpeechRecognition\&TTS
* [comfyui-mixlab-nodes](https://github.com/mixlabpro/comfyui-mixlab-nodes) ⭐ 1,870 | 🐛 227 | 🌐 JavaScript | 📅 2026-11-24 - Workflow-to-APP、ScreenShare\&FloatingVideo、GPT & 3D、SpeechRecognition\&TTS
* [gptdeploy](https://github.com/jina-ai/gptdeploy) ⭐ 1,861 | 🐛 17 | 🌐 Python | 📅 2023-08-01 - One line to create them all
* [symbolicai](https://github.com/xpitfire/symbolicai) ⭐ 1,784 | 🐛 2 | 🌐 Python | 📅 2026-10-22 - Compositional Differentiable Programming Library
* [Caption-Anything](https://github.com/ttengwang/caption-anything) ⭐ 1,775 | 🐛 20 | 🌐 Python | 📅 2023-08-29 - Caption-Anything is a versatile tool combining image segmentation, visual captioning, and ChatGPT, generating tailored captions with diverse controls for user preferences.
* [twitterbio](https://github.com/nutlope/twitterbio) ⭐ 1,765 | 🐛 26 | 🌐 TypeScript | 📅 2026-10-23 - Generate your Twitter bio with Mixtral and GPT-3.5.
* [GPTeam](https://github.com/101dotxyz/gpteam) ⭐ 1,722 | 🐛 41 | 🌐 Python | 📅 2026-11-25 - GPTeam: An open-source multi-agent simulation
* [viper](https://github.com/cvlab-columbia/viper) ⭐ 1,713 | 🐛 15 | 🌐 Jupyter Notebook | 📅 2024-01-29 - Code for the paper "ViperGPT: Visual Inference via Python Execution for Reasoning"
* [GPTeacher](https://github.com/teknium1/gpteacher) ⭐ 1,676 | 🐛 2 | 🌐 Python | 📅 2023-09-15 - A collection of modular datasets generated by GPT-4, General-Instruct - Roleplay-Instruct - Code-Instruct - and Toolformer
* [Portal](https://github.com/lxfater/portal) ⚠️ Archived - protal releases:system tray mode supportsapi chat mode historyoptional solution for chatgpt web disconnection issuesautomatic remote update
* [smart-excel-ai](https://github.com/weijunext/smart-excel-ai) ⭐ 1,653 | 🐛 8 | 🌐 TypeScript | 📅 2025-07-05 - Generate the Excel formulas you need in seconds using ChatGPT.
* [gpts-works](https://github.com/all-in-aigc/gpts-works) ⭐ 1,626 | 🐛 4 | 🌐 TypeScript | 📅 2025-03-27 - A Third-party GPTs store
* [commitgpt](https://github.com/romanhotsiy/commitgpt) ⭐ 1,587 | 🐛 20 | 🌐 TypeScript | 📅 2024-07-15 - Automatically generate commit messages using ChatGPT
* [Generative\_Deep\_Learning\_2nd\_Edition](https://github.com/davidadsp/generative_deep_learning_2nd_edition) ⭐ 1,585 | 🐛 39 | 🌐 Jupyter Notebook | 📅 2024-06-02 - The official code repository for the second edition of the O'Reilly book Generative Deep Learning: Teaching Machines to Paint, Write, Compose and Play.
* [thinkgpt](https://github.com/alaeddine-13/thinkgpt) ⭐ 1,579 | 🐛 14 | 🌐 Python | 📅 2024-05-23 - Tunisair App REST API
* [yakGPT](https://github.com/yakgpt/yakgpt) ⭐ 1,575 | 🐛 18 | 🌐 TypeScript | 📅 2024-05-08 - Locally running, hands-free ChatGPT UI
* [auto\_job\_\_find\_\_chatgpt\_\_rpa](https://github.com/frrrrrrrrank/auto_job__find__chatgpt__rpa) ⭐ 1,572 | 🐛 29 | 🌐 Python | 📅 2024-10-09 - This is a tool used to automatically generate a cover letter using chatgpt based on your resume and job description and send messages to bosses in China.
* [zola](https://github.com/ibelick/zola) ⭐ 1,542 | 🐛 28 | 🌐 TypeScript | 📅 2025-12-11 - The open source ChatGPT alternative for developers. Fast, multi-model AI chat. Agents + MCP coming soon.
* [evo](https://github.com/evo-hq/evo) ⭐ 1,507 | 🐛 37 | 🌐 Python | 📅 2026-11-17 - turns your codebase into an autoresearch loop — discovers what to measure, instruments the benchmark, then runs tree search with parallel subagents.
* [AutoAgents](https://github.com/link-agi/autoagents) ⭐ 1,496 | 🐛 26 | 🌐 Python | 📅 2025-09-09 - \[IJCAI 2024] Generate different roles for GPTs to form a collaborative entity for complex tasks.
* [takt](https://github.com/nrslib/takt) ⭐ 1,487 | 🐛 50 | 🌐 TypeScript | 📅 2026-12-01 - TAKT Agent Koordination Topology - Define how AI agents coordinate, where humans intervene, and what gets recorded — in YAML
* [gpt-newspaper](https://github.com/rotemweiss57/gpt-newspaper) ⭐ 1,485 | 🐛 22 | 🌐 Python | 📅 2026-11-01 - GPT based autonomous agent designed to create personalized newspapers tailored to user preferences.
* [AIChatWeb](https://github.com/nanjiren01/aichatweb) ⭐ 1,469 | 🐛 31 | 🌐 TypeScript | 📅 2024-07-19 - 在ChatGPT-Next-Web的基础上，增加注册登录，额度限制，邀请，敏感词，支付，基于docker一键部署。提供后台管理系统，可配置标题、欢迎词、额度不足提醒、公告
* [ai-to-pptx](https://github.com/chatbookai/ai-to-pptx) ⭐ 1,467 | 🐛 5 | 🌐 TypeScript | 📅 2026-06-12 - Ai-to-pptx是一个使用AI技术(ChatGpt和Gemini)制作PPTX的助手，支持在线修改和导出PPTX。 主要功能: 1 使用ChatGPT等大语言模型来生成大纲 2 生成的内容允许用户再次修改 3 生成PPTX的时候可以选择不同的模板 4 支持在线修改PPTX的文字内容，样式，图片等 5 支持导出PPTX，PDF，PNG等多种格式
* [ai-to-pptx](https://github.com/smartschoolai/ai-to-pptx) ⭐ 1,467 | 🐛 5 | 🌐 TypeScript | 📅 2026-06-12 - 前端后端同时开源。 Ai-to-pptx是一个使用AI技术(DeepSeek)制作PPTX的助手，支持在线生成和导出PPTX。 主要功能: 1 使用DeepSeek等大语言模型来生成大纲 2 生成PPTX的时候可以选择不同的模板 3 支持导出PPTX
* [chatgpt-md](https://github.com/bramses/chatgpt-md) ⭐ 1,457 | 🐛 33 | 🌐 TypeScript | 📅 2026-08-31 - A (nearly) seamless integration of ChatGPT into Obsidian.
* [gpt-legion](https://github.com/eumemic/gpt-legion) ⭐ 1,437 | 🐛 14 | 🌐 TypeScript | 📅 2025-05-27 - Radiant Blockchain Node (RXD) - SHA512/256 Proof-of-Work
* [ChatWaifu\_Mobile](https://github.com/voine/chatwaifu_mobile) ⭐ 1,436 | 🐛 17 | 🌐 C++ | 📅 2026-10-19 - 移动版二次元 AI 老婆聊天器
* [stackexplain](https://github.com/shobrook/stackexplain) ⭐ 1,426 | 🐛 19 | 🌐 Python | 📅 2024-12-20 - Explain your error message with ChatGPT
* [ChatGPT-Mirror](https://github.com/dairoot/chatgpt-mirror) ⭐ 1,407 | 🐛 21 | 🌐 Vue | 📅 2026-03-10 - 🚀 一键部署自己的 ChatGPT 镜像站
* [azurechatgpt](https://github.com/microsoft/azurechatgpt) ⚠️ Archived - 🤖 Azure ChatGPT: Private & secure ChatGPT for internal enterprise use 💼
* [ChatReviewer](https://github.com/nishiwen1214/chatreviewer) ⭐ 1,375 | 🐛 20 | 🌐 Python | 📅 2024-11-22 - ChatReviewer: 使用ChatGPT分析论文优缺点，提出改进建议
* [ChatGPT\_Custom\_Instructions](https://github.com/daveshap/chatgpt_custom_instructions) ⚠️ Archived - Repo of custom instructions that you can use for ChatGPT
* [cccc](https://github.com/chesterra/cccc) ⭐ 1,357 | 🐛 14 | 🌐 Rust | 📅 2026-12-01 - Coordinate your coding agents like a group chat — read receipts, delivery tracking, and remote ops from your phone. One pip install, zero infrastructure. A production‑minded orchestrator for 24/7 workflow
* [frontier-evals](https://github.com/openai/frontier-evals) ⭐ 1,347 | 🐛 78 | 🌐 Python | 📅 2026-10-12 - code for reproducing some of the diagrams in the paper "Multimodal Neurons in Artificial Neural Networks"
* [helmor](https://github.com/dohooo/helmor) ⭐ 1,330 | 🐛 44 | 🌐 TypeScript | 📅 2026-08-22 - Open-source local workbench for multi-agent software development.
* [babyagi-ui](https://github.com/miurla/babyagi-ui) ⚠️ Archived - BabyAGI UI is designed to make it easier to run and develop with babyagi in a web app, like a ChatGPT.
* [NeuroGPT](https://github.com/em1tsan/neurogpt) ⭐ 1,317 | 🐛 7 | 🌐 PowerShell | 📅 2026-10-03 - ChatGPT 4
* [chatgpt-vscode](https://github.com/ai-genie/chatgpt-vscode) ⭐ 1,270 | 🐛 116 | 🌐 HTML | 📅 2026-10-08 - Your best AI pair programmer in VS Code
* [following-instructions-human-feedback](https://github.com/openai/following-instructions-human-feedback) ⚠️ Archived - @rachel\_l\_woods this is my go-to paper for instructing gpt to not hallucinate
* [gpt4all-chat](https://github.com/nomic-ai/gpt4all-chat) ⚠️ Archived - gpt4all-j chat
* [LlamaAcademy](https://github.com/danielgross/llamaacademy) ⭐ 1,196 | 🐛 8 | 🌐 Python | 📅 2023-05-01 - A school for camelids
* [ChatGPT-Feishu](https://github.com/bestony/chatgpt-feishu) ⭐ 1,170 | 🐛 45 | 🌐 JavaScript | 📅 2025-01-13 - 给飞书准备的 ChatGPT 机器人
* [chatgpt-wechat](https://github.com/whyiyhw/chatgpt-wechat) ⭐ 1,167 | 🐛 20 | 🌐 Go | 📅 2026-05-20 - 企业微信/微信 安全使用的 ChatGPT 个人助手应用
* [ping-island](https://github.com/erha19/ping-island) ⭐ 1,152 | 🐛 8 | 🌐 Swift | 📅 2026-10-15 - A Dynamic Island-style command center for managing all your AI coding agents on macOS.
* [ChatGPT-API-Faucet](https://github.com/terobox/chatgpt-api-faucet) ⭐ 1,138 | 🐛 10 | 🌐 TypeScript | 📅 2025-04-16 - AI 圈的水龙头网站，每24小时可领取一个令牌用于开发测试 AI 产品
* [chatgpt-to-api](https://github.com/acheong08/chatgpt-to-api) ⚠️ Archived - Advanced HTTP Library
* [chatgpt-team-helper](https://github.com/kylsky/chatgpt-team-helper) ⭐ 1,106 | 🐛 2 | 🌐 JavaScript | 📅 2026-03-24 - 一站式Team账号管理
* [GPT-4V-Act](https://github.com/ddupont808/gpt-4v-act) ⭐ 1,056 | 🐛 7 | 🌐 JavaScript | 📅 2024-12-09 - AI agent using GPT-4V(ision) capable of using a mouse/keyboard to interact with web UI
* [Bunny](https://github.com/baai-dcai/bunny) ⭐ 1,054 | 🐛 25 | 🌐 Python | 📅 2024-11-18 - A family of lightweight multimodal models.
* [99AI](https://github.com/vastxie/99ai) ⭐ 1,040 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-30 - 99AI 稳定版：基于 NineAI 二开的可商业化 AI Web 应用（免授权，无后门，支持快速部署）。目标 ALL-IN-CHAT
* [HydraLab](https://github.com/microsoft/hydralab) ⭐ 1,031 | 🐛 62 | 🌐 Java | 📅 2026-11-05 - Intelligent cloud testing made easy.
* [typingmind](https://github.com/typingmind/typingmind) ⭐ 1,006 | 🐛 0 | 🌐 HTML | 📅 2026-10-10 - The most advanced Web UI for AI chat
* [chatgpt-tarot-divination](https://github.com/dreamhunter2333/chatgpt-tarot-divination) ⭐ 1,006 | 🐛 21 | 🌐 TypeScript | 📅 2026-10-28 - AI 算命，占卜，塔罗牌，姓名五格，周公解梦，生辰八字，梅花易数
* [GPTstudio](https://github.com/michelnivard/gptstudio) ⭐ 989 | 🐛 10 | 🌐 R | 📅 2026-01-03 - R and FORTRAN based optimizer specifically written to estimate genetic variance component models, in which fixed effects and moderation effects are allowed.
* [gptrpg](https://github.com/dzoba/gptrpg) ⭐ 988 | 🐛 9 | 🌐 JavaScript | 📅 2023-05-03 - A demo of an GPT-based agent existing in an RPG-like environment
* [MM-REACT](https://github.com/microsoft/mm-react) ⭐ 965 | 🐛 22 | 🌐 Python | 📅 2026-10-26 - Official repo for MM-REACT
* [WELearnHelper](https://github.com/ssmjae/welearnhelper) ⭐ 953 | 🐛 50 | 🌐 TypeScript | 📅 2024-06-06 - 显示WE Learn随行课堂题目答案；支持班级测试；自动答题；刷时长；基于生成式AI(ChatGPT)的答案生成
* [universal-db-mcp](https://github.com/anarkh-lee/universal-db-mcp) ⭐ 944 | 🐛 17 | 🌐 TypeScript | 📅 2026-03-17 - 通用数据库 MCP 连接器：支持 MySQL、PostgreSQL、Oracle、MongoDB 等 17 种数据库，支持 Claude Desktop、Cursor、Windsurf、VS Code、ChatGPT 等 50+ 平台，用自然语言查询和分析数据
* [ChatGDB](https://github.com/pgosar/chatgdb) ⭐ 936 | 🐛 2 | 🌐 Python | 📅 2024-12-09 - Harness the power of ChatGPT inside the GDB or LLDB debugger!
* [ChatGPT-on-WeChat](https://github.com/kx-huang/chatgpt-on-wechat) ⭐ 934 | 🐛 8 | 🌐 TypeScript | 📅 2024-11-19 - 🤖️ Deploy ChatGPT on your WeChat within 2 steps! 两步在云端部署你的微信ChatGPT聊天机器人！🤖️
* [yobulkdev](https://github.com/yobulkdev/yobulkdev) ⭐ 911 | 🐛 58 | 🌐 JavaScript | 📅 2023-08-03 - 🔥 🔥 🔥Open Source & AI driven Data Onboarding Platform:Free flatfile.com alternative
* [ChatGemini](https://github.com/bclswl0827/chatgemini) ⚠️ Archived - ✨ ChatGemini 是一个基于 Google Gemini 的网页客户端，对标 ChatGPT 3.5，操作逻辑同 ChatGPT 3.5 一致，同时支持在聊天中上传图片，应用会自动调用 Gemini-Pro-Vision 模型进行识图。
* [legitify](https://github.com/legit-labs/legitify) ⭐ 897 | 🐛 18 | 🌐 Go | 📅 2026-08-31 - Detect and remediate misconfigurations and security risks across all your GitHub and GitLab assets
* [airport-access](https://github.com/chatgpt-helper-tech/airport-access) ⭐ 889 | 🐛 0 | 📅 2026-12-01 - Netflix，含使用教程。
* [Replit-Xray](https://github.com/yonggekkk/replit-xray) ⭐ 885 | 🐛 0 | 📅 2024-05-08 - Replit容器部署xray代理，支持自定义伪装网页，一键五协议共存，支持搭建vless、vmess、trojan、shadowsocks、socks，支持本地上传与replit平台fork两种模式部署
* [vectordb](https://github.com/epsilla-cloud/vectordb) ⭐ 873 | 🐛 18 | 🌐 C++ | 📅 2026-10-04 - Epsilla is a high performance Vector Database Management System. Try out hosted Epsilla at <https://cloud.epsilla.com/>
* [PandaGPT](https://github.com/yxuansu/pandagpt) ⭐ 865 | 🐛 25 | 🌐 Python | 📅 2023-06-01 - PandaGPT: One Model To Instruction-Follow Them All
* [council](https://github.com/chain-ml/council) ⭐ 856 | 🐛 6 | 🌐 Python | 📅 2025-01-16 - Council is an open-source platform for the rapid development and robust deployment of customized generative AI applications
* [SeeAct](https://github.com/osu-nlp-group/seeact) ⭐ 852 | 🐛 15 | 🌐 Python | 📅 2025-02-03 - SeeAct is a system for generalist web agents that autonomously carry out tasks on any given website, with a focus on large multimodal models (LMMs) such as GPT-4V(ision).
* [wechatgpt](https://github.com/houko/wechatgpt) ⭐ 845 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-25 - wechatgpt golang版 chatgpt机器人(可docker部署)，目前支持wechat，telegram
* [auto-playwright](https://github.com/lucgagan/auto-playwright) ⭐ 845 | 🐛 23 | 🌐 TypeScript | 📅 2025-07-08 - Automating Playwright steps using ChatGPT.
* [ChatWaifu](https://github.com/cjyaddone/chatwaifu) ⭐ 830 | 🐛 13 | 🌐 Python | 📅 2024-04-08 - Combined ChatGPT with Moegoe TTS to create a Chatting Waifu
* [chapyter](https://github.com/chapyter/chapyter) ⭐ 822 | 🐛 30 | 🌐 Python | 📅 2023-10-20 - Chapyter: ChatGPT Code Interpreter in Jupyter Notebooks
* [Image2Paragraph](https://github.com/showlab/image2paragraph) ⭐ 819 | 🐛 19 | 🌐 Python | 📅 2023-04-28 - Transform Image into Unique Paragraph with ChatGPT, BLIP2, OFA, GRIT, Segment Anything, ControlNet.
* [Malware](https://github.com/objective-see/malware) ⭐ 810 | 🐛 1 | 📅 2026-10-18 - macOS Malware Collection
* [rome](https://github.com/kmeng01/rome) ⭐ 798 | 🐛 27 | 🌐 Python | 📅 2024-04-20 - Locating and editing factual associations in GPT (NeurIPS 2022)
* [claude-chatgpt-mcp](https://github.com/syedazharmbnr1/claude-chatgpt-mcp) ⭐ 798 | 🐛 11 | 🌐 JavaScript | 📅 2025-11-20 - A Claude MCP tool to interact with the ChatGPT desktop app on macOS
* [cogni-comfyui-openrouter-chatgpt](https://github.com/dulaiduwang003/cogni-comfyui-openrouter-chatgpt) ⭐ 789 | 🐛 3 | 🌐 Vue | 📅 2025-10-28 - Applications developed based on the spring-cloud-alibaba microservice architecture (SpringBoot3)
* [chatgpt-next](https://github.com/xcatliu/chatgpt-next) ⭐ 777 | 🐛 7 | 🌐 TypeScript | 📅 2025-08-08 - 微信风格的 ChatGPT，使用 Next.js 构建，私有化部署的最佳选择！
* [GPT-WEB-JAVA](https://github.com/a616567126/gpt-web-java) ⭐ 771 | 🐛 8 | 🌐 Java | 📅 2026-11-18 - 基于JDK8 AI 聊天机器人！微信公众号 Midjourney画图、卡密兑换、web 支持ChatGPT、Midjourney画图、sd画图，卡密兑换，易支付，公众号引流，邮件注册🔥
* [OpenELM](https://github.com/carperai/openelm) ⭐ 748 | 🐛 6 | 🌐 Python | 📅 2023-11-15 - Evolution Through Large Models
* [ai-job](https://github.com/yangfeng20/ai-job) ⭐ 738 | 🐛 4 | 🌐 Java | 📅 2026-08-18 - 找工作，用AI工作猎手！让AI帮您找工作！【DeepSeek+ChatGpt】赋能，ai助理作为您的求职者分身7\*24小时在线找工作，并结合您的简历信息定制化回复。批量投递，自动发送简历，交换联系方式。hr拒绝挽留。高意向邮件通知，让您不错过每一份工作机会。BOSS直聘
* [gpt-json](https://github.com/piercefreeman/gpt-json) ⚠️ Archived - Structured and typehinted GPT responses in Python
* [chatgpt-action](https://github.com/kxxt/chatgpt-action) ⚠️ Archived - Let ChatGPT review PRs for you
* [smart-ide](https://github.com/airuikun/smart-ide) ⭐ 725 | 🐛 4 | 🌐 JavaScript | 📅 2025-03-20 - 在vscode插件中结合chatgpt能力，实现智能研发提效
* [chatchan-dist](https://github.com/easychen/chatchan-dist) ⭐ 723 | 🐛 10 | 🌐 Dockerfile | 📅 2024-07-29 - Chat酱独立部署版，docker方案自带代理
* [gpt-aggregated-edition](https://github.com/1595901624/gpt-aggregated-edition) ⭐ 712 | 🐛 11 | 🌐 Rust | 📅 2025-06-07 - 聚合ChatGPT官方版、ChatGPT免费版、文心一言、Poe、chatchat等多平台，支持自定义导入平台
* [rustgpt](https://github.com/bitswired/rustgpt) ⭐ 708 | 🐛 1 | 🌐 Rust | 📅 2025-11-18 - RustGPT is a ChatGPT UI built with Rust + HTMX: the power of Rust coupled with the simplicity of HTMX 💚
* [KeyboardGPT](https://github.com/mino260806/keyboardgpt) ⭐ 704 | 🐛 20 | 🌐 Java | 📅 2025-08-18 - LSPosed Module to integrate Generative AI like ChatGPT in keyboard.
* [chatgpt-api](https://github.com/taranjeet/chatgpt-api) ⭐ 701 | 🐛 13 | 🌐 Python | 📅 2023-07-10 - This repository contains code to parse various site
* [ChatGPTSwiftUI](https://github.com/alfianlosari/chatgptswiftui) ⭐ 694 | 🐛 11 | 🌐 Swift | 📅 2024-04-10 - A ChatGPT native iOS, macOS, watchOS, tvOS SwiftUI Application
* [skill.color-expert](https://github.com/meodai/skill.color-expert) ⭐ 680 | 🐛 0 | 🌐 Shell | 📅 2026-10-21 - Agent skill for color science expertise. Many references covering color spaces, accessibility (APCA, WCAG), palette   generation, pigment mixing, and historical color theory. Works with Claude Code, Codex, Cursor, Copilot & others.
* [gost-install.ipynb](https://github.com/lewangdev/gost-install.ipynb) ⭐ 673 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-04-21 - 通过 Jupyter  Notebook 安装 GOST
* [gpt-macro](https://github.com/retrage/gpt-macro) ⭐ 669 | 🐛 1 | 🌐 Rust | 📅 2026-11-09 - ChatGPT powered Rust proc macro that generates code at compile-time.
* [shadcn-nextjs-boilerplate](https://github.com/horizon-ui/shadcn-nextjs-boilerplate) ⭐ 653 | 🐛 2 | 🌐 TypeScript | 📅 2025-01-28 - Shadcn UI NextJS Boilerplate ⚡️ Free Open-source ChatGPT UI Admin Dashboard Template - Horizon AI Boilerplate
* [flutter\_chat\_box](https://github.com/bravekingzhang/flutter_chat_box) ⭐ 650 | 🐛 13 | 🌐 Dart | 📅 2024-02-22 - Flutter开发的和ChatGPT聊天的App，全平台支持
* [pubmedgpt](https://github.com/stanford-crfm/pubmedgpt) ⚠️ Archived - Composing methods for ML training efficiency
* [pandora-helper-with-linux-do-oauth](https://github.com/kylsky/pandora-helper-with-linux-do-oauth) ⭐ 644 | 🐛 1 | 🌐 Java | 📅 2025-06-11 - 支持Linux DO的ChatGPT/Claude/Midjourney/API/Grok 共享平台-后端项目
* [DAIL-SQL](https://github.com/beachwang/dail-sql) ⭐ 642 | 🐛 11 | 🌐 Python | 📅 2025-03-07 - A efficient and effective few-shot NL2SQL method on GPT-4.
* [PodcastCopilot](https://github.com/microsoft/podcastcopilot) ⚠️ Archived - Scalable, fast, and lightweight system for large-scale topic modeling
* [ChatGPT-airport-tizi-fanqiang](https://github.com/axiba053/chatgpt-airport-tizi-fanqiang) ⭐ 636 | 🐛 0 | 📅 2026-12-01 - ChatGPT科学上网梯子机场推荐，GPT4升级教程，Claude-3免费使用教程
* [GPTSecurity](https://github.com/mo-xiaoxi/gptsecurity) ⭐ 627 | 🐛 5 | 🌐 HTML | 📅 2025-01-26 - 塑造未来的安全领域智能革命
* [caddy-defender](https://github.com/jasonlovesdoggo/caddy-defender) ⭐ 599 | 🐛 21 | 🌐 Go | 📅 2026-11-29 - Caddy module to block or manipulate requests originating from AIs or cloud services trying to train on your websites
* [ChatPaper2Xmind](https://github.com/masteryip/chatpaper2xmind) ⭐ 590 | 🐛 16 | 🌐 Python | 📅 2024-02-23 - 论文XMind笔记生成工具，将论文pdf通过ChatGPT转换为带有图片和公式的简要XMind笔记，提高论文阅读效率。
* [colorGPT](https://github.com/sonnylazuardi/colorgpt) ⭐ 574 | 🐛 6 | 🌐 TypeScript | 📅 2023-11-01 - Generating color name captured from real-world using AI
* [AI-Infinity](https://github.com/meetpateltech/ai-infinity) ⭐ 571 | 🐛 55 | 📅 2026-02-17 - A set of AI tools that will help you explore the infinite possibilities of AI.
* [Multi-GPT](https://github.com/rumpfmax/multi-gpt) ⭐ 563 | 🐛 5 | 🌐 Python | 📅 2023-10-10 - An experimental open-source attempt to make GPT-4 fully autonomous.
* [gpt4v-browsing](https://github.com/unconv/gpt4v-browsing) ⭐ 559 | 🐛 1 | 🌐 JavaScript | 📅 2024-01-31 - Web Scraping with GPT-4 Vision API and Puppeteer
* [chatapi-single](https://github.com/bytemate/chatapi-single) ⚠️ Archived - Simple and powerful ChatGPT-API-Server
* [oai-skills](https://github.com/eliasjudin/oai-skills) ⚠️ Archived - The contents of /home/oai/skills in ChatGPT's code interpreter environment
* [hostedgpt](https://github.com/allyourbot/hostedgpt) ⭐ 514 | 🐛 8 | 🌐 Ruby | 📅 2026-11-29 - An open version of ChatGPT you can host anywhere or run locally.
* [chatgpt-artifacts](https://github.com/ozgrozer/chatgpt-artifacts) ⭐ 512 | 🐛 7 | 🌐 JavaScript | 📅 2024-08-01 - Bring Claude's Artifacts feature to ChatGPT
* [robustlearn](https://github.com/microsoft/robustlearn) ⭐ 511 | 🐛 11 | 🌐 Python | 📅 2024-07-12 - A respository for MDATP PowerBI Templates
* [gpt-4-for-code](https://github.com/anysphere/gpt-4-for-code) ⭐ 496 | 🐛 0 | 🌐 C++ | 📅 2023-03-14 - Some examples of GPT-4 for code!
* [minlora](https://github.com/cccntu/minlora) ⭐ 495 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2023-06-21 - 🚀 exciting news! i just released my new repo, minlora 🎉 this powerful library lets you apply lora to *any* pytorch model in a few lines of code. from @huggingface's transformers, diffusers, to @karpathy's nanogpt. check it out now at
* [ChatGPT-DeMod](https://github.com/4as/chatgpt-demod) ⭐ 488 | 🐛 11 | 🌐 JavaScript | 📅 2025-07-20 - Tampermonkey/Greasemonkey script that hides the moderation results when communicating with ChatGPT.
* [ChatGPT-Midjourney-Pro](https://github.com/licoy/chatgpt-midjourney-pro) ⭐ 486 | 🐛 0 | 📅 2026-07-14 - 🤖️ 基于 Golang + Vue3 + NaiveUI 的全新 ChatGPT-Midjourney 的 AIGC 应用
* [ai-commit](https://github.com/insulineru/ai-commit) ⭐ 481 | 🐛 21 | 🌐 JavaScript | 📅 2025-01-31 - ✨ Make commits easier with ChatGPT, Gitmoji and Conventional Commits 🚀
* [chatgpt-spring-boot-starter](https://github.com/linux-china/chatgpt-spring-boot-starter) ⭐ 479 | 🐛 0 | 🌐 Java | 📅 2025-02-19 - Spring Boot ChatGPT Starter
* [ChatCaptioner](https://github.com/vision-cair/chatcaptioner) ⭐ 469 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2023-04-13 - Official Repository of ChatCaptioner
* [stable-diffusion-webui-chatgpt-utilities](https://github.com/hallatore/stable-diffusion-webui-chatgpt-utilities) ⭐ 467 | 🐛 10 | 🌐 Python | 📅 2023-03-12 - Enables use of ChatGPT directly from the UI
* [gptAssist](https://github.com/woheller69/gptassist) ⭐ 467 | 🐛 23 | 🌐 Java | 📅 2026-05-19 - gptAssist is a simple WebView wrapper for ChatGPT
* [examples](https://github.com/mosaicml/examples) ⭐ 466 | 🐛 25 | 🌐 Shell | 📅 2026-03-25 - Fast and flexible reference benchmarks
* [TIME-SEA-chatgpt](https://github.com/dulaiduwang003/time-sea-chatgpt) ⭐ 451 | 🐛 15 | 🌐 Vue | 📅 2024-01-15 - 基于SpringBoot3开发的Ai平台 含双端 网页以及小程序 包含chatgpt newbing claude , 双端数据同步 支持自定义预设词,功能板块定义,各类绘图  web兼容手机展示
* [check](https://github.com/yeahwu/check) ⭐ 446 | 🐛 8 | 🌐 Shell | 📅 2023-07-19 - Streaming Media Unlock Test
* [WiNGPT2](https://github.com/winninghealth/wingpt2) ⭐ 436 | 🐛 2 | 🌐 Python | 📅 2024-11-28 - WiNGPT是一个基于GPT的医疗垂直领域大模型，旨在将专业的医学知识、医疗信息、数据融会贯通，为医疗行业提供智能化的医疗问答、诊断支持和医学知识等信息服务，提高诊疗效率和医疗服务质量。
* [contoso-creative-writer](https://github.com/azure-samples/contoso-creative-writer) ⭐ 434 | 🐛 29 | 🌐 Bicep | 📅 2026-02-11 - Samples for Microsoft agent identities enabling AI agents to call downstream APIs as autonomous agents, or on behalf of users.
* [aoc-gpt](https://github.com/max-sixty/aoc-gpt) ⭐ 432 | 🐛 3 | 🌐 Python | 📅 2022-12-13 - Solve Advent of Code puzzles with GPT-3
* [personal\_chatgpt](https://github.com/chunhuizhang/personal_chatgpt) ⭐ 417 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-01-11 - personal chatgpt
* [ChatGPT-Proxy](https://github.com/dqzboy/chatgpt-proxy) ⚠️ Archived - ChatGPT Proxy
* [gpt-wpre](https://github.com/moyix/gpt-wpre) ⭐ 411 | 🐛 0 | 🌐 Python | 📅 2022-12-31 - Whole-Program Reverse Engineering with GPT-3
* [explain-source-code-by-chatgpt](https://github.com/cuishuang/explain-source-code-by-chatgpt) ⭐ 406 | 🐛 1 | 🌐 Go | 📅 2024-09-06 - 👂🏻 chatgpt讲解Go知名项目的源码
* [ChatGPT.el](https://github.com/joshcho/chatgpt.el) ⭐ 394 | 🐛 1 | 🌐 Emacs Lisp | 📅 2023-10-31 - ChatGPT in Emacs
* [devchat](https://github.com/devchat-ai/devchat) ⭐ 393 | 🐛 40 | 🌐 Python | 📅 2025-03-12 - Automate your dev tasks with AI-powered scripts, from your IDE's chat panel.
* [IATelligence](https://github.com/fr0gger/iatelligence) ⭐ 386 | 🐛 0 | 🌐 Python | 📅 2022-12-09 - IATelligence is a Python script that will extract the IAT of a PE file and request GPT to get more information about the API and the ATT\&CK matrix related
* [vectorhub](https://github.com/guangzhengli/vectorhub) ⭐ 383 | 🐛 4 | 🌐 TypeScript | 📅 2024-07-03 - Quickly and easily build AI website or application by using embeddings!
* [commavq](https://github.com/commaai/commavq) ⭐ 380 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-08-08 - commaVQ is a dataset of compressed driving video
* [ChatGPT-miniprogram](https://github.com/leon-fong/chatgpt-miniprogram) ⭐ 378 | 🐛 6 | 🌐 JavaScript | 📅 2024-05-03 - 🤖 ChatGPT 小程序
* [ChatGPTBook](https://github.com/liucongg/chatgptbook) ⭐ 377 | 🐛 6 | 🌐 Python | 📅 2023-12-09 - 《ChatGPT原理与实战：大型语言模型的算法、技术和私有化》
* [wechat-chatGPT](https://github.com/gtoxlili/wechat-chatgpt) ⭐ 374 | 🐛 5 | 🌐 Go | 📅 2022-12-14 - 实现微信公众号被动返回接口的ChatGPT
* [personoids-lite](https://github.com/personoids/personoids-lite) ⭐ 374 | 🐛 7 | 🌐 JavaScript | 📅 2023-09-29 - "The Power of Autonomy in Every Chat." - Transform ChatGPT into a powerful autonomous agent that can independently accomplish complex tasks.
* [Chatgpt-Makes-Money](https://github.com/xiaoming2028/chatgpt-makes-money) ⭐ 370 | 🐛 3 | 📅 2026-05-18 - ChatGPT副业赚钱技巧必看, ChatGPT副业赚钱秘籍, ChatGPT从入门到精通
* [Callisto](https://github.com/jetp1ane/callisto) ⭐ 369 | 🐛 4 | 🌐 Python | 📅 2023-07-24 - Callisto - An Intelligent Binary Vulnerability Analysis Tool
* [ChatGPT-Simple](https://github.com/logankilpatrick/chatgpt-simple) ⭐ 362 | 🐛 1 | 🌐 HTML | 📅 2023-04-02 - Build a simple locally hosted version of ChatGPT in less than 100 lines of code
* [Sekiryu](https://github.com/20urc3/sekiryu) ⚠️ Archived - Automatic decompilation and analysis of binary files with your favorite decompiler and and ChatGPT
* [ExcelGPT](https://github.com/asterecho/excelgpt) ⭐ 360 | 🐛 12 | 🌐 C# | 📅 2023-09-24 - chatgpt for Excel ，基于ExcelDNA开发
* [Dorothy](https://github.com/charlie85270/dorothy) ⭐ 358 | 🐛 11 | 🌐 TypeScript | 📅 2026-10-23 - Dorothy, the wife your AI agents needs.
* [gpt-4-search](https://github.com/andylokandy/gpt-4-search) ⭐ 352 | 🐛 1 | 🌐 Python | 📅 2023-04-10 - A command line GPT-4 REPL with Google search in 200 lines of code
* [code-gpt](https://github.com/vaibhavacharya/code-gpt) ⚠️ Archived - Make sense of any code, anytime. 🚀
* [go2coding.github.io](https://github.com/go2coding/go2coding.github.io) ⭐ 349 | 🐛 6 | 🌐 HTML | 📅 2025-10-15 - AI工具导航，免费chatgpt，chatgpt4，midjourney，notion ai，tome.app
* [Mr.trans](https://github.com/illumine-labs/mr.trans) ⭐ 345 | 🐛 0 | 📅 2023-06-19 - Illuminate Minds, Transcend Learning
* [SQL-GPT](https://github.com/cl-lau/sql-gpt) ⭐ 342 | 🐛 0 | 🌐 Python | 📅 2024-03-26 - Use ChatGPT to generate SQL and perform execution. Optimization and error correction of SQL is also possible.
* [reflex-chat](https://github.com/reflex-dev/reflex-chat) ⭐ 342 | 🐛 3 | 🌐 Python | 📅 2026-06-02 - A ChatGPT clone built in Reflex
* [qcg-installer](https://github.com/rockchinq/qcg-installer) ⚠️ Archived - ChatGPT QQ 机器人的自动安装器，自动化部署，适用于QChatGPT项目: <https://github.com/RockChinQ/QChatGPT> ⭐ 19,308 | 🐛 101 | 🌐 Python | 📅 2026-12-01
* [VardaGPT](https://github.com/ixaxaar/vardagpt) ⭐ 332 | 🐛 2 | 🌐 Python | 📅 2023-07-08 - Associative memory-enhanced GPT-2 model
* [gpt-games](https://github.com/jimliu/gpt-games) ⭐ 322 | 🐛 1 | 🌐 Python | 📅 2024-07-23 - Build games with GPT
* [DecodingTrust](https://github.com/ai-secure/decodingtrust) ⭐ 321 | 🐛 15 | 🌐 Python | 📅 2024-09-16 - A Comprehensive Assessment of Trustworthiness in GPT Models
* [deep-RL-elements](https://github.com/amazingang/deep-rl-elements) ⭐ 319 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-11-24 - Deep RL algorithm in pytorch
* [TalkingHeads](https://github.com/ugorsahin/talkingheads) ⚠️ Archived - A library to communicate with ChatGPT, Claude, Copilot, Gemini, HuggingChat, and Pi
* [cformers](https://github.com/nolanoorg/cformers) ⭐ 312 | 🐛 29 | 🌐 C | 📅 2023-12-09 - SoTA Transformers with C-backend for fast inference on your CPU.
* [sol-mate-eink](https://github.com/blixt/sol-mate-eink) ⭐ 311 | 🐛 0 | 🌐 Python | 📅 2026-01-04 - The Sol Mate GPT but on your e-Paper display!
* [data-winners](https://github.com/frontanalyticsinc/data-winners) ⭐ 307 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-09-28 - A collection of FREE python and R scripts for website development, analysis, and optimization. Includes advanced resources for topical authority and semantic content optimization.
* [gayolGate](https://github.com/gayolgate/gayolgate) ⭐ 306 | 🐛 4 | 📅 2023-04-15 - Information about my GitHub profile
* [gpts](https://github.com/ruvnet/gpts) ⭐ 305 | 🐛 1 | 📅 2024-07-18 - A collection of the GPTs created by rUv
* [ChatGPT-Virtual-Live](https://github.com/smallnew666/chatgpt-virtual-live) ⭐ 304 | 🐛 6 | 🌐 Python | 📅 2023-08-07 - ChatGPT虚拟主播、支持B站、抖音、视频号
* [chatgpt-source-watch](https://github.com/0xdevalias/chatgpt-source-watch) ⭐ 303 | 🐛 16 | 🌐 JavaScript | 📅 2025-04-17 - Analyzing the evolution of ChatGPT's codebase through time with curated archives and scripts
* [nanoChatGPT](https://github.com/sanjeevanahilan/nanochatgpt) ⭐ 295 | 🐛 0 | 🌐 Python | 📅 2023-11-25 - A crude RLHF layer on top of nanoGPT with Gumbel-Softmax trick
* [Robo-GPT](https://github.com/rokstrnisa/robo-gpt) ⭐ 295 | 🐛 1 | 🌐 Python | 📅 2023-04-29 - A simple and extensible program that helps you run GPT-4 model autonomously.
* [WTF-JavaScript](https://github.com/wtfacademy/wtf-javascript) ⭐ 295 | 🐛 7 | 🌐 JavaScript | 📅 2026-11-24 - 我最近在重新学 JavaScript, 巩固一下细节, 也写一个“WTF JavaScript极简入门”，供新人学习。
* [xai-gpt-agent-toolkit](https://github.com/xpressai/xai-gpt-agent-toolkit) ⭐ 292 | 🐛 2 | 🌐 Python | 📅 2026-01-08 - Xircuits toolkit for creating and experimenting with BabyAGI/AutoGPT-style agents
* [Machine-Learning-Goodness](https://github.com/aurimas13/machine-learning-goodness) ⭐ 287 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2026-01-05 - The Machine Learning project including ML/DL projects, notebooks, cheat codes of ML/DL, useful information on AI/AGI and codes or snippets/scripts/tasks with tips.
* [MindGeniusAI](https://github.com/xianjianlf2/mindgeniusai) ⭐ 287 | 🐛 1 | 🌐 TypeScript | 📅 2026-06-29 - Auto generate MindMap with ChatGPT
* [consult-omni](https://github.com/armindarvish/consult-omni) ⭐ 286 | 🐛 6 | 🌐 Emacs Lisp | 📅 2026-06-25 - A Powerful Versatile Omni Search inside Emacs
* [run-wild](https://github.com/refcell/run-wild) ⭐ 283 | 🐛 0 | 🌐 Rust | 📅 2023-03-26 - Augment GPT-4 Environment Access
* [GreatMaster](https://github.com/illumine-labs/greatmaster) ⭐ 275 | 🐛 0 | 📅 2023-05-30 - Master, help us to awaken and enlighten. 大师，我悟了。
* [SlashGPT](https://github.com/snakajima/slashgpt) ⭐ 275 | 🐛 4 | 🌐 Jupyter Notebook | 📅 2026-05-12 - @snakajima さんによるSlashGPTの解説後でコードを確認する。
* [timetask](https://github.com/haikerapples/timetask) ⭐ 272 | 🐛 54 | 🌐 Python | 📅 2024-08-20 - 一款支持自定义定时任务的chatgpt-on-wechat插件
* [ChatGPT\_Agent](https://github.com/liyucheng09/chatgpt_agent) ⭐ 270 | 🐛 1 | 🌐 TypeScript | 📅 2023-11-02 - A Game Demo Powered by ChatGPT Agents
* [vscode-chatgpt-reborn](https://github.com/christopher-hayes/vscode-chatgpt-reborn) ⭐ 269 | 🐛 32 | 🌐 TypeScript | 📅 2026-03-19 - Refactor, improve, and debug your code in VSCode with GPT-3 and GPT-4.
* [vscode-reborn-ai](https://github.com/vscode-reborn-ai/vscode-reborn-ai) ⭐ 269 | 🐛 32 | 🌐 TypeScript | 📅 2026-03-19 - Refactor, improve, and debug your code in VSCode with GPT-3 and GPT-4.
* [kindle-gpt](https://github.com/mckaywrigley/kindle-gpt) ⭐ 263 | 🐛 0 | 🌐 TypeScript | 📅 2023-03-10 - AI search & chat on your Kindle highlights.
* [WavCaps](https://github.com/xinhaomei/wavcaps) ⭐ 262 | 🐛 4 | 🌐 Python | 📅 2024-07-25 - This reporsitory contains metadata of WavCaps dataset and codes for downstream tasks.
* [lightspeedGPT](https://github.com/andrewgcodes/lightspeedgpt) ⭐ 261 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2023-08-09 - Use GPT4 and GPT3.5 on inputs of unlimited size. Uses multithreading to process multiple chunks in parallel. Useful for tasks like Named Entity Recognition, information extraction on large books, datasets, etc.
* [gptstore-data-backup](https://github.com/ainativelab/gptstore-data-backup) ⭐ 261 | 🐛 1 | 📅 2026-04-14 - The daily archive of GPT Store's trending data
* [DriveBench](https://github.com/worldbench/drivebench) ⭐ 256 | 🐛 12 | 🌐 Python | 📅 2025-12-12 - \[ICCV 2025] Are VLMs Ready for Autonomous Driving? An Empirical Study from the Reliability, Data, and Metric Perspectives
* [instruction-tuned-sd](https://github.com/huggingface/instruction-tuned-sd) ⭐ 250 | 🐛 4 | 🌐 Python | 📅 2024-02-16 - Code for instruction-tuning Stable Diffusion.
* [chatgpt-mirror-server-deploy](https://github.com/xyhelper/chatgpt-mirror-server-deploy) ⭐ 250 | 🐛 6 | 🌐 Shell | 📅 2024-08-21 - chatgpt-mirror-server快速部署库文件
* [chatgpt](https://github.com/putyy/chatgpt) ⭐ 246 | 🐛 1 | 🌐 PHP | 📅 2024-07-09 - uniapp、hyperf MineAdmin 实现的 chatgpt应用，支持小程序、h5、app！
* [babyagi4all](https://github.com/kroll-software/babyagi4all) ⭐ 245 | 🐛 0 | 🌐 Python | 📅 2023-05-14 - BabyAGI to run with GPT4All
* [sendbird-uikit-react](https://github.com/sendbird/sendbird-uikit-react) ⭐ 240 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-01 - Build chat in minutes with Sendbird UIKit open source code.
* [ChatGPT\_principle\_fine-tuning\_code\_paper](https://github.com/julycoding/chatgpt_principle_fine-tuning_code_paper) ⭐ 237 | 🐛 3 | 📅 2024-05-27 - 本『ChatGPT资源库(原理/微调/代码/论文)』的初始版本来自July CSDN博客上阅读量高达50万的ChatGPT系列，联合发起人：七月ChatGPT原理课学员，6月初正式对外发布
* [monocle-rizz](https://github.com/acui51/monocle-rizz) ⭐ 235 | 🐛 2 | 🌐 JavaScript | 📅 2023-04-02 - rizzGPT
* [Chat-CodeReview](https://github.com/nangongchengfeng/chat-codereview) ⭐ 226 | 🐛 3 | 🌐 Python | 📅 2023-09-04 - ChatGPT集成Gitlab，自动审计代码进行评论
* [chatgpt](https://github.com/emacs-openai/chatgpt) ⭐ 218 | 🐛 9 | 🌐 Emacs Lisp | 📅 2026-06-19 - Use ChatGPT inside Emacs
* [chatgpt-jiezi](https://github.com/hncboy/chatgpt-jiezi) ⭐ 212 | 🐛 6 | 🌐 Vue | 📅 2023-07-22 - ChatGPT 管理端-解字
* [gpt3-email](https://github.com/danimelchor/gpt3-email) ⭐ 210 | 🐛 4 | 🌐 JavaScript | 📅 2023-01-21 - Using GPT-3 to help you write emails.
* [gpt-code-search](https://github.com/wolfia-app/gpt-code-search) ⭐ 208 | 🐛 3 | 🌐 Python | 📅 2023-08-08 - GitHub Action to upload your app for automating the distribution of your app.
* [Ivy-Tendril](https://github.com/ivy-interactive/ivy-tendril) ⭐ 204 | 🐛 175 | 🌐 C# | 📅 2026-11-30 - AI agents can now write 99% of the code. This changes what it means to be a developer. Our role shifts to knowing "what good looks like". To do that, we need completely new developer tools. Tendril is what replaces your IDE in an agentic era.
* [inPars](https://github.com/zetaalphavector/inpars) ⭐ 203 | 🐛 5 | 🌐 Python | 📅 2026-11-03 - VOSviewer Online is a tool for network visualization. It is a web-based version of VOSviewer, a popular tool for constructing and visualizing bibliometric networks.
* [Apilot](https://github.com/6vision/apilot) ⭐ 201 | 🐛 11 | 🌐 Python | 📅 2024-04-19 - 基于chatgpt\_on\_wechat项目的一个api调用插件
* [one-switch](https://github.com/yinxulai/one-switch) ⭐ 201 | 🐛 11 | 🌐 TypeScript | 📅 2026-11-24 - Solidity smart contracts for the TRON blockchain <https://tron.network>
* [fastGPT](https://github.com/certik/fastgpt) ⭐ 200 | 🐛 20 | 🌐 Fortran | 📅 2026-02-14 - Fast GPT-2 inference written in Fortran
* [ChatGPTForTelegram](https://github.com/kylelin1998/chatgptfortelegram) ⭐ 197 | 🐛 3 | 🌐 Java | 📅 2024-02-07 - 目前机器人基于ChatGPT进行开发  使用机器人可以让你轻松进行对话， 后续机器人的更新升级一个命令即可搞定， 无需再上服务器进行升级机器人
* [chatgpt\_stock\_report](https://github.com/ddobokki/chatgpt_stock_report) ⭐ 192 | 🐛 0 | 🌐 Python | 📅 2026-04-02 - 그날의 증권사 리포트를 챗 gpt를 활용해 요약하는 레포
* [ChatGPT-Python-Applications](https://github.com/xiaowuc2/chatgpt-python-applications) ⭐ 188 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-04-22 - ChatGPT Python Applications integrated with third party libraries and modules
* [ESP32-ChatGPT](https://github.com/techiesms/esp32-chatgpt) ⭐ 186 | 🐛 9 | 🌐 C++ | 📅 2024-03-31 - This Repo contains the code for using ChatGPT on ESP32 board along with Audio Response using i2s amplifier module
* [JinJinLeDao\_QA\_Dataset](https://github.com/tech-podcasts/jinjinledao_qa_dataset) ⭐ 183 | 🐛 0 | 📅 2023-04-16 - The dataset contains over 18,000 Chinese question-answer pairs extracted from 281 episodes of the Chinese podcast "JinJinLeDao".
* [chatgpt-token](https://github.com/croissanteth/chatgpt-token) ⭐ 179 | 🐛 0 | 🌐 TypeScript | 📅 2023-11-17 - Fully automated token deployment on ETH, using ChatGPT and DALL-E.
* [supercov](https://github.com/supercorp-ai/supercov) ⭐ 175 | 🐛 6 | 🌐 Rust | 📅 2026-11-30 - Coverage, security and code quality for coding agents
* [DeeperSpeed](https://github.com/eleutherai/deeperspeed) ⭐ 172 | 🐛 2 | 🌐 Python | 📅 2026-11-20 - DeepSpeed is a deep learning optimization library that makes distributed training easy, efficient, and effective.
* [flutter\_chatgpt\_api](https://github.com/coskuncay/flutter_chatgpt_api) ⭐ 169 | 🐛 8 | 🌐 Dart | 📅 2022-12-23 - Dart
* [ChatGPT-Nine-Ai](https://github.com/dreamergrow/chatgpt-nine-ai) ⭐ 166 | 🐛 0 | 📅 2024-03-21 - 使用 Nestjs 和 Vue3 搭建的 商业化ChatGPT网站
* [ChatGPT-Next-Web-PRO](https://github.com/llboo/chatgpt-next-web-pro) ⭐ 166 | 🐛 6 | 🌐 TypeScript | 📅 2023-09-25 - ChatGPT-Next-Web 接入管理后台，包括：key管理、用户鉴权、公众号注册/扫码登录、支付管理、卡密管理等
* [cloudgpt](https://github.com/ustayready/cloudgpt) ⭐ 165 | 🐛 1 | 🌐 Python | 📅 2023-04-17 - Vulnerability scanner for AWS customer managed policies using ChatGPT
* [ChatGPT-SDImg-Web](https://github.com/chengxs1994/chatgpt-sdimg-web) ⭐ 165 | 🐛 0 | 🌐 PHP | 📅 2026-08-13 - 基于ChatGPT-Next-Web，集成SD webui AI绘图，实现注册登录，次数限制，充值，分享等功能
* [chatwire](https://github.com/theokafadaris/chatwire) ⚠️ Archived - Self hosted ChatGPT clone using Laravel
* [uizze](https://github.com/uizze/uizze) ⭐ 160 | 🐛 7 | 🌐 JavaScript | 📅 2026-11-17 - Four free UI skills, focused UIZZE MCP references, and a conservative GitHub Action for coding agents.
* [SAIL](https://github.com/luohongyin/sail) ⭐ 158 | 🐛 1 | 🌐 Python | 📅 2025-07-22 - SAIL: Search Augmented Instruction Learning
* [gpt-react-designer](https://github.com/xd2sketch/gpt-react-designer) ⚠️ Archived - ⚡️ Generate and preview ⚛️ React components with 🤖 ChatGPT
* [gpt-takes-the-bar-exam](https://github.com/mjbommar/gpt-takes-the-bar-exam) ⭐ 143 | 🐛 1 | 🌐 HTML | 📅 2023-01-09 - GPT Takes the Bar Exam
* [a1gpt](https://github.com/a1k0n/a1gpt) ⭐ 141 | 🐛 1 | 🌐 C++ | 📅 2024-06-01 - throwaway GPT inference
* [ComposeAI](https://github.com/ebfvince/composeai) ⭐ 137 | 🐛 2 | 🌐 Kotlin | 📅 2025-10-13 - An Android & iOS application ChatGPT like made with Compose Multiplatform
* [pictureChange](https://github.com/yanyutin753/picturechange) ⭐ 135 | 🐛 9 | 🌐 Python | 📅 2024-08-15 - 适用于chatgpt-on-wechat项目插件
* [Using-ChatGPT-to-Learn-Programming](https://github.com/blackstar1453/using-chatgpt-to-learn-programming) ⭐ 133 | 🐛 0 | 📅 2023-10-06 - "Learn how to use ChatGPT to enhance your learning of Programming
* [gwipt](https://github.com/benwr/gwipt) ⭐ 124 | 🐛 2 | 🌐 Rust | 📅 2025-03-12 - Automatically commit all edits to a wip branch with GPT-3 commit messages
* [nba-cba-ai-chat](https://github.com/mckaywrigley/nba-cba-ai-chat) ⭐ 124 | 🐛 3 | 🌐 TypeScript | 📅 2023-08-30 - Use AI to ask questions about the new 676-page NBA CBA.
* [magic-happens](https://github.com/empath-nirvana/magic-happens) ⭐ 123 | 🐛 0 | 🌐 Python | 📅 2023-04-17 - A kubernetes operator you should never run under any circumstances
* [chatGPT-python-elm](https://github.com/vrescobar/chatgpt-python-elm) ⭐ 119 | 🐛 0 | 🌐 Python | 📅 2022-12-04 - A repository fully generated by ChatGPT making it believed it checked out a this repository which I described like the first line of the README.
* [chatgpt-yaml-generator](https://github.com/robusta-dev/chatgpt-yaml-generator) ⭐ 118 | 🐛 1 | 🌐 Python | 📅 2023-07-08 - Give ChatGPT full knowledge of Kubernetes schemas + validation capabilities
* [pandora](https://github.com/dave1010/pandora) ⭐ 113 | 🐛 7 | 🌐 PHP | 📅 2023-09-16 - ChatGPT Coding Unleashed! Pandora gives ChatGPT the ability to read and write files and run commands on your machine.
* [nuclei\_gpt](https://github.com/sf197/nuclei_gpt) ⭐ 109 | 🐛 1 | 🌐 Python | 📅 2023-11-10 - Chat automates Nuclei template generation
* [ChatLog](https://github.com/thu-keg/chatlog) ⭐ 106 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2024-05-30 - ⏳ ChatLog: Recording and Analysing ChatGPT Across Time
* [reddit-profile-analyzer](https://github.com/grays42/reddit-profile-analyzer) ⭐ 106 | 🐛 1 | 🌐 Python | 📅 2023-09-18 - ChatGPT-based reddit profile analyzer. BYO api key
* [chat-review](https://github.com/ikoofe/chat-review) ⭐ 103 | 🐛 8 | 🌐 TypeScript | 📅 2025-02-09 - ChatGPT Gitlab Code Review
* [review-gpt](https://github.com/vibovenkat123/review-gpt) ⭐ 98 | 🐛 1 | 🌐 Go | 📅 2023-03-27 - An automatic code review tool that uses gpt-3, gpt-3.5, and gpt-4
* [RickAndMortai](https://github.com/code-bullet/rickandmortai) ⭐ 95 | 🐛 7 | 🌐 C# | 📅 2024-03-27 - a chatgpt thingy with rick and morty characters and portals and theres shrek idk.
* [gptlink-web](https://github.com/gptlink/gptlink-web) ⭐ 94 | 🐛 4 | 🌐 TypeScript | 📅 2024-09-10 - A ChatGPT web app by React and Tailwind CSS，API by gptlink。
* [talkGPT](https://github.com/chenyukang/talkgpt) ⭐ 93 | 🐛 0 | 🌐 Python | 📅 2023-03-16 - An simple Python program that help you talk with ChatGPT, practice Spoken English ...
* [NarraNexus](https://github.com/netmindai-open/narranexus) ⭐ 90 | 🐛 52 | 🌐 Python | 📅 2026-11-30 - A framework for building nexuses of agents -- where intelligence emerges from interaction, not isolation.
* [GENIUS](https://github.com/mingkai-zheng/genius) ⭐ 88 | 🐛 0 | 🌐 Python | 📅 2023-07-18 - Can GPT-4 Perform Neural Architecture Search?
* [chatgpt-web-go](https://github.com/heimeropen/chatgpt-web-go) ⚠️ Archived - A golang service for chatgpt application
* [AIXP](https://github.com/davila7/aixp) ⭐ 83 | 🐛 0 | 🌐 Python | 📅 2025-01-16 - AI-Exchange Protocol (AIXP): A Communication Standard for Artificial Intelligence Agents
* [midjourney\_turbo](https://github.com/chazzjimel/midjourney_turbo) ⭐ 83 | 🐛 1 | 🌐 Python | 📅 2023-10-26 - chatgpt-on-wechat的mj画图插件，支持次数限制，GPT关键词润色，图片合成，以图生图
* [ida\_gpt](https://github.com/mayerdaniel/ida_gpt) ⭐ 80 | 🐛 0 | 🌐 Python | 📅 2022-12-04 - code to integrate #chatgpt into @hexrayssa to comment gpt's description of functions and rename variables and function names for you.
* [PolyglotSiri-Apple-Shortcut](https://github.com/munntein/polyglotsiri-apple-shortcut) ⭐ 78 | 🐛 1 | 📅 2024-08-21 - PolyglotSiri is based on [ChatGPT-Siri](https://github.com/Yue-Yang/ChatGPT-Siri) ⭐ 3,657 | 🐛 50 | 📅 2026-02-27 and enhances its multilingual and speech capabilities.
* [offensive-chatgpt](https://github.com/payloadartist/offensive-chatgpt) ⭐ 76 | 🐛 0 | 🌐 HTML | 📅 2022-12-05 - Offensive security use cases of ChatGPT
* [brain-reply](https://github.com/caidukai/brain-reply) ⭐ 69 | 🐛 0 | 🌐 TypeScript | 📅 2023-07-25 - 更优雅的ChatGPT客户端
* [scrapbox\_chatgpt\_connector](https://github.com/nishio/scrapbox_chatgpt_connector) ⭐ 68 | 🐛 1 | 🌐 Python | 📅 2026-10-24 - ChatGPT reads Scrapbox
* [Auto-GPT](https://github.com/kanecohen/auto-gpt) ⭐ 63 | 🐛 0 | 🌐 Python | 📅 2023-04-11 - An experimental open-source attempt to make GPT-4 fully autonomous.
* [AI-Toolbox](https://github.com/enbifa/ai-toolbox) ⭐ 63 | 🐛 3 | 📅 2024-03-30 - Building a comprehensive resource for AI enthusiasts and professionals
* [GPT4Company](https://github.com/easychen/gpt4company) ⭐ 61 | 🐛 0 | 🌐 JavaScript | 📅 2023-04-21 - Gpt4Company is a request forwarder used to prevent Samsung-style leaks. Gpt4Company 是一个用来避免三星式泄密的请求转发器
* [ThreatResearch](https://github.com/securityjoes/threatresearch) ⭐ 60 | 🐛 0 | 🌐 Python | 📅 2023-04-13 - during our latest incident response, @charleslomboni implemented #chatgpt into #ghidra.we've released the code so you could use it too: called it askjoe 🤠enjoy & share
* [claude-in-slack-server](https://github.com/llmkira/claude-in-slack-server) ⭐ 60 | 🐛 4 | 🌐 Python | 📅 2023-09-28 - HTTP server that help you interact with Claude in slack, compatible with ChatGPT Web API.
* [bpy-chat-gpt](https://github.com/joshuaknauber/bpy-chat-gpt) ⭐ 58 | 🐛 3 | 🌐 Python | 📅 2023-03-08 - Chat GPT api integrated into a simple blender addon
* [chatgpt-localfiles](https://github.com/samrawal/chatgpt-localfiles) ⭐ 58 | 🐛 3 | 🌐 Python | 📅 2023-06-29 - Make local files accessible to ChatGPT
* [critique-apps](https://github.com/inspired-cognition/critique-apps) ⭐ 56 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-03-06 - Apps built using Inspired Cognition's Critique.
* [chat\_gpt\_error\_handler](https://github.com/schwad/chat_gpt_error_handler) ⭐ 54 | 🐛 0 | 🌐 Ruby | 📅 2023-07-20 - Try out my new gem "chat\_gpt\_error\_handler" today!It pops a (hopefully) helpful ChatGPT snippet before your error stacktrace
* [OpenCopilot](https://github.com/newfyu/opencopilot) ⭐ 52 | 🐛 4 | 📅 2023-10-22 - ChatGPT的跨平台桌面客户端，简洁的用户界面和随时唤起的体验。有构建本地知识库、网络检索、长文本阅读、执行本地代码等功能。
* [2048](https://github.com/inishchith/2048) ⭐ 44 | 🐛 1 | 🌐 JavaScript | 📅 2023-05-02 - yet another 2048, but this time it's controlled by GPT
* [OpenGPT-Business](https://github.com/black-fruit/opengpt-business) ⭐ 42 | 🐛 0 | 🌐 TypeScript | 📅 2023-08-21 - chatgpt商业应用！79E/ChatGpt-Web 的1.3.9最新！本人破解，无需授权！
* [sd-webui-chatgpt](https://github.com/non906/sd-webui-chatgpt) ⭐ 42 | 🐛 9 | 🌐 Python | 📅 2025-03-19 - This is a repository for using ChatGPT in Stable Diffusion web UI.
* [FalconStreaming](https://github.com/andrewgcodes/falconstreaming) ⭐ 40 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-06-06 - Falcon40B and 7B (Instruct) with streaming, top-k, and beam search
* [gihyo-ChatGPT](https://github.com/gamasenninn/gihyo-chatgpt) ⭐ 39 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2023-09-21 - Gihyo ChatGPT Book
* [nvim-gpt](https://github.com/archibate/nvim-gpt) ⭐ 39 | 🐛 4 | 🌐 Python | 📅 2023-09-27 - Integrated ChatGPT + Bing AI in NeoVim just for neo-pioneers like you :)
* [MathGPT](https://github.com/meiyulee/mathgpt) ⭐ 38 | 🐛 0 | 🌐 Batchfile | 📅 2024-05-13 - 免費數字驅動的數學模型人工智能 | 為你的數字建立數學模型 |
* [search-mcp](https://github.com/parallel-web/search-mcp) ⭐ 38 | 🐛 4 | 📅 2026-11-17 - Free web search and page fetching for agents. Hosted MCP, no API key required.
* [tell-me-a-story-ai](https://github.com/kiki-le-singe/tell-me-a-story-ai) ⭐ 37 | 🐛 0 | 🌐 TypeScript | 📅 2023-05-30 - "Tell me a story" is a small app that allows you to write a story using ChatGPT and React Native.
* [cgpt\_exceptions](https://github.com/fkhan0520/cgpt_exceptions) ⭐ 36 | 🐛 0 | 🌐 Python | 📅 2022-12-06 - made a python package to automatically get help from chatgpt when an exception is thrown. check it out!
* [ChattyCaty](https://github.com/cyberark/chattycaty) ⭐ 36 | 🐛 0 | 🌐 JavaScript | 📅 2023-04-20 - chattycaty - oss tool that creates polymorphic programs using gpt models.
* [ChatGPT-fine-tuning](https://github.com/iongpt/chatgpt-fine-tuning) ⭐ 34 | 🐛 0 | 🌐 Python | 📅 2023-10-20 - Utility class for training fine tuning ChatGPT
* [chatgpt-web-plus](https://github.com/chanzhaoyu/chatgpt-web-plus) ⭐ 31 | 🐛 0 | 📅 2023-12-28 - chatgpt-web-plus
* [AISisterAIChan](https://github.com/manju-summoner/aisisteraichan) ⚠️ Archived - ChatGPT3.5を搭載した伺かゴースト「AI妹アイちゃん」です。利用には別途ChatGPTのAPIキーが必要です。
* [ai-review.vim](https://github.com/yuki-yano/ai-review.vim) ⭐ 29 | 🐛 1 | 🌐 TypeScript | 📅 2024-10-29 - Count your code, quickly.
* [LongReadBenchmark](https://github.com/xueyidong/longreadbenchmark) ⭐ 28 | 🐛 0 | 🌐 R | 📅 2025-02-17 - Benchmarking long-read RNA-seq analysis tools
* [chatreview](https://github.com/specful-ai/chatreview) ⭐ 28 | 🐛 8 | 🌐 JavaScript | 📅 2023-08-14 - Code Review Mode for ChatGPT
* [Partial-English-Subtitle-Translation](https://github.com/goldengrape/partial-english-subtitle-translation) ⭐ 27 | 🐛 2 | 🌐 Python | 📅 2023-03-20 - 各位假门假事儿学英语的亲们，我又带学英语的工具来啦这次是只翻译字幕中的生词，自己选难度。本次 #抛砖 的重点是，通过gpt翻译出了单词在句中的含义。网页版：：
* [operant-mcp](https://github.com/operantlabs/operant-mcp) ⭐ 27 | 🐛 0 | 🌐 TypeScript | 📅 2026-04-01 - Turn your AI agent into a hacker by plugging in this MCP
* [careerboost](https://github.com/dmswl98/careerboost) ⭐ 25 | 🐛 1 | 🌐 TypeScript | 📅 2025-03-09 - 📝 chatGPT 이력서 첨삭 서비스
* [AI-Twitter-History](https://github.com/jtmuller5/ai-twitter-history) ⭐ 23 | 🐛 0 | 📅 2026-09-10 - ChatGPT is good but you don't know how to use it
* [azurechatgpt](https://github.com/dandinu/azurechatgpt) ⭐ 23 | 🐛 0 | 🌐 TypeScript | 📅 2024-01-02 - 🤖 Azure ChatGPT: Private & secure ChatGPT for internal enterprise use 💼
* [GoodMemory](https://github.com/hjqcan/goodmemory) ⭐ 21 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-20 - Local-first, auditable memory layer for AI apps and coding agents — Codex, Claude Code, MCP, HTTP, TypeScript, and Python.
* [Audits-Smart-Contracts](https://github.com/audit-ace/audits-smart-contracts) ⭐ 20 | 🐛 7 | 📅 2026-03-27 - 🚀 announcing audit report congratulations chat gpt 🎉 audits dm -
* [larc\_gpt4](https://github.com/evanthebouncy/larc_gpt4) ⭐ 20 | 🐛 0 | 🌐 Python | 📅 2023-05-25 - larc solving with gpt4
* [rinna\_gpt-neox\_ggml-lora](https://github.com/yukaryavka/rinna_gpt-neox_ggml-lora) ⚠️ Archived - The repository contains scripts and merge scripts that have been modified to adapt an Alpaca-Lora adapter for LoRA tuning when assuming the use of the "rinna/japanese-gpt-neox..." \[gpt-neox] model converted to ggml.
* [Taqyim](https://github.com/arbml/taqyim) ⭐ 19 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2024-02-13 - Python intefrace for evaluation on chatgpt models
* [AutoGPT-FR](https://github.com/mikiane/autogpt-fr) ⭐ 18 | 🐛 3 | 🌐 Python | 📅 2023-04-14 - Version française d'Auto GPT
* [lorem-chatum-for-indesign](https://github.com/twardoch/lorem-chatum-for-indesign) ⭐ 17 | 🐛 0 | 🌐 JavaScript | 📅 2025-09-24 - Lorem Chatum script for Adobe InDesign that uses ChatGPT to produce better lorem ipsum
* [learnGPT](https://github.com/dadukhankevin/learngpt) ⭐ 17 | 🐛 0 | 🌐 Svelte | 📅 2023-05-15 - A free, open source, AI powered alternative to Quizlet.
* [livecodingthefuture-docker-terraform](https://github.com/digitalinnovationone/livecodingthefuture-docker-terraform) ⭐ 15 | 🐛 0 | 🌐 Dockerfile | 📅 2023-08-03 - Projeto Criado para salvar os Exemplos da Live Conding The Future. Realizando deploy de uma aplicação web em cloud com Docker, Terraform, Bard e ChatGPT
* [celltypewriter](https://github.com/ntranoslab/celltypewriter) ⭐ 14 | 🐛 0 | 🌐 Python | 📅 2023-04-20 - 👉update: you can now use #celltypewriter without a #gpt4 api-key. we've set up a #free version so you can try it out on your #data. ✨this will be active for a few days or until funds run out : ) have fun! github link:
* [GilgaiDetection](https://github.com/geezacoleman/gilgaidetection) ⭐ 12 | 🐛 0 | 🌐 Python | 📅 2023-03-28 - Simple colour thresholdhing for Gilgai detection
* [ChatGPT-Saver](https://github.com/billionshields/chatgpt-saver) ⭐ 11 | 🐛 0 | 🌐 HTML | 📅 2026-08-20 - Chat GPT ChatGPT Saver
* [M5Burner\_M5Unified\_StackChan\_ChatGPT\_README](https://github.com/robo8080/m5burner_m5unified_stackchan_chatgpt_readme) ⭐ 11 | 🐛 0 | 📅 2023-04-25 - M5Burner版M5Unified\_StackChan\_ChatGPTのREADMEです。
* [ChatGPTforRhino](https://github.com/4kk11/chatgptforrhino) ⭐ 10 | 🐛 0 | 🌐 C# | 📅 2023-04-07 - chatgptforrhinoにgui実装してそれっぽくした！あとgithubに置いといた！
* [slack-knowledgebase-chatgpt-responder](https://github.com/nearform/slack-knowledgebase-chatgpt-responder) ⭐ 10 | 🐛 16 | 🌐 JavaScript | 📅 2026-11-30 - ChatGPT powered slack responder to the questions that are about NearForm knowledge base
* [paytm-movies](https://github.com/hedcet/paytm-movies) ⚠️ Archived - #bimbisara #jan9mon collection 1,852₹, 77% occupancy (1,852/2,400), 5 shows, #testcinemaocl #waterland
* [gptneox](https://github.com/dfalbel/gptneox) ⭐ 8 | 🐛 0 | 🌐 R | 📅 2023-05-11 - What the Package Does (One Line, Title Case)
* [chirp](https://github.com/rogueocelot/chirp) ⭐ 8 | 🐛 0 | 🌐 Ruby | 📅 2023-08-24 - Relay ChatGPT questions and answers from Discord
* [MaterialGPT](https://github.com/dylanakp/materialgpt) ⭐ 7 | 🐛 2 | 🌐 Vue | 📅 2023-05-28 - MaterialGPT is a clone of ChatGPT using API
* [composum-AI](https://github.com/ist-dresden/composum-ai) ⭐ 7 | 🐛 5 | 🌐 Java | 📅 2026-11-01 - Artificial intelligence services for the Composum Pages CMS and Adobe AEM
* [M5Core2ImageAvatarLiteChatGPT](https://github.com/robo8080/m5core2imageavatarlitechatgpt) ⭐ 6 | 🐛 0 | 🌐 C++ | 📅 2023-03-31 - ImageAvatarLiteChatGPT for M5Stack Core2
* [GptMedCode](https://github.com/rohit43/gptmedcode) ⭐ 6 | 🐛 0 | 🌐 R | 📅 2022-12-28 - @zakkohane @arjunmanrai from #ehr analytic perspective, was wondering if obtaining codes could be automated using #chatgpt backend. but the quality of codes returned was not that reliable. quality \~ icd > loinc > snomed
* [suppr-skills](https://github.com/wilddatax/suppr-skills) ⭐ 6 | 🐛 0 | 📅 2026-11-28 - 超能文献（Suppr）AI 文档翻译与学术文献检索技能集
* [blindvisaidgpt](https://github.com/justanotherlad/blindvisaidgpt) ⭐ 5 | 🐛 6 | 🌐 C | 📅 2023-04-01 - An interactive aid for blind people using microsoft/visual-chatgpt
* [EOSIO-Vulnerability-Scanner](https://github.com/sentnl/eosio-vulnerability-scanner) ⭐ 4 | 🐛 1 | 🌐 Python | 📅 2023-05-25 - Bug Bounty for P0 Network security issue on a layer 1 blockchain protocol
* [rewind-for-ai-chats](https://github.com/pme26elvis/rewind-for-ai-chats) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2026-03-26 - JSON import, analytics, and shareable recap cards.
* [codex-local-hub](https://github.com/makorise/codex-local-hub) ⭐ 4 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-17 - Codex Lookout — monitor, continue, and review Codex tasks from your phone over your local network.
* [binary-dist](https://github.com/poslogithub/binary-dist) ⭐ 3 | 🐛 0 | 🌐 HTML | 📅 2025-07-05 - 実行可能バイナリ配布用
* [feishu-chatgpt](https://github.com/1130600015/feishu-chatgpt) ⚠️ Archived - 一个集成ChatGPT的飞书应用
* [OutlineStormingGPT](https://github.com/mayaenomoto/outlinestorminggpt) ⭐ 1 | 🐛 0 | 🌐 C# | 📅 2023-04-25 - Just a tool to talk softly with GPT
* [noobnooc](https://github.com/noobnooc/noobnooc) ⭐ 0 | 🐛 0 | 📅 2026-07-02 - The content of my profile, blog, and homepage (<https://www.nooc.ink>) .
* [reflexion](https://github.com/noahshinn024/reflexion) - Reflexion: an autonomous agent with dynamic memory and self-reflection
* [ChatGPT-Bypass](https://github.com/grimoutlaw/chatgpt-bypass) - Simple scripts that allows you to bypass content filtering in ChatGPT through the API
* [SPTH](https://github.com/spthvx/spth) - Second Part To Hell's artworks: artificial (life/evolution/intelligence)
* [AlitaAI](https://github.com/alita-ai/alitaai) - #notion #chatgpt #AlitaAI 肝了一个月终于出来了，和 ChatGPT 一起产品/设计/前后端 ，新人求关注Alita AI（save to notion）是一款基于 Notion、ChatGPT 的人工智能助手， 能帮你渐进式学习、自动化高效录入知识片段抢先版：
* [pandora](https://github.com/pengzhile/pandora) - 潘多拉，一个让你呼吸顺畅的ChatGPT。Pandora, a ChatGPT that helps you breathe smoothly.
* [sample-app-aoai-chatGPT](https://github.com/microsoft/sample-app-aoai-chatgpt) - \[PREVIEW] Sample code for a simple web chat experience targeting chatGPT through AOAI.
* [PROFILEGPT](https://github.com/odiks/profilegpt) - PROFILEGPT is a tool for analyzing profiles and hashtags on Twitter. The application exploits various technologies and APIs to collect data and generate information for users.
* [chatgpt-auto-continue](https://github.com/adamlui/chatgpt-auto-continue) - ⏩ Automatically continue generating multiple ChatGPT responses
* [chatgpt-business](https://github.com/garyvalue/chatgpt-business) - 已汇总41个Chatgpt商业版及提供更多的变现方式,商业源码程序,账号API渠道,支付收款渠道,服务器渠道,课程配套服务,CHATGPT知识星球,开发定制外包
* [spring-chatgpt-sample](https://github.com/azure-samples/spring-chatgpt-sample) - Java Stack
* [drugchat](https://github.com/ucsd-ai4h/drugchat) - DrugChat: Towards Enabling ChatGPT-Like Capabilities on Drug Molecule Graphs
* [ChatGPT-Next-Web-Pro](https://github.com/vual/chatgpt-next-web-pro) - 基于chatgpt-next-web，增加了midjourney绘画功能。后续会接入stable-diffusion，注册登录，后台管理，接入知识库等。
* [talk](https://github.com/proxoar/talk) - Talking with ChatGPT is a breeze
* [wechat\_gpt\_laf](https://github.com/husanr/wechat_gpt_laf) - 使用Laf云平台，两步将ChatGPT接入微信公众号
* [muchat-aio](https://github.com/panyanyany/muchat-aio) - 团队版 ChatGPT Web 应用，多用户，免登录。适合公司、组织或小团体内部使用。Team version of ChatGPT web application- multi-user and no log-in required. Suitable for internal use in companies, organizations or small groups.
* [chatgpt-java](https://github.com/plexpt/chatgpt-java) - ChatGPT Java SDK。支持 GPT3.5、 GPT4 API。开箱即用。
* [inke](https://github.com/yesmore/inke) - 📖 A WYSIWYG notebook with AI assisted writing and real-time collaboration. Support self hosting.  一个所见即所得的Markdown笔记本，支持AI辅助写作和多人协作，支持自部署，使用IndexedDB存储笔记。
* [CoGPT](https://github.com/geniucker/cogpt) - Hmm Copilot or GPT? Who knows. Get access to gpt-4 via copilot.
* [wechatSDK](https://github.com/kawika-git/wechatsdk) - 微信机器人是一个创新的基于Python 3.11开发的项目，通过结合ChatGPT模型和微信原生API，为用户提供智能聊天、自动绘画、自动发朋友圈、自动发视频号等多样的API集成服务，旨在提升日常沟通效率和趣味性。
* [wechatSDK](https://github.com/wechatapis/wechatsdk) - 微信机器人是一个创新的基于Python 3.11开发的项目，通过结合ChatGPT模型和微信原生API，为用户提供智能聊天、自动绘画、自动发朋友圈、自动发视频号等多样的API集成服务，旨在提升日常沟通效率和趣味性。
* [Protofy](https://github.com/protofy-xyz/protofy) - AI Supercharged LowCode Platform CMS and Framework 🚀🚀
* [show-me](https://github.com/marlaman/show-me) - A visual and transparent alternative to open-source ChatGPT O1
* [chatgpt-api-server](https://github.com/xyhelper/chatgpt-api-server) - 基于chatgpt官网账号转接对外实现API服务
* [FastApps](https://github.com/fastappsorg/fastapps) - ⚡ The fastest way to build Apps in ChatGPT
* [cchub](https://github.com/moresl/cchub) - CCHub - Claude Code 生态管理平台 | Claude Code Ecosystem Management Platform (MCP, Skills, Hooks, Config)
* [AutoTeam](https://github.com/cnitlrt/autoteam) - ChatGPT Team 账号自动轮转管理 - Codex 额度监控、自动换号、CPA 认证同步

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-01._
