# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **대상 레포지토리**: `/Users/comseong/n_lm/books/entry-arduino` (`https://github.com/JeongJun-Lee/entry-arduino`)
- **총 대화 수 / 스텝 수 (워크스페이스 기준)**: 5건 / 873스텝 (`entry-arduino` 단일 레포에 대한 직접 수정 대화는 0건)
- **최근 작업일**:
  - 워크스페이스 대화 기준: `2026-12-03 09:22:26` (`GitBook Repository Translation to Uzbek`)
  - 레포지토리 Git 커밋 기준: `2026-11-23` (`e057d2b`)

---

## 1. 프로젝트 개요

- **목적**: 엔트리(Entry) 블록코딩 기본 지식이 있는 입문자 및 교육자를 대상으로 아두이노 기초와 입출력을 다루는 온라인 교재 **《엔트리로 실전 아두이노 배우기》** GitBook 저장소입니다.
- **기술 스택 / 형식**:
  - Markdown 문서 + GitBook 목차(`SUMMARY.md`) + 정적 이미지/GIF 애셋(`.gitbook/assets/`)
  - 별도 빌드 시스템·패키지 매니저(`package.json`, `pyproject.toml` 등)는 없는 순수 문서 레포지토리입니다.
  - `README.md` 하단에 GitBook 재사용 블록 문법(`{% include "https://app.gitbook.com/s/.../~/reusable/..." %}`)이 포함되어 있습니다.
- **연관 레포지토리 및 워크스페이스 관계**:
  - 본 레포는 `/Users/comseong/n_lm/books/` 하위 멀티 레포 워크스페이스에 함께 묶여 있었습니다.
  - 같은 `books/` 디렉토리에 `entry-ai`, `entry-python`, `gitbook-entry-pygame_zero`, `pygame_zero-entry_basic` 등 엔트리/파이썬 계열 교재 레포들과 `gitbook-intro`, `gitbook-main`, `python-esp`, `gitbook-python-esp`, `python-pico`, `gitbook-python-pico` 등 다수의 GitBook 교재 레포들이 공존합니다.

---

## 2. 디렉토리 구조 및 핵심 파일

```text
entry-arduino/
├── README.md                        # 교재 소개, 변경내역(v1~v1.3), 저자/참고서적/라이선스, GitBook reusable include
├── SUMMARY.md                       # GitBook 전체 목차 정의
├── entry.md                         # 1. 엔트리란
├── arduino.md                       # 2. 아두이노란
├── epilog.md                        # 6. 마무리
├── .gitbook/
│   └── assets/                      # 본문 스크린샷/회로 이미지 및 GIF (50개 파일)
├── coding_start/                    # 3. 아두이노 블록코딩의 시작
│   ├── README.md
│   ├── block_limitation.md          # 3.1 아두이노 블록코딩의 한계
│   ├── hw_connect.md                # 3.2 아두이노 보드와 연결하기
│   ├── digital_analog.md            # 3.3 디지털 신호와 아날로그 신호
│   ├── hello-world.md               # 3.4 Hello World 코딩
│   ├── code_uplaod.md               # 3.5 코드 업로드 하기 (파일명 철자 주의)
│   └── code_transform.md            # 3.6 블록코딩을 텍스트 코딩으로 변환하기
├── board_basic/                     # 4. 아두이노 보드 기본
│   ├── README.md
│   ├── arduino_sort.md              # 4.1 아두이노 보드의 종류
│   └── input_output.md              # 4.2 아두이노 입출력 핀 구성
├── block_coding/                    # 5. 실전 아두이노 블록코딩
│   ├── README.md
│   ├── digital_output.md            # 5.1 디지털 출력 코딩
│   ├── digital_input.md             # 5.2 디지털 입력 코딩
│   ├── analog_output.md             # 5.3 아날로그 출력 코딩
│   └── analog_input.md              # 5.4 아날로그 입력 코딩
└── appendix/                        # 7. 부록
    ├── README.md
    ├── resistor_value.md            # 색 띠 저항값 읽는 법
    ├── pir_sensor.md                # PIR 센서모듈 설정 방법
    └── how_to_use_bluetooth.md      # 엔트리로 블루투스 사용하기
```

---

## 3. Antigravity 주요 작업 이력

### 3.1 Antigravity 대화 이력 (멀티 레포 워크스페이스 참고)
`13_books_entry-arduino.json`에 매핑된 5건의 대화(총 873스텝)는 모두 `books/` 멀티 레포 워크스페이스 환경에서 진행되었으며, 대화 로그 및 요약 확인 결과 **`entry-arduino` 자체를 직접 조회·수정한 작업은 없었습니다.** 해당 대화들은 연관 레포에서 다음 작업을 수행했습니다.

1. **GitBook Python Pico Circuit Correction** (`2026-11-30`, 415스텝)
   - `gitbook-python-pico`, `python-pico`의 LCD/블루투스/센서 챕터 버그 수정 및 Wokwi 임베드 반영.
2. **ESP32 TinyUSB Build Error** (`2026-12-02`, 208스텝)
   - `esp32s3-tflm-micropython`의 TinyUSB/카메라(`RGB565`, `GRAYSCALE`) 빌드·테스트 및 가이드 문서화.
3. **(untitled)** (`2026-12-02`, 24스텝)
   - 기록된 요약 없음.
4. **GitBook Python ESP Uzbek Links** (`2026-12-02`, 165스텝)
   - `gitbook-python-esp`, `python-esp`, `gitbook-python-pico`의 위키/교재 링크 수정 및 Teachable Machine 영어 스크린샷 교체.
5. **GitBook Repository Translation to Uzbek** (`2026-12-03`, 61스텝)
   - `gitbook-intro`의 `gitbook-docs.yaml` 생성·수정 및 `espzero`, `picozero_rw` 문서 내 교재 링크 추가.

### 3.2 Git 커밋 이력 (`entry-arduino` 레포 자체)
- `e057d2b` (`2026-11-23`): `GITBOOK-195: change request with no subject merged in GitBook` — GitBook에서 병합된 변경 요청이 반영되며 전체 챕터(`SUMMARY.md`, `appendix/how_to_use_bluetooth.md`, `.gitbook/assets/` 등 74개 파일)가 동기화됨.
- `6abec9d`, `d8ca2b3`, `12f12a2` (`2021-05-29`): 초기 저장소 생성 및 `README.md` 업데이트 (`v1` 태그).
- `README.md` 변경내역 기준 버전: `v1` (2021/6/8) → `v1.1` (2021/6/10) → `v1.2` (2023/2/17) → `v1.3` (2026/2/16, 블루투스 연결설정 추가).

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 브랜치**: `main` (`origin/main`과 동기화, 최신 커밋 `e057d2b`)
- **작업 트리 상태**: Antigravity 세션 동안 본 레포에서 수정된 파일은 없었으며, clean 상태였습니다(본 인수인계용 `CLAUDE.md` 파일만 신규 추가됨).
- **미완료 항목 / 알려진 특이사항**:
  - Antigravity에서 진행 중이던 미완료 작업이나 오픈 이슈는 없습니다.
  - `SUMMARY.md`의 `coding_start/code_uplaod.md`는 파일명 오타(`uplaod`) 상태 그대로 링크되어 있으므로, 링크 깨짐을 방지하려면 별도 요청 없이 파일명을 임의로 변경하지 마세요.
  - `SUMMARY.md` 내 `7. 부록` 하위 항목 번호가 `6.1`, `6.2`, `6.3`으로 표기되어 있습니다(`SUMMARY.md` L23–L25). 목차 번호 정리 요청이 있을 때 함께 확인하면 됩니다.
  - `gitbook-docs.yaml`은 현재 이 레포에 존재하지 않습니다(단일 GitBook 스페이스 sync 구조).

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

### 확인 명령어
별도의 빌드·테스트 스크립트가 없으므로 Git 상태 확인 및 마크다운/링크 검색 명령을 사용합니다.

```bash
# 저장소 상태 및 최근 커밋 확인
git status -sb
git log -n 5 --oneline

# 특정 링크/문구 검색 (예: 외부 URL, 이미지 경로, GitBook 문법 확인)
rg -n "http|assets|include" .
```

### 작업 시 주의사항 및 컨벤션
1. **GitBook 구조 유지**: 새 페이지 추가·이동·삭제 시 반드시 루트의 `SUMMARY.md` 목차를 함께 갱신해야 GitBook 사이트에 반영됩니다.
2. **GitBook 특수 문법 보존**: `README.md`의 `{% include "..." %}` 같은 GitBook reusable content 블록이나 `.gitbook/assets/` 상대 경로를 일반 Markdown 문법으로 임의 변경하지 마세요.
3. **애셋 파일명**: `.gitbook/assets/` 내에는 공백·괄호·한글 파일명(`image (1).png`, `unknown (1).png` 등)이 다수 포함되어 있으므로, Markdown 링크에서 `<...>` 감싸기 또는 기존 인코딩/참조 형식을 유지하세요.
4. **GitBook 양방향 동기화**: `e057d2b` 커밋처럼 GitBook 웹 에디터(Change Request)에서도 커밋이 올라오므로, 로컬 작업 시작 전 `git pull`로 원격(`origin/main`) 최신 상태를 먼저 확인하는 것을 권장합니다.
