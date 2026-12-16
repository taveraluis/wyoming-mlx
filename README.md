> **Moved to [Home Assistant Voice Stack](https://github.com/taveraluis/home-assistant-voice-stack).** Both Wyoming services now share one Compose project. Use the migration instructions there. This repository is archived for historical reference.

# Wyoming MLX

Run English and Spanish speech recognition for Home Assistant on an Apple Silicon Mac. Docker Compose manages a small Wyoming adapter. MLX-Serve runs natively on the Mac and uses Qwen3-ASR for inference.

    Home Assistant Assist → Wyoming TCP 10300 → bridge → MLX-Serve HTTP 11234

This replaces the speech-to-text role of Whisper. It does not install Whisper, a second model server, a conversation agent, or a voice synthesizer. Existing Piper and conversation settings can stay in place.

## Prepare the Mac

1. Install OrbStack with Docker Compose. Set OrbStack and MLX-Serve to start at login and keep the Mac awake while serving requests.
2. In MLX-Serve, install [Qwen3-ASR 0.6B 8-bit](https://huggingface.co/mlx-community/Qwen3-ASR-0.6B-8bit). Start the API on port 11234. The bridge uses the OpenAI-style multipart transcription endpoint without an API key. Use a trusted network.
3. Check the model is visible from Docker. The output should contain the exact model ID in `.env.example`.

```sh
docker run --rm python:3.13-slim python -c 'import json,urllib.request; print([m["id"] for m in json.load(urllib.request.urlopen("http://host.docker.internal:11234/v1/models",timeout=5))["data"] if "transcription" in m.get("capabilities",[])])'
```

Tested with MLX-Serve 26.12.2, OrbStack, Docker Compose 5.5.0 and Home Assistant Core 2026.12.2. The image digest and Wyoming package hash are pinned. The host application and model are supplied separately.

## Deploy

```sh
git clone https://github.com/taveraluis/wyoming-mlx.git
cd wyoming-mlx
cp .env.example .env
```

Edit `.env` before starting. Set `BIND_IP` to the Mac's reserved LAN IPv4 address for a separate Home Assistant host. The default loopback binding only accepts connections from the Mac. Choose a free `PORT` if another Wyoming service is running. Keep the host and model settings unless your MLX-Serve configuration differs.

**Network boundary.** Wyoming uses plain TCP without authentication or encryption. Anyone who can reach the port can submit audio. Keep it on a trusted network, restrict incoming connections at the network boundary where possible, and do not forward it through a router. OrbStack can translate all incoming clients to one gateway address. The optional comma-separated `ALLOWED_PEERS` filter uses addresses seen *inside* the container and cannot distinguish clients behind one gateway. An empty list allows all reachable clients.

```sh
docker compose config -q
docker compose up -d --build --wait
docker compose ps
docker compose exec -T bridge python -B check.py
```

The health check verifies Wyoming discovery and the model listing. It does not run inference. The container runs unprivileged with a read-only filesystem. Audio is held in memory for up to 90 seconds of input per request. The bridge logs elapsed time and language, never transcripts. Check MLX-Serve separately for its logging settings.

## Verify transcription

On macOS, run `sh smoke.sh` to generate two synthetic commands with eSpeak NG in a disposable container and transcribe both. This requires internet access to fetch the test tool. No commands are sent to devices. Or supply your own mono 16-bit PCM 16 kHz WAV files.

```sh
docker compose exec -T bridge python -B check.py en < english.wav
docker compose exec -T bridge python -B check.py es < spanish.wav
docker compose logs --tail 10 bridge
```

## Connect Home Assistant

1. In **Settings → Devices & services → Add integration**, choose [Wyoming Protocol](https://www.home-assistant.io/integrations/wyoming/). Enter the Mac's LAN IP and published port (default 10300). If replacing a bridge at the same address, reload the existing entry instead.
2. In **Settings → Voice assistants**, select the Mac recognizer and an English assistant with a multilingual conversation agent. Set it as the primary assistant on your speaker, select Okay Nabu and disable the second wake word.
3. With `AUTO_LANGUAGE=1` (default), the bridge omits the language hint so the model can recognize English and Spanish from the audio. Set it to 0 to force the pipeline language. The current pipeline language still governs built-in intents. Spanish device commands may require a conversation agent with access to the exposed devices.
4. For matching voices, use [bilingual Piper](https://github.com/taveraluis/wyoming-piper-compose). The agent should reply in the language of the current question. If the Mac goes offline, manually select the previous recognizer and speech synthesizer.

## Operations

- After changing .env, run `docker compose up -d --wait`. After source updates, add `--build`.
- Docker restarts the bridge unless explicitly stopped. An unhealthy status alone does not trigger a restart. Check MLX-Serve availability, model ID, and host connectivity first.
- To remove the adapter, switch assistants back to Whisper, then run `docker compose down`. This leaves the Mac's model files and MLX-Serve intact.
