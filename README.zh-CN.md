# HopperXceed-Dense

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **统一主仓库 `CUDAXceed v1.2.4` 发布：** 本架构专用分支构建自 6 大原生架构（`sm_70..sm_121a` + `sm_61`）统一引擎 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**。**[主仓库 Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [交互式配置中心](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [赞助支持](https://github.com/sponsors/wjsghk7664)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.2.4-10B981.svg" alt="Version: v1.2.4" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-Lean%20Dense%2FVLM-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.2.4-2563EB.svg" alt="Upstream CUDAXceed v1.2.4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

由上游 **[CUDAXceed v1.2.4](https://github.com/wjsghk7664/CUDAXceed)** 确定性导出的精简版 Hopper Dense/VLM 专属衍生仓库（`CX_ARCH_PACKS=hopper;ampere;portable`，`CX_MODEL_SCOPE=dense`）。

---

## 核心架构亮点

- **精简独立 Hopper `sm_90a` Dense/VLM 引擎**：零 MoE 编译单元（`223` 个文件），输出 `hxd` 及标准 `vx` 别名，内置原生 `wgmma.mma_async`（`m64nNk16` FP16 与 `m64nNk32` FP8 E4M3）、硬件 2D TMA、228 KiB FA3、`PDL` 以及 50 MiB L2 驻留（`CUPTI dropped=0`、`STL=0`）。
- **原生 `FITQ 2.0` 与 `XQ v2.2` 支持**：完整支持 `FITQ 2.0`（`Container v2`、15 码网格、Plain8、Block-128 A8）、`XQ v2.2`（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`、`hxq_wgmma_sm90.cuh`）以及 `W4A8-FP8`（`NVFP4` → FP8 E4M3 WGMMA），支持无损 `DFlash-2` 投机解码与视觉 VLM。
- **H100 80GB SXM5 Cycle 5 Roofline 实测**：`Muse-Glimmer-1.5-30B`（`FITQ 2.0`）4K/16K/32K 预填充 **`9,883.1 / 8,960.1 / 8,095.9 tok/s`**（`5.80×`）、RAW **`125.71 tok/s`**、`C=16` **`677.23 / 764.40 tok/s`**（`4.91×`）；`Muse-30B`（`NVFP4-SP` `W4A8-FP8`）4K 预填充 **`10,067.4 tok/s`**（`5.41×`）、RAW **`84.76 tok/s`**（`3.85×`）、`C=16` **`789.15 / 870.93 tok/s`**。

---

## 仓库配置

| 属性 | 说明 |
| :--- | :--- |
| **发布版本** | **`v1.2.4`**（同步自 `CUDAXceed` main，含 `XQ v2.2` + PR #18/#19） |
| **目标架构** | **Hopper (`sm_90a`)** — H100 SXM5 80GB、H100 PCIe 80GB、H100 NVL 94GB、H200 SXM 141GB、GH200 Grace Hopper |
| **模型范围** | **精简独立通用 Dense/VLM 专用**（零 MoE 编译单元；`Muse-Glimmer`、`Gemma 2/3/4`、`Llama 3/3.3`、`Qwen 2.5/3`、`Phi-3/4`、`EXAONE`、Vision VLM） |
| **CMake 参数轴** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=dense` · `HXD_CUDA_ARCH=90a-real` |
| **输出二进制** | `hxd` + `vx` 别名 |
| **CUDA 工具链** | CUDA 12.8 / 12.9+（推荐 12.9+ 以启用 `sm_90a` WGMMA/TMA） |
| **姊妹仓库** | **[HopperXceed](https://github.com/wjsghk7664/HopperXceed)** |
| **量化编解码器** | **`FITQ 2.0`**、**`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、`W4A8-FP8`（`NVFP4`）、`FP8 E4M3`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0`、GGUF |

---

## 快速开始

### 1. 构建与测试

```bash
# CUDA 构建（sm_90a，-Werror）
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DHXD_CUDA=ON -DHXD_CUDA_ARCH="90a-real" -DHXD_WERROR=ON
cmake --build build-cuda -j

# 仅主机单元测试（无需 GPU）
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DHXD_CUDA=OFF -DHXD_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 运行与服务

```bash
# GPU 合成内核自检（预期 0 failures）
./build-cuda/hxd kcheck

# OpenAI / Anthropic / Responses / Ollama HTTP 服务（无损 DFlash-2 + Vision + INT8/FP8 KV）
./build-cuda/hxd serve \
  --model ./models/model.fitq \
  --drafter ./models/drafter_dflash2.gguf \
  --max-slots 16 --paged-kv-tokens 16384 --kv-mode i8 --no-relax \
  --host 127.0.0.1 --port 8080

# 同时安装标准 vx 别名：
./build-cuda/vx serve ./models/model.fitq --drafter ./models/drafter_dflash2.gguf --port 8080
```

---

## 物理硬件实测基准（`v1.1.0` Cycle 5 终版）

实机 **1× NVIDIA H100 80GB HBM3 SXM5**（`sm_90a`，132 SMs，实测 HBM3 `2,905–2,972 GB/s`，`CUPTI dropped=0`，`STL=0`）验证数据：

| 模型 | 量化与放置 | 纯预填充 (`tok/s`) | 无损 RAW 解码 (`T=0.0`, `tok/s`) | 多并发服务 (`T=0.0`, `tok/s`) | C0 → Cycle 5 终版 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | `C=1`: `101.65`/`106.15` · `C=4`: `222.76`/`231.63` · `C=8`: `394.13`/`424.69` · `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | `C=1`: `76.93`/`78.48` · `C=4`: `247.56`/`256.78` · `C=8`: `471.54`/`500.80` · `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |

---

## 验证门禁与文档

- **H100 `sm_90a` 验证门禁（`GCC 13.3 + CUDA 12.9`，`-DVX_WERROR=ON`）**：`hxd kcheck` `0 failure(s)`、`CUPTI dropped=0`、WGMMA `STL=0`。
- **完整文档**：[docs/BENCHMARKS.zh-CN.md](docs/BENCHMARKS.zh-CN.md) · [docs/MODELS.zh-CN.md](docs/MODELS.zh-CN.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.zh-CN.md](docs/RELEASE_NOTES_v1.1.0.zh-CN.md)。

---

<!-- XCEED_HF_MODELS_START -->
## 预量化 Hugging Face 模型（`karwin7664`）

**HopperXceed-Dense** 为精简 **通用 Dense 与 VLM 专用** 引擎，兼容 Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) 下的 **56** 个 Dense/VLM 检查点（全部 **56** 个已上线；不包含 MoE 模型 —— 如需 MoE + Dense 请前往兄弟仓库 [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed)）。

| 模型家族 | 检查点数 | 主力 / 推荐与兼容检查点（`karwin7664`） |
| :--- | :--- | :--- |
| **Muse-Glimmer-1.5-30B** | **26** (`26` 已上线) | **标准版**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-5.5bpw)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ) · [VTQ 3.6bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-3.6bpw) · [VTQ 4.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-4.1bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-5.1bpw)<br>**Uncensored**: ⭐ **[FITQ2 2.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-2.5bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-5.5bpw)** · ⭐ **[FITQ2 12G-Full](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-12G-Full)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-Uncensored-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win16G-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-Uncensored-VTQ) |
| **Gemma-4-31B-it** | **8** (`8` 已上线) | **标准版**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-VTQ) · [BX-Win12G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win12G-DFlash-VTQ) · [BX-Win16G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win16G-DFlash-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-Uncensored-VTQ) |
| **G4-MeroMero-31B** | **3** (`3` 已上线) | **微调版**: [v1 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-31B-FITQ-3.25bpw) · [v2 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-3.25bpw) · [v2 FITQ 4.5bpw-tp2](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) |
| **Gemma-4-12B-it** | **7** (`7` 已上线) | **标准版**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-FITQ) · [FITQ sm70-16G-32k](https://huggingface.co/karwin7664/gemma-4-12B-it-FITQ-sm70-16G-32k) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-Uncensored-FITQ) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-Uncensored-VTQ) |
| **Llama-3.3-70B-Instruct** | **6** (`6` 已上线) | **标准版**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-Uncensored-VTQ) |
| **Qwen3-32B** | **6** (`6` 已上线) | **标准版**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-Uncensored-VTQ) |

- **完整四语模型目录（`CUDAXceed`）**：**[docs/MODELS.zh-CN.md](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.zh-CN.md)** · **[English](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.md)** · **[한국어](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ko.md)** · **[日本語](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ja.md)**
- **配套量化工具与完整 MoE 兄弟仓库**：[**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed)
<!-- XCEED_HF_MODELS_END -->

---

## 许可证

本项目采用 [MIT 许可证](LICENSE) 发布。第三方声明请参阅 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
