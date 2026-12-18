# PineAIVocalModel

Pine Player Pro의 **AI Vocal**(음원 분리) 기능에서 쓰는 Core ML 모델과 배포 파일을 보관하는 저장소입니다.

모델은 Meta의 [Demucs](https://github.com/facebookresearch/demucs) 4.1.0 사전 학습 모델 `htdemucs`를 Core ML로 변환한 것으로, 음원을 **drums, bass, other, vocals** 네 가지 소스로 분리합니다.

## 폴더 구성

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

## 모델 정보

| 항목 | 값 |
| --- | --- |
| 파일 | `HTDemucs.mlmodelc` |
| 형식 | Core ML ML Program (spec v8), Float16 |
| 원본 | Demucs 4.1.0 `htdemucs` (STFT/iSTFT 제외, 앱에서 직접 처리) |
| 출력 소스 | drums, bass, other, vocals |
| 출력 텐서 | `spec_out` [1, 4, 4, 2048, 336], `wave_out` [1, 4, 2, 343980] |
| 요구 사항 | macOS 14 이상, Apple silicon, Pine Player Pro 3.1.0 이상 |

## 배포 매니페스트 (`upload/models.json`)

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

## 설치

- **자동**: Pine Player Pro가 모델을 자동으로 내려받아 설치합니다.
- **수동**: zip을 풀어 `HTDemucs.mlmodelc`를 `~/Music/PinePlayerPro/Models/`에 넣습니다.

## 라이선스

Demucs 코드와 사전 학습 가중치는 MIT License를 따릅니다 (`work/LICENSE-demucs.txt` 참조).
Copyright (c) Meta Platforms, Inc. and affiliates.
