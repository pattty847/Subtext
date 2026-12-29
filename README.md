# Subtext

![The Subtext home screen: paste a video link or choose a file, optionally identify speakers, create transcript](https://lolcopeharder.com/media/subtext-home.jpg)

Paste a link from your phone and get a transcript back, made on your own computer. Subtext uses a video's own captions when it has them and runs Whisper locally when it does not. A local model through Ollama can then run a few preset analyses on the transcript.

It has two parts:

- **A private web service** you reach from your phone over Tailscale: transcribe a link, several links or an uploaded file, download the video or just the audio, and label speakers.
- **A desktop app** for reviewing and editing transcripts, running analysis, and exporting to JSON, Markdown, HTML, PDF or text.

## Set up the web service

You need [`uv`](https://docs.astral.sh/uv/getting-started/installation/), [FFmpeg](https://www.ffmpeg.org/download.html) with `ffmpeg` and `ffprobe` on your `PATH`, and Tailscale on the computer and the phone.

```bash
uv sync
export SUBTEXT_SERVER_KEY="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
export SUBTEXT_MODEL=large-v3-turbo   # optional; the default is small.en
uv run python run_web.py
```

The service listens on `127.0.0.1:8000` only. `SUBTEXT_SERVER_KEY` is the shared secret your phone sends to it. To reach it from your phone, let Tailscale proxy your tailnet to that port:

```bash
tailscale serve --bg 8000 http://127.0.0.1:8000
tailscale serve status
```

Open the address that `serve status` prints and enter the key. Only devices on your tailnet can reach it; this is not a public deployment.

## Run the desktop app

```bash
uv run python run.py
```

Analysis needs [Ollama](https://ollama.com/download) and a model, for example `ollama pull gemma3:4b`.

## Notes

- On Apple Silicon, Whisper runs through MLX on the GPU, and `large-v3-turbo` is the recommended model there. Its first use downloads about 1.6 GB of weights.
- When a video has no captions, Whisper is capped at 20 minutes of audio per link by default, so a long video does not run by accident.
- Speaker labels are optional and need a one-time setup on an Apple Silicon Mac.

The [guide](docs/GUIDE.md) has the rest: the command line, keeping the service running at login, speaker labels, settings, performance and troubleshooting. [Architecture](docs/ARCHITECTURE.md) describes how it is built.

## License

MIT
