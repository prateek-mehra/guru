# How Guru works

Two views of the same app: the high-level flow (what you see) and the low-level flow (which code runs where, and what each request carries).

## High-level design

<p align="center">
  <img src="how-it-works.svg" width="100%" alt="How Guru works: 1. you upload a paper and the browser splits it into paragraphs; 2. sarvam-105b explains a paragraph in Kanpuriya Hindi as lines to say and things to draw; 3. Bulbul voices each line and the drawings become a whiteboard sketch; 4. you watch and listen, then it moves to the next paragraph. Any time, press M to ask a doubt: Saaras turns your speech into text, sarvam-105b answers on a fresh whiteboard, and saying aage badho resumes the same sentence.">
</p>

## Low-level flow

<p align="center">
  <img src="low-level-flow.svg" width="100%" alt="Low-level flow across three columns: your browser (guru/static/app.js), Guru's server (guru/server.py) and Sarvam AI. 1. loadPdf uses pdf.js to split the PDF into paragraphs in the browser. 2. runFrom and explain POST /api/explain; call_llm sends Guru's style plus the paper to sarvam-105b, which returns a SAY/DRAW script; parse_lesson and layout.py turn it into steps of say text and SVG. 3. playSteps draws each step and speaks it through POST /api/tts, where tts picks bulbul v4-flash or v3 and returns an MP3. 4. Pressing M records a question, POST /api/stt sends it to saaras:v4 for a transcript, then ask POSTs /api/ask and the answer from sarvam-105b plays on a fresh board. 5. goAhead restores the board and resumes the same sentence from cache.">
</p>

A few details the diagram leaves out:

- **Prefetching.** While paragraph *i* plays, the browser already asks for paragraph *i+1*, and while one sentence plays it fetches the next sentence's audio. That's why there's no wait between paragraphs.
- **Cancelling.** Every playback has an id (`S.playId`). Interrupting, clicking another paragraph or pressing M bumps it, so any reply that arrives late for an old playback is ignored.
- **Errors.** `_raise_for()` in `server.py` turns Sarvam's error replies into short messages (a wrong key or a rate limit gets a plain Hindi one), and the browser shows them as the caption.
- **No API key?** Set `MOCK=1` and the server returns canned replies instead of calling Sarvam (the voice falls back to the browser's own), so the UI can be tried without a key.

## Other images here

- [`benchmarks/`](benchmarks/): the charts used in [benchmarks/README.md](../benchmarks/README.md).
