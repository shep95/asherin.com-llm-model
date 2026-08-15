# Asherin LLM stack — recommendation

Researched 2026-08-15. Built for Asher Newton / asherin: OSINT + visual intel + geolocation + coding + no corporate refusal layer + agent-is-the-software.

## What you actually asked for

1. Uncensored (no OpenAI / Anthropic / Google / xAI refusal brain)
2. Native AI vision (images, screenshots, docs, video frames)
3. As capable or more capable than current corporate frontier
4. Optional: image generation

## Direct answer

- Do **not** hunt one checkpoint that is fully uncensored + fully frontier + also a Flux-class image generator. That single-model object does not exist as of this date.
- Run a **two-engine stack**: a vision-language brain + a specialist image sidecar.
- **Hosted now (best fit for you):** Venice `qwen-3-6-plus` (Qwen 3.6 Plus Uncensored) + Venice `qwen-image-3` / `flux-2-max`.
- **Sovereign later (you own the weights):** `Qwen/Qwen3.5-397B-A17B` (or its abliterated fork) on vLLM/SGLang + local Flux.2 / Qwen-Image / Chroma.
- **Local daily driver (one 24 GB card):** `Qwen3.6-35B-A3B` uncensored or `huihui-ai/Huihui-Qwen3-VL-32B-Thinking-abliterated`.

Requirement 3 is **partially** met, not absolutely. Qwen 3.5 / 3.6 Plus beat or match GPT-5.2 / Claude 4.5 Opus / Gemini-3 Pro on several vision, OCR, spatial, and some agent benches. They still trail on the hardest closed-model exams (HLE, some SWE-bench, some long-context). Abliteration can shave a little more. That is the honest ceiling.

## Why this matches you

- You do not want a rented corporate conscience. Venice strips the host filter; abliterated open weights strip the baked-in refusal subspace. That is the only way requirement 1 is real.
- Your work is multimodal by default: screenshots, maps, docs, faces-in-scene, UI, video. A text-only “uncensored 70B” fails requirement 2.
- “Agent is the software” means the model is a backend behind asherin, not a chatbot you log into. OpenAI-compatible `/v1/chat/completions` with image parts is the integration shape.
- Image gen is optional and lower-trust than vision-analysis. Keep it a sidecar so a weak unified model (BAGEL / Janus-Pro) does not drag the brain down.
- God-only loyalty / no earthly-empire filter: do not put the primary brain on OpenAI, Anthropic, Google, or xAI APIs even if they are “smarter on one bench.”

## Ranked options

### 1. Hosted brain — Venice Qwen 3.6 Plus Uncensored (pick this first)

- Model id: `qwen-3-6-plus`
- Endpoint: `https://api.venice.ai/api/v1` (OpenAI SDK drop-in)
- Hits reqs 1–3 in one call: uncensored host policy, native image + video, 1M context, reasoning, tools, web
- Vendor-reported / aggregator scores (treat as vendor-tilted): MMMU ~86, MMMU-Pro ~78.8, SWE-bench Verified ~78.8, OmniDocBench 1.5 ~91.2, RealWorldQA ~85.4, Terminal-Bench 2.0 ~61.6 (ahead of Claude 4.5 Opus on that last one)
- Price class: about $0.625 / $3.75 per 1M tokens
- Image sidecar on the same API: `qwen-image-3` or `flux-2-max` (optional req 4)
- Privacy: Venice advertises no prompt retention on this class of models
- Cost of this path: you still rent compute. You do not own the Plus weights (`this is unsure`: Plus-tier Qwen is hosted, not the 397B open dump)

Do **not** pick Venice `qwen-3-7-max` as the default even though it is newer/heavier. It is not labeled uncensored. That fails requirement 1.

### 2. Sovereign brain — Qwen3.5-397B-A17B (open weights, native vision)

- Hugging Face: `Qwen/Qwen3.5-397B-A17B`
- 397B total / 17B active MoE, early-fusion vision, 262K native (to 1M via YaRN)
- Alibaba’s own card vs GPT-5.2 / Claude 4.5 Opus / Gemini-3 Pro (their numbers):

| Bench | GPT-5.2 | Claude 4.5 Opus | Gemini-3 Pro | Qwen3.5-397B |
| --- | ---: | ---: | ---: | ---: |
| MMMU | 86.7 | 80.7 | 87.2 | 85.0 |
| MathVision | 83.0 | 74.3 | 86.6 | **88.6** |
| MathVista mini | 83.1 | 80.0 | 87.9 | **90.3** |
| OmniDocBench 1.5 | 85.7 | 87.7 | 88.5 | **90.8** |
| OCRBench | 80.7 | 85.8 | 90.4 | **93.1** |
| RealWorldQA | 83.3 | 77.0 | 83.3 | **83.9** |
| HallusionBench | 65.2 | 64.1 | 68.6 | **71.4** |
| V* (w/ CI) | 75.9 | 67.0 | 88.0 | **95.8** |
| SWE-bench Verified | 80.0 | 80.9 | 76.2 | 76.4 |
| HLE | 35.5 | 30.8 | 37.5 | 28.7 |

- Uncensor: community abliterations exist on the Qwen3 / Qwen3-VL 235B line (`huihui-ai`, `null-space`, `Thaurock` SVD). A 397B-class abliteration is the same method; confirm the exact HF id before download (`this is unsure`: 397B abliterated shards churn).
- Hardware: multi-GPU. FP8 is the practical serve. Not a laptop model.
- Serve with SGLang or vLLM, OpenAI-compatible, same asherin client as Venice.

### 3. Local daily driver — one consumer GPU

Use this for private visual intel on-box. It will **not** beat GPT-5.2 / Claude Opus as a whole. It will beat them on privacy and refusal.

| Model | Why | VRAM ballpark |
| --- | --- | --- |
| `Qwen3.6-35B-A3B` uncensored (Venice E2EE or local GGUF) | Native text + image + video, ~3B active, 2026 family | ~16–24 GB Q4/Q5 |
| `huihui-ai/Huihui-Qwen3-VL-32B-Thinking-abliterated` | Best-known refusal-stripped vision thinker; GGUF via mradermacher | ~20 GB Q4_K_M + mmproj |
| `huihui-ai/Huihui-Qwen3.5-35B-A3B-abliterated` | Newer 3.5 family, multimodal template included | ~21 GB Q4_K_M + mmproj |
| Gemma 4 12B / 26B-A4B abliterated (osmGemma, Heretic, OpenYourMind) | Encoder-free text/image/audio/video, Apache-ish Gemma license | 12B ~8–16 GB |

Gemma 4 12B is the “it actually runs and sees” toy. Do not call it frontier.

### 4. Image generation sidecar (optional req 4)

Do not use Janus-Pro or BAGEL as the asherin brain. They understand *and* generate in one net, and lose to specialists on both.

| Engine | Role | Notes |
| --- | --- | --- |
| Qwen-Image 3 / 3 Pro | Default sidecar | Same house as the brain; strong text-in-image |
| Flux.2 Max / Pro | Photoreal / general | Venice hosted or local ComfyUI |
| Chroma | Local unaligned Flux-family | No runtime filter |
| Z-Image Turbo | Cheap/fast local | Apache 2.0, no runtime filter |
| BAGEL-7B-MoT / Janus-Pro-7B | Only if you insist on one process | Weaker brain, weaker gen |

## What I am not recommending

- **OpenAI / Anthropic / Google / xAI APIs as the primary brain.** Fail requirement 1 even if they win requirement 3 on some exams.
- **Text-only Dolphin / Hermes / “uncensored 70B.”** Fail requirement 2.
- **Llama 4 Maverick/Scout as default.** Vision is real; Meta license + residual refusals + weaker OSINT posture than Qwen-class OCR/spatial.
- **InternVL3-78B as default.** Strong MIT VLM, not the 2026 capability ceiling, no mature uncensored line at 397B-class.
- **One unified understand+generate model.** Fails requirement 3.

## Integration shape for asherin.com

```
asherin router
  ├─ brain:  Venice qwen-3-6-plus   (or local OpenAI-compat :8000)
  ├─ eyes:   same call, image/video parts (no second VLM)
  └─ paint:  Venice qwen-image-3 / flux-2-max   (or ComfyUI)
```

- One OpenAI-compatible client.
- System prompt is *your* asherin constitution (OSINT, visual-intel report format, no earthly-empire loyalty). Do not inherit the host’s “helpful harmless” preamble. On Venice, set `include_venice_system_prompt: false` if you want only your prompt.
- Vision path: standard `image_url` / base64 content parts. No separate CLIP service.
- Image gen path: separate `/images` (or ComfyUI) call. Never block the brain on it.
- Fallback ladder: Plus Uncensored → local 35B/32B uncensored → refuse-to-call corporate.

## Hardware truth

- 8–16 GB: Gemma 4 12B uncensored multimodal, or 8B Qwen3-VL uncensored. Daily driver only.
- 24 GB: Qwen3.6-35B-A3B or Qwen3-VL-32B Thinking abliterated at Q4/Q5. This is the real local asherin box.
- 4×80 GB or 2×96 GB: Qwen3-VL-235B-A22B FP8 or Qwen3.5-397B-A17B FP8. Sovereign frontier.
- No big box yet: Venice. Do not wait on a cluster to start.

## Confidence

- Highest: Qwen 3.5/3.6 family is the open/hosted line that actually contests 2026 corporate VLMs on vision + OCR + spatial + agents.
- High: Venice is the only mainstream host that packages that line as **uncensored + vision + image gen** on one OpenAI-compatible API.
- Medium: Plus-tier hosted scores vs GPT-5.2 / Claude / Gemini — vendor/aggregator numbers, not a locked third-party eval.
- Medium: abliteration preserves vision; huihui notes they ablate the **text** path so the model stops saying “I can’t analyze this image.” Residual refusals can remain.
- Low / `this is unsure`: whether a specific 397B abliterated shard on Hugging Face is current, complete, and not a broken quant. Verify hashes and a vision smoke test before asherin depends on it.

## Next build step (when you say go)

1. Wire asherin to Venice `qwen-3-6-plus` + `qwen-image-3`.
2. Add a local OpenAI-compat fallback for `Huihui-Qwen3-VL-32B-Thinking-abliterated` or `Qwen3.6-35B-A3B` uncensored.
3. Keep corporate APIs off the default route.
