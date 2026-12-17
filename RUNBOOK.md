---
workflow: v1
name: Rebel Shine
type: prospect
status: MOCKED
next: 'Mockup built in site/; no pitch drafted - decide: pitch or drop'
blocker: none
last_touched: '2026-11-10'
repo: /workspace/clients/rebel_shine
deploy: —
slug: rebel_shine
---

# Rebel Shine — client record

## Context

Mockup site for Rebel Shine. Records live in this repo; the published site lives under `site/`.

## Site layout migration (2026-11-10)

Converted to the `site/` standard: site files under `site/`, records at the repo root.
No Cloudflare Pages project exists for this client yet. When one is created: set `root_dir=site`,
leave the build command blank, and deploy from this repo.
