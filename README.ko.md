# HopperXceed-Dense

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **통합 본진 `CUDAXceed v1.2.4` 출시:** 이 세대 특화 포크는 6개 네이티브 아키텍처(`sm_70..sm_121a` + `sm_61`) 통합 엔진 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**에서 빌드됩니다. **[본진 Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [인터랙티브 셋업 허브](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [후원하기](https://github.com/sponsors/wjsghk7664)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>한국어</strong> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.2.4-10B981.svg" alt="Version: v1.2.4" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-Lean%20Dense%2FVLM-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.2.4-2563EB.svg" alt="Upstream CUDAXceed v1.2.4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

업스트림 **[CUDAXceed v1.2.4](https://github.com/wjsghk7664/CUDAXceed)**에서 결정론적으로 내보낸 경량 Hopper Dense/VLM 전용 파생 저장소입니다 (`CX_ARCH_PACKS=hopper;ampere;portable`, `CX_MODEL_SCOPE=dense`).

---

## 핵심 아키텍처 하이라이트

- **경량 독립형 Hopper `sm_90a` Dense/VLM 엔진**: MoE 번역 단위 0개(`223`개 파일), 표준 `vx` 별칭과 함께 `hxd` 바이너리를 생성하며 네이티브 `wgmma.mma_async` (`m64nNk16` FP16 · `m64nNk32` FP8 E4M3), 하드웨어 2D TMA, 228 KiB FA3, `PDL`, 50 MiB L2 지속성(`CUPTI dropped=0`, `STL=0`)을 지원합니다.
- **네이티브 `FITQ 2.0` 및 `XQ v2.2` 지원**: `FITQ 2.0`(`Container v2`, 15-code trellis + Plain8 + Block-128 A8), `XQ v2.2`(`VXQ v2.1`/`ATXQ v2`/`TXQ v1`, `hxq_wgmma_sm90.cuh`), `W4A8-FP8`(`NVFP4` → FP8 E4M3 WGMMA), 무손실 `DFlash-2` 투기 디코딩 및 Vision VLM을 기본 내장합니다.
- **실물 H100 80GB SXM5 Cycle 5 Roofline 실측**: `Muse-Glimmer-1.5-30B` (`FITQ 2.0`) 4K/16K/32K 프리필 **`9,883.1 / 8,960.1 / 8,095.9 tok/s`**(`5.80×`), RAW **`125.71 tok/s`**, `C=16` **`677.23 / 764.40 tok/s`**(`4.91×`); `Muse-30B` (`NVFP4-SP` `W4A8-FP8`) 4K 프리필 **`10,067.4 tok/s`**(`5.41×`), RAW **`84.76 tok/s`**(`3.85×`), `C=16` **`789.15 / 870.93 tok/s`**.

---

## 저장소 프로필

| 항목 | 값 |
| :--- | :--- |
| **릴리즈 버전** | **`v1.2.4`** (`CUDAXceed` main `XQ v2.2` + PR #18/#19 포함 동기화) |
| **대상 아키텍처** | **Hopper (`sm_90a`)** — H100 SXM5 80GB, H100 PCIe 80GB, H100 NVL 94GB, H200 SXM 141GB, GH200 Grace Hopper |
| **모델 범위** | **경량 독립형 범용 Dense/VLM 전용** (MoE 번역 단위 0개; `Muse-Glimmer`, `Gemma 2/3/4`, `Llama 3/3.3`, `Qwen 2.5/3`, `Phi-3/4`, `EXAONE`, Vision VLM) |
| **CMake 축** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=dense` · `HXD_CUDA_ARCH=90a-real` |
| **생성 바이너리** | `hxd` + `vx` 별칭 |
| **CUDA 툴킷** | CUDA 12.8 / 12.9+ (`sm_90a` WGMMA/TMA 기준 12.9+ 권장) |
| **자매 포크** | **[HopperXceed](https://github.com/wjsghk7664/HopperXceed)** |
| **양자화 코덱** | **`FITQ 2.0`**, **`XQ v2.2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), `W4A8-FP8` (`NVFP4`), `FP8 E4M3`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF |

---

## 빠른 시작

### 1. 빌드 및 테스트

```bash
# CUDA 빌드 (sm_90a, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DHXD_CUDA=ON -DHXD_CUDA_ARCH="90a-real" -DHXD_WERROR=ON
cmake --build build-cuda -j

# 호스트 단위 테스트 (GPU 불필요)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DHXD_CUDA=OFF -DHXD_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 실행 및 서빙

```bash
# GPU 합성 커널 자가 검증 (0 failures 확인)
./build-cuda/hxd kcheck

# OpenAI / Anthropic / Responses / Ollama HTTP 서버 (무손실 DFlash-2 + Vision + INT8/FP8 KV)
./build-cuda/hxd serve \
  --model ./models/model.fitq \
  --drafter ./models/drafter_dflash2.gguf \
  --max-slots 16 --paged-kv-tokens 16384 --kv-mode i8 --no-relax \
  --host 127.0.0.1 --port 8080

# hxd와 함께 표준 vx 별칭도 자동 설치됩니다:
./build-cuda/vx serve ./models/model.fitq --drafter ./models/drafter_dflash2.gguf --port 8080
```

---

## 실물 하드웨어 검증 벤치마크 (`v1.1.0` Cycle 5 최종)

실물 **1× NVIDIA H100 80GB HBM3 SXM5** (`sm_90a`, 132 SMs, 실측 HBM3 `2,905–2,972 GB/s`, `CUPTI dropped=0`, `STL=0`) 검증 결과:

| 모델 | 양자화 및 배치 | 순수 프리필 (`tok/s`) | 무손실 RAW 디코드 (`T=0.0`, `tok/s`) | 멀티 유저 서빙 (`T=0.0`, `tok/s`) | C0 → Cycle 5 최종 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | `C=1`: `101.65`/`106.15` · `C=4`: `222.76`/`231.63` · `C=8`: `394.13`/`424.69` · `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | `C=1`: `76.93`/`78.48` · `C=4`: `247.56`/`256.78` · `C=8`: `471.54`/`500.80` · `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |

---

## 검증 게이트 및 문서

- **H100 `sm_90a` 게이트 (`GCC 13.3 + CUDA 12.9`, `-DVX_WERROR=ON`)**: `hxd kcheck` `0 failure(s)`, `CUPTI dropped=0`, WGMMA `STL=0`.
- **전체 문서**: [docs/BENCHMARKS.ko.md](docs/BENCHMARKS.ko.md) · [docs/MODELS.ko.md](docs/MODELS.ko.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.ko.md](docs/RELEASE_NOTES_v1.1.0.ko.md).

---

<!-- XCEED_HF_MODELS_START -->
## 사전 양자화 Hugging Face 모델 (`karwin7664`)

**HopperXceed-Dense**는 경량 **범용 Dense & VLM 전용** 엔진으로 Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664)의 호환 Dense/VLM 체크포인트 **56**종(전체 **56**종 라이브)을 지원합니다(MoE 모델 제외 — MoE + Dense 통합은 형제 저장소 [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed) 참고).

| 모델 패밀리 | 체크포인트 | 주력 / 권장 및 호환 체크포인트 (`karwin7664`) |
| :--- | :--- | :--- |
| **Muse-Glimmer-1.5-30B** | **26** (`26` 라이브) | **표준**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-5.5bpw)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ) · [VTQ 3.6bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-3.6bpw) · [VTQ 4.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-4.1bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-VTQ-5.1bpw)<br>**Uncensored**: ⭐ **[FITQ2 2.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-2.5bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-5.5bpw)** · ⭐ **[FITQ2 12G-Full](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-12G-Full)** · ⭐ **[FITQ2 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k)** · [FITQ 3.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-3.5bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-4.5bpw) · [FITQ 5.5bpw](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-5.5bpw) · [FITQ 16G-32k](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ-16G-32k) · [AX-NVFP4](https://huggingface.co/karwin7664/AX-Muse-Glimmer-1.5-30B-Uncensored-NVFP4) · [BX-Win12G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win12G-NVFP4-VTQ) · [BX-Win16G NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Uncensored-Win16G-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Muse-Glimmer-1.5-30B-Uncensored-VTQ) |
| **Gemma-4-31B-it** | **8** (`8` 라이브) | **표준**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-VTQ) · [BX-Win12G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win12G-DFlash-VTQ) · [BX-Win16G DFlash-VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-Win16G-DFlash-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-31B-it-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-31B-it-Uncensored-VTQ) |
| **G4-MeroMero-31B** | **3** (`3` 라이브) | **파인튜닝**: [v1 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-31B-FITQ-3.25bpw) · [v2 FITQ 3.25bpw](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-3.25bpw) · [v2 FITQ 4.5bpw-tp2](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) |
| **Gemma-4-12B-it** | **7** (`7` 라이브) | **표준**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-FITQ) · [FITQ sm70-16G-32k](https://huggingface.co/karwin7664/gemma-4-12B-it-FITQ-sm70-16G-32k) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Gemma-4-12B-it-Uncensored-FITQ) · [BX-NVFP4](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Gemma-4-12B-it-Uncensored-VTQ) |
| **Llama-3.3-70B-Instruct** | **6** (`6` 라이브) | **표준**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Llama-3.3-70B-Instruct-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Llama-3.3-70B-Instruct-Uncensored-VTQ) |
| **Qwen3-32B** | **6** (`6` 라이브) | **표준**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-VTQ)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-Qwen3-32B-Uncensored-FITQ) · [BX-NVFP4+VTQ](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) · [VX-VTQ](https://huggingface.co/karwin7664/VX-Qwen3-32B-Uncensored-VTQ) |

- **전체 4개국어 모델 카탈로그 (`CUDAXceed`)**: **[docs/MODELS.ko.md](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ko.md)** · **[English](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.md)** · **[简体中文](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.zh-CN.md)** · **[日本語](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ja.md)**
- **동반 양자화 도구 및 통합 MoE 형제 저장소**: [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**HopperXceed**](https://github.com/wjsghk7664/HopperXceed)
<!-- XCEED_HF_MODELS_END -->

---

## 라이선스

[MIT 라이선스](LICENSE)로 배포됩니다. 제3자 고지 사항은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고하세요.
