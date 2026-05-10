# Dobosar — News Ingest, Curation, and Multi-Format Fanout

**Status:** Design — approved through brainstorming, awaiting implementation plan.
**Date:** 2026-05-09

## Purpose

Aggregate Serbian-language news from a wide range of sources, let a trusted team of moderators curate it, and publish each curated story (or digest, or running thread) to multiple social platforms in formats tailored to each — text posts, image cards, and short vertical videos — across Serbian Latin, Serbian Cyrillic, and English.

The audience is the Serbian diaspora: geographically distributed, generationally mixed, consuming on different platforms in different languages. The system optimizes for editorial quality (humans approve every published artifact) and breadth of distribution (one curated story can reach six platforms in three languages without re-curation).

## Scope

### In scope (MVP)

- **Ingest** from RSS, scraped sites (per-site adapters), Telegram channels, and limited social monitoring (named X accounts via official API; named IG/FB Pages we own or have authorized access to). Mixed media (text, image, video). Broader third-party social monitoring is treated as a stretch goal — see ingest layer notes.
- **AI-assisted enrichment**: per-item pre-filter, dedup, clustering, importance scoring; AI drafts of summaries and platform-specific rewrites; AI translation Serbian ↔ English; AI-generated short videos (TTS voiceover + b-roll + captions).
- **Human moderation** by a team of 5–20, mixed desktop and mobile, with auth (via Cloudflare Access), roles, an audit log, and per-story discussion.
- **Fanout to six platforms**: X, BlueSky, LinkedIn, Instagram (image post), Instagram Reels, YouTube Shorts. Languages: Serbian Latin, Serbian Cyrillic, English.
- **Four publication shapes**: simple fanout (1 story → many platforms), digests (many stories → 1 publication), multi-angle (1 cluster → many stories), threads/carousels (1 story → many ordered posts on one platform).

### Out of scope (deferred)

- Long-form YouTube video (a project of its own).
- Open community contribution / contributor reputation system (we have a closed team).
- Additional output languages beyond SR-Latin, SR-Cyrillic, EN. Easy to add later.
- Native mobile apps. PWA covers mobile use.

## Architecture

### Approach

A **staged pipeline** (`raw_items` → `clusters` → `stories` → `publications` → `posts`) orchestrated by Python workers, with **adapter interfaces only at the edges** (source ingest and platform publish). The middle (curation workflow) stays opinionated rather than plugin-shaped — it's a specific UX, not a generic kernel.

### Deployment

Single **Raspberry Pi 5 (8 GB RAM, 1 TB NVMe SSD)**, all services in **Docker Compose**, ingress via **Cloudflare Tunnel** with **Cloudflare Access** in front of the moderator UI. Nightly off-box backups to **Backblaze B2**. No public ports opened on the home network.

```
┌───────────────────────────── Pi 5 (Docker Compose) ─────────────────────────────┐
│                                                                                  │
│   [api]          FastAPI         (REST/SSE for moderator UI)                     │
│   [web]          Next.js         (responsive PWA, mobile-friendly)               │
│   [worker-ingest]                (poll source adapters)                          │
│   [worker-enrich]                (LLM filter / dedup / cluster / draft / xlate)  │
│   [worker-render-publish]        (render publications → posts; push to platforms)│
│   [postgres]                     (all persistent state)                          │
│   [redis]                        (Arq job queue, caching)                        │
│   [cloudflared]                  (outbound persistent tunnel; ingress)           │
│   [grafana, prometheus, loki]    (observability)                                 │
│   [backup]                       (cron: pg_dump + media → B2)                    │
│                                                                                  │
│   /data/media/  (volume — rendered images, videos, downloaded source media)      │
└──────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       │ outbound only (Cloudflare Tunnel)
                                       ▼
                              Cloudflare edge
                              ├─ Cloudflare Access (Google login wall on /admin)
                              ├─ TLS termination
                              ▼
                              Browsers (moderators) and the public site
```

Workers and `api` share one Python codebase but use different entrypoints. They communicate **only** via Postgres (state) and Redis (jobs); they never call each other.

**Why split workers this way:** ingest is bursty I/O (don't let a slow scrape stall enrichment); enrichment is LLM-bound (needs separate concurrency limits and budget control); render and publish share a worker because they operate on the same unit (a publication) and the heavy step (video render) is local CPU while publish is short outbound I/O — separating them would just add a queue hop. Render runs when a publication enters `ready`; publish runs at `scheduled_for` (or immediately if none). Same process, two job types.

### Constraints accepted

- **Home internet uptime is the SLA.** ISP / power outages mean downtime; acceptable for this audience. Most sources retain items long enough to be picked up on next poll after a brief outage; very-fast-moving feeds (Telegram, X) may show gaps for the duration of the outage.
- **Single concurrent video render.** The Pi 5 has no hardware H.264 encoder; ffmpeg software encode runs at ~2–4× realtime on a 30s vertical short. Adequate at normal news cadence; not adequate for backfilling 50 shorts in an hour.
- **Single device hardware risk.** Mitigated by automated off-box backups + weekly restore drills.

## Data model

Relational state in Postgres. Binary media (downloaded source media + rendered images and videos) on a local volume at `/data/media/{yyyy}/{mm}/{sha256}.{ext}`, indexed by the `media_assets` table.

### Tables

**`sources`** — one row per ingest source.
`id`, `kind` (`rss` | `scraper` | `telegram` | `social_x` | `social_ig` | `social_fb`), `name`, `config_json` (URL, channel handle, scraper module name, polling interval, filters), `enabled`, `last_polled_at`, `created_at`.

**`raw_items`** — one row per ingested artifact, before curation.
`id`, `source_id`, `external_id` (dedup within a source), `fetched_at`, `published_at`, `url`, `title`, `body_text`, `media_json`, `lang_detected`, `raw_payload_jsonb`, `cluster_id` (nullable, set by enrich), `ai_signals_json` (topic, importance, sentiment, dedup hash), `status` (`new` | `clustered` | `surfaced` | `discarded`).

**`clusters`** — first-class group of related raw items.
`id`, `topic_summary` (AI-written, editable), `importance`, `first_seen_at`, `last_updated_at`, `state` (`active` | `closed` | `archived`).

**`stories`** — atomic curated content unit, language-neutral.
`id`, `title`, `summary` (canonical text in Serbian Latin, ~3 sentences), `tags[]`, `importance` (`breaking` | `top` | `standard`), `hero_media_id`, `created_by_user_id`, `state` (`draft` | `ready` | `archived`), `created_at`, `updated_at`.

**`story_clusters(story_id, cluster_id, role)`** — many-to-many. Usually one cluster per story; synthesis pieces can pull from many.

**`publications`** — a planned output release.
`id`, `template` (`single` | `thread` | `carousel` | `digest` | `continuation`), `platform`, `language` (`sr_latin` | `sr_cyrillic` | `en`), `state` (`draft` | `ready` | `scheduled` | `publishing` | `published` | `failed`), `scheduled_for`, `parent_publication_id` (continuations and pointer-posts), `created_by_user_id`, `notes`, `cost_cents`.

**`publication_stories(publication_id, story_id, position, role)`** — ordered join. `role` ∈ {`lead`, `supporting`, `callout`}. Single/thread/carousel publications usually have one row; digests have many.

**`posts`** — actual on-platform artifact.
`id`, `publication_id`, `sequence_number` (0 for single; 0..N for thread tweets / carousel slides), `text_body`, `media_asset_id`, `external_post_id` (set after successful API call), `posted_at`, `error_log`.

**`events`** — append-only audit log.
`id`, `actor_user_id` (or `system` / worker name), `action` (`ingested` | `clustered` | `surfaced` | `summarized` | `translated` | `approved` | `rejected` | `scheduled` | `posted` | `failed`), `subject_type` + `subject_id`, `payload_json`, `at`. **Never updated, never deleted.** Forensic trail and "why is this story worded this way" debug tool.

**`users`** — moderators. `id`, `email`, `display_name`, `roles[]` (`moderator` | `editor` | `admin`), `notification_prefs`. Identities mirrored from Cloudflare Access via `Cf-Access-Authenticated-User-Email`.

**`story_comments`** — discussion threads on a story. `id`, `story_id`, `author_user_id`, `body`, `at`. @-mentions trigger web push.

**`media_assets`** — `id`, `path`, `mime`, `width`, `height`, `duration_s`, `sha256`, `created_at`. Dedup by hash.

**`platform_credentials`** — `id`, `platform`, `account_label`, `tokens_jsonb` (encrypted at rest with a key from env), `obtained_at`, `expires_at`.

### Design notes

- **`stories.summary` is the canonical text.** All renderings derive from it. Re-rendering is idempotent — edit canonical text and downstream regenerates cleanly.
- **Language is a property of the publication, not the story.** The same story produces three publications for three languages.
- **No event sourcing.** `events` is just an append-only audit log; current state lives in normal tables.

### Lifecycle

```
   raw_items ─cluster─► clusters ─spawn─► stories ─compose─► publications ─render─► posts ─push─► platform
                       (AI)      (mod)   (mod)    (mod)     (worker)             (worker)

   stories: draft ──► ready ──► archived
   publications: draft ──► ready ──► scheduled ──► publishing ──► published | failed
```

A story in `ready` may participate in many publications across time (today's fanout, next week's digest, year-end roundup).

## Ingest layer

### Source adapter interface

The only deliberately generic interface in the system:

```python
class SourceAdapter(Protocol):
    kind: str  # "rss", "scraper:n1.rs", "telegram", "social_x"
    async def poll(self, source: Source, since: datetime) -> AsyncIterator[RawItemDraft]:
        ...
```

`RawItemDraft` is a dataclass with the fields needed to insert into `raw_items`. Adapters never touch the DB; the ingest worker writes their output. Adapters are testable in isolation (mock HTTP, assert yielded items).

### Adapters at MVP

| Adapter | Library | Notes |
|---|---|---|
| `rss` | `feedparser` + `httpx` | Generic; one adapter handles all RSS sources via per-source config (URL, etag, last-modified). |
| `scraper:<site>` | `httpx` + `selectolax` + `trafilatura` | One Python module per site (~50 lines). Common base class for retry/UA/rate-limit. |
| `telegram` | `telethon` (MTProto) or `python-telegram-bot` | Watches public channels; supports media download. |
| `social_x` | `tweepy` (paid X API) **or** nitter-RSS bridge as a free fallback | Start with the cheaper path; flag for upgrade if it becomes flaky. |
| `social_ig` / `social_fb` | Meta Graph API for owned accounts only | Monitoring third-party IG/FB at scale is hard and ToS-risky. **Recommend deferring or scoping to owned Pages.** |

### Polling

Arq cron jobs, one per source, interval from `sources.config_json`. RSS at 5–15 min; Telegram at 1–5 min; scrapers at 15–60 min.

### Dedup + cluster (the "enrich" worker)

When a `raw_item` lands, an enrich job:

1. Compute a content hash → drop exact dupes.
2. Call Claude (with prompt caching on the recent-items context) with the new item + recent items (last 24h) → returns `{topic_tags, importance_score, cluster_with_id_or_new}`.
3. Set `raw_items.cluster_id` and `ai_signals_json`; flip `status` to `clustered` or `surfaced` (the latter if importance crosses a threshold and the cluster is new — surface to moderators immediately).

### Cost discipline at the edge

- **Per-source daily item cap** (`max_items_per_day`) — hard stop on a runaway feed; new items past the cap are dropped with a logged event.
- **Per-day total LLM-spend cap** — enrich worker checks before each call. If exceeded: skip the AI step, leave the item as `new` (queued for retry tomorrow), surface a banner in the moderator UI. Render worker behaves the same.
- **Per-day per-platform publish cap** — sanity guard against runaway publication; admin alert + pause when hit.
- **Per-publication hard cost ceiling** (e.g. one short ≤ $0.50 in TTS+LLM). If a render is projected to exceed it, the render fails with `error_log = "cost ceiling"` and surfaces in the Failures panel for editor override.
- **Claude prompt caching** enabled on the enrich call (the "recent items" context dominates tokens).

## Moderation UX

Next.js (App Router), responsive, PWA-installable, dark-mode default. State from FastAPI via REST + Server-Sent Events for live queue updates. Auth handled by Cloudflare Access at the edge; the app reads identity from `Cf-Access-Authenticated-User-Email`.

### Screens

**Queue** — landing page with four lanes:

```
┌─ CLUSTERS ───────┬─ NEEDS REVIEW ─────┬─ IN PROGRESS ────┬─ READY / SCHEDULED ┐
│ Active clusters, │ Surfaced raw items │ Stories claimed  │ Stories with one+  │
│ sorted by        │ awaiting story     │ by a moderator   │ publication in     │
│ importance.      │ creation.          │ (state='draft'). │ ready or scheduled.│
│ Spawn story      │                    │                  │                    │
│ from any cluster.│                    │                  │                    │
└──────────────────┴────────────────────┴──────────────────┴────────────────────┘
```

Live updates via SSE: new items slide in, claims grey out cards. Claim is atomic. Filters: source, importance, tag, language, age. Keyboard shortcuts on desktop (`j/k`, `c`, `/`); large tap targets and swipe gestures on mobile.

**Story editor** — two pane (desktop) / tabs (mobile).

- **Left:** canonical story — `title`, `summary`, `tags`, `importance`, `hero_media`. AI assist bar at top: "Draft summary from sources," "Tighten," "Make more neutral," "Expand."
- **Right:** **Sources pane** — collapsible cards for every `raw_item` in the cluster, with one-click "use this image as hero" / "quote this passage."
- **Publications tab** — list of planned publications for this story; "+ New publication" opens the publication composer.

**Publication composer** — pick template → platform → language. For `thread`/`carousel`, ordered slots with per-slot text and an "AI split into thread" button. For `continuation`, pick parent publication; conversation context shown above. Schedule, notes, save → `draft`. Approve to move to `ready`.

**Digest composer** — pick N stories from a searchable list (filter by cluster, tag, date), drag to order, assign roles, pick a template, then platform/language. From there it's a regular publication.

**Cluster detail** — all raw items in the cluster, all stories spawned from it, all publications descended from those stories. Useful for "what have we said about X?"

**Activity log** — tail of `events`, filterable by user / story / publication / action. Read-only.

### Roles

- `moderator` — claim, edit, approve, schedule own work.
- `editor` — also: edit/unclaim others' drafts, override schedules, force-republish.
- `admin` — also: source config, AI/cost settings, user role changes, retry/abort `publishing` items, manage `platform_credentials`.

### Mobile affordances

Bottom-sheet AI-assist actions instead of top bar; swipe-to-claim / swipe-to-reject in queue. Complex story editing remains a desktop activity; mobile is for triage, quick approvals, and reviewing.

## Render and publish

The render worker consumes jobs of shape `(publication_id)` and produces 1..N `posts` rows depending on template:

- `single` → 1 post.
- `thread` / `carousel` → N ordered posts.
- `digest` → 1 post (or N if itself a thread on X).
- `continuation` → 1 post; publish step also fetches `parent_publication.posts[0].external_post_id` to post as a reply.

### Per-language transformation

- `sr_latin` → identity (canonical text).
- `sr_cyrillic` → `cyrtranslit` library, deterministic, no LLM cost.
- `en` → Claude, prompt-cached on a stable diaspora-register style guide.

### Per-platform transformation

| Platform | Output | Notes |
|---|---|---|
| `x` | ≤280 char text + 1–4 images optional + thread if needed | Auto-thread split on sentence boundaries when over limit. |
| `bluesky` | ≤300 char text + images | `atproto` SDK. |
| `linkedin` | ≤3000 char post + 1 image, professional register | Different prompt: more context, less shouty. |
| `instagram_post` | 1080×1350 image (story card template) + caption ≤2200 char + hashtags | Image rendered with **Pillow** from a small set of templates; supports Cyrillic via bundled fonts. |
| `instagram_reel` | 1080×1920 vertical MP4, 20–45s + caption | See video pipeline below. |
| `youtube_shorts` | Same MP4 as IG reel + title + description | Reuses the rendered video asset. |

### Image template engine

4–6 hand-designed templates (`templates/cards/*.json`) describing layout. Pillow renders the headline (auto-shrink to fit), wraps source image, applies brand bar. Live-preview in the moderator UI by calling `/api/render/preview/<publication_id>`.

### Short-video pipeline

1. **Script** — Claude generates a ~120-word voiceover script from the publication's text, tuned for spoken delivery, with `<break/>` markers.
2. **TTS** — ElevenLabs API (Serbian voice or English voice depending on language) → MP3. Cached by hash of script + voice.
3. **Visuals** — slot hero image and any cluster media into a Python-driven ffmpeg pipeline (xfade, zoompan). Cuts every 4–6 seconds.
4. **Captions** — auto-generated from the script (already exists) → burned via `ffmpeg drawtext` with Cyrillic-capable font.
5. **Compose** — `ffmpeg` mux: background video + voiceover + captions + brand intro/outro (~1s each). Output `1080x1920 H.264 yuv420p`, ~3–5 MB for 30s.
6. **Store** in `media_assets`; reference from the relevant `posts` row.
7. **Concurrency = 1** (Arq worker setting).

### Publish worker

```python
class Publisher(Protocol):
    platform: str
    async def publish(self, post: Post, asset: MediaAsset | None, *, reply_to: str | None = None) -> PublishResult: ...
    async def publish_thread(self, posts: list[Post]) -> list[PublishResult]: ...
```

- `x`, `bluesky` — implement `publish_thread`.
- `instagram_post`, `instagram_reel`, `youtube_shorts` — single `publish`, IG carousel uses container API.
- `linkedin` — single `publish`.

OAuth tokens stored encrypted in `platform_credentials`. One-time admin-UI flow per platform to obtain.

### Rate limiting and retries

Each publisher has a token-bucket limit matching the platform's published limits. Failed publishes set `posts.error_log` and surface in admin "Failures" panel. Up to 3 immediate retries with exponential backoff; no silent retry beyond that.

### Scheduling

If `publications.scheduled_for` is set, the orchestrator waits and enqueues the publish job at that time. Per-platform jitter (a few seconds) avoids bot-like simultaneity.

## Errors, observability, ops

### Failure model

Every async job is a discrete Arq task with bounded retries (3, exponential backoff). Final failure writes to the relevant row's `error_log` and appends an `events` row. **No silent retries beyond policy.**

### Failure surfaces

A persistent admin "Failures" panel groups failed jobs by stage (ingest source, enrich, render, publish). Each entry has the row, error, timestamp, and a "Retry" button. Top-bar badge shows count.

### Logs

Structured JSON logs from every process to stdout → captured by Docker → tailed via `docker compose logs`. For archival/search, **Grafana Loki** running on the Pi (lightweight, ~50MB RAM) with 30-day retention.

### Metrics

Prometheus client in FastAPI and each worker; scraped by a Prometheus container; rendered in **Grafana**. Dashboards: items ingested per source per hour; enrich/render/publish queue depths; publish success rate per platform; LLM tokens/day; cost vs cap; Pi CPU/RAM/disk.

### Alerts

- **In-UI banner** for moderators: budget cap hit, source repeatedly failing, publish failures pending > N.
- **Push notification to admins** (web push via PWA) for: enrich queue depth > threshold, publish failure rate > 10% in last hour, disk > 85%, Pi unreachable from outside (via Cloudflare healthcheck pinging `/health` every minute → email admin on miss).

### Backups

Cron-driven nightly job in a `backup` container:

- `pg_dump --format=custom` → upload to Backblaze B2, versioned, 30 daily + 12 monthly.
- `tar` of `/data/media` → `restic` (deduped, encrypted) → B2.
- **Weekly automated restore drill** — pull last night's dump into a throwaway Postgres container, run `SELECT count(*) FROM stories` smoke check, alert if it fails. Untested backups = no backups.

### Health checks

Each container has a `HEALTHCHECK` directive (used by Docker for restart-on-unhealthy). `api` exposes `/health` (DB + Redis ping); `cloudflared` routes a public path to it; a Cloudflare healthcheck pings every minute and emails admins on consecutive misses.

## Testing strategy

Every external dependency has a fake. Real APIs only get called in a small opt-in tier.

| Layer | What | When | Tooling |
|---|---|---|---|
| Unit | Pure functions: transliteration, prompt assembly, char-count splitters, image template renderer, AI signal parsing | Every commit | `pytest` |
| Component | Source adapters with recorded HTTP fixtures; publishers against fake platform clients; render worker producing real JPEG/MP4 into tmp and asserting properties | Every commit | `pytest` + `vcrpy`; ffmpeg used for real |
| Integration (in-repo) | Full pipeline against real Postgres + Redis + ffmpeg; **fake** Claude / ElevenLabs / X / BlueSky / etc. via one in-process fake-services module | Every commit + nightly | `pytest-docker` |
| End-to-end (live) | Same flow against real external APIs but only for a sandbox source and private "test channel" outputs | Manual / nightly cron | `@pytest.mark.live`, opt-in |
| Frontend | React component tests for queue card, story editor, publication composer; Playwright E2E for claim → edit → approve → schedule → publish | Every commit (component); nightly (E2E) | `vitest` + `@testing-library`; `playwright` |
| Visual regression | Snapshot rendered IG cards across template × language; flag pixel drift | When template code changes | `pytest-regressions` with image diff |

### Critical-path tests

1. Cluster a synthetic batch of 5 raw items → spawn story → render single fanout to all 6 platforms → assert all `posts` reach `posted` state with mock external IDs.
2. Compose a digest from 3 stories → render thread on X → assert N posts created with sequential reply-to chain.
3. Cost-cap regression: configure $0 budget → enrich worker pauses → admin banner appears.
4. Backup restore drill — runs as part of CI weekly.

## Open questions for implementation planning

These are not blockers for design approval; the implementation plan should resolve them.

1. **Claude model selection per role** — Opus for enrich/cluster, Haiku for cheap drafts? Decide during plan.
2. **TTS voice selection** — which ElevenLabs Serbian voice (and English voice) sounds best for news. Pick during early implementation.
3. **Initial source list** — concrete list of Serbian outlets to ingest from at MVP launch (~10–20 sources is a reasonable first target).
4. **Brand templates** — visual design of the IG card templates and short-video brand intro/outro. Needs a design pass.
5. **Backup offsite location** — Backblaze B2 vs. alternative; account setup.
6. **Cloudflare Tunnel + Access setup** — domain, identity provider configuration.

## Glossary

- **Cluster** — a group of related raw items representing one real-world event/topic, identified by AI.
- **Story** — a moderator-curated, language-neutral content atom; canonical text in Serbian Latin.
- **Publication** — a planned content release with a specific template, platform, language, and schedule.
- **Post** — the actual on-platform artifact produced by a publication (1..N posts per publication).
- **Rendering** — the act of producing posts from a publication; not a noun in the new model.
- **Variant** — informal: a (publication × language × platform) combination.
