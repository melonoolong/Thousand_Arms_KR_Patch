# 사우전드 암즈 한국어 패치 v0.6.0

![사우전드 암즈 한국어 패치 타이틀 화면](TA.png)

PS1 일본판 『サウザンドアームズ』(Thousand Arms)용 비공식 한국어 번역 패치입니다.
게임 이미지는 들어 있지 않고, 원본 이미지에 적용하는 xdelta 패치만 있습니다.

> 에뮬레이터(DuckStation)로 엔딩까지 확인했고, 실기에서는 아직 확인하지 않았습니다.
> 문제를 발견하면 장면과 스크린샷을 함께 알려 주세요.

## 들어 있는 것

- 대사·메뉴·시스템 문구·아이템/마법 이름·메뉴 그림 글자 전체 한국어
- 영상 자막: 오프닝 주제가와 이벤트 영상
- 음성 자막
  - 대사창 없이 목소리만 나오는 장면: 필드, 미니게임·데이트, 타이틀에서 이어하기 인사, 게임오버 인사 등 298쪽
  - 전투 필살기·외침 음성 148줄
- 음성이 나오는 대사는 들리는 말의 순서에 맞춰 옮기고, 글자가 목소리에 맞춰 나오도록 싱크를 맞췄습니다.
- START로 모든 영상을 건너뛸 수 있습니다.

## 원본

| 디스크 | 원본 파일 (Redump) | 크기 | CRC32 |
|---|---|---|---|
| 1 | `Thousand Arms (Japan) (Disc 1).bin` | 745,908,576 | `97D12123` |
| 2 | `Thousand Arms (Japan) (Disc 2) (Track 1).bin` | 700,964,208 | `248B5779` |
| 2 (엔딩 음악, 패치 안 함) | `Thousand Arms (Japan) (Disc 2) (Track 2).bin` | 43,747,200 | `FD45286F` |

## 적용 방법

1. ⚠️ **시작 전에 원본 bin을 다른 곳에 복사(백업)해 두세요.** 패치 프로그램에 따라 원본을 그 자리에서 고치기도 합니다.
2. xdelta 패치 프로그램(xdelta UI, Delta Patcher, Rom Patcher JS, xdelta3 등)으로 적용합니다.
   - `ThousandArms_KR_v0.6.0_Disc1.xdelta` → `Thousand Arms (Japan) (Disc 1).bin`
   - `ThousandArms_KR_v0.6.0_Disc2.xdelta` → `Thousand Arms (Japan) (Disc 2) (Track 1).bin`
3. 결과 파일 이름을 `ThousandArms_KR_Disc1.bin`, `ThousandArms_KR_Disc2.bin`으로 하고, 동봉한 `.cue`·`.m3u`와 같은 폴더에 둡니다.
4. 2번 디스크의 원본 `Thousand Arms (Japan) (Disc 2) (Track 2).bin`도 같은 폴더에 복사합니다. 엔딩 음악이 이 트랙에 있습니다.
5. 에뮬레이터에서 `ThousandArms_KR.m3u`(디스크 교체 목록)나 각 `.cue`를 엽니다.

xdelta3 명령으로 적용하는 경우:

```
xdelta3 -d -s "Thousand Arms (Japan) (Disc 1).bin" ThousandArms_KR_v0.6.0_Disc1.xdelta ThousandArms_KR_Disc1.bin
xdelta3 -d -s "Thousand Arms (Japan) (Disc 2) (Track 1).bin" ThousandArms_KR_v0.6.0_Disc2.xdelta ThousandArms_KR_Disc2.bin
```

- 패치한 bin은 원본보다 조금 큽니다. 한국어 자료가 디스크 끝에 붙기 때문이고 정상입니다.
- 다른 판(북미판 등)이나 디스크 순서를 바꿔 넣으면 패치 프로그램이 오류를 냅니다. 이때 원본은 바뀌지 않습니다.
- `.cue`는 위 파일 이름을 그대로 찾습니다. 이름을 다르게 했다면 `.cue`를 메모장으로 열어 `FILE "…"` 줄의 따옴표 안을 실제 이름으로 고치세요.

결과 확인값:

| 파일 | 크기 | CRC32 | SHA-256 |
|---|---|---|---|
| `ThousandArms_KR_Disc1.bin` | 746,141,424 | `F0248F82` | `fabbd1f0310a211f1bb0867670be1ebb638da34e820eae33e78ac4a85c1a8b4a` |
| `ThousandArms_KR_Disc2.bin` | 701,168,832 | `FC0AC2E6` | `291406b90771f1f005c62c965155b38dfc51fe7b84117acd0c902a66da913098` |

## 알려진 문제

원인을 아직 찾지 못한 현상입니다. 겪으시면 장면과 스크린샷을 함께 알려 주세요.

- 가끔 대사창의 테두리와 바탕이 그려지지 않고 글자만 나올 때가 있습니다. 게임은 계속 진행되고, 다시 불러오면 정상으로 돌아옵니다.
- 드물게 이벤트 대사의 목소리가 도중에 끊기고 대사창 글자도 그 자리에서 멈출 때가 있습니다. 이 게임은 목소리를 디스크에서 읽으면서 틀기 때문에, 읽기가 밀리면 소리와 글이 함께 기다립니다.

## 세이브

- 이 패치를 적용한 게임에서 만든 메모리카드 세이브는 패치 판이 바뀌어도 이어서 쓸 수 있습니다.
- 패치하지 않은 일본판에서 만든 세이브를 이어서 쓰는 것은 확인하지 않았습니다.
- 에뮬레이터의 상태 저장(세이브 스테이트)은 패치 판이 바뀌면 쓰지 마세요. 게임 안에서 메모리카드에 저장한 뒤 옮기세요.

## 글꼴

글꼴 파일은 들어 있지 않고, 아래 글꼴로 그린 글자 그림만 게임 자료 안에 있습니다(모두 SIL Open Font License 1.1).

- 갈무리(Galmuri): 대사·메뉴 글자, 메뉴 그림 글자 — `OFL-Galmuri.txt`
- Noto Sans KR / Noto Sans JP: 영상 자막 — `OFL-NotoSans.txt`

## 면책

팬 번역이며 원작 개발·판매사와 관련이 없습니다. 게임 이미지는 제공하지 않으니 본인이 소유한 원본으로만 사용해 주세요.
