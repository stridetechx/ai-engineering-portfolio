# 02 · Clipper: long video → captioned Instagram Reels, automatically

| | |
|---|---|
| **What it is** | My own product: turns one long talking-head video into ready-to-post vertical Reels and schedules them across Instagram accounts |
| **My role** | Solo: product, architecture, build |
| **Stack** | Python 3.12, FastAPI, SQLite, faster-whisper, Claude API, OpenCV, Pillow, ffmpeg, Instagram Graph API |
| **Status** | **In development.** The pipeline and dashboard work end to end on my machine. Instagram publishing is built and tested in dry-run mode. Claude clip selection and cloud deploy are next. |

## Problem
Cutting a long video into good Reels is hours of manual editing. You watch the whole thing, find the moments that stand alone, cut them, reframe them to vertical, add word-by-word captions, write a caption and hashtags, and then post on a schedule. Across 10 Instagram accounts, that doesn't scale with a human editor.

## How it works, in screenshots

**1. Add a video.** Upload a file or paste a Google Drive, Dropbox or YouTube link. Choose the spoken language, how many clips you want, and the clip length.

![Add a video form](assets/clipper-1-add-video.png)

**2. Clipper does the editing.** It transcribes the video with word timestamps, picks the moments, follows the speaker's face to crop to 9:16, burns in a hook and word-by-word captions with the current word highlighted, and renders each clip at Instagram spec.

![Generated clips: vertical crop with hook text and word-by-word captions](assets/clipper-2-clips.png)

**3. Review, then approve.** Every clip waits for a human. You can edit the caption and hashtags, pick an Instagram account (or leave it to auto-assign), and approve or reject. Approved clips go into the posting schedule.

<img src="assets/clipper-3-review.png" alt="Clip review card with caption, hashtags, account and Approve / Reject" width="320">

> These screenshots are from a test run on a cricket coaching video. That run used the **fallback splitter**, because no Claude key was set on this machine yet: clips were cut evenly and the captions are raw transcript. With Claude enabled, the same screens show picked moments, written hooks, captions and hashtags (see *AI integration* below).

## Architecture
```mermaid
flowchart LR
  IN[Upload / Drive / Dropbox / YouTube link] --> ING[ingest]
  ING --> TR[Whisper<br/>word timestamps]
  TR --> AI[Claude<br/>pick clips + hook + caption]
  AI --> RF[OpenCV face tracking<br/>smooth 9:16 virtual camera]
  RF --> CAP[Pillow word-by-word captions]
  CAP --> R[ffmpeg encode<br/>1080×1920, loudness-normalised]
  R --> DB[(SQLite jobs + clips)]
  DB --> UI[FastAPI dashboard<br/>review · edit · approve]
  UI --> SCH[Scheduler + worker]
  SCH --> IG[Instagram Graph API]
```

Every stage saves its output in the job folder (`transcript.json`, `clips.json`, …), so a rerun only redoes what changed. That keeps re-edits cheap and lets each stage be tested on its own.

## AI integration
- **Where the model sits:** choosing *which* 20–60 second moments work as standalone clips. That's an editorial call (a hook, it stands on its own, it pays off), not something a rule can do.
- **Contract:** Claude returns a Pydantic-validated list. Each clip has `start`, `end`, `title`, `hook_text` (≤ 8 words), `caption`, `hashtags`, a 1–100 `score` and a one-line `reason`. Timestamps must line up with transcript line boundaries, so no clip starts mid-sentence.
- **Prompt:** written like a brief for a senior short-form editor. Open on a hook, no filler starts, must stand alone, end right after the payoff, skip sponsor reads and intros, no overlaps, and write in the speaker's own language (Hinglish stays Hinglish, in Roman script).
- **Fallback:** without API credentials, a deterministic splitter takes over, so the rest of the pipeline still runs and can be tested. That's what produced the screenshots above.
- **Human in the loop:** nothing posts until someone approves it in the dashboard.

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
| Whisper auto-detect labelled Indian-accented English as Hindi: garbled text and ~10× slower | Language is set per job, defaulting to "English or Hinglish" (the dropdown in step 1) |
| Homebrew ffmpeg ships without `libass`, so subtitle burn-in failed | Captions are drawn as frames with Pillow, then composited by ffmpeg. No system dependency. |
| Instagram's resumable upload only works with Facebook Login | Serves signed, expiring media URLs from a public base URL for Instagram to fetch; the dashboard itself stays on localhost |
| OpenCV 5 dropped Haar cascades | Pinned `<5`; face positions smoothed into a virtual camera so the crop doesn't jitter |

## Publishing (built, in dry-run)
- Official Instagram API only: no browser bots, no proxies, so accounts stay safe.
- Each account has its own posting times. Approved clips are spread across accounts automatically.
- `INSTAGRAM_DRY_RUN=1` runs the whole publish flow without posting.

## What's next
1. Turn on Claude clip selection and compare it against the fallback on real videos
2. Deploy to a small cloud VM (Oracle Cloud free tier, Mumbai) with dashboard login
3. Connect the first Instagram accounts and post for real
4. Feed each clip's Instagram insights back into the selection prompt
