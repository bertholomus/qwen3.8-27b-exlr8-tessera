# Qwen3.8 27B recipes for Tessera

<!-- banner:start -->
![Qwen3.8 27B recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Qwen3.8-27B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 2<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| Mac&nbsp;mini&nbsp;M4, 24&nbsp;GB | [Qwen3.8 27B bit235](#mac-mini-m4-24-gb-qwen38-27b-bit235) | **17.4** | **20.5** | **55** | 131,072 | 131,072&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

This Mac reads new text slowly: a new 8K prompt takes about 2 minutes before the first word, 32K about 10 minutes, and 128K about an hour. Follow-up messages start in under 2 seconds. Keep only [one very long chat](mac-mini-24gb/README.md#long-chats) open at a time.

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### Mac mini M4, 24 GB: Qwen3.8 27B bit235

[![Qwen3.8 27B bit235 on Mac mini M4, 24 GB: 17.4 tok/s for one session, 20.5 tok/s in total for 2 sessions, 55 tok/s prefill, 131,072 tokens of context](docs/cards/mac-mini-24gb.svg)](mac-mini-24gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/qwen3.8-27b-exlr8-tessera#cb6e95d82b09eb8ae97550509689f6755f118349 serve
```

Tested: 2026-12-24 on an M4 with tesserax 0.8.20. It answered a chat of 128,000 tokens, then 2 sessions ran for 40 minutes: 45 requests finished with no errors, and at least 13% of memory stayed free.

**[Recipe and full results](mac-mini-24gb/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `qwen3.8-27b` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen3.8-27b", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->

<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/qwen38/)

| Weights | EXLR8 bit235 |
| --- | --- |
| Used on | Mac mini |
| Bits per weight | 3.62 |
| Loaded size | 12 GiB |
| **Fidelity** | **90.5%** |
| in code | 93.8% |
| in agent work | 81.2% |
| in long text | 91.8% |
| in reasoning | 97.0% |
| in prose | 91.6% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

At this size some GGUF files stay closer to the original model, as the picture shows. The recipe also shrinks the output layer from BF16 to 4 bits when it loads, to fit in 24 GB. The QuantMark score does not include that step.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. bit235 means the model's layers use 2.35 bits per weight on average. The word tables stay at 16 bits in the download, so the average over the whole file is higher.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights, with the drafter inside: [kindlingai/qwen3.8-27b-exlr8-bit235](https://huggingface.co/kindlingai/qwen3.8-27b-exlr8-bit235/tree/f107b46b49451e785425f5bc4eee62289b5d5a1e)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: Apache-2.0
