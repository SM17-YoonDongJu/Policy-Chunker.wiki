> **기간** 2026-10-20 ~ 10-23 · **근거** [이슈 #72](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/72)(결정 기록·기준선 댓글 2개) · **구현** PR [#76](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/76)~[#80](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/80)

표 추출 VLM을 **qwen3-vl 8B(페이지 전체 입력)에서 PaddleOCR-VL-1.6(레이아웃 crop 입력)으로 교체**한 과정의 기록이다. 증상 → 측정 → 원인 → 대안 검증(PoC) → 조치 → 검증 순서로 적는다.

| | 전환 전 | 전환 후 |
|---|---|---|
| 모델 | qwen3-vl 8B (Ollama/vLLM) | PaddleOCR-VL-1.6 (vLLM, `--dtype half`) |
| 입력 | gap 휴리스틱이 고른 쪽의 **페이지 전체** 이미지 | PP-DocLayoutV3(CPU)가 잡은 **표 영역만 crop** (200 DPI) |
| 호출당 지연 | p50 56.3초 / p95 274.2초 (운영) | 1~3초 (PoC, T4) |
| 출력 잘림 | 28.0% | 퇴행 출력은 폐기 (루프·length는 버림) |
| 표 구조 | 행 어긋남, 좌우 두 표 합쳐짐, 세로 병합 소실 | 검증셋 진짜 표 9/9 정확 |

---

## 1. 증상

사이클이 목표 주기(7일)를 지키지 못했다. 대기 문서 4,337건, 적재 속도가 그에 못 미쳤다.

전환 전 운영 기준선(`items.jsonl` 129,118줄, 단계 기록 있는 OK 문서 235건 — 수치 전체는 [이슈 #72 댓글](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/72)):

| 지표 | 값 |
|---|---|
| 문서당 처리 시간 | p50 541.8초 / p95 3,145.6초 / max 7,511.6초 |
| 단계 합에서 vlm 비중 | 75.9% (+ tables_cpu 12.3% → 표 추출만 88.2%) |
| VLM 호출당 지연 | p50 56.3초 / p95 274.2초 |
| VLM 출력 잘림(max_tokens) | 1,041건 / 3,715건 (28.0%) |
| 문서당 VLM 시간 | p50 250.2초 / p95 2,809.3초 |

극단 사례(434쪽 문서)는 VLM이 처리 시간의 95~97%를 먹고, 문서당 상한 50쪽에 걸려도 VLM만 20분 안팎이었다.

속도만의 문제가 아니었다. 백지 쪽에서 `100000…01`을 무한 반복하다 max_tokens에서 잘리고, 본문·목차를 표로 둔갑시키는 품질 문제가 같이 있었다.

## 2. 측정 먼저 — 전환 전 기준선 고정

전환 효과를 주장하려면 전후를 같은 잣대로 재야 한다. 교체 작업 전에 운영 이력 `items.jsonl`(129,118줄, 2026-10-12~10-21)을 받아 `eval/notebooks/prod_baseline.py`(브랜치 `eval/colab-notebooks`)로 분포를 뽑고, 이슈 #72에 댓글 두 개(누적치·분포)로 박제했다. 전환 뒤 **같은 스크립트로 같은 표**를 뽑아 짝지어 비교한다.

비교 축 4개: 호출당 지연 · 단계 합에서 VLM 비중 · 잘림률 · 문서당 VLM 시간.

운영 노트(기준선 추출의 함정):
- `kubectl exec`로 61MB 파일을 한 번에 받으면 스트림이 끊긴다. `dd bs=1M skip=N count=8`로 8MB씩 받고 크기를 대조한다.
- `kubectl exec deploy/...`는 Pending 파드를 고를 수 있다. 파드 이름으로 지정한다.

## 3. 원인

1) **타게팅 휴리스틱이 엉뚱한 쪽을 고른다.** `VLM_TARGET=gap`은 "텍스트 레이어가 비는 쪽"을 고르는데, 그런 쪽은 대부분 백지·목차·안내 페이지다. 434쪽 문서에서 211쪽을 골랐고, 그중 상당수는 VLM이 0.6초 만에 "표 없음"으로 끝났다. 정작 진짜 표는 PyMuPDF가 텍스트를 뽑는 쪽에 있다.

2) **페이지 전체 입력은 구조적으로 한계가 있다.** 150 DPI든 200 DPI든 입력 토큰이 똑같이 1,273 — 모델이 페이지를 약 1MP로 줄여 받기 때문에 해상도를 올려도 무효다. 넓은 입력에 표 아닌 내용이 섞이니 본문을 표로 둔갑시키고, 백지는 반복 루프를 유발한다.

3) **모델 자체가 느리다.** qwen3-vl 8B는 운영 로그(434쪽 문서) 기준 쪽당 p50 88.6초, 생성 18.7 토큰/초.

## 4. 대안 검증 (PoC — 2026-10-20, Colab T4)

조건: 운영 노드와 같은 GPU(T4), vLLM `--dtype half`, 보험사 4곳(DB·메리츠·삼성화재·현대해상) × 6쪽(괘선 표 2·gap 2·긴 표 1·본문 1) = 24쪽, 프롬프트 `Table Recognition:`.

| 방법 | 입력 | 결과 |
|---|---|---|
| A. 페이지 전체 150 DPI (당시 방식) | 쪽 전체 | 백지에서 무한 반복 → 4096토큰 잘림(24쪽 중 6쪽). 본문·목차를 표로 둔갑(4/4 문서). 진짜 표도 행 어긋남, "2종"→"2줌" 오독 |
| B. 페이지 전체 200 DPI | 쪽 전체 | A와 같음. 입력 토큰 1,273 동일 → 해상도 상향 무효 입증 |
| **C. 레이아웃 crop 200 DPI** | PP-DocLayoutV3(CPU)가 `table`로 잡은 영역만 | **진짜 표 9쪽 전부 구조 정확**(22행 분류표, 12행 장해 분류표, 좌우 두 표 분리). 표 아닌 11쪽 전부 건너뜀. 쪽당 p50 6~12초(레이아웃 CPU 포함), 영역당 1~3초 |
| D. PaddleOCR 공식 파이프라인 | 레이아웃 → 블록별 인식 | 표 결과 C와 동일. 쪽당 10~11초 |

모델 선정 과정:
- **GLM-OCR 탈락** — 한국어 오독("약관"→"악관"). 근거는 Notion [모델 비교](https://app.notion.com/p/3fa30798f08f80d5a990e12da93eccf8).
- **PaddleOCR-VL 1.5 vs 1.6** — 페이지 전체 입력에서 3개 문서가 1.5가 낮고, 영역 입력은 같거나 낮음 → 1.6 채택.
- **C와 D가 동일** → 공식 파이프라인 전체를 들이지 않고 레이아웃 모듈(`paddleocr.LayoutDetection`)만 쓴다.

부수 수확: PyMuPDF `find_tables`가 테두리 안 본문(DB p236, 현대 p31)을 표로 오탐하고, `parse_text`가 그 박스 안 줄을 본문에서 빼서 **본문이 유실**되고 있었다([#73](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/73) → PR #77). PyMuPDF 표 품질 열위(여러 줄 셀 뭉침, 세로 병합 소실)도 확인.

남은 오독: 영역 입력에서도 "관혈/비관혈"→"관협/비관협" 1건. 영역당 입력 토큰이 1,100~1,300에서 막혀 해상도로는 못 고친다 → 텍스트 레이어 스냅으로 교정(PR #79).

## 5. 조치 — 구현 (스택 PR #76~#80, 2026-10-23 main 머지)

| PR | 내용 |
|---|---|
| [#76](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/76) | 출력 변환기를 실측 실패 모양에 맞게 수정 — `<table>` 블록별 분리(좌우 두 표), colspan은 첫 칸만, 셀 안 `<br>` 보존, LaTeX 위첨자 정규화, 퇴행 출력 폐기(`finish_reason=length`·셀 반복 루프 → None) |
| [#77](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/77) | `find_tables` 테두리 오탐으로 유실되던 본문 복구 (#73) |
| [#78](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/78) | **본체** — layout 단계 신설(PP-DocLayoutV3, CPU, 백지 선필터), 표 영역 200 DPI crop 입력, gap 휴리스틱 대체, pdfplumber·camelot 제거, `LAYOUT_BACKEND=off` 롤백 경로 |
| [#79](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/79) | `VLM_SNAP_TEXT` — VLM 표 셀을 텍스트 레이어로 교정하는 스냅 (기본 off) |
| [#80](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/80) | 텍스트 레이어 없는 스캔 쪽의 본문을 VLM OCR로 복구 ([#74](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/74)) |

설계 선택:
- VLM 대상 선정을 휴리스틱(gap)에서 레이아웃 박스로 바꾸면서, 문서당 호출 상한의 단위도 **쪽 수 → 박스 수**로 바꿨다.
- pdfplumber·camelot 경로를 제거했다. Paddle crop이 역할을 대신하고, [#71 OOM](https://github.com/SM17-YoonDongJu/Policy-Chunker/pull/71)의 메모리 벡터(쪽 캐시)가 영원히 사라진다.
- 단계 순서는 이슈 계획(text→layout)과 달리 **layout→text**다. 텍스트에서 표 영역을 제외하는 기준이 레이아웃 박스라서 layout이 먼저 돌아야 한다.
- paddle이 없는 환경(로컬 개발)은 자동으로 기존 경로로 폴백한다 — 필수 의존성이 아니다.

## 6. 검증 상태

- **PoC(완료)**: 위 표 C. 진짜 표 9/9 구조 정확, 비표 11/11 스킵, 영역당 1~3초. 기대 효과: VLM 비중 1/10 이하(이슈 #72).
- **CI(완료)**: 머지 시점에 ruff · import smoke · pytest 273개 통과.
- **운영 벤치(예정)**: `eval/bench` core 문서셋으로 paddle-crop vs baseline 짝지어 비교 + 47문항 R@5. 완료 기준은 이슈 #72 §6. 운영 기준선(§2)과 같은 스크립트로 전후 비교.
- **배포(2026-10-23 기준 중단)**: 이미지 빌드의 ECR 로그인이 조직 SCP(`ecr:GetAuthorizationToken` deny)로 실패해 최종 커밋이 미배포. K8s-manifests 쪽 vLLM 모델 교체와 chunker env(`VLM_MODEL`·`VLM_TIMEOUT=60`·`VLM_DPI=200`·`LAYOUT_MODEL`) 반영도 남아 있다. *운영 수치가 나오면 이 절을 갱신한다.*

## 7. 롤백 · 운영 노트

- `LAYOUT_BACKEND=off` → 기존 경로(gap 휴리스틱 + 페이지 전체 입력)로 돌아간다.
- **롤백 시 `VLM_TIMEOUT=300`을 env로 줘야 한다.** 코드 기본값이 60초로 내려갔는데(Paddle 기준), qwen3-vl은 300초가 필요하다.
- `VLM_SNAP_TEXT`는 기본 off. 오독 교정이 필요할 때만 켠다.

## 8. 교훈

- **기준선을 먼저 뽑는다.** 운영 이력은 사이클마다 처리 문서가 달라서, 기준선 없이 전후를 비교하면 문서 구성 차이가 개선 효과처럼 보인다. 고정 문서셋 벤치(`eval/bench`)를 만든 이유도 같다.
- **"해상도를 올리면 되겠지"는 입력 토큰 수로 반증됐다.** 150/200 DPI의 입력 토큰이 똑같다는 실측이 없었으면 DPI 튜닝에 시간을 버렸을 것이다. 모델의 전처리 동작은 실측으로 확인하고 결정한다.
- **휴리스틱이 뭘 고르는지 눈으로 확인한다.** gap 휴리스틱은 표가 아니라 백지·목차를 고르고 있었다. 타게팅 로직은 선정 결과 표본을 직접 봐야 한다.
- **필요한 모듈만 들인다.** 공식 파이프라인과 결과가 같으면 레이아웃 모듈만 쓴다 — 의존성과 롤백 범위가 줄어든다.
- **스택 PR은 아래를 머지하기 전에 위 PR의 base를 먼저 main으로 바꾼다.** `gh pr merge --delete-branch`의 자동 리타겟이 레이스로 실패해 #77이 닫혔었다(브랜치 복원 → reopen → base 수정으로 복구).

## 참고

- 결정·계획·기준선: [이슈 #72](https://github.com/SM17-YoonDongJu/Policy-Chunker/issues/72) (댓글 2개가 전환 전 기준선)
- 실험 노트북: 브랜치 `eval/colab-notebooks`의 `eval/notebooks/` (README 포함)
- 실험 산출물: Drive `MyDrive/bench/paddle-accuracy/` — `results.json`, `report.html`(쪽 그림 + 레이아웃 박스), `summary.csv`
- GLM-OCR 탈락 근거: Notion [모델 비교](https://app.notion.com/p/3fa30798f08f80d5a990e12da93eccf8)
- 짝지어 비교 벤치마크: `eval/bench/README.md`
