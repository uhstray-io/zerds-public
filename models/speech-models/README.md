# Speech models

The speech models Zerds downloads from this repository. The publisher replaces
these files in place from time to time, and an app that checks a pinned SHA-256
then refuses the new file. These copies do not change: a newer export gets a
new release tag.

The files are too large for git, so they are assets of the release
[`speech-models-v1`](https://github.com/uhstray-io/zerds-public/releases/tag/speech-models-v1).

| File | Model | License | Bytes | SHA-256 |
|---|---|---|---|---|
| [`sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8.tar.bz2`](https://github.com/uhstray-io/zerds-public/releases/download/speech-models-v1/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8.tar.bz2) | NVIDIA Parakeet TDT 0.6B v2, int8 ONNX (English) | CC BY 4.0 | 482423982 | `32138e576b4f074155bb3c51f3a7c242c741948b5fce2c6e670cfbf43ccd4775` |
| [`sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2`](https://github.com/uhstray-io/zerds-public/releases/download/speech-models-v1/sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2) | NVIDIA Parakeet TDT 0.6B v3, int8 ONNX (25 languages) | CC BY 4.0 | 488140948 | `45894326b0394a80b928be7f80dad937e94275acd0ebbd8de356c95f4d539f9d` |
| [`kokoro-int8-multi-lang-v1_0.tar.bz2`](https://github.com/uhstray-io/zerds-public/releases/download/speech-models-v1/kokoro-int8-multi-lang-v1_0.tar.bz2) | Kokoro-82M v1.0, int8 ONNX (text to speech) | Apache-2.0 | 120498271 | `34b8c25e89ffefd43489bddc9d44ffa203835b5b93870c8ad8412d00f32a3c14` |

The two Parakeet archives are exact copies of the publisher's archives. The
Kokoro archive is repacked with only the files Zerds uses: see
[`NOTICE`](NOTICE) for what was left out. Licenses:
[`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) and
[`LICENSE-APACHE-2.0`](LICENSE-APACHE-2.0).

Check a download:

```sh
shasum -a 256 kokoro-int8-multi-lang-v1_0.tar.bz2
```
