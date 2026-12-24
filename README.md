# amd-ai-bench

**A single binary that measures local AI on AMD Radeon and Ryzen AI machines running Linux: every way a model can reach the chip (ROCm, Vulkan, the CPU, the NPU), on the same weights, with the same requests.**

![The live dashboard with eight users](docs/screenshots/live.png)

## What it has found

Measured with this tool on a Ryzen AI Max 390 (Radeon 8050S, 128 GB, 96 GiB given to the GPU) running Qwen4-35B-A3B.

### The GPU and the NPU can work at once, at a price

![Speed each engine keeps when the GPU and the NPU work at once](docs/figures/gpu-npu-together.svg)

With one model on the GPU and one on the NPU, both answering, the GPU keeps 91 to 94% of its speed and the NPU 72 to 73%. The loss follows memory traffic and package power, which the two share. With both engines loaded, the machine also reset by itself 3 times in 24 hours with an uncorrected hardware error; it has not done so with either engine alone. The points and the scripts are on the [`lab-data`](https://github.com/luokelabs/amd-ai-bench/tree/lab-data) branch; `aab pair` runs the same test on your machine.

### ROCm and Vulkan under load

![Total tokens per second with 1 to 32 requests at once, ROCm and Vulkan](docs/figures/concurrency.svg)

One request at a time, Vulkan writes about 7% faster than ROCm (47.4 against 44.5 tokens/s). With several requests at once the two are level up to 8, and at 32 ROCm delivers 83 tokens/s in total against 75. From 4 at once, each request gets less than 60% of the speed it would have alone.

More, in the same run: the NPU writes 14 tokens/s on 58 W where the GPU writes 44 to 47 on 85 to 100 W, so a token written on the NPU costs about twice the energy; a 32k-token prompt waits 33 s for its first token on the GPU, 88 s on the NPU and 242 s on the CPU.

## Quick start

~~~sh
cargo install --git https://github.com/luokelabs/amd-ai-bench --locked   # the command is aab
aab probe   # what the tool sees
aab run     # about ten minutes per model
~~~

`aab probe` lists firmware, kernel, memory split, GPU and sensors; `aab run` writes `report.html`. Nix is in [Commands](docs/commands.md).

To measure a server you already run (Ollama, FastFlowLM, LM Studio, vLLM, your own llama.cpp): `aab run --endpoint http://localhost:11434/v1`.

## Supported hardware

| | |
|---|---|
| System | Linux on x86-64. Measuring needs an AMD machine; building the arena, `aab summary` and `aab demo` work anywhere. |
| GPU, Vulkan | Any Radeon the Vulkan driver exposes. |
| GPU, ROCm | Families with a pinned ROCm runtime in [`localbench/runtimes.json`](localbench/runtimes.json): today gfx1151 (Radeon 8050S and 8060S, Ryzen AI Max). Another runtime can be passed with `--rocm-runtime`. |
| NPU | Ryzen AI, through a server you start, such as FastFlowLM, measured with `--endpoint`. |
| CPU | A llama.cpp build of your own with `--engine-backend cpu`, or any server with `--endpoint`. |
| Tested on | Ryzen AI Max 390 with Radeon 8050S, Ubuntu 26.04, kernel 7.0.  |

## How it measures

- **The same thing on every path.** The engine build and the model weights are pinned and checked against SHA-256 sums; ROCm and Vulkan run the same file. Sampling is at temperature 0 with a fixed seed, thinking off.
- **Requests of an exact size.** Prompts are built with the engine's own tokenizer to the token (within 2% for a server the tool did not start); a reply that is not of the asked length does not count. Every measured prompt starts differently, so nothing is answered from a saved prompt unless the test is about that.
- **Medians, with the range beside them.** Warm-up requests are never recorded. Each size is asked 3 times (quick) or 5 times (standard), and the report gives the median with the lowest and highest value.
- **Proof of where the model ran.** The engine's log is read for the device, the layers placed on it and the memory taken; a run that fell back to the CPU is marked as one.
- **The machine, while it works.** GPU use, memory, package power and temperatures are read 4 times a second and cut into loading, reading the prompt and writing the reply.
- **Servers it did not start** are measured through the same requests; what cannot be read from their logs is shown as the engine's own word.
- **Two runs differ.** `aab compare` calls a change one only when the two runs' ranges do not overlap and the medians are at least 10% apart.

## Documentation

- [Commands](docs/commands.md): every command and test, other ways to install, your own models and engines, replaying recorded requests, `aab pair` and `aab compare`.
- [What a run looks like](docs/dashboard.md): the plan page, the live dashboard and its themes, the summary and the share card.
- [Earlier measurements and the Python runners](docs/earlier-measurements.md): Windows against Ubuntu, Q4 against Q8, MTP by workload, and the scripts that made them.
- [`localbench/`](localbench/README.md): the Python prototype of the same core; the Rust tool reads its registry files.
- [`data/`](data/README.md): the audited tables behind the earlier measurements.
