# 14일 학습 계획: 두 논문을 나란히

## 목표

14일 동안 MRD-EDGE와 Fragmentia-AI를 **매일 같은 질문으로 나란히** 읽으면서 다음 세 가지를 익힌다.

1. 두 논문이 같은 문제(혈액 속 극소량의 암 신호 찾기)를 어떻게 다르게 정의하고 푸는지
2. 각 단계에서 ML/AI가 어떻게 쓰였는지 (라벨, 입력 표현, 모델, 학습, 집계, 평가)
3. 그 과정에서 필요한 유전체 배경지식 (필요할 때 그 자리에서 배우고, 자동으로 쌓인다)

끝에는 [comparison.md](../papers/comparison.md)가 완성되고, 연구 아이디어 3개가 나온다.

## 한 줄로 본 두 논문

| | MRD-EDGE (2024) | Fragmentia-AI (2026) |
|---|---|---|
| 무엇을 보나 | 변이를 담은 조각 하나하나가 진짜 암 변이인지, 시퀀싱 오류인지 | 조각의 위치·길이·끝 서열 패턴이 암 환자 쪽인지 |
| ML의 역할 | 조각 단위 지도학습 분류기 (CNN + MLP 앙상블)로 **노이즈를 걸러** 신호 강화 | 조각 언어 모델(DNABERT-2) + attention MIL로 **환자 단위 약지도학습** |
| 데이터 | 종양 WGS + 혈장 WGS 30x | 타깃 패널 30,000x 또는 초저심도 WGS 0.1x |

## 14일 진행표

매일 하나의 **비교 축**을 정하고, 두 논문의 해당 부분을 나란히 읽는다. "배경지식"은 그날 자동으로 정리되어 `genomics-101/`과 `glossary.md`에 쌓인다.

### 1주차: 문제와 데이터, 그리고 ML이 들어가는 자리

| Day | 비교 축 | MRD-EDGE에서 읽을 곳 | Fragmentia-AI에서 읽을 곳 | ML 관점 질문 | 쌓일 배경지식 | 결과물 |
|---|---|---|---|---|---|---|
| 1 | **문제 정의**: 무엇을 예측하나 | Abstract, Introduction | Summary, Introduction, Fig 1A | 둘 다 "극단적 불균형 속 희귀 신호"인데, 예측 단위가 조각인가 환자인가? | 00 암·ctDNA·MRD | 두 논문 문제 정의 7칸 표 (입력·출력·난점) |
| 2 | **신호의 원천**: 혈액 속 DNA 조각 | Intro의 ctDNA 희소성 논리 | Intro, Fig 1A (변이 의존 vs 비의존) | 신호가 "변이(내용)"에 있나, "조각 모양(메타데이터)"에 있나? | 01 DNA·유전체, 02 cfDNA 생물학 | 신호 원천 비교 메모 |
| 3 | **데이터**: 무엇을 얼마나 시퀀싱했나 | Methods: WGS 30x, 종양/정상 WGS | Methods: 패널 30,000x, ULP-WGS 0.1x | 같은 혈액에서 "넓고 얕게" vs "좁고 깊게" vs "아주 얕게"는 샘플 수를 어떻게 바꾸나? | 03 시퀀싱·깊이·UMI | 계산 실습: 두 설정의 기대 암 조각 수 (Python) |
| 4 | **전처리**: BAM에서 모델 입력까지 | Methods: SNV 조각 추출, 품질 필터 | Methods: 좌표 추출, MAPQ≥30, ±6 bp, 참조 서열 | 둘 다 같은 BAM에서 시작하는데 무엇을 버리고 무엇을 남기나? | 03 BAM 포맷 | 실습: pysam으로 BAM에서 Fragmentia식 조각 레코드 뽑기 |
| 5 | **라벨**: 정답을 어떻게 만드나 | Methods: 학습셋 구성 (고 TF 환자 조각 = 양성, 정상인 오류 조각 = 음성, 1:1) | Methods: bag 라벨만 (암/비암), 고 VAF 환자로 학습 | 조각 단위 지도학습 vs 환자 단위 약지도학습(MIL). 라벨 노이즈는 어디서? | 04 체세포 변이·VAF·tumor-informed | 라벨 설계 비교표 |
| 6 | **입력 표현**: 조각을 어떻게 텐서로 만드나 | Fig 1d, Methods: 18×240 텐서 (참조 vs R1·R2, 위치, 품질) | Methods: BPE 토큰 (참조 서열, 읽은 염기 아님) | 손으로 설계한 인코딩 vs 학습된 토큰화. Fragmentia가 실제 읽은 염기를 안 쓰는 이유는? | 05 시퀀싱 오류(PIR, edit distance), 08 BPE | 실습: 조각 하나를 두 방식으로 인코딩 |
| 7 | **도메인 지식의 위치**: 피처로 넣나, 모델이 배우나 | Fig 1a–c: SBS, 조각 길이, 복제 타이밍·크로마틴 (regional MLP) | Fig 6: 끝 서열 motif, GC, 길이 (모델이 스스로 학습) | inductive bias를 명시적으로 넣는 것 vs 데이터에서 배우게 하는 것 | 05 변이 시그니처·복제 타이밍·크로마틴, 07 fragmentomics | Feature 카드 6장 + **1주차 점검** |

### 2주차: 모델, 학습, 평가, 그리고 임상

| Day | 비교 축 | MRD-EDGE에서 읽을 곳 | Fragmentia-AI에서 읽을 곳 | ML 관점 질문 | 쌓일 배경지식 | 결과물 |
|---|---|---|---|---|---|---|
| 8 | **모델 구조** | Methods: fragment CNN + regional MLP + 앙상블 (Keras) | Methods: DNABERT-2 → CLS(768) → gated attention pooling → MLP | 각 구조의 inductive bias. 왜 Fragmentia는 attention MIL이 필요한가? | 08 DNA 언어 모델·MIL | 두 모델의 PyTorch 의사코드 |
| 9 | **학습과 과적합** | Methods: 1:1 샘플링, 환자 단위 holdout, 다른 구조 비교 | SPS 증강, 정적 데이터 ablation (Fig S1) | 수백만 instance의 bag에서 과적합을 어떻게 막나? | (ML 중심) | 실습: SPS 기대 커버리지 공식 계산 |
| 10 | **조각 점수 → 환자 판정** | Z-score vs 대조군 노이즈 분포, TF 추정, 95% 특이도 기준, plasma-only 검출률 | attention pooling 점수, 95% 특이도 기준, calibration (Brier) | 집계 방식이 다르면 무엇이 달라지나? DRAGEN MRD의 통계적 노이즈 모델은 어디에 가까운가? | 09 민감도·특이도·calibration | 판정 흐름도 2개 + DRAGEN 위치 메모 |
| 11 | **조각 길이라는 공통 신호** | MRD-EDGE_CNV: read depth(rPCA, PON), BAF, 조각 길이 엔트로피 | Fig 6A–F: 짧은 조각, attention 엔트로피 | 서로 다른 길로 "조각 길이 이질성"에 도달했다. 왜? | 06 CNV·이수성, 07 fragmentomics | 실습: BAM에서 구간별 조각 길이 엔트로피 |
| 12 | **평가 설계와 일반화** | in silico admixture, LLOD, ddPCR 교차검증 | 조각 수 subsampling, 저 VAF·변이 없음 subset, 패널 교차, ULP-WGS, DELFI 등 6개 벤치마크, 플랫폼 역검증 | "일반화"를 각자 어떻게 증명했나? 누수·배치 효과는? | 09 평가 지표 | 평가 프로토콜 비교 + 누수 체크리스트 |
| 13 | **임상 결과와 해석 가능성** | Fig 3–6: 대장암·폐암·TNBC MRD, 선종, 흑색종 ICI, lead time | Fig 5: 폐암 수술 후(n=66), 면역치료(n=133) 생존 분석; Fig 6 해석 | 표본 크기와 신뢰구간 폭으로 주장을 비판적으로 읽기 | 09 Kaplan-Meier·hazard ratio | "주장 / 근거 / n / 의문" 표 |
| 14 | **종합과 아이디어** | 전체 | 전체 | 두 방식을 결합하면? DRAGEN 대비 무엇이 나은가? | 전체 복습 | comparison.md 완성, 연구 아이디어 3개, 생물학자 질문 5개, **2주차 점검** |

## 원래 14일 가이드와의 관계

[MRD-EDGE 분석 노트](https://claude.ai/code/artifact/fb63b0d4-de21-4c9e-b1a4-b314cf55fa34)의 14일 가이드는 참고 자료로 둔다. 거기서 가져온 것:

- Day 1 문제 정의 7칸 표 (이제 두 논문 모두에 대해 채운다)
- 변이 패턴·크로마틴·복제 타이밍 비중 → Day 7
- BAM/pysam 실습 → Day 4, 6, 11
- 기대 read 수 계산 → Day 3
- DRAGEN MRD 베이스라인 → Day 10, 14
- 주간 점검 → Day 7, 14

## 배경지식이 자동으로 쌓이는 방식

매 세션은 Claude와 함께 한다. 저장소의 [CLAUDE.md](../CLAUDE.md)에 세션 규칙이 있어서, "Day N 시작"이라고 하면 Claude가 다음을 자동으로 한다.

```
Day N 시작
  │
  ├─ 1. 그날 필요한 배경지식을 genomics-101과 glossary에 먼저 채움
  ├─ 2. study/dayNN.md 강의본 작성 (설명, 문제와 답, 완성된 결과물)
  ├─ 3. 질문 받기: 답한 내용으로 101 항목 보강
  │      └─ 설명한 배경지식 → genomics-101/NN-주제.md에 추가 (어느 Day에 나왔는지 표시)
  │      └─ 새 용어 → glossary.md에 추가
  ├─ 4. comparison.md의 그날 행 채우기
  ├─ 5. 마지막 퀴즈 (오늘 3문항 + 지난 Day 복습 1문항), 채점
  └─ 6. log/YYYY-MM-DD.md 기록, 질문은 onboarding/questions.md로
```

즉 genomics-101은 미리 쓰는 교재가 아니라 **14일 동안 실제로 필요했던 것만 모인 교재**가 된다.

## 세션 루틴 (60~90분)

2026-12-07부터 단기 속성 강의 방식이다. Claude가 먼저 다 설명하고, 퀴즈는 마지막에만 낸다.

| 단계 | 시간 | 할 일 |
|---|---|---|
| 강의 읽기 | 40~60분 | study/dayNN.md 강의본 (설명, 문제와 답, 완성된 결과물). 필요하면 논문 해당 부분 확인 |
| 질문 | 10~20분 | 막히는 것을 묻는다. 답은 genomics-101 항목에 보강된다 |
| 마지막 퀴즈 | 10분 | 오늘 3문항 + 지난 Day 복습 1문항, 채점 |

## 진행 상황

| Day | 날짜 | 상태 |
|---|---|---|
| 1 | 2026-12-04 | 완료 (7칸 표 확정, [log](../log/2026-12-04.md)) |
| 2 | 2026-12-07 | 완료 (강의 방식으로 전환, [log](../log/2026-12-07.md)) |
| 3 | 2026-12-10 | 완료 (퀴즈 1 맞음·2 대부분·3 틀림·4 절반, [log](../log/2026-12-10.md)) |
| 4 | | 강의본 작성 완료 ([day04](../study/day04.md)), 예정 |
| 5–14 | | 예정 |

## 데이터 주의

- MRD-EDGE PDF는 라이선스 때문에 저장소에 없다. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/pdf/nihms-2005923.pdf)에서 받아 `papers/mrd-edge-2024/paper.pdf`로 두면 로컬에서만 쓰인다.
- 실습용 공개 BAM은 cfDNA가 아니라 약 167 bp 봉우리가 안 보인다. 사내 cfDNA 데이터 여부는 [questions.md](questions.md) 1번.
