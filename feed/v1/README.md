# 소식 파일 `jino.json` — 칸 설명 (schema 1)

근거: 마스터 지침서 3-12 · 3-14, 「연결 설계 - Jino 프로그램과 GitHub 개발자 홈 - 2026-12-18」 4장.

## 바꾸지 않을 약속

- **주소는 바꾸지 않습니다:** `https://jino-prg-center.github.io/feed/v1/jino.json`. 판을 깨는 큰 변화가 생기면 `feed/v2/`를 새로 만들고, v1은 남겨 둡니다.
- **칸은 더하기만 합니다:** 프로그램은 모르는 칸을 건너뛰므로 옛 판이 깨지지 않습니다.
- **프로그램은 읽기만 합니다:** 주소에 아무것도 붙이지 않고, 쿠키나 고유 번호도 쓰지 않습니다.

## 맨 위 칸

| 칸 | 뜻 |
|---|---|
| `schema` | 1 |
| `updated` | 고친 날짜 |
| `publisher` | Jino PRG Center |
| `home` | 홈 주소 |
| `products` | 제품마다 최신 판 한 줄 |
| `notices` | 소식(지금은 빈 목록 — 쓰는 법은 결정 대기, 마스터 8-6의 19) |
| `lineup` | 라인업 |

## `products[]` 칸

SmartCapture `updater.py`의 계약에 `key`를 더했습니다(H-01, 2026-12-31).

- **프로그램은 `key`로 자기 줄을 찾습니다.** 번호는 바뀔 수 있지만 `key`는 바꾸지 않습니다.
- `products`의 "09" 줄은 번호로 찾는 옛 SmartCapture를 위한 것입니다. "10" 줄과 늘 같게 고칩니다. LifeTrack은 `product`에 "09"를 쓰지 않습니다.

| 칸 | 뜻 |
|---|---|
| `product` | 제품 번호(드라이브 폴더 번호. "09"만 위의 예외) |
| `key` | 바뀌지 않는 이름표(예: "smartcapture") |
| `name` | 제품 이름 |
| `latest` | 최신 판 |
| `date` | 판 날짜 |
| `stage` | ALPHA · BETA · STABLE |
| `important` | 보안 결함을 고친 판이면 true |
| `min_version` | 이 판으로 바로 올라올 수 있는 가장 낮은 판 |
| `notes` | `{언어: {good, fixed, care}}` — 좋아진 것 · 고친 문제 · 주의할 것, 쉬운 말 한 줄씩 |
| `url` | 설치판 주소(공개 제품의 Releases). 임상판과 비공개 제품(03·08)은 빈칸 |
| `sha256` | 설치판 지문. 프로그램은 지문이 같을 때만 설치를 권합니다 |
| `page` | 제품 소개 페이지 |
| `issues` | 문제 알리기 주소 |

## `lineup[]` 칸

| 칸 | 뜻 |
|---|---|
| `product` | 제품 번호(드라이브 폴더 번호) |
| `key` | 바뀌지 않는 이름표 |
| `name` · `name_ko` | 이름 · 한글 이름 |
| `job` | 하는 일 |
| `public` | 공개 제품인지 |
| `page` | 소개 페이지 |
| `stage` | 개발 단계(ALPHA · BETA · STABLE, 모르면 null) |
| `status` | 화면에 보이는 말(준비 중 · 개발 중 · 임상 중) |

## 고치는 순서(제작자)

판 묶음 → Releases에 설치판과 SHA256 → 이 파일 고치기 → (서명 — 결정 뒤) → 게시 → 시험 PC에서 확인 → 빌드업 원장.
