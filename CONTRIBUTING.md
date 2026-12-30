# Contributing to knault

Thank you for your interest in contributing to **knault** (Knowledge Vault)! Every bug report, idea, documentation improvement, and pull request is welcome.

> If you find **knault** useful, please give the repository a ⭐ **Star** on GitHub before contributing — it helps more learners and developers discover the project!

---

## Project Structure

```text
knowledge-vault/
├── apps/
│   ├── api/            # Express + TypeScript backend, RAG pipeline, AI clients & file-based stores
│   ├── web/            # React + TypeScript + Tailwind + React Flow frontend
│   └── desktop/        # Electron wrapper (auto-starts single-file embedded API, skips web auth)
├── packages/
│   └── shared/         # Shared TypeScript types
├── docker/             # Nginx config for Docker web container
├── assets/             # README screenshots & HLD workflow diagram
├── docs/               # Topic-based project documentation
├── .github/workflows/  # CI workflow (build, typecheck, and Vitest on push/PR)
├── Dockerfile.api
├── Dockerfile.web
└── docker-compose.yml
```

---

## Getting Started

### Prerequisites

- **Node.js** 24+ (see `.nvmrc`)
- **pnpm** (`corepack enable`)

### 1. Fork & Clone

```bash
git clone https://github.com/mohdaffan01/knault.git
cd knault
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment (Optional)

Create `apps/api/.env` if you want to test AI features:

```env
AI_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
VECTOR_STORE=local
```

> **Note:** Never commit `.env` files or API keys. You can also add, switch, or remove **Groq** / **Gemini** keys inside the app under **Settings → API Key**.

---

## Running the App Locally

### Option A — Web Development Mode (2 Terminals)

```bash
# Terminal 1: Backend API (http://localhost:5000)
pnpm dev:api

# Terminal 2: Frontend Web (http://localhost:5173)
pnpm dev:web
```

### Option B — Docker (Web + API)

```bash
docker compose up --build
```

- **Web UI:** `http://localhost:8080`
- **API:** `http://localhost:5000`
- Persistent data is stored in the `api_data` Docker volume.

### Option C — Electron Desktop App (Windows, macOS, Linux)

```bash
# Run locally in Electron
pnpm dev:desktop

# Build installer for your current OS
pnpm build:desktop          # Windows (.exe)
pnpm build:desktop:mac      # macOS (.dmg & .zip) — build on macOS or GitHub Actions
pnpm build:desktop:linux    # Linux (.AppImage & .deb) — build on Linux or GitHub Actions
```

Output installers are written to `apps/desktop/release/` (local `.env` and `data/` are excluded automatically). Push a `v*` tag or run `.github/workflows/release.yml` manually to build Windows, macOS, and Linux installers together.

---

## Testing & Building

### Verify Everything (Build + Typecheck + Tests)

```bash
pnpm verify
```

### Run Tests Only

```bash
# Run all Vitest suites (api + web)
pnpm test

# Run individually
pnpm --filter @knowledge-vault/api test
pnpm --filter @knowledge-vault/web test
```

All tests run completely offline without making any AI API calls or touching production data.

### Build Code Workspaces

```bash
pnpm --filter @knowledge-vault/shared build
pnpm --filter @knowledge-vault/api build
pnpm --filter @knowledge-vault/web build
```

---

## How to Submit a Pull Request

> **Before you start:** Please comment on the issue and wait to be assigned before opening a Pull Request so multiple contributors don't duplicate the same work.

1. **Create a branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
   Use prefixes like `feat/`, `fix/`, `docs/`, or `chore/`.
2. **Keep changes focused** and follow the existing TypeScript, React, and Tailwind conventions.
3. **Verify your changes** by running `pnpm verify` (builds, typecheck, and all tests) and `pnpm --filter @knowledge-vault/web lint`.
4. **Commit with a clear message**, for example:
   ```bash
   git commit -m "feat: add keyboard shortcut hint on sidebar toggle"
   ```
5. **Push your branch** and open a Pull Request against `main` describing what changed and why (attach screenshots for UI updates).

## Reporting Bugs & Feature Requests

- Open an issue on GitHub with clear steps to reproduce, expected vs. actual behavior, and whether it occurred on **Web**, **Docker**, or **Electron Desktop**.
- Include screenshots or error logs (with any API keys removed).
