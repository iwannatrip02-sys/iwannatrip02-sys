### Nauta IA

I run AI agents locally on modest hardware and measure what actually happens: engine, model, quantization and the agent harness.

- **Hardware:** AMD RX 5500 XT 8 GB, Ryzen 5 3600, 16 GB RAM.
- **Rules:**
  - Every number comes from logs on this machine.
  - Predictions are written before measuring and kept when they fail.
  - Each study ships its scripts and raw data.

**Latest:** [Hybrid models were re-reading their system prompt in llama.cpp](https://github.com/iwannatrip02-sys/local-ai-lab/tree/main/studies/01-hybrid-checkpoints): 19.7 % of prompt-reading time, fixed with one setting at the same RAM.

All studies: [local-ai-lab](https://github.com/iwannatrip02-sys/local-ai-lab) · X: [@i_wanna_trip](https://x.com/i_wanna_trip)

---
*En español:* corro agentes de IA en local con hardware modesto y mido lo que de verdad pasa. Publico cada estudio con sus datos y su código.
