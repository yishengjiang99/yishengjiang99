# Yisheng Jiang

**@yishengjiang99 · GrepAwk · Palo Alto** · [X](https://x.com/YishengJiang) · [LinkedIn](https://www.linkedin.com/in/yishengjiang)

**Full-stack agentic AI engineer who ships production products end to end, putting tool calls wherever they run best.**

I build and run fast AI camera, music, and video apps, from architecture to the App Store.

- Each tool call runs where it works best: on the phone, in the browser, or on the server.
- Local first. The cloud is a deliberate fallback.
- Real-time audio and video, tuned for speed.

## Recent work

### FinalCut / FinalCap

<img src="https://yishengjiang99.github.io/img/finalcap/02-chat-the-edit.webp" width="360" alt="FinalCap: Edit videos by chatting — a typed request trims a mountain-lake clip and the edit card shows Applied" />

**Live on the App Store · web live**

Chat with Grok to edit video. The iOS app runs 45 FFmpeg tools for you, and the web app edits in your browser with ffmpeg.wasm, so your video isn't uploaded.

- 45 FFmpeg tools driven by chat — and now voice commands too
- ffmpeg.wasm in-browser editing with no upload; in-browser captions, translation, and lyric captions
- Lighthouse performance: 99 mobile, 100 desktop

[Download on the App Store](https://apps.apple.com/us/app/finalcap-ai-video-editor/id6815060815) · [grepawk.com](https://grepawk.com) · [GitHub](https://github.com/yishengjiang99/finalcut)

Read: [Chat video editing](https://grepawk.com/blog/finalcap-model-plans-client-renders) · [Bilingual captions](https://grepawk.com/blog/bilingual-captions-elevenlabs-streaming) · [Timeline and Chinese captions](https://grepawk.com/blog/finalcap-ios-timeline-chinese-captions)

### GBK Composer

<img src="https://yishengjiang99.github.io/img/gbk/studio.webp" width="720" alt="GBK Composer studio: piano roll of a fugue with tracks, automation lanes and the AI Composer panel" />

**WebMCP app · ChatGPT plugin · Live · open source**

An AI music studio. Describe a song, and an agent writes the notes, tracks and arrangement; a SoundFont synth plays it in your browser. It's a WebMCP app and a remote MCP server: the studio gives its tools to in-page agents through `navigator.modelContext`, and any MCP client can call the same composer tools at [compose.grepawk.com/mcp](https://compose.grepawk.com/mcp). Guests need no login.

- WebMCP app + remote MCP server; also works as a ChatGPT plugin and with Codex
- Server renders WAV and MIDI with no browser, and songs can play right in an MCP client's chat
- One audio and event path feeds the SoundFont synth: files, the workstation, sheet scans and the recorder all load as SMF

[compose.grepawk.com](https://compose.grepawk.com) · [Use in ChatGPT](https://compose.grepawk.com/chatgpt) · [SF2 + MIDI Explorer](https://yishengjiang99.github.io/gbk/) · [GitHub](https://github.com/yishengjiang99/gbk)

Read: [Composer MCP server](https://grepawk.com/blog/gbk-composer-mcp-server) · [Audio and event path](https://grepawk.com/blog/gbk-audio-and-event-path) · [WebMCP tools](https://grepawk.com/blog/gbk-webmcp-music-workstation-tools) · [How SoundFonts work](https://grepawk.com/blog/how-soundfonts-work)

### Coyote Jump

<img src="https://yishengjiang99.github.io/img/coyote-jump/sunset-canyon.webp" width="720" alt="Sunset Coyote Run, a canyon-themed Coyote Jump level designed by an AI agent over MCP" />

**Remote MCP server · Live**

A platformer whose level designer is an AI agent. Coyote Jump puts its level builder behind a remote MCP server, so Claude or any MCP client can compose a level piece by piece — ground, gaps, stairs, enemies, coyote-time jumps — and prove it can be beaten before anyone plays it.

- 36 tools at grepawk.com/jumper/mcp. No sign-in and no cost: none of the tools call a model, so the agent on the other end does all the thinking
- `validate_level` runs the real player physics from spawn to goal; if a jump can't be made it says where and why, and the agent fixes the level in the loop
- First proof: an agent designed Sunset Coyote Run through these tools, then tuned it across three versions

[Play Coyote Jump](https://grepawk.com/jumper/) · [Play the agent-built level](https://grepawk.com/jumper/?l=scgsagzs) · [MCP endpoint](https://grepawk.com/jumper/mcp)

Read: [Coyote Jump remote MCP server](https://grepawk.com/blog/coyote-jump-remote-mcp-server)

### FilmCraft

<img src="https://yishengjiang99.github.io/img/filmcraft/export-speedups.webp" width="720" alt="Chart: FilmCraft browser export before and after. Export wall time 9.3x, 35x and 111x faster; page 95th-percentile frame time 19x to 58x better; peak WebAssembly memory 3.0x to 3.9x lower" />

**Optimization · Web demo live · open source**

Browser export of 6 seconds of 4K went from about 18 minutes to about 10 seconds. FilmCraft is an open-source Rust video editor that also runs in a web page; in my fork, each export stage moved to the hardware built for it.

- Export time: 4K with heavy effects 1118 s → 10.09 s (111x); a 12 s 1080p edit 168.2 s → 4.80 s (35x)
- Hardware H.264 through WebCodecs: encoding one 1080p frame went from 99 ms to 9 ms
- Peak WebAssembly memory 1933 → 655 MiB on 4K — measured on an Apple M4 Pro, each output checked against a reference render

[grepawk.com/filmcraft](https://grepawk.com/filmcraft/) · [GitHub](https://github.com/yishengjiang99/filmcraft)

Read: [18 minutes to 10 seconds](https://grepawk.com/blog/webassembly-video-export-18-minutes-to-10-seconds) · [How browser export got fast](https://grepawk.com/blog/filmcraft-optimization-results) · [SIMD and an adaptive budget](https://grepawk.com/blog/filmcraft-fork-webassembly-speedups)

## More apps

### ProTune AI Camera

<img src="https://yishengjiang99.github.io/img/protune/02-auto-optimize.webp" width="360" alt="ProTune Auto Optimize setting shutter, ISO, EV, white balance and focus for a mountain sunset" />

**Live on the App Store**

The AI camera that sets shutter, ISO, and focus for you. Auto Optimize runs a sense → reason → apply → verify loop on the live viewfinder: on-device Vision reads the scene, a recipe scorer picks a field technique, and the app writes shutter, ISO, EV, white balance and focus to the real camera dials. It is not a filter — you still press the shutter. The first pass stays on the phone: no pixels leave the device.

ProTune 2.0.2 is live on the App Store now (released December 29, 2026):

- **Subject-motion shutter floor.** Shutter speed is capped by how fast the subject moves across the frame (1.5 ÷ subject speed in px/s, engaging above 50 px/s — a walking subject gets ~1/90s), on every recipe including HDR. Moving subjects stay sharp in low light instead of blurring at 1/8s; the trade is a darker-but-sharp frame, and the finder says so. Panning with the subject is unaffected by design.
- **Server-updated recipe weights.** The scorer's weights and decision boundaries are served from the server (versioned — first publish 2026-12-26.1) and update without an App Store release. Every payload is validated on the phone, with the bundled weights as fallback, and every scoring run reports the weights version, top features and margin behind its pick.
- **Fast first run.** Vision models warm up when the camera opens, so the first Auto Optimize lands in ~0.4 s instead of ~7.3 s — the ~6.3 s Vision model load no longer lands on the first shot.
- **Better night exposures.** Plans no longer solve dark by construction — an underexposure yield lengthens the shutter when ISO is exhausted, bounded by the motion floor — and the verify loop's tolerance tightened from 0.3 to 0.15 EV.
- **More to shoot with.** 29 recipes, including Everyday, Night and Color Looks packs plus video presets, HSL grading, Video mode and a built-in Edit tab.

[App Store](https://apps.apple.com/app/id6813991381) · [photo.grepawk.com](https://photo.grepawk.com) · [GitHub](https://github.com/yishengjiang99/photo-recipes)

Read: [Recipes to camera settings](https://grepawk.com/blog/protune-recipes-to-camera-settings) · [ProTune 1.4 / Pro](https://grepawk.com/blog/protune-1-4-pro) · [Selfie Auto Optimize](https://grepawk.com/blog/protune-selfie-auto-optimize)

### AI Camera – Music Reader

<img src="https://yishengjiang99.github.io/img/music-reader/01-snap-and-play.webp" width="360" alt="Music Reader playing a photographed page of sheet music with the current staff highlighted" />

**In App Store review · coming soon**

Snap sheet music and hear it play, with the page highlighting as it follows along. Recognition is a Swift port of the open-source homr pipeline — SegNet finds the ink, an encoder reads each staff, a decoder writes symbols into MIDI — running through ONNX Runtime with its Core ML provider, models shipped with the app. No upload, no account.

[GitHub](https://github.com/yishengjiang99/omr-sheet-cam)

Read: [How recognition works](https://grepawk.com/blog/how-music-reader-recognizes-sheet-music) · [Core ML or ONNX Runtime?](https://grepawk.com/blog/music-reader-coreml-vs-onnx)

### AI Music Radar

<img src="https://yishengjiang99.github.io/img/music-radar/01-hear-it.webp" width="360" alt="AI Music Radar list of recorded takes with a record button" />

**In App Store review · coming soon**

Turns what you hear into sheet music, live on your iPhone. Microphone audio or an imported file goes through a Basic Pitch model on Core ML; the app quantizes tempo, meter and key and engraves a staff. No audio leaves the phone. Export MIDI, MusicXML, or PDF, with playback highlighting notes on the engraved page.

[music.grepawk.com](https://music.grepawk.com) · [Web demo](https://grepawk.com/music-hear/) · [GitHub](https://github.com/yishengjiang99/earsheet)

Read: [Audio to sheet music](https://grepawk.com/blog/ai-music-radar-audio-to-sheet-music)

## More code

- [ffmpeg.wasm](https://github.com/yishengjiang99/ffmpeg.wasm) — maintained multithreaded FFmpeg WASM fork (FFmpeg 8.0.1 on Emscripten 4)
- [sf2rend](https://github.com/yishengjiang99/sf2rend) — MIDI / SoundFont player ([live demo](https://yishengjiang99.github.io/sf2rend))
- [mc4](https://github.com/yishengjiang99/mc4) — browser Minecraft-style voxel engine
- [grepaudio](https://github.com/yishengjiang99/grepaudio) — parametric EQ / DSP mixer
- [sf2player-swift](https://github.com/yishengjiang99/sf2player-swift) — the Swift port of the GBK synth; it plays the scores in Music Reader and AI Music Radar
- Experiments and demos: [pages](https://github.com/yishengjiang99/pages)

---

More, including how these apps are built: [yishengjiang99.github.io](https://yishengjiang99.github.io/) · [GrepAwk blog](https://grepawk.com/blog)

*Open to collaboration on audio, video, WASM, and on-device ML.*
