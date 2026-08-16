# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-08-15

### Added

- **cf-hono-react-file-uploader-template** — fullstack file uploader on Cloudflare Workers: Hono API + React SPA, `POST /api/upload`, drag-and-drop UI, and ephemeral metadata previews.

## [0.1.0] - 2026-08-15 (fullstack)

### Added

- **Cloudflare Worker** fullstack app — **Hono** API + **React** SPA in one repo (`@cloudflare/vite-plugin`, `npm run dev` / `wrangler deploy`).
- **`GET /health`** — public liveness endpoint for frontend connectivity checks (`{ success, data: { status, timestamp } }`).
- **`POST /api/upload`** — multipart upload, in-memory classification, metadata, and ephemeral previews (no persistence).
- **Supported file kinds** — PNG, JPEG, plain text, JSON, PDF, ZIP (`415` for unsupported types).
- **Upload handler** — `file-type` detection and `@jsquash` WASM codecs for Worker-compatible image/text metadata (`src/api-server/uploadHandler.ts`).
- **React upload UI** — drag-and-drop dropzone, in-memory upload history (latest 10), theme toggle, API health indicator in header.
- **Upload metadata dialog** — file kind badge, size, structured metadata list with optional image/text previews.
- **Standardized JSON responses** — `{ success, data }` / `{ success: false, error }` via `src/utils/response.ts`.
- **CORS** — configurable via `ALLOWED_ORIGINS` for local dev and production frontends.
- **Request logging** and centralized error handling middleware.
- **Shared contracts** — `src/types/` (`UploadResponse`, `FileKind`, API envelopes); processing in `src/utils/`.
- **OKF bundle** — root [`index.md`](index.md), `specs/features/`, `.agents/skills/`.
- **Template init wizard** — `./scripts/init-from-template.sh` personalizes repo metadata, `wrangler.toml`, and `package.json` from `templates/`.
- **Shared repository scaffolding** — Dependabot, CODEOWNERS placeholders, issue templates, PR template, and standard markdown docs via `@open-templates/specs`.

---

## Repository documents

[README](README.md) | [INSTRUCTIONS](INSTRUCTIONS.md) | **CHANGELOG** | [CONTRIBUTING](CONTRIBUTING.md) | [SECURITY](SECURITY.md) | [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md)
