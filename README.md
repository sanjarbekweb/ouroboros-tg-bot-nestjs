# Telegram AI Bot — NestJS Edition

A Telegram bot that sends each kind of request to the right AI service: chat, image generation, slide decks, and file analysis. It is a rewrite of [`ouroboros-tg-bot`](../ouroboros-tg-bot) in NestJS, with one module for each feature.

## Commands

| Input | What happens | Provider |
| --- | --- | --- |
| Any text message | Chat reply, with per-user conversation memory | Google Gemini |
| `/image <prompt>` | Generates an image | Hugging Face (FLUX.1-dev) |
| `/presentation <topic>` | Writes slide content and sends a `.pptx` file | Gemini + pptxgenjs |
| `/file`, then upload a document or photo | Reads and explains the file | Gemini (multimodal) |
| `/reset` | Clears your chat history | — |
| `/start`, `/help` | Welcome message and help | — |

## Setup

Requirements: Node.js 20+.

```bash
npm install
cp .env.example .env
```

Fill in `.env`:

| Variable | Where to get it |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | [@BotFather](https://t.me/BotFather) → `/newbot` |
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey) |
| `HF_TOKEN` | [Hugging Face → Access tokens](https://huggingface.co/settings/tokens) |

Run it:

```bash
npm run start:dev     # development, restarts on changes
npm run build && npm run start:prod
```

The bot uses long polling, so it doesn't need a public URL or webhook.

## Project structure

```
src/
  telegram/       Command and message handlers (nestjs-telegraf)
  chat/           Gemini chat + chat-memory service
  image/          Hugging Face image generation
  presentation/   Slide content generation and .pptx export
  file/           Document and photo analysis
  app.module.ts   Root module and config
```

Each feature is its own Nest module. To change a provider, edit only that module's service.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run start:dev` | Run with watch mode |
| `npm run build` | Compile to `dist/` |
| `npm run start:prod` | Run the compiled build |
| `npm test` / `npm run test:e2e` | Unit / end-to-end tests (Jest) |
| `npm run lint` / `npm run format` | ESLint / Prettier |

## Notes

Chat history is kept in memory, so it resets when the bot restarts. For production, move it to Redis or a database.

## Tech stack

NestJS 11, Telegraf (nestjs-telegraf), @google/genai, @huggingface/inference, pptxgenjs, TypeScript, Jest.
