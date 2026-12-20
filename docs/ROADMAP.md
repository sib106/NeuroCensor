# Development roadmap

All phases are planned.

| Phase | Acceptance criteria |
| --- | --- |
| Audio Foundation | Correct peak, RMS, duration; mono/stereo and empty-buffer tests |
| Windows Audio | Capture and render known signals without feedback; measure latency |
| Real-Time Engine | Bounded buffers, stress tests, explicit overrun/underrun handling |
| Speech Processing | Reproducible local VAD/ASR accuracy and latency benchmarks |
| Rules | Matching, normalization and timestamp mapping tests |
| Replacement | Correct bleep/silence intervals and fail-closed tests |
| Integration | End-to-end routing, OBS and visible failure status |

## Current assignment: Audio Block Analyzer

Implement independently in C++20: AudioBuffer with sample rate, channels and interleaved samples; peak, overall and per-channel RMS; duration from frames; explicit empty/invalid-buffer behavior. Test silence, constant 0.5, sine with whole periods, stereo with distinct channels and amplitudes above 1. Avoid unnecessary copies. Review before WASAPI integration.
