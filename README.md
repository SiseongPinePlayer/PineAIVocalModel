# PineAIVocalModel

[English](#english) · [日本語](#日本語) · [한국어](#한국어)

---

## English

This repository holds the Core ML model and distribution files for the **AI Vocal** (source separation) feature of Pine Player Pro.

The model is Meta's [Demucs](https://github.com/facebookresearch/demucs) 4.1.0 pretrained `htdemucs`, converted to Core ML. It separates audio into four sources: **drums, bass, other, vocals**.

> Large files (`*.zip`, `weights/*.bin`) are stored with [Git LFS](https://git-lfs.com). Install Git LFS before cloning (`brew install git-lfs && git lfs install`).

### Folder structure

```
PineAIVocalModel/
├── upload/                      # Files uploaded to the distribution server
│   ├── models.json              # Model manifest: the app reads it to download and install
│   └── HTDemucs-1.0.zip         # Distribution package (zipped contents of work/)
└── work/                        # Package source
    ├── HTDemucs.mlmodelc/       # Compiled Core ML model
    ├── LICENSE-demucs.txt       # Demucs MIT license
    └── README.txt               # Readme included in the package
```

### Model details

| Item | Value |
| --- | --- |
| File | `HTDemucs.mlmodelc` |
| Format | Core ML ML Program (spec v8), Float16 |
| Origin | Demucs 4.1.0 `htdemucs` (without STFT/iSTFT, which the app handles itself) |
| Output sources | drums, bass, other, vocals |
| Output tensors | `spec_out` [1, 4, 4, 2048, 336], `wave_out` [1, 4, 2, 343980] |
| Requirements | macOS 14 or later, Apple silicon, Pine Player Pro 3.1.0 or later |

### Distribution manifest (`upload/models.json`)

The app reads `models.json`, downloads the model, verifies it, and installs it.

| Field | Value |
| --- | --- |
| `id` | `htdemucs` |
| `version` | `1.0` |
| `file` | `HTDemucs-1.0.zip` |
| `size` | 79,061,920 bytes |
| `sha256` | `11ee6c86464f52d3b80918d4c0f6adba4e306bb25fb2711f7964ac06f088af66` |
| `installedSize` | 105,328,640 bytes |
| `installAs` | `HTDemucs.mlmodelc` |
| `minMacOS` / `minAppVersion` | `14.0` / `3.1.0` |

To release a new version, rebuild the zip from `work/` and update `version`, `file`, `size`, `sha256`, `installedSize` and `updated` in `models.json` together.

```sh
cd work
zip -r -X ../upload/HTDemucs-<version>.zip HTDemucs.mlmodelc LICENSE-demucs.txt README.txt -x '*.DS_Store'
cd ..
stat -f %z upload/HTDemucs-<version>.zip           # size
shasum -a 256 upload/HTDemucs-<version>.zip        # sha256
```

### Installation

- **Automatic**: Pine Player Pro downloads and installs the model automatically.
- **Manual**: Unzip the package and place `HTDemucs.mlmodelc` in `~/Music/PinePlayerPro/Models/`.

### License

Demucs code and pretrained weights are under the MIT License (see `work/LICENSE-demucs.txt`).
Copyright (c) Meta Platforms, Inc. and affiliates.

---

## 日本語

このリポジトリは、Pine Player Pro の **AI Vocal**(音源分離)機能で使用する Core ML モデルと配布ファイルを保管しています。

モデルは Meta の [Demucs](https://github.com/facebookresearch/demucs) 4.1.0 学習済みモデル `htdemucs` を Core ML に変換したもので、音源を **drums、bass、other、vocals** の4つのソースに分離します。

> 大きなファイル(`*.zip`、`weights/*.bin`)は [Git LFS](https://git-lfs.com) で管理しています。クローンする前に Git LFS をインストールしてください(`brew install git-lfs && git lfs install`)。

### フォルダ構成

```
PineAIVocalModel/
├── upload/                      # 配布サーバーにアップロードするファイル
│   ├── models.json              # モデル一覧(マニフェスト):アプリが読み込んでダウンロード・インストール
│   └── HTDemucs-1.0.zip         # 配布用モデルパッケージ(work/ の内容を圧縮)
└── work/                        # パッケージの元ファイル
    ├── HTDemucs.mlmodelc/       # コンパイル済み Core ML モデル
    ├── LICENSE-demucs.txt       # Demucs MIT ライセンス
    └── README.txt               # パッケージに含まれる説明書
```

### モデル情報

| 項目 | 値 |
| --- | --- |
| ファイル | `HTDemucs.mlmodelc` |
| 形式 | Core ML ML Program (spec v8)、Float16 |
| 元モデル | Demucs 4.1.0 `htdemucs`(STFT/iSTFT を除く。アプリ側で処理) |
| 出力ソース | drums、bass、other、vocals |
| 出力テンソル | `spec_out` [1, 4, 4, 2048, 336]、`wave_out` [1, 4, 2, 343980] |
| 動作要件 | macOS 14 以降、Apple シリコン、Pine Player Pro 3.1.0 以降 |

### 配布マニフェスト(`upload/models.json`)

アプリは `models.json` を読み込み、モデルをダウンロードして検証した後にインストールします。

| フィールド | 値 |
| --- | --- |
| `id` | `htdemucs` |
| `version` | `1.0` |
| `file` | `HTDemucs-1.0.zip` |
| `size` | 79,061,920 bytes |
| `sha256` | `11ee6c86464f52d3b80918d4c0f6adba4e306bb25fb2711f7964ac06f088af66` |
| `installedSize` | 105,328,640 bytes |
| `installAs` | `HTDemucs.mlmodelc` |
| `minMacOS` / `minAppVersion` | `14.0` / `3.1.0` |

新しいバージョンを配布する際は、`work/` から zip を作り直し、`models.json` の `version`、`file`、`size`、`sha256`、`installedSize`、`updated` を合わせて更新します。

```sh
cd work
zip -r -X ../upload/HTDemucs-<バージョン>.zip HTDemucs.mlmodelc LICENSE-demucs.txt README.txt -x '*.DS_Store'
cd ..
stat -f %z upload/HTDemucs-<バージョン>.zip           # size
shasum -a 256 upload/HTDemucs-<バージョン>.zip        # sha256
```

### インストール

- **自動**:Pine Player Pro がモデルを自動でダウンロードしてインストールします。
- **手動**:zip を解凍し、`HTDemucs.mlmodelc` を `~/Music/PinePlayerPro/Models/` に配置します。

### ライセンス

Demucs のコードと学習済み重みは MIT License に従います(`work/LICENSE-demucs.txt` を参照)。
Copyright (c) Meta Platforms, Inc. and affiliates.

---

## 한국어

Pine Player Pro의 **AI Vocal**(음원 분리) 기능에서 쓰는 Core ML 모델과 배포 파일을 보관하는 저장소입니다.

모델은 Meta의 [Demucs](https://github.com/facebookresearch/demucs) 4.1.0 사전 학습 모델 `htdemucs`를 Core ML로 변환한 것으로, 음원을 **drums, bass, other, vocals** 네 가지 소스로 분리합니다.

> 큰 파일(`*.zip`, `weights/*.bin`)은 [Git LFS](https://git-lfs.com)로 관리합니다. 클론하기 전에 Git LFS를 설치하세요 (`brew install git-lfs && git lfs install`).

### 폴더 구성

```
PineAIVocalModel/
├── upload/                      # 배포 서버에 올리는 파일
│   ├── models.json              # 모델 목록(매니페스트): 앱이 읽어 다운로드·설치
│   └── HTDemucs-1.0.zip         # 배포용 모델 패키지 (work/ 내용을 압축)
└── work/                        # 패키지 원본
    ├── HTDemucs.mlmodelc/       # 컴파일된 Core ML 모델
    ├── LICENSE-demucs.txt       # Demucs MIT 라이선스
    └── README.txt               # 패키지에 들어가는 설명서
```

### 모델 정보

| 항목 | 값 |
| --- | --- |
| 파일 | `HTDemucs.mlmodelc` |
| 형식 | Core ML ML Program (spec v8), Float16 |
| 원본 | Demucs 4.1.0 `htdemucs` (STFT/iSTFT 제외, 앱에서 직접 처리) |
| 출력 소스 | drums, bass, other, vocals |
| 출력 텐서 | `spec_out` [1, 4, 4, 2048, 336], `wave_out` [1, 4, 2, 343980] |
| 요구 사항 | macOS 14 이상, Apple silicon, Pine Player Pro 3.1.0 이상 |

### 배포 매니페스트 (`upload/models.json`)

앱은 `models.json`을 읽어 모델을 내려받고 검증한 뒤 설치합니다.

| 필드 | 값 |
| --- | --- |
| `id` | `htdemucs` |
| `version` | `1.0` |
| `file` | `HTDemucs-1.0.zip` |
| `size` | 79,061,920 bytes |
| `sha256` | `11ee6c86464f52d3b80918d4c0f6adba4e306bb25fb2711f7964ac06f088af66` |
| `installedSize` | 105,328,640 bytes |
| `installAs` | `HTDemucs.mlmodelc` |
| `minMacOS` / `minAppVersion` | `14.0` / `3.1.0` |

새 버전을 배포할 때는 `work/`에서 zip을 다시 만들고, `models.json`의 `version`, `file`, `size`, `sha256`, `installedSize`, `updated`를 함께 갱신합니다.

```sh
cd work
zip -r -X ../upload/HTDemucs-<버전>.zip HTDemucs.mlmodelc LICENSE-demucs.txt README.txt -x '*.DS_Store'
cd ..
stat -f %z upload/HTDemucs-<버전>.zip           # size
shasum -a 256 upload/HTDemucs-<버전>.zip        # sha256
```

### 설치

- **자동**: Pine Player Pro가 모델을 자동으로 내려받아 설치합니다.
- **수동**: zip을 풀어 `HTDemucs.mlmodelc`를 `~/Music/PinePlayerPro/Models/`에 넣습니다.

### 라이선스

Demucs 코드와 사전 학습 가중치는 MIT License를 따릅니다 (`work/LICENSE-demucs.txt` 참조).
Copyright (c) Meta Platforms, Inc. and affiliates.
