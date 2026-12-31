# HopperXceed-Dense

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **統合ハブ `CUDAXceed v1.2.1` リリース：** 本アーキテクチャ特化フォークは 6 世代ネイティブ統合エンジン **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**（`sm_70..sm_121a` + `sm_61`）からビルドされています。**[統合ハブを Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [インタラクティブセットアップハブ](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [スポンサー](https://github.com/sponsors/wjsghk7664)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <strong>日本語</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-Lean%20Dense%2FVLM-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

アップストリーム **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** から決定論的にエクスポートされた軽量スタンドアロン Hopper Dense/VLM 専用派生リポジトリです（`CX_ARCH_PACKS=hopper;ampere;portable`、`CX_MODEL_SCOPE=dense`）。

---

## 主なアーキテクチャ特長

- **軽量スタンドアロン Hopper `sm_90a` Dense/VLM エンジン**：MoE コンパイル単位ゼロ（`223` ファイル）、標準 `vx` エイリアスと共に `hxd` バイナリを出力し、ネイティブ `wgmma.mma_async`（`m64nNk16` FP16・`m64nNk32` FP8 E4M3）、ハードウェア 2D TMA、228 KiB FA3、`PDL`、50 MiB L2 常駐（`CUPTI dropped=0`、`STL=0`）を実装します。
- **ネイティブ `FITQ 2.0` & `XQ v2.2` 対応**：`FITQ 2.0`（`Container v2`、15コード・トレリス、Plain8、Block-128 A8）、`XQ v2.2`（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`、`hxq_wgmma_sm90.cuh`）、`W4A8-FP8`（`NVFP4` → FP8 E4M3 WGMMA）に加え、ロスレス `DFlash-2` 投機デコードおよび Vision VLM に対応します。
- **実機 H100 80GB SXM5 Cycle 5 Roofline 実測**：`Muse-Glimmer-1.5-30B`（`FITQ 2.0`）4K/16K/32K プリフィル **`9,883.1 / 8,960.1 / 8,095.9 tok/s`**（`5.80×`）、RAW **`125.71 tok/s`**、`C=16` **`677.23 / 764.40 tok/s`**（`4.91×`）；`Muse-30B`（`NVFP4-SP` `W4A8-FP8`）4K プリフィル **`10,067.4 tok/s`**（`5.41×`）、RAW **`84.76 tok/s`**（`3.85×`）、`C=16` **`789.15 / 870.93 tok/s`**。

---

## リポジトリプロファイル

| 項目 | 値 |
| :--- | :--- |
| **リリースバージョン** | **`v1.1.0`**（`CUDAXceed` main の `XQ v2.2` + PR #18/#19 含む同期） |
| **対象アーキテクチャ** | **Hopper (`sm_90a`)** — H100 SXM5 80GB、H100 PCIe 80GB、H100 NVL 94GB、H200 SXM 141GB、GH200 Grace Hopper |
| **モデル範囲** | **軽量スタンドアロン汎用 Dense/VLM 専用**（MoE コンパイル単位ゼロ；`Muse-Glimmer`、`Gemma 2/3/4`、`Llama 3/3.3`、`Qwen 2.5/3`、`Phi-3/4`、`EXAONE`、Vision VLM） |
| **CMake 軸** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=dense` · `HXD_CUDA_ARCH=90a-real` |
| **出力バイナリ** | `hxd` + `vx` エイリアス |
| **CUDA ツールキット** | CUDA 12.8 / 12.9+（`sm_90a` WGMMA/TMA のため 12.9+ 推奨） |
| **姉妹フォーク** | **[HopperXceed](https://github.com/wjsghk7664/HopperXceed)** |
| **量子化コーデック** | **`FITQ 2.0`**、**`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、`W4A8-FP8`（`NVFP4`）、`FP8 E4M3`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0`、GGUF |

---

## クイックスタート

### 1. ビルドとテスト

```bash
# CUDA ビルド（sm_90a、-Werror）
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DHXD_CUDA=ON -DHXD_CUDA_ARCH="90a-real" -DHXD_WERROR=ON
cmake --build build-cuda -j

# ホスト単体テスト（GPU 不要）
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DHXD_CUDA=OFF -DHXD_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 実行とサービング

```bash
# GPU 合成カーネル自己検証（0 failures 期待）
./build-cuda/hxd kcheck

# OpenAI / Anthropic / Responses / Ollama HTTP サーバー（ロスレス DFlash-2 + Vision + INT8/FP8 KV）
./build-cuda/hxd serve \
  --model ./models/model.fitq \
  --drafter ./models/drafter_dflash2.gguf \
  --max-slots 16 --paged-kv-tokens 16384 --kv-mode i8 --no-relax \
  --host 127.0.0.1 --port 8080

# hxd と併せて標準 vx エイリアスもインストールされます：
./build-cuda/vx serve ./models/model.fitq --drafter ./models/drafter_dflash2.gguf --port 8080
```

---

## 実機ハードウェア検証ベンチマーク（`v1.1.0` Cycle 5 最終）

実機 **1× NVIDIA H100 80GB HBM3 SXM5**（`sm_90a`、132 SMs、実測 HBM3 `2,905–2,972 GB/s`、`CUPTI dropped=0`、`STL=0`）実測結果：

| モデル | 量子化・配置 | 純粋プリフィル (`tok/s`) | ロスレス RAW デコード (`T=0.0`, `tok/s`) | マルチユーザーサービング (`T=0.0`, `tok/s`) | C0 → Cycle 5 最終 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | `C=1`: `101.65`/`106.15` · `C=4`: `222.76`/`231.63` · `C=8`: `394.13`/`424.69` · `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | `C=1`: `76.93`/`78.48` · `C=4`: `247.56`/`256.78` · `C=8`: `471.54`/`500.80` · `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |

---

## 検証ゲートとドキュメント

- **H100 `sm_90a` ゲート（`GCC 13.3 + CUDA 12.9`、`-DVX_WERROR=ON`）**：`hxd kcheck` `0 failure(s)`、`CUPTI dropped=0`、WGMMA `STL=0`。
- **詳細ドキュメント**：[docs/BENCHMARKS.ja.md](docs/BENCHMARKS.ja.md) · [docs/MODELS.ja.md](docs/MODELS.ja.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.ja.md](docs/RELEASE_NOTES_v1.1.0.ja.md)。

---

<!-- XCEED_HF_MODELS_START -->
## 事前量子化 Hugging Face モデル（`karwin7664`）

**HopperXceed-Dense** は軽量 **汎用 Dense & VLM 専用** エンジンとして Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) の対応 Dense/VLM チェックポイント **56** 件（全 **56** 件公開済み）をサポートします（MoE モデルは除外 — MoE + Dense 統合は兄弟リポジトリ [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed) を参照してください）。

| モデルファミリー | チェックポイント数 | 主要 / 推奨・対応チェックポイント（`karwin7664`） |
| :--- | :--- | :--- |
| **Muse-Glimmer-1.5-30B** | **26** (`26` 公開済み) | **標準**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-5.5bpw)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ) · [VTQ 3.6bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-3.6bpw) · [VTQ 4.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-4.1bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-5.1bpw)<br>**Uncensored**: ⭐ **[FITQ2 2.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-2.5bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-5.5bpw)** · ⭐ **[FITQ2 12G-Full](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-12G-Full)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-Uncensored-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win16G-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-Uncensored-VTQ) |
| **Gemma-4-31B-it** | **8** (`8` 公開済み) | **標準**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-VTQ) · [BX-Win12G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win12G-DFlash-VTQ) · [BX-Win16G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win16G-DFlash-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-Uncensored-VTQ) |
| **G4-MeroMero-31B** | **3** (`3` 公開済み) | **ファインチューン**: [v1 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-31B-FITQ-3.25bpw) · [v2 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-3.25bpw) · [v2 FITQ 4.5bpw-tp2](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) |
| **Gemma-4-12B-it** | **7** (`7` 公開済み) | **標準**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-FITQ) · [FITQ sm70-16G-32k](https://huggingface.co/karwin7664/gemma-4-12B-it-FITQ-sm70-16G-32k) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-Uncensored-FITQ) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-Uncensored-VTQ) |
| **Llama-3.3-70B-Instruct** | **6** (`6` 公開済み) | **標準**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-Uncensored-VTQ) |
| **Qwen3-32B** | **6** (`6` 公開済み) | **標準**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-Uncensored-VTQ) |

- **4 言語完全モデルカタログ（`CUDAXceed`）**：**[docs/MODELS.ja.md](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ja.md)** · **[English](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.md)** · **[한국어](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ko.md)** · **[简体中文](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.zh-CN.md)**
- **コンパニオン量子化ツール・フル MoE 兄弟リポジトリ**：[**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed)
<!-- XCEED_HF_MODELS_END -->

---

## ライセンス

[MIT ライセンス](LICENSE) の下で公開されています。サードパーティ表記については [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
