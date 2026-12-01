# Mifjpn-PT-Clouds — Lightweight Dual-Layer Spherical Cloud Edition

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/mifjpn/mifjpn-pt-clouds/blob/main/LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20%20--%2026.x-brightgreen.svg)](https://www.minecraft.net/)
[![Iris + Sodium](https://img.shields.io/badge/Iris%20%2B%20Sodium-Required-orange.svg)](https://irisshaders.dev/)
[![LabPBR](https://img.shields.io/badge/Material-LabPBR%201.3-purple.svg)](https://shaderlabs.org/wiki/LabPBR_Material_Standard)

> **Edition Scope — Lightweight Dual-Layer Spherical Cloud Edition (`Midrange GPU Tier`)**
> Expands the sky dome to a 22 km spherical dual-layer cloud system and crisp cerulean-cobalt ozone atmosphere while retaining the fast, low-bandwidth lighting and post-processing pipeline of `Mifjpn-PT`.

## Mifjpn-PT Series Comparison

Each edition compiles a distinct GLSL program topology and texture-fetch budget matched to its target hardware tier:

| Edition | Target Tier & Design Goal | Cloud & Sky Architecture | Denoiser & Weather Pipeline |
| :--- | :--- | :--- | :--- |
| **[`Mifjpn-PT`](https://github.com/mifjpn/mifjpn-pt)** | **Standard Single-Layer**<br>Entry to Midrange GPUs | 9 km planar 3D volumetric cloud slab (`192m`) + Chapman Rayleigh/Mie/ozone sky | Variance-guided temporal SSPT GI + 3D DDA raindrops & wet puddles |
| **`Mifjpn-PT-Clouds`** *(This Pack)* | **Lightweight Dual-Layer Clouds**<br>Midrange GPUs | 22 km spherical cumulus (`320m`) + Cirrus/Cirrocumulus (`2400m`) + cobalt ozone sky | Lightweight temporal SSPT GI (zero extra spatial bilateral passes) |
| **[`Mifjpn-PT-Clouds-Refurbish`](https://github.com/mifjpn/mifjpn-pt-clouds-refurbish)** | **Multi-Stage HDR Denoise & 3D Storm**<br>High-Throughput GPUs | 32 km convective cumulus (`1024m`) + ±20-chunk 4-tap 3D cloud raycast shadows | 2-stage edge-preserving denoiser + 3D storm rain & protected snow pass |

---

## Edition Highlights & Sky Architecture (vs. `Mifjpn-PT`)

- **22 km Spherical-Shell Cumulus Deck (`320m` Base)**: Curved earth-shell ray intersection (`R = 68 km`, thickness `180m`, default `CLOUD_COVERAGE = 0.52`) combining synoptic cloud streets and cellular fair-weather cumulus parcels with aerial perspective horizon blending and camera wake turbulence.
- **High-Altitude Cirrus, Cirrostratus & Cirrocumulus Veil (`2400m`)**: Dedicated upper ice-crystal shell rendering wind-sheared fibrous Cirrus/Cirrostratus streaks alongside fine-grained mackerel Cirrocumulus ripples (`CLOUD_HIGH_COVERAGE`, `CLOUD_HIGH_DENSITY`).
- **Low-Turbidity Cerulean-Cobalt Sky**: Calibrated Rayleigh scattering, reduced clear-air Mie aerosol extinction, and enriched Chappuis-band ozone absorption for vivid cobalt zeniths and clean pale-cyan horizons—without adding extra post-denoise frame cost.
- **Full Core Pipeline Retained**: Includes R2 Screen-Space Path-Traced GI, **MC 26.x Reversed-Z** shadows (including player shadows), LabPBR 1.3 / OldPBR + 32-step POM, 28-band Jacobian ocean optics, Nether/End volumes, and `POTATO` – `RTX_MAX` profiles.

## Requirements & Verified Compatibility

- **Required Core**: Minecraft Java Edition `1.20` – `26.x` + **Sodium** + **Iris Shaders** *(OptiFine and Canvas are not supported)*.
- **Verified Mod & Pack Compatibility**:
  - **Physics Mod**: Verified with `PHYSICS_OCEAN_V3` waves and dynamic snow *(Note for MC 26.3: if terrain or entity shadows disappear, set `Options -> Physics Settings -> Smoke` to `Off`)*.
  - **RealisticSeasons**: Verified across seasonal transitions, player shadows, rain, rain-thunderstorms, snowfall, and snow-thunderstorms.
  - **PBR Formats**: Supports **LabPBR 1.3** and **OldPBR (Legacy)** resource packs.

## Installation & License

Place `Mifjpn-PT-Clouds.zip` directly into `.minecraft/shaderpacks/` *(do not unzip)* and select it in **Options → Video Settings → Shader Packs** (`en_us` / `ja_jp` UI). Distributed under the [MIT License](https://github.com/mifjpn/mifjpn-pt-clouds/blob/main/LICENSE).

---

# Mifjpn-PT-Clouds — 軽量2層球殻雲版（日本語ドキュメント）

> **エディション位置付け：軽量2層球殻雲版（ミドル帯GPU向け・広域2層大気パイプライン）**
> `Mifjpn-PT` の軽快なパストレーシング・ポストプロセス負荷はそのまま維持し、空と雲を **22km球殻積雲（高度`320m`）＋ 高層巻雲・巻層雲・うろこ雲（高度`2400m`）＋ 低濁度コバルトオゾン大気** へ拡張したエディションです（`POTATO` プロファイル選択時は自動で軽量フォールバックします）。

## シリーズ3エディションの比較

| エディション | 設計目的・対象GPU帯 | 雲・大気散乱アーキテクチャ | デノイズ・天候パイプライン |
| :--- | :--- | :--- | :--- |
| **[`Mifjpn-PT`](https://github.com/mifjpn/mifjpn-pt)** | **単層標準版**<br>エントリー〜ミドル帯GPU | 9km平面3Dボリューム雲（高度`192m`）＋ チャップマン球面大気 | 時間軸分散クランプSSPT GI ＋ 3D空間DDA雨滴・水たまり |
| **`Mifjpn-PT-Clouds`** *(本パック)* | **軽量2層球殻雲版**<br>ミドル帯GPU | 22km球殻積雲（高度`320m`）＋ 高層巻雲・うろこ雲（`2400m`）＋ 低濁度オゾン青空 | 軽量時間軸SSPT GI（重負荷な空間バイラテラル処理を省略） |
| **[`Mifjpn-PT-Clouds-Refurbish`](https://github.com/mifjpn/mifjpn-pt-clouds-refurbish)** | **多段HDRデノイズ＋3D天候統合版**<br>広帯域GPU向け | 32km球殻対流雲（高度`1024m`）＋ ±20チャンク精密4タップ3D雲影 | 2段階エッジ保存デノイズ ＋ 3層DDA屈折雨カーテン＆雪結晶保護パス |

## 動作環境・実機確認済みMod

- **必須環境**: Minecraft Java Edition `1.20` – `26.x` ＋ **Sodium** ＋ **Iris Shaders**（OptiFine / Canvas 非対応）
- **実機確認済みMod・フォーマット**:
  - **Physics Mod ＆ RealisticSeasons**: 海洋波浪フック（`Ocean v3`）、四季変化、一人称・三人称の自キャラ影、雨・雨雷・雪・雪雷のすべてで正常動作を確認済み（※MC 26.3環境で影が消える場合は `Physics Settings -> Smoke` を `Off` に設定してください）
  - **PBRフォーマット**: LabPBR 1.3 および 旧PBR形式（OldPBR）に対応

## 導入方法・ライセンス

`Mifjpn-PT-Clouds.zip` を解凍せずに `.minecraft/shaderpacks/` に配置して選択してください。本シェーダーは [MIT License](https://github.com/mifjpn/mifjpn-pt-clouds/blob/main/LICENSE) の下で公開されています。
