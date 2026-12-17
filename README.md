# radd-models

The on-device model behind «التسميع بالصوت» in the Radd app: a Whisper model trained on Quran recitation, converted for whisper.cpp.

| File | Size | SHA-256 |
| --- | --- | --- |
| `ggml-quran-q5_0.bin` | 55,295,433 bytes | `1eb6255686651cb496e7ef52bc15c4f4f3fe197af6eea40eeb60e9f212a96950` |

Download it from the [`quran-whisper-v1` release](../../releases/tag/quran-whisper-v1). The app loads it only when its size and SHA-256 match the values above.

## Source and license

- Original model: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) by Tarteel, Apache License 2.0 (see `LICENSE` and `NOTICE`).
- Converted to ggml with whisper.cpp and quantized to q5_0. No further training.

The model runs entirely on the phone. No audio leaves the device.
