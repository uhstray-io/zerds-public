# zerds-public

Public assets that [Zerds](https://github.com/uhstray-io/zerds) downloads at
runtime. This repository exists **only** because the main Zerds repository is
private: GitHub release assets inherit their repository's visibility, so an app
running on a user's machine — an anonymous client — cannot fetch them.

Everything in this repository is a file Zerds needs to be publicly reachable.
Most of it is an open-source model redistributed under its own license. The
exception is `models/hyper-tuned/`: those adapters are Uhstray's own, and
being downloadable here does not make them open source. Each path has its own
license, listed below.

## Contents

| Path | What it is | License |
|---|---|---|
| `models/yamnet/model.onnx` | YAMNet audio-event classifier, converted from the official TensorFlow Hub model to ONNX. Takes a 1-D 16 kHz mono waveform and returns 521 AudioSet class scores per ~0.48 s frame. Zerds uses it to mark laughter, applause, cheering, crying, coughs and sneezes on the timeline. | Apache-2.0 — see [`models/yamnet/LICENSE`](models/yamnet/LICENSE) and [`models/yamnet/NOTICE`](models/yamnet/NOTICE) |
| Release [`nv-diarization-3-v1`](https://github.com/uhstray-io/zerds-public/releases/tag/nv-diarization-3-v1) (optional) | NV Diarization 3, the int8 ONNX speaker-diarization model (graph `model_quantized.onnx` plus weights `model_quantized.onnx_data`, about 120 MB). An optional second source for networks that block the upstream host; Zerds downloads the upstream copy first. Too large for git, so it is a release asset. | OpenMDW-1.1, see [`models/nv-diarization-3/LICENSE`](models/nv-diarization-3/LICENSE) and [`models/nv-diarization-3/NOTICE`](models/nv-diarization-3/NOTICE) |
| [`models/hyper-tuned/`](models/hyper-tuned/README.md) and release [`hyper-tuned-v1.0.0`](https://github.com/uhstray-io/zerds-public/releases/tag/hyper-tuned-v1.0.0) | The Hyper Tuned adapters: small LoRA files Zerds loads onto its on-device language models for transcript cleanup, meeting summary and dictation. The manifest, its status file and a card for each adapter are in the tree; the adapter files (10 to 50 MB each) are release assets. | Proprietary, Uhstray's own: use only in applications owned and distributed by Uhstray. See [`models/hyper-tuned/LICENSE`](models/hyper-tuned/LICENSE) and [`models/hyper-tuned/NOTICE`](models/hyper-tuned/NOTICE) |
| [`models/base-models/`](models/base-models/README.md) and release [`base-models-v1`](https://github.com/uhstray-io/zerds-public/releases/tag/base-models-v1) (optional) | The three small base language models Zerds runs on the device, as unmodified Q4_K_M GGUF files: Qwen3 0.6B, Qwen3 1.7B and MiniCPM5-2B (0.4 to 1.6 GB each). A second source for networks that block the upstream host. Too large for git, so they are release assets. | Apache-2.0, see [`models/base-models/LICENSE`](models/base-models/LICENSE) and [`models/base-models/NOTICE`](models/base-models/NOTICE) |
| [`models/speech-models/`](models/speech-models/README.md) and release [`speech-models-v1`](https://github.com/uhstray-io/zerds-public/releases/tag/speech-models-v1) | Three speech models Zerds runs on the device, as int8 ONNX: NVIDIA Parakeet TDT 0.6B v2 and v3 (transcription) and Kokoro-82M (the read-aloud voice), 120 to 490 MB each. Copies that do not change, because the publisher replaces its files in place. Too large for git, so they are release assets. | Parakeet: CC BY 4.0. Kokoro: Apache-2.0. See [`models/speech-models/NOTICE`](models/speech-models/NOTICE) |

## Integrity

Every file here is pinned by SHA-256 in the Zerds source. A download whose
digest doesn't match the pinned value is rejected before it reaches the
runtime, so replacing a file in this repository does not silently change what
users run — it makes their download fail until Zerds is updated to match.

Current digests:

```
9a6aef46391df10a4ff804ea196266855a532a200ec13894024da24e16aaf7b1  models/yamnet/model.onnx
fff7d18c7439c9fdc1c6c4dfec924cb42d3344264ca879780dfaf7ee886e6c1e  model_quantized.onnx       (release nv-diarization-3-v1)
002d7483e1c865c35c82220fdb378f185ff213c6d35922b38ae421c8ec72c338  model_quantized.onnx_data  (release nv-diarization-3-v1)
```

The digests of the base language models are in
[`models/base-models/README.md`](models/base-models/README.md), and
those of the speech models in
[`models/speech-models/README.md`](models/speech-models/README.md).

The Hyper Tuned adapters are pinned differently: each file's digest is in
[`models/hyper-tuned/manifest.json`](models/hyper-tuned/manifest.json), and
the digest of that manifest is in `models/hyper-tuned/latest.json`.

Verify locally with:

```sh
shasum -a 256 models/yamnet/model.onnx
```

## Adding files

Two constraints worth knowing before adding anything large:

- **GitHub rejects files over 100 MB** (and warns above 50 MB).
- **Git keeps every version forever.** Replacing a binary does not free the old
  one; the repository only grows, and every clone pays for it.

So this tree suits assets in the tens of megabytes. For anything larger — the
Whisper models are hundreds of MB, GGUF language models are gigabytes — use a
GitHub **release** on this repository instead: release assets are public here
too, are served from a CDN, have no practical size limit, and stay out of git
history.

## How the YAMNet model was produced

Not hand-converted. `.github/workflows/build-yamnet-onnx.yml` in the Zerds
repository converts the official Apache-2.0 TF-Hub model with `tf2onnx` and
validates the result in the same run — graph shape, frame counts against
YAMNet's 0.96 s window / 0.48 s hop, and numeric parity against the original
TensorFlow model. It refuses to publish anything that fails. The build that
produced this file reported a maximum score difference of 1.2e-06 against
TensorFlow and 100% top-class agreement across four waveform lengths.
