### Deidei Corp — AI automation & software development 👋

We build production systems end to end: **LLM pipelines, AI agents, browser automation, Telegram bots and serverless back-ends.** We take a task from zero to something that runs unattended in production. Based in Nha Trang, Vietnam (UTC+7). Open to remote work.

📄 **[Download CV (PDF)](Roman_Deidei_AI_Automation_Engineer_CV.pdf)**

**Stack:** Python · RAG / vector search · n8n · MCP · JavaScript/Node.js · Cloudflare Workers/KV/Workers AI · Playwright / Chrome DevTools Protocol · Groq / Gemini / Claude APIs · Whisper · Edge TTS · ffmpeg · Linux VPS (nginx, systemd) · Flask · Firebase · Git

#### Featured projects
| Project | What it shows |
|---|---|
| [**ai-job-hunter**](https://github.com/admin11111111113/ai-job-hunter) | An autonomous agent that collects jobs from 7 sources, scores them with an LLM and auto-applies through Greenhouse, Lever, Ashby or email with Playwright. It also tracks replies in Gmail and sends Telegram digests. |
| [**job-search-mcp**](https://github.com/admin11111111113/job-search-mcp) | A Model Context Protocol server: AI agents such as Claude search jobs across 4 boards, get salary stats, score fit and track applications. It supports stdio and streamable HTTP, has 43 tests (unit tests plus end-to-end tests through an MCP client) and a recorded live session. |
| [**rag-docs-assistant**](https://github.com/admin11111111113/rag-docs-assistant) · [live demo](https://rag-docs-assistant.videorils.workers.dev) | A RAG chatbot over a 380-page product docs site (RU/EN). It runs on Cloudflare Workers AI (bge-m3 embeddings, Llama 3.3) with Vectorize. Answers cite their sources, and it says "I don't know" when the docs don't cover a question. On a 16-question eval: 93% hit@5, MRR 0.82, 2/2 correct refusals. |
| [**n8n-ai-workflows**](https://github.com/admin11111111113/n8n-ai-workflows) | 4 n8n workflows with an LLM: lead qualification with rubric scoring, email triage with invoice math checks, an RSS job monitor with de-duplication, and an AI agent with tools. They passed 81/81 checks against a live n8n instance and include screenshots. |
| [**telegram-english-tutor**](https://github.com/admin11111111113/telegram-english-tutor) | A voice AI tutor on Cloudflare Workers: Whisper STT, an LLM that corrects mistakes, Edge TTS, a 200-lesson course and spaced repetition. |
| [**nhatrang-alert-worker**](https://github.com/admin11111111113/nhatrang-alert-worker) | A serverless monitoring bot: RSS and the Open-Meteo forecast go through regex filters, then Workers AI translates and summarizes. Results are de-duplicated in KV and delivered to Telegram. |
| [**VideoRils**](https://videorils.com) · [site repo](https://github.com/admin11111111113/videorils-site) | Our SaaS product, an AI short-video generator. Windows desktop apps (installer, auto-updater, licensing) were also published in the **Microsoft Store** (MSIX, publisher Deidei Corp). It writes scripts with an LLM, voices them with TTS, picks stock media, adds word-level subtitles from Whisper and renders with ffmpeg. There is a desktop app and a browser version (WebCodecs, WASM Whisper). The product has crypto payments and licensing. |
| [**android-fleet-control**](https://github.com/admin11111111113/android-fleet-control) | Production-derived system for fleets of Android phones on 2 PCs: a tkinter ADB panel (uiautomator tab control, a per-device thread pool, a time-window scheduler, real health monitoring), a PC agent, a Cloudflare Durable Object backend and a React Native remote app. |
| [**shortvideo-autopilot**](https://github.com/admin11111111113/shortvideo-autopilot) | Daily autopilot for a short-video channel. An LLM writes the script, the video is built and passes a Whisper quality gate, then publishing is scheduled to YouTube Shorts, TikTok, VK and Facebook over the Chrome DevTools Protocol. |
| [**ai-avatar-content-pipeline**](https://github.com/admin11111111113/ai-avatar-content-pipeline) | AI-avatar channel automation: trend research, LLM scripts with retention-based hooks, HeyGen avatar video, ffmpeg editing and subtitles, publishing to 6 platforms, and analytics fed back into the prompts. |
| [**telegram-lead-catcher**](https://github.com/admin11111111113/telegram-lead-catcher) | A Telethon userbot that watches 90+ city Telegram groups. It classifies requests into 18 categories with keyword rules plus Gemini and filters out sellers, spam and scams. The filters were tuned on a labeled message history. Leads go to forum topics. |
| [**classifieds-feed-worker**](https://github.com/admin11111111113/classifieds-feed-worker) | A Cloudflare Worker that turns rental listings from Vietnam's Chotot classifieds into Telegram cards, with cron, KV de-duplication and a protected manual run. |

#### Websites we built (live, source on GitHub)
| Site | About |
|---|---|
| [videorils.com](https://videorils.com/) · [repo](https://github.com/admin11111111113/videorils-site) | The SaaS product site: 600+ bilingual pages, programmatic SEO, a web app with in-browser rendering |
| [vietavto.pro](http://vietavto.pro/) · [repo](https://github.com/admin11111111113/vietavto) | A car rental site in Nha Trang (RU/EN), with leads sent to a Telegram bot through a relay server |
| [putevkavray.pro](https://putevkavray.pro/) · [repo](https://github.com/admin11111111113/putevkavray) | A tours and travel affiliate site (Travelpayouts) |
| [helphelper.pro](https://helphelper.pro/) · [repo](https://github.com/admin11111111113/helphelper) | A psychological support site with an AI chat assistant |
| [VietFlowers](https://admin11111111113.github.io/vietflowers/) · [repo](https://github.com/admin11111111113/vietflowers) | A flower delivery site for Nha Trang, built by a static generator |
| [RepairBoard](https://admin11111111113.github.io/repairboard-site/) · [repo](https://github.com/admin11111111113/repairboard-site) | A repair-services board |
| [CoreAI Pool](https://admin11111111113.github.io/coreai-pool/) · [repo](https://github.com/admin11111111113/coreai-pool) | The frontend for an AI chat subscription service |
| [tut-more.ru](http://tut-more.ru/) · [repo](https://github.com/admin11111111113/-gotur) | A travel site |

#### Also built (code private: client work under NDA or commercial)
- A multi-marketplace operations console: browser automation over CDP for platforms with no public API, LLM reply drafting with human-in-the-loop, and scheduled AI agents for incident fixing and KPI reports.
- An RTMP restream server on a VPS: one OBS stream goes to 5 platforms through nginx-rtmp, stunnel and ffmpeg.
- A Telegram lead-capture userbot (Telethon) that watches 90+ groups and classifies messages with rules plus an LLM.

📫 Telegram: [@workminer](https://t.me/workminer)
