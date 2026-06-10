# Daily Concierge — Initial Architecture & Implementation Plan

> Handoff document for deeper planning in Claude Code. This is a first-pass blueprint:
> module boundaries, tech decisions with rationale, data flow, and a phased roadmap.
> It is intentionally opinionated where a default is needed and flags open questions where
> a real decision is still owed.

---

## 1. What we're building

A personal, on-device "concierge" that passively records what the user does during a
workday and turns it into useful recall the next day: an action plan, answers about what
was decided in meetings, and reminders.

**Capture surface (all local, all user-consented):**
- Keystrokes + pasted text
- Screenshots on window/app switch
- Online meeting audio (mic + system audio), transcribed locally

**Output surface:**
- On-demand Q&A over the day's activity ("what did we decide about X?")
- Scheduled recaps (next-day action plan, reminders)
- Everything toggleable per-feature

**Hard principles:**
- Local-first. No data leaves the machine unless the user explicitly points the LLM at a remote/cloud endpoint.
- Highly modular — every capture source, the storage, the transcriber, and the LLM are independently replaceable.
- Default LLM runtime is **MLX-LM** on Apple Silicon; swappable for Ollama / LM Studio / cloud behind one interface.

---

## 2. Key feasibility findings (settled in pre-planning)

These are confirmed and drive the architecture; included so Claude Code doesn't re-litigate them.

| Capability | Verdict | Mechanism | macOS permission |
|---|---|---|---|
| Global keystroke capture | Feasible | `CGEventTap` (Quartz Event Services) | Input Monitoring |
| Pasted-text detection | Feasible | Poll `NSPasteboard.changeCount`; correlate with ⌘V keydown | none (basic) |
| Screenshot on window switch | Feasible | `NSWorkspace` activation notifications + ScreenCaptureKit | Screen Recording |
| Meeting audio (both sides) | Feasible | ScreenCaptureKit per-app **system audio** (them) + AVFoundation (mic, you) | Screen Recording + Microphone |
| Local transcription | Feasible | `mlx-whisper` (or whisper.cpp) on-device | none |

**Non-obvious wins:**
- Password fields are invisible to event taps (macOS *secure input mode*) — we cannot and will not capture passwords.
- ScreenCaptureKit captures system audio natively (macOS 13+) → **no virtual audio device, no bot joining the call**.
- Mic and system audio are **separate streams** → speaker attribution (you vs. them) is nearly free, no diarization model needed for the basic case.

**Two corrections to original assumptions:**
1. **Capture cannot be containerized.** Docker on Mac is a Linux VM with no access to Screen Recording / Input Monitoring / AVFoundation. The capture layer must be a **native host process**. (User has dropped the Docker requirement — good.)
2. **The native edge wants Swift, not Python.** PyObjC bindings to ScreenCaptureKit/event taps are clunky. Use a thin Swift capture daemon; keep Python (FastAPI) for everything downstream.

---

## 3. High-level architecture

```
┌──────────────────────────────────────────────────────────────┐
│  macOS host (native, runs as the logged-in user)              │
│                                                                │
│  ┌────────────────────────────┐                               │
│  │  Capture Daemon (Swift)    │  ← owns OS permissions        │
│  │  • event tap (keys/paste)  │                               │
│  │  • window-switch watcher   │   emits events + media files  │
│  │  • screenshot grabber      │ ───────────────┐              │
│  │  • meeting audio capture   │                │              │
│  └────────────────────────────┘                │              │
│                                                 ▼              │
│                              ┌─────────────────────────────┐  │
│                              │  Backend (Python / FastAPI) │  │
│                              │  • ingestion API            │  │
│                              │  • storage (SQLite + files) │  │
│                              │  • transcription orchestr.  │  │
│                              │  • LLM gateway (pluggable)  │  │
│                              │  • recap / insight engine   │  │
│                              │  • query API                │  │
│                              └─────────────────────────────┘  │
│                                   │            │               │
│                  ┌────────────────┘            └──────────┐    │
│                  ▼                                        ▼    │
│         ┌─────────────────┐                    ┌───────────────┐
│         │ LLM Provider    │                    │ Transcriber   │
│         │ (MLX-LM default)│                    │(mlx-whisper)  │
│         └─────────────────┘                    └───────────────┘
│                                                                │
│  ┌────────────────────────────┐                               │
│  │  UI (menu-bar + local web) │ ← talks to FastAPI only       │
│  └────────────────────────────┘                               │
└──────────────────────────────────────────────────────────────┘
```

**Process topology (no Docker needed):**
- Swift capture daemon → runs as a `LaunchAgent` (or a menu-bar app during dev).
- Python backend → `uvicorn` FastAPI service, started by a LaunchAgent or manually during dev.
- MLX-LM → in-process via the `mlx-lm` Python package, or as a local OpenAI-compatible server.
- Transport between Swift and Python → localhost HTTP (POST events to FastAPI) or a unix domain socket. HTTP is simplest for dev.

---

## 4. Module breakdown

Every module sits behind an interface so it can be swapped or disabled. Suggested package layout:

### 4.1 `capture-daemon/` (Swift)
The only component that touches macOS privacy APIs. Deliberately dumb: capture, timestamp, hand off. No analysis here.

- `KeystrokeTap` — `CGEventTap`, emits `{ts, keycode, modifiers, isPaste, frontApp, windowTitle}`. Never logs secure-input fields.
- `ClipboardWatcher` — polls `changeCount`; on ⌘V correlation, attaches pasted content.
- `WindowWatcher` — `NSWorkspace` activation + AX focused-window title; the trigger source for screenshots.
- `ScreenGrabber` — ScreenCaptureKit capture on window-switch events (debounced).
- `MeetingRecorder` — starts/stops on meeting detection (see §7); writes two audio streams.
- `Emitter` — batches events, POSTs to the backend ingestion API; buffers to disk if backend is down.

### 4.2 `backend/` (Python, FastAPI)
- `ingest/` — endpoints receiving events + media from the daemon; validation, dedup, write to store.
- `storage/` — see §5. SQLite for structured events; filesystem for blobs (screenshots, audio, transcripts).
- `transcription/` — orchestrates `mlx-whisper`; chunked near-real-time; labels stream (you/them).
- `llm/` — **the pluggable LLM gateway** (see §6).
- `vision/` — sends screenshots to a vision-capable model to decide keep-vs-discard + extract structured notes.
- `insights/` — recap generation, action-plan builder, reminder extraction; runs on schedule or on demand.
- `query/` — natural-language Q&A over stored events/transcripts (retrieval + LLM).
- `config/` — central feature flags & settings (see §8).
- `api/` — the FastAPI app wiring all of the above; also serves the UI.

### 4.3 `llm-providers/` (Python, plugin pattern)
- `base.py` — `LLMProvider` protocol (`chat`, `embed`, `vision`, capability flags).
- `mlx_provider.py` — **default**, wraps `mlx-lm`.
- `openai_compat_provider.py` — covers Ollama, LM Studio, and cloud (all expose OpenAI-compatible APIs) via a base-URL config.
- Selection is config-driven; adding a provider = drop a file + register it.

### 4.4 `transcribers/` (Python, plugin pattern)
- `base.py` — `Transcriber` protocol.
- `mlx_whisper_transcriber.py` — **default** (shares the MLX runtime).
- `whisper_cpp_transcriber.py` — alternate for non-MLX setups.

### 4.5 `ui/`
- Menu-bar item (start/stop capture, status, quick toggles).
- Local web UI served by FastAPI for recaps, search, settings. Keeps the UI thin — it only calls the API.

---

## 5. Data model & storage

**Structured store: SQLite** (local, zero-config, good enough for single-user volume).

Core tables (first pass):
- `events` — `id, ts, type{key,paste,window_switch,screenshot,meeting}, app, window_title, payload_json, blob_ref`
- `screenshots` — `id, ts, path, app, window_title, kept{bool}, extracted_notes, ocr_text`
- `meetings` — `id, started, ended, app, title, participants(optional)`
- `transcript_segments` — `id, meeting_id, ts_start, ts_end, speaker{you|them}, text`
- `insights` — `id, day, type{action_plan,reminder,recap}, content, source_refs`
- `embeddings` — vector index for retrieval (sqlite-vec / faiss / chroma — decide in deeper planning).

**Blob store:** filesystem under an app-data dir; screenshots and audio referenced by path. Retention policy + encryption-at-rest are config options (see §8 / §10).

---

## 6. LLM gateway design (MLX-LM default, swappable)

Single interface, config-selected implementation. Pseudocode:

```python
class LLMProvider(Protocol):
    def chat(self, messages, **opts) -> str: ...
    def vision(self, images, prompt, **opts) -> str: ...   # optional capability
    def embed(self, texts) -> list[list[float]]: ...        # optional capability
    @property
    def capabilities(self) -> set[str]: ...                 # {"chat","vision","embed"}

# config.yaml
llm:
  provider: mlx            # mlx | openai_compat
  model: mlx-community/...
  # for openai_compat (ollama / lm studio / cloud):
  base_url: http://localhost:11434/v1
  api_key: ...
```

- **MLX provider** is the shipped default and a first-class part of the system, not an afterthought.
- Vision step (screenshot triage + note extraction) needs a vision-capable model. Flag in deeper planning whether the default MLX vision model is good enough, or whether vision routes to a separate provider/model than chat. Capability flags on the provider make this graceful.

---

## 7. Meeting pipeline (no recording dump, no bot)

1. **Detect** a meeting: frontmost app ∈ {Zoom, Meet (browser), Teams, …} + active mic, or a manual toggle. (Detection heuristics → deeper planning.)
2. **Capture** two streams: system audio (ScreenCaptureKit, per-app) = *them*; mic (AVFoundation) = *you*.
3. **Transcribe** each stream in chunks with `mlx-whisper`, near real-time, labeled by stream → cheap speaker attribution.
4. **The LLM only ever sees text.** Audio is transcribed locally and can be discarded immediately after (config: keep audio or not).
5. **Summarize incrementally** — rolling chunk summaries keep the context window small so even a small local model copes.
6. Decisions/action items extracted into `insights` with back-references to transcript segments.

Consent is handled **externally** (limited, consenting participants) per project scope — no in-app consent flow required for v1, but keep a config note documenting the assumption.

---

## 8. Configuration & toggles

Single source of truth (`config.yaml` + runtime overrides via API/UI). Everything the user can turn off:

- Per-capture-source on/off: keystrokes, clipboard, screenshots, meeting capture.
- Screenshot triage aggressiveness (keep-everything ↔ LLM-gated).
- Recap schedule (daily action plan time; enable/disable).
- Reminder generation on/off.
- LLM provider + model.
- Transcriber provider + model.
- Retention windows + whether raw blobs (screenshots/audio) are kept or deleted post-extraction.
- Encryption-at-rest on/off.

---

## 9. Scheduling & recaps

- A scheduler (APScheduler in-process, or a LaunchAgent hitting an endpoint) triggers the next-day action plan and reminders.
- Recap job: pull yesterday's events → retrieve salient screenshots/transcripts → LLM composes action plan + reminders → store as `insights` → surface in UI / notification.

---

## 10. Cross-cutting concerns

- **Permissions UX:** four separate grants (Input Monitoring, Screen Recording, Microphone, Accessibility). Build a first-run checklist that detects missing grants and deep-links to the right System Settings panes.
- **TCC + dev builds:** permission grants bind to the binary; rebuilding an unsigned daemon can reset them. Run the daemon from a stable app bundle / signed dev cert to avoid re-granting every build.
- **Privacy by construction:** secure-input fields already excluded; add app/url denylist (e.g. never capture password managers, banking sites); local-only by default.
- **Backpressure & offline:** daemon buffers to disk when the backend is down; backend processes async so capture never blocks.
- **Encryption at rest:** option to encrypt the SQLite DB + blob dir (SQLCipher / filevault-reliance — decide in deeper planning).

---

## 11. Suggested build phases

**Phase 0 — skeleton.** FastAPI backend + SQLite + LLM gateway with MLX provider; a `/health` and `/chat` endpoint proving MLX-LM runs locally. No capture yet.

**Phase 1 — passive capture.** Swift daemon: keystroke tap + clipboard + window-switch screenshots → POST to backend → stored. First-run permission checklist. Verify end-to-end on a real workday.

**Phase 2 — screenshot intelligence.** Vision triage (keep/discard) + note extraction; correlate keystrokes/paste to app via timestamp.

**Phase 3 — meetings.** ScreenCaptureKit system audio + mic capture; `mlx-whisper` chunked transcription with stream labels; decision/action extraction.

**Phase 4 — insights & recaps.** Retrieval + Q&A endpoint; scheduled next-day action plan + reminders; menu-bar + local web UI.

**Phase 5 — hardening.** Config/toggles surface, retention + encryption, provider-swap tests (Ollama/LM Studio), packaging as LaunchAgents.

---

## 12. Open questions for deeper planning

1. **Swift↔Python transport:** localhost HTTP vs unix socket vs a shared queue? (HTTP recommended to start.)
2. **Vision model:** does the default MLX vision model handle screenshot triage well, or route vision to a separate model?
3. **Retrieval stack:** sqlite-vec vs chroma vs faiss for the embedding index.
4. **Meeting detection heuristics:** app-list + mic-active vs explicit user toggle for v1.
5. **Screenshot cadence:** purely on-switch, or also time-interval fallback for long-lived windows (IDE, browser)?
6. **Packaging:** menu-bar app embedding the daemon, vs separate LaunchAgents for daemon + backend.
7. **Encryption approach:** SQLCipher vs rely on FileVault for at-rest protection.

---

## 13. Default tech stack (summary)

| Concern | Default choice | Swappable? |
|---|---|---|
| Capture layer | Swift native daemon (LaunchAgent) | — (OS-mandated) |
| Backend | Python + FastAPI + uvicorn | — |
| Structured store | SQLite | yes (interface) |
| Blob store | local filesystem | yes |
| LLM runtime | **MLX-LM** | yes → Ollama / LM Studio / cloud (OpenAI-compatible) |
| Transcription | **mlx-whisper** | yes → whisper.cpp |
| Scheduler | APScheduler / LaunchAgent | yes |
| UI | menu-bar + local FastAPI-served web | — |
| Containerization | none (native host process) | n/a |
