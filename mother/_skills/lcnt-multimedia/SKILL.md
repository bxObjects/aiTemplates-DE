---
name: lcnt-multimedia
description: Use when working on the multimedia side of an LCNT (Libre CoNtenT) presentation — choosing per frame whether Reveal shows the Beamer frame as an image or as native HTML (the `b:lcnt:pres:frame/*` dblocks, `disposition.gened`), recorded-talk projects that combine the slides with narration audio, assembled/captioned video, and `.vtt` subtitles. Also narration audio by text-to-speech (Piper) beside the author's recordings, with `audio/audioProc.spcs` (`ttsGenerate`, `audioSelect`, `ttsClean`), and Reveal frames that show broken images (`beamerDerivedFullBuild`). Also audio spans: a music or narration track played across several slides (`:audioSpan`, `:audioSpanSrc`, `audioSpans.hva`, the RevealAudioSpanSlides plugin), and silences for slides without narration (`silence <ms>`, `audioSelect sil-<ms>`). Covers the MmUnite flow (`lcntProc.sh -i mmUniteStart`, `mmUnite.sh`, the `audio/` and `video/` panels), `.vtt` captions of a video from what was said (Whisper: `captionTranscribe`, `captionVtt`, `captionEmbed`; aeneas for older documents), and the audio/video asset conventions. For building the slide deck itself see lcnt-build-and-release.
---

# LCNT Multimedia (MmUnite)

Beyond PDF/HTML/Reveal, an LCNT presentation can be a **multimedia** artifact: the slides plus
synchronized narration audio, an assembled/captioned video, and subtitle tracks. This machinery is
called **MmUnite** ("multimedia unite"). It is optional — only recorded-talk projects (e.g. an
EmacsConf presentation) carry `audio/`, `video/`, and `qAndA-video/` trees.

## Frame dispositions: Beamer image or native HTML, per frame

Beamer is the master. The Reveal deck serves two uses:

1. **Recorded talk.** Reveal auto-plays each frame with its voice-over (`\frameaudio`, the
   reveal.js audio-slideshow plugin) while OBS records the screen; the result is the video (YouTube
   etc.). Only the look of each slide matters, and no HTML is as good as Beamer, so these frames are
   images of the Beamer PDF.
2. **Reveal in a browser.** Each frame chooses image or native HTML (HeVeA from the same LaTeX).

The choice is the frame dblock in `body*.tex` (`%%%#+BEGIN: b:lcnt:pres:<type> ... :label "<name>"`):

| Dblock                      | In Reveal                                                        |
|-----------------------------|------------------------------------------------------------------|
| `frame/derivedImage`        | the Beamer frame's image                                         |
| `frame/derivedVideo`        | a video standing for the frame                                   |
| `frame:begin/{blank,plain,regular}` | native HTML of the frame (HeVeA)                         |
| `frame/insertDerivedImage`  | the image of the frame named by `:derivedLabel` (raw HTML)       |
| `frame/insertDerivedVideo`  | the video of the frame named by `:derivedLabel`                  |

**The image-then-HTML pair.** Where links must be clickable, an `insertDerivedImage` (or
`insertDerivedVideo`) frame shows the Beamer image of the next frame, and the next frame, a
`frame:begin/plain` with the same title and its `:label` equal to that `:derivedLabel`, gives the
same content as native HTML ("And here are the same links as a native Reveal slide"). The video keeps
Beamer's looks; the deck keeps working links. Example: `obtainingSourcesInsert` then
`obtainingSources` in the EmacsConf25 presentation. The insert frame also leaves a placeholder page
("Reveal Image Insertion Of ...") in the Beamer PDF; Reveal and the video do not show it.

**Part-opening frames.** A `\part` dblock (`bx:dblock:lcnt:latex-part`) alone makes no slide in
Beamer. To show the audience a new part, follow it with a `frame/derivedImage` labelled
`part_<name>`, with `:beamer ""` (a non-plain frame, so the headline shows) and `\tableofcontents`
as its body: it lists that part's sections. Example: `part_polyexistentialsBook` in EmacsConf25.

So "slides as images" is a per-frame choice with HTML available, not a loss of links or text; do not
present it as a weakness of the model.

**How the images are made** (a build whose `results` include `disposition`, or
`lcntProc.sh -i beamerDerivedFullBuild`):
1. `beamerExternalExtensions.py -i latexSrcToDispositionUpdate ./presentationEnFa.pdf` (needs
   `PyPDF4`) reads the `.snm` and writes `disposition.gened/slideN/value` = the frame's label.
2. `beamerPdfPages.cs -i updatePages ./presentationEnFa.pdf` cuts each page (`pdftk`) into
   `disposition.gened/<label>/slide.pdf` and renders `slide-1.png` (`pdftoppm -r 600`), the file the
   Reveal frames reference.
The build runs step 2 with `lpDo`, so a failure there is silent: the deck then has broken images.
Check `ls disposition.gened/*/slide-1.png | wc -l` after a build.

**A Reveal build alone does not make them.** A `pres-reveal` build spec whose `results` is just
`html` only builds the HTML; `revealJsBase/` links `disposition.gened` from the document. The images
come from `lcntProc.sh -i beamerDerivedFullBuild` (clean, PDF, steps 1 and 2, then `lcntBuild cur`),
or from a build whose `results` lists `disposition` before `html`. `disposition.gened/` is not in git,
a fresh clone has none, and `lcntProc.sh -i fullClean ForGit` deletes it (a plain `fullClean` does not).
So when the Reveal deck shows broken images, run `beamerDerivedFullBuild`; also after editing frames,
since the images are of the last PDF. (Found 2026-11-17, EmacsConf26.)

If the images are there but one frame's is broken, compare the `label=` of its `\begin{frame}[...]`
with its dblock's `:label` (and `ls disposition.gened`): an edit inside the dblock body renames the
frame's image and audio, and an `insertDerivedImage` that names the old label shows nothing, while the
PDF looks fine (2026-12-02: `label=TheretwoParts`). Restore it, rebuild, then
`audio/audioProc.spcs -i audioOrphans --clean=tts`.

**A video for a frame.** Change the frame dblock's type from `frame/derivedImage` to
`frame/derivedVideo` (only that word of the header) and regenerate with `bx-dblock`. Reveal then plays
`video/derived-<label>.mp4` instead of the frame (its sound replaces the voice-over: the tts is still
made, not played); the PDF keeps the frame. `revealJsBase/video` links `../video`. A placeholder:
`ffmpeg -f lavfi -i color=c=0x1a1a40:s=1280x720:d=5:r=10 -f lavfi -i anullsrc=r=48000:cl=mono -t 5 -vf drawtext=fontfile=<ttf>:textfile=<txt>:fontcolor=white:fontsize=40:x=(w-text_w)/2:y=(h-text_h)/2 -c:v libx264 -crf 30 -pix_fmt yuv420p -c:a aac -shortest derived-<label>.mp4`
(about 25 KB; the silent track lets Reveal move on). `video/.gitignore` keeps `*.mp4` out of git; a
`<label>.txt` beside each says what it shows. A release does not carry the videos yet (a link).

## Narration audio: text-to-speech and recordings (`audio/audioProc.spcs`)

A frame's narration is its `\pnote`; Reveal plays `audio/<label>.mp3` (`\frameaudio` becomes
`data-audio-src`). The tool is bisos.lcnt's `audio/audioProc.spcs`; it replaces the Bash
`audio/mmUniteAudio.sh` (seed `seedAudioProc.sh`), now obsolete. The build runs it:
`lcntProc.sh -i beamerDerivedFullBuild` calls `vis_audioBuild` after the frame images, wherever
`audio/audioProc.spcs` is planted, so on a new system that one command gives the narrated deck.

```bash
lcntAudio-seed.cs -i audioPlant .      # audio/audioProc.spcs, .gitignore, ttsLexicon
cd audio
./audioProc.spcs -i audioBuild         # all of it, incrementally; last line "audioBuild: ok|fail ..."
./audioProc.spcs -i narrationList      # deck frames, words, estimated time; source labels not in the deck
./audioProc.spcs -i narrationsExtract  # <label>.narr and narrations.txt, for a tele-prompter
./audioProc.spcs -i recordCmnds        # the recordFrame command of each frame, with its state
./audioProc.spcs -i recordFrame <label> # silent rec-<label>.mp3 if none, the .narr path, opens Audacity
./audioProc.spcs -i audioSelect tts <label>   # switch one frame; audioSelect rec: recordings everywhere
./audioProc.spcs -i audioReport        # what plays per frame, stale, recording format, total time
./audioProc.spcs -i audioClean         # all that audioBuild makes again (ttsClean: the tts only)
./audioProc.spcs -i audioOrphans       # files of labels no longer in the deck; --clean=tts deletes their tts
./audioProc.spcs -i recImport          # once, for a document of mmUniteAudio.sh: <label>.wav into rec-
```

- *The frames are the deck's*: `../disposition.gened/slideN/value`, in order, each label once (what
  `beamerExternalExtensions.py` read from the Beamer `.snm`). The narration is the source's `\pnote`,
  matched by label; a deck frame with no `\pnote` is listed "no narration", a source label not in the
  deck is skipped and listed. No `disposition.gened`: the tool stops and names `beamerDerivedFullBuild`.
- Two sources: `rec-<label>.{mp3,textHash,length}` (the recording; the mp3 is the original, exported once
  from Audacity at 192 kbps CBR, 48 kHz, mono; there is no `.wav`) and `tts-<label>.{mp3,length,textHash}`.
  What plays, `<label>.mp3` and `<label>.length`, are relative links to one of them.
- *Recording* (`recordFrame <label>`, any frame, any order): it makes `rec-<label>.mp3` as 0.5 s of
  silence in the recording format when there is none, prints the `.narr` path, presets Audacity's export
  (`audacity.cfg`: MP3, constant 192 kbps, into this `audio/`; only when no Audacity runs, since Audacity
  writes the file on quitting) and opens the mp3. In Audacity: `R` records after the silence, `Space`
  stops, `Ctrl+Shift+E`, Enter, Yes (replace), close without saving. Mono and 48 kHz come from the
  placeholder. A placeholder (1.1 s or less) gets no `.length`, so nothing plays it; `audioBuild`
  finalizes and selects the real ones. Audacity is one instance: a second `recordFrame` opens another
  window and returns; nothing waits for the recording. Tested with Audacity 3.7 under Xvfb (xdotool
  clicks; keys need a window manager): the export dialog showed the preset, a generated tone went through.
- `.length` is a file parameter: a directory with `value` (milliseconds) and `_tree_`, as
  `fileParamManage.py` writes it; the Impressive path reads it the same way.
- A recording's `.textHash` is `<narrationHash> mp3-<audioHash>`: a new or replaced recording is marked
  current at the next `audioBuild` (and selected); an unchanged one keeps its mark, so editing its `\pnote`
  shows it stale. Re-record, or keep it.
- git keeps `rec-<label>.mp3`, `rec-<label>.textHash` and the `<label>.mp3` links (the record of what
  plays; a link to tts dangles on a fresh clone until `audioBuild`). The cleans never remove a
  `<label>.mp3` link or a recording. `lcntProc.sh -i fullClean` (and `ForGit`) leave `audio/` alone.
- A failed command still exits 0 (bisos.b `g_csMain`): read `audioBuild`'s last line, as the seed does.
- `ttsLexicon` (`term = spoken`) fixes pronunciation, for the tts only; `.narr` has no lexicon. Rules
  apply in order: list longer terms first (`bisos` above `bisos.aiActivity` stops the longer one
  matching). Case-sensitive, whole words: one line per case (`BISOS`, `bisos`); a term followed by `-`
  is not replaced, one followed by `.` is. Check with `-i narrationText <label>`.
- Piper and its voices (public-domain recordings only) come from `piperTts-sbom.pcs`; facts in
  `lcntTtsInfo.py`. A container has no sound device: generate there, listen elsewhere.
- A release (`extent` with `release`) copies what plays into the released `audio/` (`cp -L` of each
  `<label>.mp3`, `vis_releaseAudioResolve`); the released `disposition.gened` and `figures` are still
  links that do not resolve from `Release/`.

## Audio spans: one track across slides (RevealAudioSpanSlides)

A span is a run of consecutive frames over which one track (music, or a narration across slides) plays,
on top of each frame's own `<label>.mp3`. The plugin is its own repo, `bisos-web/revealAudioSpanSlides`
(MIT; spec, design and the dispenser argument in its `AI-WorkPlan.org` and `doc/revealAsDispenser.md`).
`revealJs-sbom.pcs` links its clone into `/usr/local/lib/node_modules`; `revealJsTail.html` loads it when there.

- *Mark* in the source: `:audioSpan "<id>"` on each frame, image or photo dblock of the span, or once on an
  album dblock (all its photos); `:audioSpanSrc "span/<id>.mp3"` (relative to `audio/`) on one of them, else
  `audio/span-<id>.mp3`. No `-` in ids or track names. Tracks are kept in git (`audio/span/`).
- *Times*: `audioBuild` computes each frame's start in its span (earlier frames' `.length` + 500 ms
  advance each) into `audio/audioSpans.hva`; HeVeA's `beamer.hva` prints `data-audio-span*` from it. So
  the deck needs `beamerDerivedFullBuild` (audio before HTML); `audioSpanTimeline <id>` and `audioReport`
  show each span's timeline against its track.
- *Silent frames*: every span frame must play something with a `.length`. `silence <ms>` writes
  `sil-<ms>.mp3`/`.length`; `audioSelect sil-<ms> <label>...` links frames to it (restored by `audioBuild`
  after `audioClean`). To fit a track: (track − Σ narration − (N−1)×500)/S for N frames of which S are
  silent; mp3 pads to whole 24 ms frames, so use the encoded `.length` (sil-24735 lasts 24768).
- *Volume*: the plugin is a dispenser (start, position by slide, stop, follow the deck). Music under
  narration is lowered in the files by the build (lcnt WorkPlan 7.8), never in the plugin; refitting
  silences after a narration change is 7.7 (`spanFit`) until done.
- Worked example: bro_lcntBases-rawBisos `examples/photosAudioSpan-yalda` (its README: build from scratch).

## Entry points

```bash
lcntProc.sh -v -n showRun -i mmUniteStart     # start the MmUnite flow
mmUnite.sh                                    # the audio/video orchestrator
```

Each area has its own Blee panel: `MmUnitePanel.org` at the root, `audio/Panel.org`,
`video/` scripts (`mmUniteVideo.sh`), and `audio/mmUniteAudio.sh`. The root `Panel.org` has
clickable links for every step.

## Asset conventions

- `audio/` — per frame label (e.g. `titlePage`, `part_*`): with `audioProc.spcs` as above; in older
  documents of `mmUniteAudio.sh`, `<label>.wav` (the source, with 1 s silence placeholders for frames
  not recorded) + `<label>.mp3` + `<label>.length` (`recImport` moves them over).
- `video/` — the main rendering `plpc-<nu>-<date>.mp4` (and `.mkv`), a `-captioned.mp4` variant,
  intro/outro clips (`mbIntro.mp4`, `endVideo.mp4`), and `derived-*.mp4` excerpt clips.
- `<name>.narration` — plain-text narration script used to drive subtitle sync.
- `<name>.vtt` — WebVTT subtitles (the deliverable captions).
- `qAndA-video/` — Q&A session media and its `.vtt` files.
- `disposition.gened/` — generated: `slide1`…`slideN` each name a frame label; each
  `<label>/` holds `slide.pdf` and `slide-1.png` (and parameters such as `transition`). See above.
- `audio/<label>.mp3` — a frame's voice-over, keyed by the frame's label (`\frameaudio`); with
  `audioProc.spcs`, a link to `tts-<label>.mp3` or `rec-<label>.mp3` (see above).

## Captions (.vtt) of a video of the deck, by Whisper (`audioProc.spcs`)

The captions are what was actually said, not the pnote text (decided 2026-12-03,
aiActivity_EmacsConf26 WorkPlan 4.4). Whisper (faster-whisper, large-v3, CPU int8) transcribes the
video with word timestamps; the pnotes only locate each deck frame in it. aeneas is dropped.

```bash
whisper-sbom.pcs -i sbom_fullUpdate     # once: /bisos/venv/py3/isolated/fasterWhisper + the model (3 GB)
cd audio
emacs captionLexicon                    # "heard = written" fixes, and terms (also Whisper's prompt)
./audioProc.spcs -i captionTranscribe ../video/<video>.mp4   # <video>.whisper.json; ~11 min for 45 min
./audioProc.spcs -i captionFrames ../video/<video>.mp4       # each frame's start, % of its pnote heard
./audioProc.spcs -i captionFrames ../video/<video>.mp4 <label>  # a frame's words (a screencast's)
./audioProc.spcs -i captionVtt ../video/<video>.mp4          # <video>.vtt; kept once there (--force=t)
./audioProc.spcs -i captionEmbed ../video/<video>.mp4        # <video>-captioned.mp4, soft mov_text
```

- captionTranscribe is long (about a quarter of the video's length) and writes `<video>.whisper.json`
  only when it ends: no transcript does not mean none is running. One run at a time:
  `pgrep -f lcntWhisperWorker` before starting another.
- The `.vtt` has one-line cues of at most 50 characters, never across a frame, and a `NOTE <label>`
  before each frame's cues. Edit it in subed (with mpv); captionVtt will not overwrite it without
  `--force=t`. Then captionEmbed again (seconds: nothing is re-encoded).
- The lexicon is applied to each cue line, longest heard form first; a fix split across two cues is
  missed, so prefer single-word entries. Whisper mishears names: Claude -> Cloud, BISOS -> BySource /
  by sauce, Blee -> BLE, magit -> MugIt; `captionFrames <label>` text shows them.
- `derivedVideo` frames (`video/derived-<label>.*`) have their own sound: they get the transcript
  between the frames around them. Keep `<video>.vtt` in git; `*.whisper.json` is ignored.
- The library is `bisos.lcnt.lcntCaption`, the commands `lcntCaption_csu`; the worker
  (`lcntWhisperWorker.py`) runs in the isolated venv and reads the wav itself (PyAV 19 breaks
  faster-whisper 1.2.1's decoder).
- The old way, for older documents: aeneas force-aligning a `.narration` text
  (`/bisos/core/lcnt/bin/lcaPy3AeneasBinsPrep.sh`, `video/mmUniteVideo.sh -i aeneasVideoAllign`).

## Gotchas

- MmUnite assets are large (audio hundreds of MB, video can exceed a GB). Don't copy or `git add`
  the heavy media casually — check the project's `.gitignore`; derived media are often
  regenerated, not versioned.
- captionTranscribe keeps its transcript: after editing `captionLexicon`'s terms (Whisper's prompt),
  rerun it with `--force=t`; mere "heard = written" fixes need only captionVtt `--force=t`.
- Testing a deck's audio in headless Chrome: serve it over HTTP *with byte ranges* (Python's
  `http.server` has none: Chrome cannot seek, every jump lands at 0) and run Chrome with
  `--autoplay-policy=no-user-gesture-required`. Working example: `bisos-web/revealAudioSpanSlides`
  `test/run.sh`. No sound device here: it checks positions; listening is the user's.
- The slide deck build (Reveal/PDF) and the MmUnite assembly are separate steps — build the deck
  first (see `lcnt-build-and-release`), then run MmUnite.

## References

- MmUnite scripts: `/bisos/core/lcnt/bin/` (`seedMmUnite.sh`, `seedAudioProc.sh`,
  `lcaAudioManage.sh`, `lcaPy3AeneasBinsPrep.sh`).
- Per-project panels: `MmUnitePanel.org`, `audio/Panel.org`, `video/mmUniteVideo.sh`.
- Build the deck: `lcnt-build-and-release`.
