# 사우전드 암즈 한국어 패치

![사우전드 암즈 한국어 패치 타이틀 화면](images/title.png)

PlayStation 일본판 『サウザンドアームズ』(Thousand Arms)용 비공식 한국어 번역 패치입니다.
게임 이미지는 배포하지 않으며, 본인이 가진 원본 이미지에 적용하는 xdelta 차분 패치만 제공합니다.

> ⚠️ **패치는 반드시 아무것도 적용하지 않은 원본 이미지에 적용하세요.**

> **엔딩까지 플레이하며 검수했지만, 모든 서브 이벤트와 동작을 확인한 것은 아닙니다.**
> 오역, 어색한 문구, 멈춤이나 글자 깨짐이 남아 있을 수 있습니다.

## 지원 원본

| 항목 | 디스크 1 | 디스크 2 |
|---|---|---|
| 게임 | サウザンドアームズ (일본판, SLPS-01780) | サウザンドアームズ (일본판, SLPS-01781) |
| 파일 | `Thousand Arms (Japan) (Disc 1).bin` | `Thousand Arms (Japan) (Disc 2) (Track 1).bin` |
| 크기 | 745,908,576 바이트 | 700,964,208 바이트 |
| CRC32 | `97D12123` | `248B5779` |
| MD5 | `023387e23f15d387893fd7d04ebc0f68` | `97363a9f9f09d46b9ecb2942264985b9` |
| SHA-1 | `30c34d967e53314d508f4f493132d8b50f3f1523` | `5ea8948838800ce2fe60791cfa9a618f6c81dfdc` |
| SHA-256 | `d885846c20cbd87fb20b785c990dc35c6e78f53a9dcc7307c8a96277b28d0025` | `0c39dd39a48e9428ee59c713d726898677f4f3e800e27a1cf20bf77cc25019d4` |

디스크 2의 엔딩 음악 트랙 `Thousand Arms (Japan) (Disc 2) (Track 2).bin`(43,747,200 바이트, CRC32 `FD45286F`)은 패치하지 않고 그대로 씁니다.

해시가 다르면 패치가 적용되지 않거나 결과가 달라집니다. 적용 전에 `.bin` 파일의 해시를 꼭 확인해 주세요.

## 패치 파일

| 파일 | 크기 | SHA-256 |
|---|---|---|
| `ThousandArms_KR_v0.6.0_Disc1.xdelta` | 1,279,979 바이트 | `cd41cbb4fb4901949c57bfff341af45f975a122178641effd8a5ceebf34cf03d` |
| `ThousandArms_KR_v0.6.0_Disc2.xdelta` | 1,332,077 바이트 | `4d61984a19ebabd8c30da9b74edf5c3d306134784abca797c3668d2ef729ada0` |
| `ThousandArms_KR_Disc1.cue` | 87 바이트 | 결과 디스크 1용 cue 파일 |
| `ThousandArms_KR_Disc2.cue` | 211 바이트 | 결과 디스크 2용 cue 파일 (엔딩 음악 트랙 포함) |
| `ThousandArms_KR.m3u` | 54 바이트 | 디스크 교체 목록 |

[Releases](../../releases)에서 받을 수 있습니다.

## 적용 방법

### xdelta UI / Delta Patcher (Windows)
1. xdelta 두 개와 `.cue` 두 개, `.m3u`를 받습니다.
2. xdelta UI 또는 Delta Patcher에서 **Patch**에 xdelta 파일, **Source**에 원본 `.bin` 파일을 지정합니다.
   - `ThousandArms_KR_v0.6.0_Disc1.xdelta` → `Thousand Arms (Japan) (Disc 1).bin`
   - `ThousandArms_KR_v0.6.0_Disc2.xdelta` → `Thousand Arms (Japan) (Disc 2) (Track 1).bin`
3. 결과 파일 이름을 `ThousandArms_KR_Disc1.bin`, `ThousandArms_KR_Disc2.bin`으로 정하고 적용합니다.
4. 결과 `.bin` 두 개와 받은 `.cue`·`.m3u`를 같은 폴더에 둡니다. 원본 `Thousand Arms (Japan) (Disc 2) (Track 2).bin`도 이 폴더에 복사합니다.
5. 에뮬레이터에서 `ThousandArms_KR.m3u`를 엽니다. 디스크를 바꿀 때 목록에서 2번 디스크를 고르면 됩니다.

### xdelta3 명령줄
```
xdelta3 -d -s "Thousand Arms (Japan) (Disc 1).bin" ThousandArms_KR_v0.6.0_Disc1.xdelta ThousandArms_KR_Disc1.bin
xdelta3 -d -s "Thousand Arms (Japan) (Disc 2) (Track 1).bin" ThousandArms_KR_v0.6.0_Disc2.xdelta ThousandArms_KR_Disc2.bin
```

결과 파일 이름을 다르게 정했다면, 받은 `.cue`를 메모장으로 열어 `FILE "…"` 줄의 파일 이름만 바꿔 쓰면 됩니다.

### 적용 결과 확인

| 항목 | `ThousandArms_KR_Disc1.bin` | `ThousandArms_KR_Disc2.bin` |
|---|---|---|
| 크기 | 746,141,424 바이트 | 701,168,832 바이트 |
| CRC32 | `F0248F82` | `FC0AC2E6` |
| SHA-1 | `bd12f175d4c64f8b2f6321b31011d7a826415f46` | `e2e97bf94a2e4b4fc689cf7c2ad7f240ca38d4d8` |
| SHA-256 | `fabbd1f0310a211f1bb0867670be1ebb638da34e820eae33e78ac4a85c1a8b4a` | `291406b90771f1f005c62c965155b38dfc51fe7b84117acd0c902a66da913098` |

패치한 `.bin`은 원본보다 조금 큽니다. 한국어 자료가 디스크 끝에 붙기 때문이고 정상입니다.

## 현재 상태 (v0.6.0)

- 대사, 선택지, 메뉴, 시스템 문구, 아이템·마법·필살기 이름과 설명을 한국어로 표시합니다.
- 타이틀 로고와 메뉴의 그림 글자를 한글로 바꿨습니다.
- 영상 자막: 오프닝 주제가와 이벤트 영상에 한국어 자막을 넣었습니다.
- 음성 자막
  - 대사창 없이 목소리만 나오는 장면(필드, 미니게임·데이트, 타이틀에서 이어하기 인사, 게임오버 인사 등) 298쪽
  - 전투 필살기·외침 음성 148줄
- 음성이 나오는 대사는 들리는 말의 순서에 맞춰 옮기고, 글자가 목소리에 맞춰 나오도록 싱크를 맞췄습니다.
- 한글 표시를 위해 게임 실행 파일과 글꼴 자료를 수정했습니다.
- 확인 환경: DuckStation 에뮬레이터. 실기(PS1)에서는 확인하지 않았습니다.

### 플레이 안내

- START로 모든 영상을 건너뛸 수 있습니다.
- 이 패치를 적용한 게임에서 만든 메모리카드 세이브는 패치 판이 바뀌어도 이어서 쓸 수 있습니다. 패치하지 않은 일본판에서 만든 세이브를 이어서 쓰는 것은 확인하지 않았습니다.
- 에뮬레이터의 상태 저장(세이브 스테이트)은 그 시점의 대사를 메모리에 담고 있으니, 다른 판에서 만든 것은 쓰지 말고 게임 안 세이브로 불러오세요.

문제를 발견하면 Issues에 장면, 스크린샷, 사용한 에뮬레이터(또는 실기)를 함께 알려 주세요. 멈춤이면 멈추기 직전에 한 조작도 같이 적어 주시면 빨리 찾을 수 있습니다.

## 변경 이력

### v0.6.0 (2026-11-29)
- 첫 공개 릴리스.

## 글꼴

이 패치는 글꼴 파일을 담지 않고, 아래 글꼴로 미리 그린 글자 그림만 게임 자료에 넣었습니다.

| 쓰인 곳 | 글꼴 | 라이선스 |
|---|---|---|
| 대사·메뉴 글자, 메뉴 그림 글자 | Galmuri | [SIL OFL 1.1](licenses/OFL-Galmuri.txt) |
| 영상 자막 | Noto Sans KR, Noto Sans JP | [SIL OFL 1.1](licenses/OFL-NotoSans.txt) |

## 면책

- 이 프로젝트는 팬 번역이며 아틀라스(ATLUS), 레드 엔터테인먼트와 관련이 없습니다.
- サウザンドアームズ(Thousand Arms)와 관련 상표·저작물의 권리는 각 권리자에게 있습니다.
- 게임 이미지, BIOS, 원본 데이터는 제공하지 않습니다. 본인이 소유한 원본으로만 사용해 주세요.
- 패치 사용으로 생긴 문제에 대해 책임지지 않습니다.
