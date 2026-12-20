# NeuroCensor

**Local real-time intelligent audio censor for Windows 10/11.**

> Status: Research & Prototyping. No working censorship pipeline yet.

NeuroCensor detects unwanted speech in system audio and microphone streams and replaces matching intervals with a censor tone or silence before delivery to configured outputs. All inference is intended to run locally.

## Planned architecture

Independent WASAPI loopback and microphone capture → timestamped buffers → VAD and ASR → word alignment → configurable rules → delayed audio replacement → mixer → configured headphones and OBS outputs.

Capture and rendering must not block on inference. Unresolved intervals must be muted in active fail-closed mode. ASR errors remain possible; audio bypassing configured routing is not covered.

## Technology stack

| Technology | Purpose |
| --- | --- |
| C++20, MSVC, CMake, CTest | Audio engine and testing |
| WASAPI, COM, Windows SDK | Audio integration |
| Python | ML experiments |
| Silero VAD, Whisper / faster-whisper, ONNX Runtime | Candidate inference technologies |
| C# / WPF | Planned desktop UI |

CPU-only operation is an MVP research goal; GPU acceleration is optional. Final model selection depends on benchmarks.

## Roadmap

- [ ] Audio Foundation: buffers, peak, RMS, duration and synthetic tests.
- [ ] Windows Audio Integration: capture, rendering and virtual endpoints.
- [ ] Real-Time Engine: bounded buffers, threads and synchronization.
- [ ] Speech Recognition: VAD, ASR and timestamps.
- [ ] Censorship Engine: dictionaries and matching.
- [ ] Audio Replacement: bleep and silence.
- [ ] Application Integration: profiles, monitoring and end-to-end tests.

## Development

Windows 10/11, VS Code, MSVC, Windows SDK, CMake 3.20+.

```powershell
cmake -S . -B build
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

Initial build infrastructure only; no executable or tests yet.

## Limitations

Recognition introduces delay and can miss words. Noise, music and overlapping speakers may reduce accuracy. Replacement in a mixed stream also suppresses background audio. Perfect censorship is not guaranteed.

## License

TBD; no open-source license selected.

**Build it, understand it, measure it.**
