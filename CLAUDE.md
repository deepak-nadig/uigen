# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style
- Use comments sparingly. Only comment complex code.

## Commands

```bash
# First-time setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

Set `ANTHROPIC_API_KEY` in `.env` to use Claude. Without it, a `MockLanguageModel` in `src/lib/provider.ts` returns static component examples.

## Architecture

**UIGen** is an AI-powered React component generator. Users describe components in a chat interface; Claude generates files in a virtual (in-memory) file system that are instantly previewed.

### Layout (`src/app/main-content.tsx`)

Two-panel layout:
- **Left panel** — `ChatInterface` (chat input + message history)
- **Right panel** — toggles between `PreviewFrame` (live render) and a code view (`FileTree` + `CodeEditor`)

### Virtual File System (`src/lib/file-system.ts`)

All generated files exist only in memory as a `VirtualFileSystem` (tree of `FileNode`). No files are written to disk. The FS is serialized to JSON for API requests and for Prisma persistence.

### AI Integration (`src/app/api/chat/route.ts`)

- Uses Vercel AI SDK (`streamText`) with `@ai-sdk/anthropic`
- Model: `claude-haiku-4-5` (set in `src/lib/provider.ts`)
- Two tools exposed to Claude:
  - `str_replace_editor` — create/str_replace/insert file operations on the virtual FS
  - `file_manager` — rename/delete operations on the virtual FS
- The system prompt is in `src/lib/prompts/generation.tsx`
- On finish, saves messages + serialized FS to the Prisma `Project` record (authenticated users only)

### Context Providers (`src/lib/contexts/`)

- `FileSystemProvider` — wraps the `VirtualFileSystem` instance; exposes CRUD and a `handleToolCall` callback that applies AI tool calls to the FS
- `ChatProvider` — wraps Vercel AI SDK's `useChat`; sends the serialized FS on every request; routes `onToolCall` events to `FileSystemProvider.handleToolCall`

### Preview (`src/components/preview/PreviewFrame.tsx` + `src/lib/transform/jsx-transformer.ts`)

The preview runs inside a sandboxed `<iframe srcdoc=...>`. The pipeline:
1. `createImportMap` — Babel-transforms all `.jsx/.tsx` files using `@babel/standalone`, creates blob URLs, and builds an ES module import map. Third-party packages resolve to `https://esm.sh/`. Missing local imports get placeholder empty modules.
2. `createPreviewHTML` — generates an HTML document with the import map, Tailwind CDN, and a `<script type="module">` that dynamically imports the entry point (`/App.jsx` by default) and mounts it with `ReactDOM.createRoot`.
3. The iframe re-renders on every `refreshTrigger` increment from `FileSystemContext`.

### Authentication (`src/lib/auth.ts`)

Custom JWT auth using `jose`. Sessions stored in an `httpOnly` cookie (`auth-token`). `src/middleware.ts` protects routes. Anonymous users can use the tool; their work is tracked in `src/lib/anon-work-tracker.ts` and can be migrated on sign-up.

### Database (`prisma/schema.prisma`) — reference this file to understand stored data structure

SQLite via Prisma. Two models:
- `User` — email + bcrypt password
- `Project` — belongs to a user (optional); stores `messages` and `data` as JSON strings. `data` is the serialized `VirtualFileSystem`.

Prisma client is generated to `src/generated/prisma` (not the default location).

### Routing

- `/` — home; redirects authenticated users to their most recent project, or creates one
- `/[projectId]` — loads a project and renders `MainContent` with its saved messages + file system data
