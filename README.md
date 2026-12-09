# My AI setup

## The hardware

- **CPU:** AMD Ryzen 7 9800X3D
- **GPU:** 2× NVIDIA GeForce RTX 3090 24 GB (ASUS ROG Strix + MSI SUPRIM X) — 48 GB VRAM total
- **RAM:** 128 GB DDR5-5600 (2× 64 GB)
- **Motherboard:** Gigabyte B850 AI TOP
- **Storage:** Samsung 990 EVO Plus 4 TB NVMe

## The inference and model

I use [Strata](https://github.com/Niko1221/Strata) terminal with `Qwen3.8-Flash-Next`. Quant IQ3_S. With some VM's and normal usage 120GB are used. I use Windows.

## The harness

I use [OpenCode](https://github.com/anomalyco/opencode) terminal with [`opencode.json`](opencode.json).

### Web search

OpenCode WebSearch is disabled because using [SearXNG](https://github.com/searxng/searxng) is better for this. Have your own instance (I use docker).

MCP is [mcp-searxng](https://github.com/ihor-sokoliuk/mcp-searxng). MCP config per repo or global. I prefer per repo to save as much context as I can.
