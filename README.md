# Next.js AI Chatbot

[![CI](https://github.com/H410M-H/nextjs-ai-chatbot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/H410M-H/nextjs-ai-chatbot/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/nextjs-ai-chatbot?include_prereleases&style=flat-square)](https://github.com/H410M-H/nextjs-ai-chatbot/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/nextjs-ai-chatbot?style=flat-square)](https://github.com/H410M-H/nextjs-ai-chatbot/discussions) [![License](https://img.shields.io/badge/license-Apache-2.0-blue.svg?style=flat-square)](LICENSE)

A full-stack, streaming AI chatbot and interactive artifact workspace built with **Next.js App Router**, **Vercel AI SDK**, **OpenAI**, **CodeMirror**, **Drizzle ORM**, **Vercel Postgres**, and **Vercel Blob**.

## 📸 Preview

![Next.js AI Chatbot](app/(chat)/opengraph-image.png)

## ✨ Key Features

- **Streaming LLM Responses**: Real-time chat streaming via `ai` and `@ai-sdk/openai`.
- **Interactive Code Canvas**: In-chat code editing and preview powered by `@codemirror/*` (`lang-javascript`, `lang-python`, `theme-one-dark`).
- **Persistent Chat History & Files**: Postgres chat threads managed with **Drizzle ORM** (`drizzle.config.ts`) and multimodal uploads stored in **Vercel Blob**.
- **Accessible UI**: Radix UI primitives, Tailwind CSS, and `@vercel/analytics`.

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js App Router, React, TypeScript |
| AI Runtime | Vercel AI SDK (`ai`), `@ai-sdk/openai` |
| Database & Storage | Drizzle ORM, Vercel Postgres, Vercel Blob |
| Code Editor & UI | CodeMirror 6, Radix UI, Tailwind CSS, Biome |

## 🚀 Getting Started

```bash
git clone https://github.com/H410M-H/nextjs-ai-chatbot.git
cd nextjs-ai-chatbot
pnpm install
cp .env.example .env.local   # OPENAI_API_KEY, AUTH_SECRET, POSTGRES_URL, BLOB_READ_WRITE_TOKEN
pnpm db:push
pnpm dev
```
