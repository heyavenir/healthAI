# 학습 계획

## 목표

MRD-EDGE와 Fragmentia-AI를 혼자 읽고, 생물학자와 같은 언어로 연구 설계를 논의할 수 있게 되는 것.
2주 끝에는 연구 아이디어 3개와 생물학자 질문 5개를 낸다.

## 무엇을 합쳤나

- **원래 14일 가이드** ([MRD-EDGE 분석 노트](https://claude.ai/code/artifact/fb63b0d4-de21-4c9e-b1a4-b314cf55fa34)의 "14일 가이드" 탭)를 뼈대로 그대로 씁니다. 일자별 읽을 것, 실습, Feature 카드, 주간 점검 질문은 그 문서에 있습니다.
- **genomics-101 순서(00~09)** 를 각 날짜에 붙였습니다. 그날 막히는 개념을 해당 101 주제에서 봅니다.
- 원래 가이드의 핵심 결정은 유지합니다.
  - 조각 길이만이 아니라 **변이 패턴, 크로마틴, 복제 타이밍**에 비중 (Day 6~8)
  - **Day 5부터 BAM/pysam 실습** (03 개념은 Day 3에 먼저)
  - **DRAGEN MRD를 베이스라인**으로 비교 (Day 5, 10, 13)
- 바뀐 점: 원래 가이드에 없던 **Fragmentia-AI를 Day 12~13에 넣었습니다.** 원래 Day 12(Plasma-only와 확장 Feature)가 바로 Fragmentia가 푸는 문제라 그 자리에 합쳤습니다.

## 14일 진행표

"날짜"는 실제로 공부한 날을 적습니다. 상태는 예정 / 진행 중 / 완료.

### 1주차: 개념과 MRD-EDGE 1회독

| Day | 날짜 | 주제 | 101 | 핵심 읽을 것 | 결과물 | 상태 |
|---|---|---|---|---|---|---|
| 1 | 2026-12-02~ | 문제 정의 | 00 | MRD-EDGE Abstract·Introduction | 문제 정의 7칸 표, 용어장 10개 | 진행 중 (7칸 표 남음) |
| 2 | | cfDNA·ctDNA·MRD | 01, 02 | Moding 2021 리뷰, Snyder 2016 Fig 1 | 용어 10개를 Biology·Data·Feature·Model로 한 줄씩 | 예정 |
| 3 | | 시퀀싱 기초, SNV와 오류 | 03 개념, 04 | Zviran 2020 Introduction·Fig 1 | 기대 ctDNA read 수 계산 노트 (Python) | 예정 |
| 4 | | CNV·이수성·BAF | 06 | MRD-EDGE Fig 2 | CNV 세 신호 비교 메모, 생물학자 질문 1개 | 예정 |
| 5 | | WGS 데이터 구조 + 실습 | 03 실습 | Galaxy 매핑 튜토리얼, DRAGEN MRD Pipeline 문서 | pysam으로 공개 BAM 열고 Insert size 히스토그램 | 예정 |
| 6 | | 조각 수준 Feature | 07, 05 | Mouliere 2018 Fig 1–2 | Feature 카드 3장: 조각 길이, Read 위치, R1·R2 일치 | 예정 |
| 7 | | 영역 수준 Feature | 05 | Polak 2015 Fig 1, Alexandrov 2020 | Feature 카드 3장: SBS, 크로마틴, 복제 타이밍 + 1주차 점검 | 예정 |

### 2주차: 두 논문 심층 분석과 비교

| Day | 날짜 | 주제 | 101 | 핵심 읽을 것 | 결과물 | 상태 |
|---|---|---|---|---|---|---|
| 8 | | MRD-EDGE SNV 모델 해부 | 05 | MRD-EDGE Fig 1, Methods(SNV) | 텐서 스펙 표 + PyTorch 의사코드, 실습: read pair 하나를 텐서로 인코딩 | 예정 |
| 9 | | MRD-EDGE CNV 모델 해부 | 06, 07 | Fig 2, Extended Data Fig 4, Methods(CNV) | 실습: Day 5 BAM에서 구간별 조각 길이 엔트로피 | 예정 |
| 10 | | 검출·TF 추정·평가 설계 | 09 | Methods(Z-score, TF), DRAGEN MRD Detect·eVAF | 평가 프로토콜 1쪽, 누수 체크리스트, MRD-EDGE vs DRAGEN 비교표 | 예정 |
| 11 | | 임상 통계와 결과 | 09 | MRD-EDGE Fig 3–4 | 코호트 결과표 "주장 / 근거 / 표본 크기 / 의문" | 예정 |
| 12 | | Plasma-only와 Fragmentia-AI | 08, 07 | MRD-EDGE Fig 5(De novo), Fragmentia-AI Fig 1·3·6과 Methods, Lo 2021 | Fragmentia 노트의 `확인 필요` 채우기, 논문 Feature vs 확장 후보 표 | 예정 |
| 13 | | 관련 연구 비교 | 07, 09 | Fragmentia 결과부, Cristiano 2019(DELFI), Zviran 2020 결과부 | [comparison.md](../papers/comparison.md) 완성: MRD-EDGE · Fragmentia · DELFI · DRAGEN | 예정 |
| 14 | | 연구 갭 → 아이디어 | | 2주간 결과물 | 연구 아이디어 3개(각 반 쪽), 생물학자 질문 5개, 2주차 점검 | 예정 |

### 실습 트랙

| Day | 실습 | 데이터 |
|---|---|---|
| 3 | 변이 수 × 깊이 × TF로 기대 ctDNA read 수, 포아송 검출 확률 | 없음 (계산만) |
| 5 | BAM 필드(위치, CIGAR, Insert size, Base quality) 출력, Insert size 히스토그램 | 공개 BAM |
| 8 | 변이 위치의 read pair를 MRD-EDGE식 텐서로 인코딩 | Day 5 BAM |
| 9 | 구간별 조각 길이 분포와 Shannon entropy | Day 5 BAM |
| 12 (선택) | cfDNA 조각 서열을 DNABERT-2 토크나이저로 토큰화해 보기 | Day 5 BAM |

주의: 일반 WGS BAM은 cfDNA가 아니라 약 167 bp 봉우리가 나오지 않습니다. Day 5 전에 사내 cfDNA WGS 데이터가 있는지 확인합니다 ([questions.md](questions.md) 1번).

## 세션 루틴 (한 번에 60~90분)

| 단계 | 시간 | 할 일 |
|---|---|---|
| 복습 | 10분 | 지난 세션 퀴즈 3문항 풀기. 틀린 것은 log에 표시 |
| 학습 | 40~60분 | 그날의 Day 주제. 막히면 표의 101 주제로 |
| 기록 | 10분 | `log/YYYY-MM-DD.md`에 배운 것, 질문, 다음 할 것 |
| 퀴즈 | 5분 | 오늘 내용으로 3문항 만들기 (Claude에게 요청해도 됨) |

복습 간격: 퀴즈에서 틀린 문항은 1일, 3일, 7일 뒤에 다시 봅니다.

## 결과물은 어디에

| 결과물 | 위치 |
|---|---|
| 문제 정의 표, Feature 카드 | 14일 가이드 문서의 Day 탭 (지금처럼) |
| 용어 | [glossary.md](../glossary.md) |
| 논문별 메모, 비교표 | [papers/](../papers/) |
| 실습 코드 | [notebooks/](../notebooks/) |
| 그날 배운 것, 퀴즈 | [log/](../log/) |
| 질문 | [questions.md](questions.md) |

## 101 주제 진행 상황

| 주제 | 다루는 Day | 상태 |
|---|---|---|
| 00 큰 그림 | 1 | 진행 중 |
| 01 DNA와 유전체 | 2 | 예정 |
| 02 cfDNA 생물학 | 2 | 예정 |
| 03 시퀀싱과 데이터 포맷 | 3, 5 | 예정 |
| 04 변이와 VAF | 3 | 예정 |
| 05 시퀀싱 오류와 노이즈 제거 | 6, 7, 8 | 예정 |
| 06 CNV와 이수성 | 4, 9 | 예정 |
| 07 Fragmentomics | 6, 9, 12, 13 | 예정 |
| 08 DNA 언어 모델과 MIL | 12 | 예정 |
| 09 임상 평가 지표 | 10, 11, 13 | 예정 |
