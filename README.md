<div align="center">
  <img src="src/app/icon.svg" width="48" height="48" alt="DLE logo" />
  <h1>dle</h1>
  <p>Static course archive for viewing lecture slides, lab sheets, and walkthrough videos in the browser.</p>
</div>

`dle` packages local course directories into a static Next.js site backed by a Cloudflare Worker and an R2 bucket. It converts Office documents to PDF, remuxes MP4 recordings for streaming, and serves every file over HTTP byte-range requests with no sign-in required.

## What it includes

- **In-browser viewers.** PDFs render with `pdfjs-dist`, MP4 videos stream with byte-range seeking, text and config files render inline, and binary or archive files display contents and download links.
- **Content-addressed media pipeline.** The Python ingestion script hashes source files with SHA-256, deduplicates blobs under `.dle-media/files/objects/`, and writes `src/data/catalog.json`.
- **Keyboard navigation.** Press `Cmd+K` or `Ctrl+K` anywhere in the app to search across modules, sections, and files.
- **Quarantine handling.** Flagged archives show a warning before download instead of opening inline.

## Prerequisites

- [Bun](https://bun.sh/) 1.4 or later
- Python 3
- [LibreOffice](https://www.libreoffice.org/), with `soffice` on `PATH` to convert `.pptx` and `.docx` files to PDF
- [FFmpeg](https://ffmpeg.org/), with `ffmpeg` on `PATH` for faststart MP4 remuxing
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/) authenticated with Cloudflare for R2 uploads and Worker deployment

## Configuration

Course modules and ingestion rules live in [dle.config.json](dle.config.json). Each module entry defines its `code`, `title`, `semester`, `sourceDir`, `dleUrl`, `sectionOrder`, and optional `excludeDirs`, `excludeFiles`, `quarantineFiles`, and `extractZips` rules.

> [!NOTE]
> Source directories in `dle.config.json` point to local paths on disk. Update `sourceDir` and `r2Bucket` to match your environment before running ingestion.

## Local development

Install dependencies, ingest local course files, and start both the local media server and Next.js dev server:

```bash
bun install
bun run ingest
bun run dev
```

`bun run dev` starts [scripts/media-dev.ts](scripts/media-dev.ts) on `http://localhost:3001` and `next dev` with `NEXT_PUBLIC_MEDIA_BASE=http://localhost:3001`.

> [!IMPORTANT]
> Run `bun run ingest` whenever you add or change files in a module's `sourceDir` or update `dle.config.json`.

## Deployment

Sync staged media objects to Cloudflare R2, then build the static export and deploy the Worker:

```bash
bun run upload:r2
bun run deploy
```

`bun run upload:r2` creates the bucket defined in `dle.config.json` if missing and uploads changed objects from `.dle-media/files/` while tracking uploaded sizes in `.r2-state.json`. `bun run deploy` runs `next build` to output static files to `out/` and deploys [worker/index.ts](worker/index.ts) with [wrangler.jsonc](wrangler.jsonc).

## Scripts

| Command | Action |
| --- | --- |
| `bun run ingest` | Run `scripts/ingest.py` to convert, stage, and catalog course files |
| `bun run dev` | Start the local media server on port 3001 and `next dev` |
| `bun run dev:media` | Start only the local media server |
| `bun run build` | Copy the PDF.js worker and build the static Next.js export to `out/` |
| `bun run lint` | Run Biome checks across the repository |
| `bun run format` | Format files with Biome |
| `bun run typecheck` | Run TypeScript checks for the app and `worker/tsconfig.json` |
| `bun run upload:r2` | Upload staged media objects to Cloudflare R2 |
| `bun run deploy` | Build the static site and deploy to Cloudflare Workers |

## Project structure

```text
.
├── dle.config.json       # Module definitions, source paths, and R2 bucket name
├── next.config.ts        # Static export config
├── wrangler.jsonc        # Cloudflare Worker, static assets, and R2 binding
├── scripts/
│   ├── ingest.py         # Converts Office docs, remuxes MP4s, builds catalog.json
│   ├── dev.ts            # Runs media-dev.ts and next dev together
│   ├── media-dev.ts      # Local HTTP range server for .dle-media/files
│   └── upload-r2.ts      # Incremental uploader to Cloudflare R2
├── worker/
│   └── index.ts          # Serves /files/* from R2 with byte-range support
└── src/
    ├── app/              # Next.js App Router pages for home, modules, and file views
    ├── components/       # Shell, command palette, and PDF/video/text/binary viewers
    ├── data/             # Generated catalog.json
    └── lib/              # Catalog helpers and recent-items storage
```
