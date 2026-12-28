# Changelog

## 0.1.0 (unreleased)

- OpenAI-compatible `/v1/audio/speech` server for Belarusian: OmniVoice cloning a native FLEURS
  Belarusian speaker (CC-BY-4.0), WAV output, speed 0.5–2.0, memory and disk cache, `/healthz`.
- Security: PyTorch and torchaudio 2.8.0 → 2.11.0; Pillow 13.0.0, gradio 6.34.0 (uses
  meteorjson in place of orjson), transformers 5.27.1, brotli 1.2.1,
  certifi 2026.11.20, filelock 4.4.1, msgpack 1.2.4 and urllib3 2.8.0 in the lock file.
- A demo (the humanoid-companion robot's goodbye, before and after) and a generated sample.
