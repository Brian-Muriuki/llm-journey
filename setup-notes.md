# Local model setup notes

I set up Ollama, LM Studio, VS Code, and uv for Python. I then tested all three models in Ollama through the terminal and chatted with Qwen3.5 4B in LM Studio.

## Measurements

Prompt: "hello, could you introduce yourself in one short sentence"

| Model | Disk size, approx. | Loaded memory | Total time | Generation speed | Generated tokens |
|---|---:|---:|---:|---:|---:|
| Qwen3.5 9B | 7.6 GB | 7.6 GB | 28.64 s | 25.33 tokens/s | 678 |
| Qwen3.5 4B | 4.0 GB | 4.1 GB | 85.45 s | 28.35 tokens/s | 2413 |
| Gemma 4 E4B | 9.5 GB | 9.4 GB | 9.73 s | 32.48 tokens/s | 296 |

The memory values above are snapshots reported by `ollama ps`. Generated token counts include thinking. These measurements are from one greeting test per model.

Ollama ran all three models using its MLX execution engine. Each model was reported as fully GPU-loaded, with a configured context length of 4096 tokens.

## Commands

- `ollama pull <tag>`: downloads a model to disk.
- `ollama list`: lists models saved on disk and their sizes.
- `ollama ps`: lists models currently loaded and their memory footprint.
- `ollama run <tag> --verbose`: starts a chat and reports timing statistics.
- `ollama stop <tag>`: unloads a model while keeping its downloaded files.

## Observations

Tokens per second alone does not tell me how quickly I will receive a complete answer. Qwen3.5 4B generated tokens faster than Qwen3.5 9B, but it generated many more tokens and took much longer to answer the same simple question. Gemma had the highest generation speed and the shortest total response time in this test.

I also noticed that the Qwen models mentioned Google in their thinking text when asked to introduce themselves, even though Qwen was developed by Alibaba.
