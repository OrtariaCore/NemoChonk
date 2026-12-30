# Let your AI agent install NemoChonk

Instructions for a coding agent. Stop and ask the user before anything that needs sudo.

1. **Check.** Linux, a GeForce RTX 3000, 4000 or 5000 with 8 GB or more, 32 GB of RAM, NVIDIA driver 580 or newer, `nvcc` 13 or newer, 45 GB of free disk. If one is missing, say so and stop.
2. **Build.** `git clone https://github.com/OrtariaCore/OrtariaCore && cd OrtariaCore && make cuda-rtx`
3. **Download** one file into `models/nemochonk`: `nano-iq2s-m5r2.gguf` for 16 GB of GPU memory and more, `nano-iq2xxs-m5r2.gguf` below.
   `hf download OrtariaCore/NemoChonk-Nano-95B-GGUF <file> --local-dir models/nemochonk`
4. **Start.** `./scripts/serve-auto.sh models/nemochonk 8080`. It chooses its settings from the free memory of the card.
5. **Check the answer.** `curl http://127.0.0.1:8080/v1/models`, then one question on `/v1/chat/completions`. Report the measured speed, not the one of the README.
6. **Connect** the user's tools, if asked: OpenAI-compatible address `http://127.0.0.1:8080/v1`.
