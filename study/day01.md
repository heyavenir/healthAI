# Day 01: 문제 정의, 무엇을 예측하나

> 오늘의 질문: 둘 다 "극단적 불균형 속 희귀 신호"를 찾는다. 그런데 예측 단위는 조각인가, 환자인가?

## 나란히 보기

| | MRD-EDGE (Nat Med 2024) | Fragmentia-AI (Cell Rep Med 2026) |
|---|---|---|
| 읽을 곳 | Abstract, Introduction (PDF p.2–3, Results 전까지) | Summary, Introduction, Results 첫 소절 "Study rationale and design" 첫 문단, Fig 1A |
| 핵심 내용 [논문] | 표적 패널의 한계는 채혈량 안의 ctDNA 조각 수에서 온다. 그래서 혈장 WGS로 게놈 전체 SNV·CNV를 합산한다 (깊이 대신 너비). 전작 MRDetect(SVM)는 오류를 **억제**했고, MRD-EDGE는 ctDNA 변이 패턴을 학습해 신호를 **강화**한다 | 지금의 ctDNA 검사는 한 가지 목적에 맞춰져 있고, 깊거나 넓은 시퀀싱이 필요하다. 게다가 변이를 가진 ctDNA 분자는 소수라 대부분의 정보가 버려진다. 그래서 변이 대신 조각 구조를 배우는 언어 모델로 암 신호를 찾는다 |
| 핵심 숫자 [논문] | SNV 신호 대 잡음 약 300배 개선 (이전 WGS 오류 억제 대비). CNV 검출에 필요한 이수성 1 Gb → 200 Mb. 맞춤 패널에서 ctDNA 음성인 요로상피암 환자의 약 40%가 재발 (Intro, ref 1) | 입력은 기존 깊이의 약 0.1%–1%. 학습·내부검증: 폐암 105명 + 비암 184명, cfDNA 서열 약 37억 개, 8:2 분할. 범암 평가 17개 암종 |
| 예측 단위 [해석] | 조각 단위 분류 (진짜 ctDNA 변이 vs 시퀀싱 오류) → 환자 단위 집계로 TF 추정 | 환자 단위 라벨 (암 / 비암). 조각은 라벨 없는 instance |

Fig 1A [논문]: 혈장 cfDNA 격자 중 일부만 ctDNA, 그중 더 일부만 변이를 가진 ctDNA다. "변이 의존" 접근은 변이를 가진 조각만 쓰고, "변이 비의존" 접근은 ctDNA 전체를 쓴다.

## ML 관점

- **무엇이 같은가**: 양성 신호가 극히 희소하다 (MRD-EDGE가 다루는 TF는 10⁻⁴~10⁻⁶ 수준 [논문 Results]). 둘 다 조각을 instance로 보고, 환자 판정은 집계로 낸다.
- **무엇이 다른가**:
  - MRD-EDGE는 종양 변이 목록이 "어느 조각을 볼지"를 정해 준다 (tumor-informed, 강한 prior). 남은 문제는 조각 하나가 신호인지 노이즈인지 가르는 이진 분류, 즉 denoising이다.
  - Fragmentia는 모든 조각을 본다. 쓸 수 있는 양성 instance가 훨씬 많아지지만, 조각 하나의 신호는 약하다. 그래서 조각 라벨 없이 환자 라벨로 학습하는 MIL이 자연스럽다.
  - [해석] 비유하면 MRD-EDGE는 "알려진 시그니처로 로그를 필터링한 뒤 남은 이벤트를 세는" 탐지기, Fragmentia는 "로그 전체의 분포 변화를 보는" 이상 탐지기다.
  - 목표 범위도 다르다. MRD-EDGE는 환자별 종양 시퀀싱을 전제로 민감도를 높이고, Fragmentia는 검사 방식·암종·용도를 가로지르는 일반화를 내건다.
- **내가 이 문제를 받았다면 어떻게 했을까**: (세션에서 직접 적기)

## 오늘 필요한 배경지식

| 개념 | 한 줄 | 정리된 곳 |
|---|---|---|
| 암과 체세포 변이 | 태어난 뒤 한 세포에 쌓인 변이가 통제 없는 증식을 만든다 | `genomics-101/00-big-picture.md` |
| cfDNA / ctDNA | 혈액에 떠다니는 DNA 조각 / 그중 암세포에서 온 것 | `genomics-101/00-big-picture.md` |
| Tumor fraction (TF) | cfDNA 중 ctDNA 비율 | `genomics-101/00-big-picture.md` |
| MRD | 치료 후 영상에 안 보이게 남은 암 | `genomics-101/00-big-picture.md` |
| Tumor-informed / plasma-only | 종양 조직의 변이 목록을 쓰나, 혈액만 보나 | `genomics-101/00-big-picture.md` |
| 표적 패널 vs WGS | 좁고 깊게 vs 넓고 얕게 | `genomics-101/00-big-picture.md` (Day 3에 03으로 확장) |

## 읽으면서 답할 질문

- [ ] MRD-EDGE는 표적 패널의 한계를 기술(깊이) 문제로 보나, 표본(조각 수) 문제로 보나?
- [ ] 오류 억제(error suppression)와 신호 강화(signal enrichment)는 ML로 치면 각각 무엇인가?
- [ ] Fragmentia Introduction이 꼽은 현재 검사의 한계 세 가지는?
- [ ] Fig 1A에서 두 접근이 쓰는 조각 집합은 각각 무엇인가?
- [ ] 두 논문의 최종 출력은 각각 무엇인가? (연속값인가, 이진 판정인가)

## 결과물: 문제 정의 7칸 표

먼저 직접 채우고, Claude가 검토해 확정한다. 확정본은 [comparison.md](../papers/comparison.md) Day 1 행에 요약된다.

| 칸 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 입력 | | |
| 출력 | | |
| 난점 1 (생물학적) | | |
| 난점 2 (기술적) | | |
| 기존 해법과 한계 | | |
| 이 논문의 해법 (한 문장) | | |
| 아직 모르는 것 | | |

## 퀴즈 (다음 세션 복습용)

세션 끝에 채운다.

1. 
2. 
3. 
