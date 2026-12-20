# Architecture

Status: proposed, not implemented.

## Routing
Use a virtual playback endpoint and WASAPI loopback for system audio; capture microphone independently. Render processed streams to configured endpoints. OBS may require an additional virtual cable. Avoid feedback and unfiltered duplicate paths.

## Audio representation
Interleaved Float32. A frame contains one scalar sample per channel. Duration = frames / sample rate. At 48 kHz, 480 stereo frames contain 960 scalars and span 10 ms.

## Execution
Capture producers publish timestamped blocks to bounded buffers. Independent analysis workers perform resampling, VAD, ASR and alignment. Rules produce timestamped censorship intervals. Output workers apply decisions to delayed audio before mixing and rendering. Avoid blocking and heavy inference on timing-critical threads. Map model timestamps to source frames and account for device clock drift.

## Failure handling
Track verified-through positions. In active fail-closed mode mute unresolved intervals. Report overruns, underruns and analysis failures. ASR false negatives remain possible.

## Research
Benchmark CPU/GPU inference, quantization, VAD gating, streaming ASR and keyword spotting. Measure RTF, precision, recall, word timing error, memory, latency and game frame times. Model, endpoint topology, latency target and supported languages remain open decisions.
