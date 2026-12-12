# 02 · Clipper: long video → captioned Instagram Reels, automatically

| | |
|---|---|
| **Client** | Own product; source videos are my channels and creators who hired me (rights cleared) |
| **My role** | Solo: product, architecture, build, ops |
| **Stack** | Python 3.12, FastAPI, SQLite, faster-whisper, Claude API, OpenCV, Pillow, ffmpeg, Instagram Graph API |
| **Status** | Full pipeline and dashboard working locally; Instagram publishing built and tested in dry-run; cloud deploy (Oracle Cloud, Mumbai) in progress |

## Problem
Turning one 40-minute talking-head video into good Reels is 2–3 hours of manual work: watch the whole thing, find moments that stand alone, cut, reframe to vertical, caption word by word, write a caption, then post on a schedule. Across 10 Instagram accounts that doesn't scale with a human editor.

## Constraints
- **Official APIs only.** Publishing goes through the Instagram Graph API; no browser bots, no proxies, so accounts don't get banned.
- **Indian-accented English and Hinglish.** Off-the-shelf language detection gets this wrong.
- **Cheap hosting.** Has to run on a free-tier or ~₹1k/month VM.
- **Human approval before anything posts.**

## Architecture
```mermaid
flowchart LR
  IN[Upload / Drive / Dropbox / YouTube link] --> ING[ingest.py]
  ING --> TR[Whisper<br/>word timestamps]
  TR --> AI[Claude<br/>pick clips + hook + caption]
  AI --> RF[OpenCV face tracking<br/>smooth 9:16 virtual camera]
  RF --> CAP[Pillow word-by-word captions]
  CAP --> R[ffmpeg encode<br/>1080×1920, loudness-normalised]
  R --> DB[(SQLite jobs + clips)]
  DB --> UI[FastAPI dashboard<br/>review · edit · approve]
  UI --> SCH[Scheduler + worker]
  SCH --> IG[Instagram Graph API<br/>10 accounts]
```

Every stage writes its output to the job folder (`transcript.json`, `clips.json`, …), so a rerun only redoes what changed. That keeps re-edits cheap and makes each stage testable on its own.

## AI integration
- **Where the model sits:** choosing *which* 25–60 second moments work as standalone clips. That's an editorial call (hook, self-contained, payoff), not something a rule can do.
- **Contract:** Claude returns a Pydantic-validated list. Each clip has `start`, `end`, `title`, `hook_text` (≤ 8 words), `caption`, `hashtags`, a 1–100 `score` and a one-line `reason`. Timestamps must line up with transcript line boundaries, so no clip starts mid-sentence.
- **Prompt design:** the system prompt is written like a brief for a senior short-form editor: open on a hook, no filler starts, must stand alone, end right after the payoff, skip sponsor reads and intros, no overlaps, and write captions in the speaker's own language (Hinglish stays Hinglish in Roman script).
- **Failure handling:** if no API credentials are present, a deterministic splitter takes over, so the rest of the pipeline (and CI) still runs. `--no-ai` forces that path for testing.
- **Human in the loop:** nothing posts until a person approves the clip in the dashboard. Captions and hooks can be edited there first.

```python
class ClipPick(BaseModel):
    start: float      # must be the start of a transcript line
    end: float        # must be the end of a transcript line
    title: str
    hook_text: str    # on-screen hook, first 3 seconds, max 8 words
    caption: str      # ends with a question or call to action
    hashtags: list[str]
    score: int        # 1–100
    reason: str       # why this moment works on its own
```

## Engineering problems I solved
| Problem | Fix |
|---|---|
| Whisper auto-detect labelled Indian-accented English as Hindi: garbled text and ~10× slower | Language is set per job, defaulting to English/Hinglish |
| Homebrew ffmpeg ships without `libass`, so subtitle burn-in failed | Captions are drawn as frames with Pillow, then composited by ffmpeg. No system dependency. |
| Instagram's resumable upload only works with Facebook Login | Serves signed, expiring `/media/` URLs from a public base URL for Instagram to fetch; the dashboard itself stays on localhost |
| OpenCV 5 dropped Haar cascades | Pinned `<5`; face tracking smoothed into a virtual camera so the crop doesn't jitter |

## Deployment
- Runs as one process: `python -m clipper serve` (dashboard + worker + scheduler).
- Target: Oracle Cloud free tier (Mumbai), with Hostinger/Contabo as fallback.
- Per-account Instagram tokens kept in an encrypted local store; `INSTAGRAM_DRY_RUN=1` simulates publishing end to end.

## Results
- **Editing time per long video:** ~2–3 h manual → [fill in: minutes of review time]
- **Output per video:** [fill in: e.g. 5–8 ready-to-post clips]
- **Accounts managed from one dashboard:** 10
- **Cost per video:** [fill in: Claude tokens + compute, e.g. ₹X]

## What I'd do next
- Learn from performance: feed each clip's Instagram insights back into the scoring prompt.
- Move the queue to a proper job runner once more than one worker is needed.
