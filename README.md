<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.svg"><img src="assets/lockup-light.svg" alt="OrtariaCore" width="340"></picture>

# NemoChonk Nano 95B-A7B

**A 95-billion-parameter model on one gaming card: 381 tokens per second on an RTX 5090, 198 on an RTX 3090, 77 on an 8 GB RTX 3070.**

[Files](https://huggingface.co/OrtariaCore/NemoChonk-Nano-95B-GGUF) · [Engine](https://github.com/OrtariaCore/OrtariaCore) · [Speed](#speed) · [Quality](#quality) · [Install](#install) · [Limits](#limits)

</div>

Mistral 5 Nano, the largest of the three OrtariaCore models. It needs **32 GB of RAM**: what does not fit on the card waits there, and the disk is not used while it writes.

| Card | File | Size | Context |
|---|---|---:|---:|
| 16 GB and more | `nano-iq2s-m5r2.gguf` | 34.8 GB | 262,144 |
| 8 and 12 GB | `nano-iq2xxs-m5r2.gguf` | 28.8 GB | 131,072 |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/speed-dark.svg"><img src="assets/speed-light.svg" alt="Writing speed of NemoChonk on six cards" width="820"></picture>

## Speed

| Card | Prose, tok/s | Code, tok/s | Prose, top_p 0.95 | Code, top_p 0.95 | Reading 7K, tok/s | First token |
|---|---:|---:|---:|---:|---:|---:|
| RTX 5090 | **381** (371–394) | **409** (390–459) | **352** (346–375) | **405** (390–428) | 8,455 | 39 ms |
| RTX 4090 | **238** (230–249) | **259** (249–266) | **231** (223–240) | **261** (236–280) | 4,581 | 135 ms |
| RTX 3090 | **198** (196–200) | **213** (212–213) | **186** (184–188) | **209** (201–216) | 3,039 | 151 ms |
| RTX 5070 Ti | **173** (160–179) | **188** (175–195) | **169** (162–177) | **178** (172–187) | 3,002 | 269 ms |
| RTX 5070 Ti (slow bus) | **132** (123–144) | **143** (131–145) | **130** (124–137) | **134** (131–142) | 1,845 | 445 ms |
| RTX 5070 | **163** (156–175) | **175** (172–184) | **156** (154–163) | **169** (165–182) | 2,004 | 248 ms |
| RTX 3070 | **77** (74–78) | **81** (77–84) | **76** (74–77) | **82** (77–84) | 1,085 | 489 ms |

**The bus matters.** When the experts do not all fit on the card, they travel over PCIe. The two RTX 5070 Ti lines are two computers: 27.5 GB/s for the first, 14.1 GB/s for the slow one.

### Longer documents

Reading speed, and the time before the first token of the answer.

| Card | about 15K tokens | about 30K tokens |
|---|---:|---:|
| RTX 5090 | 8,510 (1.6 s) | 8,859 (3.1 s) |
| RTX 4090 | 4,897 (2.7 s) | 5,582 (4.8 s) |
| RTX 3090 | 3,205 (4.2 s) | – |
| RTX 5070 Ti | 3,343 (4.0 s) | 3,627 (7.5 s) |
| RTX 5070 Ti (slow bus) | 2,082 (6.4 s) | 2,309 (11.7 s) |
| RTX 5070 | 2,192 (6.1 s) | 2,333 (11.6 s) |
| RTX 3070 | 1,152 (11.6 s) | 1,190 (22.8 s) |

On our RTX 3090, longer still:

| Tokens read | Before our work | Now |
|---:|---:|---:|
| 8,192 | 4.0 s | **2.4 s** |
| 32,768 | 17.2 s | **10.0 s** |
| 128,676 | 82.9 s | **41.5 s** |
| 224,775 | 172.8 s | **75.1 s** |

The three facts hidden in the two longest were found. With 24 GB, another question on the same 224,700 tokens starts after 1.1 s: the document is not read again.

## Memory, power and answers

| Card | GPU memory, peak | RAM of the server, peak | Power, highest seen | Right answers, of 20 |
|---|---:|---:|---:|---:|
| RTX 5090 | 31,331 MiB | 14,298 MiB | 506 W | 19 (French 5/6, maths 8/8, code 6/6) |
| RTX 4090 | 23,425 MiB | 22,009 MiB | 396 W | 19 (French 5/6, maths 8/8, code 6/6) |
| RTX 3090 | 23,285 MiB | 21,996 MiB | 349 W | not run |
| RTX 5070 Ti | 14,972 MiB | 23,950 MiB | 260 W | 19 (French 5/6, maths 8/8, code 6/6) |
| RTX 5070 Ti (slow bus) | 14,729 MiB | 23,910 MiB | 220 W | 19 (French 5/6, maths 8/8, code 6/6) |
| RTX 5070 | 10,841 MiB | 24,201 MiB | 189 W | 19 (French 5/6, maths 8/8, code 6/6) |
| RTX 3070 | 6,720 MiB | 24,732 MiB | 199 W | 19 (French 5/6, maths 8/8, code 6/6) |

## Quality

Against the full-precision model, on 31 texts and 4,960 positions. The 60 tasks are ours, checked by a program; [they are in the engine's repository](https://github.com/OrtariaCore/OrtariaCore/tree/main/eval).

| File | Mean KL divergence (approximate) | Same first choice | 60 tasks |
|---|---:|---:|---:|
| Our earlier 3-bit file | 0.149 | 91.4 % | 58 |
| `IQ2_S`, 16 GB and more | 0.171 | 89.8 % | 57 |
| `IQ2_XXS`, 8 and 12 GB | 0.243 | 85.9 % | 57 |

The 60 tasks do not separate the three files, and do not prove that they are equal. The first two columns do: each step down is less faithful.

The authors of these 2-bit weights, ISTA-DASLab, published this for them (not measured by us):

| Weights | AIME25 | GPQA-D | LCB v6 | TB 2.1 | DeepSWE 1.1 | Average |
|---|---:|---:|---:|---:|---:|---:|
| Original | 93.96 | 89.56 | 88.57 | 86.52 | 70.80 | 85.88 |
| `IQ2_S` | 90.21 | 90.07 | 87.81 | 87.64 | 68.14 | 84.77 |
| `IQ2_XXS` | 93.33 | 88.89 | 89.71 | 82.02 | 57.52 | 82.29 |

`IQ2_XXS` loses mostly on long programming work.

### The 3-bit file against the 2-bit one

Same RTX 3090, nine texts, temperature 1: 116 tok/s with [our earlier 3-bit file](https://huggingface.co/OrtariaCore/NemoChonk-Nano-95B-Q3K-GPTQ-GGUF), 219 with `IQ2_S`. The page of the 3-bit file, with its screenshots against the official API, is [kept here](https://github.com/OrtariaCore/OrtariaCore/blob/main/docs/NEMOCHONK.md).

## Install

[OrtariaCore](https://github.com/OrtariaCore/OrtariaCore) is the engine that runs this model. It needs a GeForce RTX 3000, 4000 or 5000 and the NVIDIA driver 580 or newer. It installs for your account, without administrator rights, and there is nothing else to install.

```bash
# Linux
curl -fsSL https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.sh | sh
```

```powershell
# Windows, PowerShell
irm https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.ps1 | iex
```

Then, on both:

```bash
ortariacore get nemochonk
ortariacore run nemochonk
```

`get` downloads the version for your card and your RAM: 36.5 GB, or 30.6 GB for the compact one, with the image encoder, checks the files, and goes on from where it was if it is cut. `run` chooses the settings from the memory that is free, then the OpenAI-compatible API is at `http://127.0.0.1:8080/v1`. Ctrl+C stops it. [First question, other programs, problems](https://github.com/OrtariaCore/OrtariaCore#3-start-it).

### Which version, with how much RAM

The table at the top goes by the card. The RAM that is free counts too, and `ortariacore get nemochonk` looks at both. With a 16 GB card and less than about 23,700 MiB of RAM free, it takes the compact version, `nano-iq2xxs-m5r2.gguf`. To choose yourself: `ortariacore get nemochonk normal` or `ortariacore get nemochonk compact`.

Tried on 31 December 2026 with 16 GB of an RTX 3090, the rest of its memory being taken, and a simulated amount of free RAM:

| Version | Free RAM | Result |
|---|---:|---|
| compact | 17,500 MiB | starts, answers right, reads an image |
| compact | 16,500 MiB | starts, answers right |
| normal | 17,500 MiB | does not start: says that 3,652 MiB are missing |
| normal | 24,600 MiB | starts and answers right, even when other programs take 1,100 MiB while it loads |

When the RAM runs short while it loads, the engine first gives up its optional copies. If that is not enough, it stops and says how much is missing. This was not tried on a real 16 GB card, nor on Windows.

**Windows is a test version: its engine has never run on a graphics card there.** All the figures of this page come from Linux.

**By hand**, on Linux, with the CUDA toolkit 13 and an NVIDIA driver 580 or newer:

```bash
git clone https://github.com/OrtariaCore/OrtariaCore
cd OrtariaCore
make cuda-rtx

# 16 GB and more; nano-iq2xxs-m5r2.gguf for 8 and 12 GB
hf download OrtariaCore/NemoChonk-Nano-95B-GGUF nano-iq2s-m5r2.gguf --local-dir models/nemochonk
./scripts/serve-auto.sh models/nemochonk 8080
```

The OpenAI-compatible API is then at `http://127.0.0.1:8080/v1`.

Mistral advises temperature 1, top_p 1 and min_p 0.005: the server uses them when you send nothing. The table above shows what top_p 0.95 costs.


## Limits

- **2 to 3 bits per weight.** It is not the full-precision model.
- 32 GB of RAM. Close what you do not use: up to 24 GiB go to the server.
- Not measured: RTX 3060 and RTX 4060 Ti, because the computers we rented had 16 GB of RAM.
- One request at a time, on one card.
- Radeon: the code is written, and has never run on a real card.

## How it was measured

- 28 and 29 December 2026, Linux, one request at a time, through the HTTP API. Temperature 1, top_p 1; the two top_p 0.95 columns are separate runs.
- Tables give the median, with the slowest and the fastest answer in brackets. Six answers for each kind of text, two on the RTX 3090. Nothing was discarded.
- Each document was read once. The 7K figure is the median of three documents, one on the RTX 3090.
- The cards other than the RTX 3090 were rented, each in a different computer: the differences between two cards also come from the processor, the RAM and the bus.
- The 20 questions are ours, checked by a program, at temperature 0. They are too few to rank models: they show that a card gives sound answers.
- The published engine has small fixes made after most of these runs.

All the figures, in one file: [`results.json`](results.json).

### The computers

| Card | Processor | RAM seen by the system | Bus to the card, measured | Power limit | Driver |
|---|---|---:|---:|---:|---|
| RTX 5090 | AMD Ryzen 7 7800X3D 8-Core Processor | 31 GB | 48.9 GB/s | 500 W | 580.178.04 |
| RTX 4090 | AMD Ryzen 5 7600 6-Core Processor | 31 GB | 25.6 GB/s | 450 W | 580.178.04 |
| RTX 3090 | our own computer | – | PCIe 4.0 x16 | 350 W | – |
| RTX 5070 Ti | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 27.5 GB/s | 300 W | 620.73.04 |
| RTX 5070 Ti (slow bus) | Core™ i5-14500 | 32 GB | 14.1 GB/s | 250 W | 595.112.07 |
| RTX 5070 | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 27.5 GB/s | 250 W | 615.71.09 |
| RTX 3070 | AMD Ryzen 5 3600 6-Core Processor | 32 GB | 18.9 GB/s | 240 W | 595.99.02 |

## Credits

[Mistral AI](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (model; attribution notice: **2026 - Mistral**), [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) (2-bit experts), Diego Carlino (Mistral 5 support in ds4), [Strata](https://github.com/Niko1221/Strata) (MIT, used as a reference), and [ds4](https://github.com/antirez/ds4) by Salvatore Sanfilippo and contributors, the project our engine is built on.

Weights: [Mistral 5 Ecosystem Open-Weight License](LICENSE-MISTRAL5.md), with extra conditions for companies that sell access to the model. Engine: MIT.
