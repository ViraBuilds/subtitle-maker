# Browser Subtitle Maker

A free, offline-ready, browser-only subtitle maker and 9:16 caption previewer built with vanilla HTML, CSS, and JavaScript.

**Live demo:** https://virabuilds.github.io/subtitle-maker/

![Live demo render](https://api.microlink.io?url=https%3A%2F%2Fvirabuilds.github.io%2Fsubtitle-maker%2F&screenshot=true&meta=false&embed=screenshot.url)

## Who It Is For

Short-form creators, editors, and educators who want fast SRT, WebVTT, or styled ASS subtitle files without subscriptions or paywalls—an alternative to tools such as Captions Max ($29.99/mo, with zero AI credits on its free plan) or CapCut (where auto-captions sit behind Pro).

## Features

- **Transcript & subtitle input:** Paste plain text, load a clearly labelled fictional sample script, or upload/paste existing `.srt` or `.vtt` files.
- **Smart auto-splitting & timing:** Splits transcripts by sentence with configurable max characters/words per cue, start offset, and timing by words-per-minute (WPM) or total duration.
- **Cue editor & validation:** Edit start/end times and text inline, add/duplicate/delete cues, bulk-shift all timings (+/- seconds), and spot overlaps, `end <= start`, lines over 42 characters, or rates above 20 chars/sec.
- **9:16 phone-frame preview:** Play/pause simulation, scrubber seek, click-a-cue seeking, and style controls (font size, text colour, highlight background, top/centre/bottom alignment, bold).
- **Exports & projects:** Download `.srt`, `.vtt`, and styled `.ass` (`PlayRes 1080x1920`), copy SRT to clipboard, autosave to `localStorage`, and export/import project JSON.
- **Optional BYO Groq Whisper:** Transcribe uploaded audio using your own Groq API key (`whisper-large-v3-turbo`, `verbose_json`). Key stays in browser memory only and is sent solely to `https://api.groq.com/openai/v1/audio/transcriptions`.

## How to Use

1. Open `index.html` locally in any modern browser or visit the live demo.
2. Paste a plain transcript (or click *Fictional Sample*), then click *Auto-Split* — or paste/upload an `.srt`/`.vtt` file and click *Parse*.
3. Optionally open the BYO Groq section, enter your own key, pick an audio/video file, and transcribe.
4. Refine cues in the table, preview timing and styling in the 9:16 frame, and export *SRT*, *VTT*, or *ASS*.

## Honest Limits

- **Transcript required without a key:** Without your own Groq API key, you bring your own transcript or subtitle file.
- **Not a video editor:** This tool does not render video or burn/hardcode captions into video files; export `.srt`, `.vtt`, or `.ass` for your video editor.
- **BYO Groq transcription:** Untested by us; functionality depends on your own API key, browser network access, and Groq's current account limits, with no verified or claimed free allowances.

## Tech

Vanilla HTML5, CSS3, and ES6+ JavaScript. Zero build step, zero frameworks, zero CDNs, works completely offline (except optional user-triggered Groq API calls).

## Provenance

Built with AI assistance (GLM-5.3 Flash on chat.z.ai for the original build; published code regenerated via Google AI Studio Gemini after chat.z.ai quota was exhausted).

## Donate

If this free tool saves you time, tips are appreciated:

- **TON:** `UQAdlJHWw-2wkhmYEQDVb-bfsNdwKEFfF5T4MtuBSw5GJrdD`
- **EVM:** `0xf38cAF0757B611fD625cA2c392b24D79025D62c9`

## License

MIT — see [LICENSE](LICENSE).
