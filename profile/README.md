<div align="center">
  <img src="https://dwim.sh/hero.png" width="200" alt="dwim logo: a small robot sitting cross-legged, eyes closed, at peace">

# dwim

*Do what I mean.*

**A coding agent you control.**

The harness and local inference engine, in one Rust program. Local by
default — no API key and nothing leaves your machine. Cloud on demand to
run inference via provider when you need it.

[![Model: Inkling-2-Mini](https://img.shields.io/badge/Model-Inkling--2--Mini-3ec98a)](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
[![Model: Inkling-2-Small](https://img.shields.io/badge/Model-Inkling--2--Small-3ec98a)](https://openrouter.ai/thinkingmachines/inkling-2-small)
[![Model: Qwen4-35B-A3B](https://img.shields.io/badge/Model-Qwen4--35B--A3B-3ec98a)](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
[![Model: Qwen4 Max](https://img.shields.io/badge/Model-Qwen4--Max-3ec98a)](https://openrouter.ai/qwen/qwen4-max)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/dwim-sh/dwim/blob/main/LICENSE.md)

[GitHub](https://github.com/dwim-sh/dwim) · [Website](https://dwim.sh/) · [Docs](https://dwim.sh/docs/)

</div>

> [!NOTE]
> dwim runs shell commands on your machine as part of its work, so please
> run it in a secure environment such as a sandbox.

## Getting started

Install the latest release:

```console
curl -fsSL https://dwim.sh/install.sh | sh
```

Or the latest development version:

```console
cargo install --git https://github.com/dwim-sh/dwim
```

Then run `dwim` in a project directory. It opens a shell where you type
what you want and the agent reads files, runs commands, and answers. The
model (17.6 GB) is downloaded on first use, or `dwim --download` fetches
it ahead of time. To ask one thing and exit:

```console
dwim "Explain this codebase to me in one sentence."
```

## Why dwim

- **Runs on your machine by default.** Inkling-2-Mini, 26B parameters
  with 3.4B active, on Metal, CUDA or Vulkan, in 17.6 GB at four bits —
  it needs 32 GiB of memory.
- **Cloud on demand.** Any model can run at a host instead, such as
  OpenRouter or Vercel's AI Gateway, and a session moves between your
  machine and the cloud without losing the conversation.
- **Your own server.** Give `/login` the address of a llama.cpp or vLLM
  server running Inkling 2 or Qwen4, and the session runs there.
- **Your pick of models.** `/model` moves a session between two families,
  each with a model for your machine and a larger one for the cloud.

The [full README](https://github.com/dwim-sh/dwim/blob/main/README.md)
has the rest: the interface, benchmarks, and more.
