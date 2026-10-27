> **기준 시점** 2026-10 (main) · **소스** `insurance_chunker/extractor.py` · `vlm_stage.py` · `combine.py` · **전환 서사** [VLM 표 추출 모델 교체 트러블슈팅](트러블슈팅-VLM-표-추출-모델-교체)

약관의 표(지급률표·장해분류표·보장 요약 등)를 **markdown으로 변환**하는 단계. 2026-10에 qwen3-vl 8B 페이지 전체 입력에서 **PaddleOCR-VL-1.6 + 레이아웃 crop 입력**으로 교체했다(스택 PR [#76](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/76)~[#80](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/80)).

## 경로

```
layout.py 표 박스 ──▶ 박스를 VLM_DPI(200)로 crop ──▶ VLM ──▶ 출력 변환기 ──▶ combine
                                                     │
PyMuPDF find_tables (괘선 표) ───────────────────────┴─ VLM이 못 채운 쪽의 폴백
```

- **crop 입력이 핵심이다.** 페이지 전체 입력은 해상도를 올려도 입력 토큰이 1,273에서 막혀(모델이 ~1MP로 다운스케일) 무효였다. crop은 원본 해상도가 거의 그대로 들어가 200 DPI가 유효하고, 표 아닌 내용이 안 섞여 둔갑·루프가 사라진다.
- `LAYOUT_BACKEND=off`면 예전 경로(gap 휴리스틱이 고른 쪽의 **페이지 전체** 입력)로 돌아간다. 이때는 `VLM_TIMEOUT`을 60→300으로 올려야 한다(코드 기본값은 crop 기준).

## 백엔드

OpenAI 호환 `/v1/chat/completions` 서버면 아무거나 붙는다(`VLM_URL`).

| 환경 | 서버 | 모델 |
|---|---|---|
| 운영 | 클러스터 vLLM (`http://vllm-qwen3vl:8000`) | PaddleOCR-VL-1.6-0.9B (`--dtype half`, T4) |
| 로컬 | Ollama | `qwen3-vl:8b-instruct` |
| 끔 | `VLM_BACKEND=off` | VLM 단계 생략 — DB 없이 청킹만 볼 때 |

프롬프트는 모델명으로 자동 선택한다 — 이름에 `paddleocr`가 있으면 태스크 토큰(`Table Recognition:` / OCR는 `OCR:`), 아니면 한국어 지시문. `VLM_PROMPT`/`VLM_OCR_PROMPT`를 명시하면 그 값이 이긴다.

## 출력 변환기 — 실측 실패 모양 기준 ([#76](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/76))

PaddleOCR-VL은 HTML `<table>`을 내놓는다. 변환기는 PoC에서 실제로 관찰된 실패 모양에 맞춰 고쳤다:

- `<table>` 블록별 분리 — 좌우 두 표가 한 덩어리로 합쳐지던 문제
- colspan은 첫 칸만 채움, 셀 안 `<br>` 보존, LaTeX 위첨자 정규화
- **퇴행 출력 폐기** — `finish_reason=length`(잘림), 같은 셀 `VLM_LOOP_CELLS=20`회 연속(반복 루프)이면 결과를 버리고 None → PyMuPDF 폴백

## 텍스트 레이어 스냅 ([#79](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/79), 기본 off)

crop 입력으로도 남는 오독("관혈→관협" 류)은 해상도로 못 고친다(영역 입력 토큰이 1,100~1,300에서 포화). `VLM_SNAP_TEXT=1`이면 VLM 표의 짧은 셀(≤40자)을 같은 쪽 텍스트 레이어 줄과 대조해(`VLM_SNAP_RATIO=0.8`, 공백 제거 SequenceMatcher) 교정한다. 기본값은 벤치 `cell_match` 측정으로 정할 예정이라 아직 off다.

## 스캔 쪽 본문 복구 ([#80](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/80))

텍스트 레이어가 없는 스캔 쪽은 레이아웃이 가려내고, VLM OCR(`OCR:` 프롬프트)로 본문을 복구해 `is_ocr=True`로 combine에 넘긴다([#74](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/74)). 복구 전에는 그 쪽 본문이 통째로 비었다.

## 호출 관리 (`vlm_stage.py`)

VLM은 전환 전 문서 처리 시간의 95~97%를 먹던 단계라, 호출 자체를 하나의 클래스로 관리한다. 예전엔 이 상태(상한·차단기·기록)가 extractor의 모듈 전역 변수였다 — 스레드가 여럿이면 경합한다.

| 장치 | 동작 | 근거 |
|---|---|---|
| **동시 호출** `VLM_CONCURRENCY` | 페이지 간 의존이 없고 vLLM은 continuous batching을 하므로 동시에 보낸다. 운영 차트는 3 | smoke 벤치(T4): VLM 단계 −47.2%, 문서 처리 −42.2%. 동시도 상한은 서버 KV 캐시가 정한다 — 넘기면 빨라지지 않고 타임아웃만 는다 |
| **호출 상한** `VISION_MAX_CROPS=300`(crop)·`VISION_MAX_PAGES=50`(페이지 전체) | 대상 목록을 미리 잘라 지킨다. 넘으면 PyMuPDF 결과만 | 상한 9999 시절, 문서 20건(6.4%)이 전체 parse 시간의 53.4%를 먹었다(p50 131초 vs p90 2,879초) — 꼬리를 자르는 예산이다 |
| **차단기** `VLM_FAIL_STREAK=3` | 연속 실패 N회면 그 문서의 남은 호출을 포기 | 서버 다운 시 문서 하나가 타임아웃 × 수백 번을 기다리는 것 방지 |
| **타임아웃** `VLM_TIMEOUT=60`(읽기)·`VLM_CONNECT_TIMEOUT=5` | 영역 하나 1~3초 기준 | 서버가 없으면 즉시 실패해야 한다 |

렌더링은 문서를 연 스레드에서 한다(PyMuPDF 객체는 스레드 간 비안전) — 렌더된 PNG만 작업 스레드로 넘기고, 미리 렌더 양은 동시도×2로 묶어 메모리를 제한한다. 결과는 페이지 번호로 모아 동시도와 무관하게 재현된다(단, vLLM 배치 비결정성으로 출력이 완전 동일하지는 않음 — 품질 가드레일로 검증).

## 표 선택 (`combine.py`)

- **레이아웃 경로(기본)**: 박스 있는 쪽 = VLM 결과, VLM이 빈 쪽(퇴행 폐기·차단기·상한 초과) = PyMuPDF 폴백. 더블스페이스 비교를 쓰지 않는다 — "깨끗한 쪽"이 아니라 **레이아웃이 가리킨 쪽을 믿는 것**이 이 전환의 전제다(PoC에서 Paddle crop > PyMuPDF 표 구조).
- **레이아웃 off**: 예전 best-of 그대로(더블스페이스 적은 소스).

## 이후 처리

20행 초과 표는 [rechunk가 20행 단위 row 청크로 분할](구현-청킹)하고, 표 원본 markdown은 [S3에 저장](구현-저장과-검색#대형-표--s3)한다.

**관련** — pdfplumber·camelot 경로는 제거됐다: Paddle crop이 역할을 대신하고, pdfplumber 쪽 캐시([OOM 111회 재시작](트러블슈팅-OOM-크래시루프)의 원인)가 벡터째 사라진다.
