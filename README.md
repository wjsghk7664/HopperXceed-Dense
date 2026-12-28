# HopperXceed-Dense

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **Unified Hub `v1.1.0` is Live:** Built from **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** (all 6 NVIDIA architectures `sm_70..sm_121a` + `sm_61`, MoE + Dense + Mixed-GPU, native `FITQ 2.0` & `XQ v2.2`). Star & Watch **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** · [Interactive Setup Hub](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-Lean%20Dense%2FVLM-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

Specialized lean Dense/VLM derivative repository deterministically exported from upstream **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** (`CX_ARCH_PACKS=hopper;ampere;portable`, `CX_MODEL_SCOPE=dense`).

---

## Key Architecture Highlights

- **Lean Standalone Hopper `sm_90a` Dense/VLM Engine**: Zero MoE compilation units (`223` files), emitting `hxd` alongside the canonical `vx` alias with native `wgmma.mma_async` (`m64nNk16` FP16 & `m64nNk32` FP8 E4M3), hardware 2D TMA, 228 KiB FA3, `PDL`, and 50 MiB L2 persistence (`CUPTI dropped=0`, `STL=0`).
- **Native `FITQ 2.0` & `XQ v2.2` Support**: Full native `FITQ 2.0` (`Container v2`, 15 trellis codes + Plain8 + Block-128 A8), `XQ v2.2` (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`, `hxq_wgmma_sm90.cuh`), and `W4A8-FP8` (`NVFP4` → FP8 E4M3 WGMMA), plus lossless `DFlash-2` speculative decoding and vision VLM support.
- **Verified H100 80GB SXM5 Cycle 5 Roofline**: `Muse-Glimmer-1.5-30B` (`FITQ 2.0`) reaches **`9,883.1 / 8,960.1 / 8,095.9 tok/s`** 4K/16K/32K prefill (`5.80×`), **`125.71 tok/s`** RAW, and **`677.23 / 764.40 tok/s`** at `C=16` (`4.91×`); `Muse-30B` (`NVFP4-SP` `W4A8-FP8`) reaches **`10,067.4 tok/s`** 4K prefill (`5.41×`), **`84.76 tok/s`** RAW (`3.85×`), and **`789.15 / 870.93 tok/s`** at `C=16`.

---

## Repository Profile

| Property | Value |
| :--- | :--- |
| **Release Version** | **`v1.1.0`** (synced from `CUDAXceed` main incl. `XQ v2.2` + PR #18/#19) |
| **Target Architecture** | **Hopper (`sm_90a`)** — H100 SXM5 80GB, H100 PCIe 80GB, H100 NVL 94GB, H200 SXM 141GB, GH200 Grace Hopper |
| **Model Scope** | **Lean Standalone Universal Dense/VLM Only** (zero MoE compilation units; `Muse-Glimmer`, `Gemma 2/3/4`, `Llama 3/3.3`, `Qwen 2.5/3`, `Phi-3/4`, `EXAONE`, Vision VLM) |
| **CMake Axes** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=dense` · `HXD_CUDA_ARCH=90a-real` |
| **Emitted Binaries** | `hxd` + `vx` alias |
| **CUDA Toolkit** | CUDA 12.8 / 12.9+ (12.9+ recommended for `sm_90a` WGMMA/TMA) |
| **Companion Sibling Fork** | **[HopperXceed](https://github.com/wjsghk7664/HopperXceed)** |
| **Quantization Codecs** | **`FITQ 2.0`**, **`XQ v2.2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), `W4A8-FP8` (`NVFP4`), `FP8 E4M3`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF |

---

## Quick Start

### 1. Build & Test

```bash
# CUDA build (sm_90a, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DHXD_CUDA=ON -DHXD_CUDA_ARCH="90a-real" -DHXD_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DHXD_CUDA=OFF -DHXD_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. Run & Serve

```bash
# Synthetic GPU kernel self-check (0 failures expected)
./build-cuda/hxd kcheck

# OpenAI / Anthropic / Responses / Ollama HTTP server (lossless DFlash-2 + Vision + INT8/FP8 KV)
./build-cuda/hxd serve \
  --model ./models/model.fitq \
  --drafter ./models/drafter_dflash2.gguf \
  --max-slots 16 --paged-kv-tokens 16384 --kv-mode i8 --no-relax \
  --host 127.0.0.1 --port 8080

# Canonical vx alias is also installed alongside hxd:
./build-cuda/vx serve ./models/model.fitq --drafter ./models/drafter_dflash2.gguf --port 8080
```

---

## Verified Physical Benchmarks (`v1.1.0` Cycle 5 Final)

Verified verbatim on **1× NVIDIA H100 80GB HBM3 SXM5** (`sm_90a`, 132 SMs, measured HBM3 `2,905–2,972 GB/s`, `CUPTI dropped=0`, `STL=0`):

| Model | Quantization & Placement | Pure Prefill (`tok/s`) | Lossless RAW Decode (`T=0.0`, `tok/s`) | Multi-User Serve (`T=0.0`, `tok/s`) | C0 → Cycle 5 Final |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | `C=1`: `101.65`/`106.15` · `C=4`: `222.76`/`231.63` · `C=8`: `394.13`/`424.69` · `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | `C=1`: `76.93`/`78.48` · `C=4`: `247.56`/`256.78` · `C=8`: `471.54`/`500.80` · `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |

---

## Verification & Documentation

- **H100 `sm_90a` Gate (`GCC 13.3 + CUDA 12.9`, `-DVX_WERROR=ON`)**: `hxd kcheck` `0 failure(s)`, `CUPTI dropped=0`, WGMMA `STL=0`.
- **Full Documentation**: [docs/BENCHMARKS.md](docs/BENCHMARKS.md) · [docs/MODELS.md](docs/MODELS.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.md](docs/RELEASE_NOTES_v1.1.0.md).
- **License**: [MIT](LICENSE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
