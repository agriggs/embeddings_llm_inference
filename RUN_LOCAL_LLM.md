# Run with a Local LLM

The app's `openai` option also works with a server on your own computer or home network
that uses the OpenAI API format, so no code changes or cloud LLM API keys are needed. These steps use
[llama.cpp](https://github.com/ggml-org/llama.cpp) in Docker.

First set up the Python environment and build the embeddings, as described in the
[main README](./README.md).

## Contents

- [Choose a Model](#choose-a-model)
- [NVIDIA RTX 5080](#nvidia-rtx-5080)
- [Intel Arc Pro B60 on Proxmox](#intel-arc-pro-b60-on-proxmox)
- [Run the App](#run-the-app)
- [Check Performance](#check-performance)
- [GPU Speed Benchmark](#gpu-speed-benchmark)
- [IFEval](#ifeval)

| | RTX 5080 | Arc Pro B60 |
| --- | --- | --- |
| GPU memory | 16 GB | 24 GB |
| Host | Windows 11, with or without WSL | Debian 13 LXC on Proxmox |
| llama.cpp image | `server-cuda` | `server-vulkan` |
| Docker GPU access | `--gpus all` | `/dev/dri/renderD...` device |

## Choose a Model

The server's `-hf` value selects the model. The commands below use `gpt-oss-20b`.
To use Gemma, replace the model options with the ones in this table and restart the server.
Speeds are for writing, in tokens per second.

| Model | Model options | RTX 5080 | Arc Pro B60 |
| --- | --- | --- | --- |
| OpenAI gpt-oss-20b | `-hf ggml-org/gpt-oss-20b-GGUF --reasoning-effort low` | About 220 | About 70 |
| Google Gemma 4 12B | `-hf ggml-org/gemma-4-12B-it-GGUF:Q4_0 --no-mmproj --reasoning-budget 0` | About 100 | About 39 |
| Google Gemma 4 26B A4B | `-hf ggml-org/gemma-4-26B-A4B-it-GGUF:Q4_0 --no-mmproj --reasoning-budget 0` | About 48 | About 75 |

Low reasoning effort reduces the chance of gpt-oss-20b getting stuck in a reasoning loop.
The Gemma options turn off image input and thinking.

Gemma 4 26B A4B is a 14.6 GB download, a tight fit on a 16 GB card. Its RTX 5080 speed was
measured without `-ngl 99`, which lets llama.cpp keep part of the model in system RAM.

## NVIDIA RTX 5080

Any NVIDIA GPU with 16 GB of memory should work. You need Docker on Linux, WSL, or
Windows (Docker Desktop). Check that Docker can use the GPU:
```
docker run --rm --gpus all ubuntu nvidia-smi
```

Start the server and leave it running.

Linux / WSL
```bash
docker run --rm --name llama --gpus all \
  -p 127.0.0.1:8080:8080 \
  -v llama-cache:/root/.cache \
  ghcr.io/ggml-org/llama.cpp:server-cuda \
  -hf ggml-org/gpt-oss-20b-GGUF --reasoning-effort low \
  -ngl 99 -c 16384 --jinja --host 0.0.0.0 --port 8080
```

Windows (PowerShell)
```powershell
docker run --rm --name llama --gpus all `
  -p 127.0.0.1:8080:8080 `
  -v llama-cache:/root/.cache `
  ghcr.io/ggml-org/llama.cpp:server-cuda `
  -hf ggml-org/gpt-oss-20b-GGUF --reasoning-effort low `
  -ngl 99 -c 16384 --jinja --host 0.0.0.0 --port 8080
```

The first run downloads the Docker image and a model of about 13 GB. The model is
kept in the `llama-cache` volume. Press Ctrl+C to stop the server.

### Allow Access from Your Home Network

The commands above accept connections only from the same computer. To run the app on another
machine, make two changes to the `docker run` command:

1. Replace `-p 127.0.0.1:8080:8080` with `-p 0.0.0.0:8080:8080`.
2. Add an API key to the end of the last line. Replace `choose-a-key` with your own key:
   ```
   --api-key choose-a-key
   ```

On Windows, also allow the port through the firewall. Run this in PowerShell as Administrator.
Replace `HOME-NETWORK-SUBNET` with your home network's subnet in CIDR format, which often ends
in `/24`:
```powershell
New-NetFirewallRule -DisplayName "llama.cpp 8080" -Direction Inbound -Protocol TCP `
  -LocalPort 8080 -RemoteAddress HOME-NETWORK-SUBNET -Action Allow
```

This rule does not override broader rules, such as one created by Docker Desktop. Keep the
API key set, and do not forward the port on your router.

On the other machine, use the server's IP address and the same API key in
[Run the App](#run-the-app).

To remove the firewall rule later:
```powershell
Remove-NetFirewallRule -DisplayName "llama.cpp 8080"
```

## Intel Arc Pro B60 on Proxmox

The server runs in Docker inside a Debian 13 LXC. The app can run in a separate LXC
or on another computer.

1. In the Proxmox shell, check that the B60 is listed with `driver in use: xe`:
   ```bash
   lspci -nnk | grep -A3 -Ei "vga|display"
   ```
2. Find the B60's `renderD` device by matching its PCI address. Integrated graphics
   may be listed too.
   ```bash
   ls -l /dev/dri/by-path/
   ```
3. Create an unprivileged Debian 13 LXC with nesting enabled and about 60 GB of disk.
4. In the LXC's **Resources** tab, choose **Add > Device Passthrough** and enter the
   B60's device path, such as `/dev/dri/renderD128`.
5. Install [Docker](https://docs.docker.com/engine/install/debian/) in the LXC.
6. Create `/opt/llm/compose.yaml`. Replace `renderD128` with your device and
   `choose-a-key` with your own key:
   ```yaml
   services:
     llama:
       image: ghcr.io/ggml-org/llama.cpp:server-vulkan
       container_name: llama
       restart: unless-stopped
       devices:
         - /dev/dri/renderD128:/dev/dri/renderD128
       ports:
         - "8080:8080"
       volumes:
         - ./models:/models
       environment:
         - LLAMA_CACHE=/models
       command: >
         -hf ggml-org/gpt-oss-20b-GGUF --reasoning-effort low
         -ngl 99 -c 16384 --jinja --host 0.0.0.0 --port 8080
         --api-key choose-a-key
   ```
7. Start the server, then check that the log names the Intel GPU:
   ```bash
   cd /opt/llm
   docker compose up -d
   docker compose logs -f --tail 50
   ```

Models are kept in `/opt/llm/models`. To stop the server, run `docker compose down`.

This server is reachable from your local network. Keep the API key set, and do not
forward the port on your router.

**CPU only:** to try the server without a GPU, use the `server` image and remove the
`devices` section and `-ngl 99`. Expect it to be much slower.

## Run the App

The app can run on the same computer as the server or on a different one:

| Server location | Server address | API key |
| --- | --- | --- |
| Same computer | `localhost` | Any text, unless the server has a key |
| Another computer or LXC | The server's IP address | The server's `--api-key` value |

A remote server must accept network connections. The B60 setup above already does. For the
RTX 5080, see [Allow Access from Your Home Network](#allow-access-from-your-home-network).

From the computer that will run the app, check that the server returns `{"status":"ok"}`.
For a remote server, replace `localhost` with its IP address:
```
curl http://localhost:8080/health
```

With the virtual environment active, run inference in a second terminal.

### Server on the Same Computer

Linux / WSL
```bash
export OPENAI_BASE_URL=http://localhost:8080/v1
export OPENAI_API_KEY=local
export OPENAI_MODEL=gpt-oss-20b
python llm_car_review_context.py openai
```

Windows (PowerShell)
```powershell
$env:OPENAI_BASE_URL = "http://localhost:8080/v1"
$env:OPENAI_API_KEY = "local"
$env:OPENAI_MODEL = "gpt-oss-20b"
python llm_car_review_context.py openai
```

### Server on Another Computer

Replace `SERVER-IP` with the server's IP address and `choose-a-key` with its API key.
The embeddings must be built on the computer running the app, not on the server.

Linux / WSL
```bash
export OPENAI_BASE_URL=http://SERVER-IP:8080/v1
export OPENAI_API_KEY=choose-a-key
export OPENAI_MODEL=gpt-oss-20b
python llm_car_review_context.py openai
```

Windows (PowerShell)
```powershell
$env:OPENAI_BASE_URL = "http://SERVER-IP:8080/v1"
$env:OPENAI_API_KEY = "choose-a-key"
$env:OPENAI_MODEL = "gpt-oss-20b"
python llm_car_review_context.py openai
```

### Settings

- `OPENAI_BASE_URL` sends requests to your own server instead of OpenAI.
- `OPENAI_API_KEY` must match the server's `--api-key`. If the server has no key, any text works.
- `OPENAI_MODEL` is only a label here. The server's `-hf` value decides which model answers.

These variables apply only to the current terminal. Open a new one to use OpenAI's cloud models again.

## Check Performance

To see the speed of each request, run this on the machine hosting the server:

Linux / WSL
```bash
docker logs llama 2>&1 | grep "eval time"
```

Windows (PowerShell)
```powershell
docker logs llama 2>&1 | Select-String "eval time"
```

To watch NVIDIA GPU power, load, and memory once per second, run this in another
terminal during inference. Press Ctrl+C to stop it.
```
nvidia-smi --query-gpu=power.draw,utilization.gpu,memory.used --format=csv -lms 1000
```

For the B60, install and run `nvtop` on the Proxmox host. It does not find the GPU from
inside the LXC. Press `q` to quit.
```bash
apt install nvtop
nvtop
```

Example results with `gpt-oss-20b` on an RTX 5080 in WSL Ubuntu 24.04:

| Measurement | Result |
| --- | --- |
| Generation speed | About 220 tokens per second |
| GPU power, idle with the model loaded | About 13 W |
| GPU power, generating | About 225 W |
| GPU memory in use, including other apps | About 13.7 GB |

If the computer is on a UPS, check that its watt rating covers the whole system under
load, not just the GPU.

## GPU Speed Benchmark

Use `llama bench` to compare GPUs. It is included in the llama.cpp image. Stop the server first to free GPU memory.

RTX 5080, Linux / WSL
```bash
docker run --rm --gpus all -v llama-cache:/root/.cache \
  --entrypoint /app/llama ghcr.io/ggml-org/llama.cpp:server-cuda \
  bench -hf ggml-org/gpt-oss-20b-GGUF -p 2048 -n 128 -ngl 99
```

RTX 5080, Windows (PowerShell)
```powershell
docker run --rm --gpus all -v llama-cache:/root/.cache `
  --entrypoint /app/llama ghcr.io/ggml-org/llama.cpp:server-cuda `
  bench -hf ggml-org/gpt-oss-20b-GGUF -p 2048 -n 128 -ngl 99
```

Arc Pro B60, in the LXC (replace `renderD128` with your device)
```bash
cd /opt/llm
docker compose down
docker run --rm --device /dev/dri/renderD128 \
  -v /opt/llm/models:/models -e LLAMA_CACHE=/models \
  --entrypoint /app/llama ghcr.io/ggml-org/llama.cpp:server-vulkan \
  bench -hf ggml-org/gpt-oss-20b-GGUF -p 2048 -n 128 -ngl 99
docker compose up -d
```

Check that the `backend` column shows `CUDA` or `Vulkan`. Each test runs five times
and reports the average.

Results with `gpt-oss-20b`, in tokens per second:

| Test | Measures | RTX 5080 | Arc Pro B60 |
| --- | --- | --- | --- |
| `pp2048` | Reading a 2,048-token prompt | 12,664 | 1,911 |
| `tg128` | Writing 128 tokens | 255.6 | 69.8 |

## IFEval

[IFEval](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/ifeval)
checks how well a model follows exact instructions, such as word counts and formatting.
Use it to compare models. The score depends mainly on the model and its settings, not the GPU.

Start the server, then run the test from a second terminal. `uvx` keeps the test tools
separate from this project. For a server on another machine, replace `localhost` with
its IP address, and set `OPENAI_API_KEY` to the server's key if it has one.

Linux / WSL
```bash
export OPENAI_API_KEY=local
uvx --from "lm_eval[api,ifeval]" lm_eval --model local-chat-completions \
  --model_args "model=gpt-oss-20b,base_url=http://localhost:8080/v1/chat/completions" \
  --tasks ifeval --apply_chat_template --limit 50 \
  --gen_kwargs "max_gen_toks=4096" \
  --output_path "$HOME/llm-results"
```

Windows (PowerShell)
```powershell
$env:OPENAI_API_KEY = "local"
uvx --from "lm_eval[api,ifeval]" lm_eval --model local-chat-completions `
  --model_args "model=gpt-oss-20b,base_url=http://localhost:8080/v1/chat/completions" `
  --tasks ifeval --apply_chat_template --limit 50 `
  --gen_kwargs "max_gen_toks=4096" `
  --output_path "$HOME\llm-results"
```

- `--limit 50` is a quick check. Remove it to run all 541 questions before comparing models.
  See [Results](#results) for how long the full test takes.
- `max_gen_toks` stops an answer at 4,096 tokens if the model gets stuck.
- `prompt_level_strict_acc` is the main score: the share of questions where every
  instruction was followed.
- To make a long run resumable, add `--use_cache` with a file path. Use a different path
  for each model, setting, and GPU, or saved answers will be reused.

### Results

Full test, 541 questions, using the options in [Choose a Model](#choose-a-model):

| Card | Model | Questions, strict | Questions, loose | Instructions, strict | Instructions, loose | Cut-off answers | Total time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RTX 5080 | gpt-oss-20b | 71.3% | 74.9% | 80.0% | 83.1% | 5 | 19 minutes |
| Arc Pro B60 | gpt-oss-20b | 73.0% | 76.5% | 81.2% | 83.8% | 7 | 66 minutes |
| RTX 5080 | Gemma 4 12B | 82.1% | 84.7% | 87.6% | 89.6% | 29 | 52 minutes |
| Arc Pro B60 | Gemma 4 12B | 82.1% | 84.7% | 87.4% | 89.2% | 28 | 132 minutes |

- **Questions** counts answers that followed every instruction (`prompt_level`).
  **Instructions** counts each instruction separately (`inst_level`).
- **Loose** scoring ignores small formatting differences.
- **Models:** Gemma scored higher but was slower and got stuck more often.
- **Cards:** each model scored about the same on both cards, with any difference within the
  margin of error. The RTX 5080 finished about 3.4 times faster with gpt-oss-20b and
  2.5 times faster with Gemma.

IFEval does not measure whether answers are factually correct.
