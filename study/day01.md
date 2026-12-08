# Day 01: 문제 정의, 무엇을 예측하나

> 오늘의 질문: 둘 다 "극단적 불균형 속 희귀 신호"를 찾는다. 그런데 예측 단위는 조각인가, 환자인가?
> 오늘의 결론: MRD-EDGE는 종양 변이 목록이 알려 준 조각만 보고, 그 조각 하나하나가 진짜 암 변이인지 오류인지 가르는 **조각 단위 지도학습**이다. Fragmentia는 모든 조각을 보지만 조각 라벨이 없어서 환자 라벨로 학습하는 **MIL**이다. 두 모델 모두 출력은 연속값이고, 이진 판정은 대조군 기준 임계값으로 그다음에 만든다.

> 2026-12-08: 강의 방식으로 다시 썼다. 원래 세션에서 직접 채운 답과 고친 점은 4절 끝 "처음 답에서 고친 것"에 남겼다.

## 1. 강의

### 1.1 풀려는 문제: 수술 후 남은 암을 피로 찾기

암 수술로 종양을 떼어 내도 영상에 안 보이는 암이 남을 수 있다. 이것이 MRD이고 재발의 원인이다 ([09 MRD](../genomics-101/09-clinical.md#mrd-minimal-residual-disease-미세잔존질환)). 조직을 다시 뗄 수는 없으니 피를 반복해서 본다 ([09 Liquid biopsy](../genomics-101/09-clinical.md#liquid-biopsy-액체생검)).

피에는 몸의 세포가 죽으며 내놓은 DNA 조각(cfDNA)이 떠다니고, 그중 암세포에서 온 것이 ctDNA다 ([02 ctDNA](../genomics-101/02-cfdna-biology.md#ctdna-circulating-tumor-dna-순환-종양-dna)). ctDNA 비율이 TF다 ([02 TF](../genomics-101/02-cfdna-biology.md#tumor-fraction-tf-종양-분율)). MRD 상황에서 TF는 10⁻⁴~10⁻⁶이다 [논문 MRD-EDGE Results]. 백만 조각 중 하나를 찾는 문제다.

[해석] ML로 바꾸면 이렇다. 샘플(환자)마다 수천만~수억 개의 instance(조각)가 있고, 양성 instance 비율이 10⁻⁴~10⁻⁶이며, 어느 instance가 양성인지 꼬리표가 없다.

### 1.2 MRD-EDGE가 문제를 보는 방식

**기존 방법의 한계** [논문 Intro]. 맞춤 표적 패널로 ctDNA 음성이 나온 요로상피암 환자의 약 40%가 재발했다. 원인은 깊이가 아니라 **표본**이다. 채혈한 시험관 안에 표적 위치의 ctDNA 조각이 몇 개 없으면, 아무리 깊게 읽어도 못 본다 ([03 Targeted panel vs WGS](../genomics-101/03-sequencing-formats.md#targeted-panel-vs-wgs-표적-패널과-wgs)).

**해법의 방향**. 혈장 WGS로 유전체 전체를 읽고, 종양 조직에서 찾은 변이 수천 개를 한꺼번에 본다. 위치를 넓혀 표본 수를 늘리는 것이다 ("breadth supplants depth"). 종양 조직을 먼저 시퀀싱하므로 tumor-informed다 ([04 Tumor-informed vs plasma-only](../genomics-101/04-variants-vaf.md#tumor-informed-vs-plasma-only-종양-정보-기반-vs-혈장-단독)).

**새 난관**. WGS는 얕게(30x) 읽으니 시퀀싱 오류가 진짜 변이보다 훨씬 많다. 전작 MRDetect(SVM)는 오류의 특징을 배워 지우는 **오류 억제**를 했다. MRD-EDGE는 진짜 ctDNA 변이의 특징까지 배워 **신호 강화**를 한다 ([05 Error suppression vs signal enrichment](../genomics-101/05-sequencing-errors.md#error-suppression-vs-signal-enrichment-오류-억제-vs-신호-강화)). 결과는 SNV 신호 대 잡음비 약 300배 개선, CNV 검출에 필요한 이수성 1 Gb → 200 Mb다 [논문 Abstract].

**예측 단위**. 조각 단위 이진 분류(진짜 종양 변이 vs 오류)를 하고, 결과를 환자 단위로 모아 TF를 추정한다. 변이가 곧 "이 조각은 ctDNA"라는 표지라서, 조각 단위 라벨을 만들 수 있다.

### 1.3 Fragmentia-AI가 문제를 보는 방식

**기존 방법의 한계** [논문 Intro]. 세 가지를 든다.
1. 지금의 ctDNA 검사는 한 가지 용도(조기 검출, MRD 등)에 맞춰져 있고, 한 검사·프로토콜로 학습한 모델은 다른 검사로 잘 옮겨 가지 않는다.
2. 변이를 가진 ctDNA 분자는 소수라 시퀀싱 정보 대부분이 버려진다. 유방암은 이질성이 크고, 전립선암은 ctDNA가 적고 구조 변이 위주라 변이로 잡기 어렵다.
3. 결국 아주 깊은 표적 시퀀싱이나 넓은 WGS가 필요해 비용과 확장성 문제가 생긴다.

**해법의 방향**. 변이 대신 조각의 구조를 배우는 언어 모델을 쓴다. 입력은 기존 깊이의 약 0.1%–1%면 된다 [논문 Summary]. 종양 조직이 필요 없다.

**Fig 1A** [논문]. cfDNA 전체 ⊃ ctDNA ⊃ 변이를 가진 ctDNA. 변이 의존 접근은 가장 안쪽 집합만 쓰고, 변이 비의존 접근은 ctDNA 전체를 쓴다.

**예측 단위**. 조각 하나가 ctDNA인지 알려 줄 표지(변이)를 쓰지 않으니 조각 라벨이 없다. 라벨은 환자(암 / 비암)에만 있다. 그래서 환자 = bag, 조각 = instance인 MIL이 된다 ([08 MIL](../genomics-101/08-dna-lm-mil.md#mil-multiple-instance-learning-다중-인스턴스-학습)). 학습·내부검증은 폐암 105명 + 비암 184명, cfDNA 서열 약 37억 개, 8:2 분할이다. 평가는 17개 암종으로 넓힌다 [논문 Results].

### 1.4 ML 관점: 같은 문제, 다른 정의

| | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 어느 조각을 보나 | 종양 변이 위치를 덮은 조각만 (강한 prior) | 무작위로 뽑은 모든 조각 |
| 양성 instance 비율 | TF × (변이 위치를 덮을 확률) | TF |
| 라벨 | 조각 단위 (변이 = 표지) | 환자 단위만 |
| 학습 방식 | 조각 단위 지도학습 → 환자 단위 집계 | MIL (attention pooling) |
| 주된 어려움 | 오류가 신호보다 훨씬 많다 | 조각 하나의 신호가 약하다, 검사 간 일반화 |
| 노리는 범위 | 환자별 종양 시퀀싱을 전제로 민감도 최대화 | 검사·암종·용도를 가로지르는 일반화 |

[해석] 비유하면 MRD-EDGE는 알려진 시그니처로 로그를 걸러 남은 이벤트를 세는 탐지기이고, Fragmentia는 로그 전체의 분포 변화를 보는 이상 탐지기다.

### 1.5 출력은 연속값이다

두 모델 모두 "암 있음/없음"을 바로 내지 않는다 ([09 Continuous score and threshold](../genomics-101/09-clinical.md#continuous-score-and-threshold-at-fixed-specificity-연속-점수와-고정-특이도-임계값)).
- MRD-EDGE: TF 추정치, 그리고 대조군 노이즈 분포 대비 Z-score. TF 변화를 시계열로 추적하는 데도 쓴다.
- Fragmentia: MLP가 내는 암 점수.
- 이진 판정은 그다음 단계다. 대조군에서 특이도 95%가 되는 임계값으로 자른다. 임계값은 모델이 아니라 대조군 분포가 정한다.

## 2. 나란히 보기

| | MRD-EDGE (Nat Med 2024) | Fragmentia-AI (Cell Rep Med 2026) |
|---|---|---|
| 읽을 곳 | Abstract, Introduction (PDF p.2–3, Results 전까지) | Summary, Introduction, Results 첫 소절 "Study rationale and design" 첫 문단, Fig 1A |
| 핵심 내용 [논문] | 표적 패널의 한계는 채혈량 안의 ctDNA 조각 수에서 온다. 혈장 WGS로 게놈 전체 SNV·CNV를 합산한다 (깊이 대신 너비). 전작 MRDetect(SVM)는 오류를 억제했고, MRD-EDGE는 ctDNA 변이 패턴을 학습해 신호를 강화한다 | 현재 검사는 한 가지 목적에 맞춰져 있고 깊거나 넓은 시퀀싱이 필요하다. 변이를 가진 ctDNA 분자는 소수라 대부분의 정보가 버려진다. 변이 대신 조각 구조를 배우는 언어 모델로 암 신호를 찾는다 |
| 핵심 숫자 [논문] | SNV 신호 대 잡음 약 300배 개선. CNV 검출에 필요한 이수성 1 Gb → 200 Mb. 패널 ctDNA 음성 요로상피암 환자의 약 40% 재발 | 입력은 기존 깊이의 약 0.1%–1%. 학습·내부검증 폐암 105명 + 비암 184명, 약 37억 서열, 8:2 분할. 범암 평가 17개 암종 |
| 예측 단위 [해석] | 조각 단위 분류 → 환자 단위 집계로 TF 추정 | 환자 단위 라벨. 조각은 라벨 없는 instance |

## 3. 문제와 답

**Q1. MRD-EDGE는 표적 패널의 한계를 깊이 문제로 보나, 표본 문제로 보나?**
A. 표본 문제다. 시험관 안에 종양 변이를 담은 조각 자체가 몇 개 없으면, 깊이를 늘려도 없는 분자는 못 읽는다. 그래서 위치를 수천 곳으로 넓힌다.

**Q2. 오류 억제와 신호 강화는 ML로 치면 각각 무엇인가?**
A. 오류 억제는 노이즈 클래스의 특징을 배워 가짜를 지우는 것(precision 올리기). 신호 강화는 양성 클래스(진짜 ctDNA 변이)의 판별 피처까지 써서 두 클래스를 직접 가르는 것이다. 후자는 양성 라벨이 필요하다.

**Q3. Fragmentia Introduction이 꼽은 현재 검사의 한계 세 가지는?**
A. (1) 한 용도 전용이고 검사 간 이전이 안 된다. (2) 변이를 가진 ctDNA는 소수라 정보 대부분을 버린다 (유방암 이질성, 전립선암 저 ctDNA·구조 변이). (3) 아주 깊거나 넓은 시퀀싱이 필요해 비용·확장성 문제가 있다.

**Q4. Fig 1A에서 두 접근이 쓰는 조각 집합은?**
A. 변이 의존: 변이를 가진 ctDNA 조각만. 변이 비의존: ctDNA 조각 전체 (실제로는 그걸 모르니 cfDNA 전체를 보고 모델이 고른다).

**Q5. 왜 변이 의존 접근은 조각 단위 지도학습이 되고, 변이 비의존 접근은 MIL이 되나?**
A. 변이가 조각 단위 라벨 역할을 하기 때문이다. 변이를 안 쓰면 어느 조각이 ctDNA인지 알 방법이 없어 라벨이 환자 단위에만 남고, 그러면 MIL이 된다. "패턴을 배운다"는 두 방식 모두에 해당하니 이유가 되지 못한다.

**Q6. 두 모델의 입력은 ctDNA인가?**
A. 아니다. 둘 다 cfDNA다. 어느 조각이 ctDNA인지 모르는 것이 바로 풀 문제다.

**Q7. 두 논문의 최종 출력은 연속값인가 이진값인가?**
A. 연속값이다. MRD-EDGE는 TF 추정치·Z-score, Fragmentia는 암 점수. 이진 판정은 대조군 기준 95% 특이도 임계값으로 그다음에 만든다.

## 4. 결과물: 문제 정의 7칸 표 (완성본)

[comparison.md](../papers/comparison.md) Day 1 행에 요약되어 있다.

| 칸 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 입력 | 혈장 **cfDNA** WGS (목표 30x) + 환자 종양·정상 조직 WGS에서 뽑은 체세포 변이 목록 | 혈장 **cfDNA**에서 무작위로 뽑은 조각 (표적 패널 또는 ULP-WGS). 학습 3,000개, 추론 128,000개/샘플. 종양 조직 불필요 |
| 출력 | 연속값 (TF 추정치, 대조군 노이즈 분포 대비 Z-score). 이진 판정은 그다음 단계. TF 변화 추적에 쓰임 | 연속값 (암 점수). 95% 특이도 기준으로 잘라 판정. 수술 후 위험 분류에도 사용 |
| 난점 1 (생물학적) | TF가 10⁻⁴~10⁻⁶이고 채혈량이 정해져 있어, 시험관 안에 종양 변이를 담은 조각 자체가 몇 개 없다 | 변이를 가진 ctDNA 분자는 소수다. 유방암은 이질성이 크고, 전립선암은 ctDNA가 적고 구조 변이 위주다 [논문 Intro]. 암 조각과 정상 조각의 모양도 상당 부분 겹친다 [해석] |
| 난점 2 (기술적) | WGS 시퀀싱 오류가 진짜 변이 신호보다 훨씬 많다. 조각 단위 분류기의 작은 오양성도 수십만 번 판정에서 쌓인다 | 조각 하나의 신호가 약하고 조각 라벨이 없다 (MIL). 한 검사·프로토콜로 학습한 모델은 다른 검사로 잘 옮겨 가지 않는다 [논문 Intro] |
| 기존 해법과 한계 | 표적 패널: 채혈량 안에 없는 변이는 못 본다. 변이 후보 수십~수백 곳에 의존. 전작 MRDetect(WGS + SVM): 너비로 조각 부족은 풀었지만 오류 억제에만 집중 | 변이 기반 검사: 변이 가진 소수 조각만 보고 나머지는 버림. 깊은 패널이나 넓은 WGS가 필요해 비용·확장성 문제. 기존 fragmentomics(DELFI 등): WGS 필요, 손으로 설계한 피처. 대부분 한 용도 전용 |
| 이 논문의 해법 (한 문장) | 조각 단위 지도학습 분류기(CNN + MLP)로 종양 변이 조각과 시퀀싱 오류를 가르고, ctDNA 특화 피처로 신호를 키운 뒤, 게놈 전체에서 합산해 대조군 대비로 판정한다 | 사전학습 DNA 언어 모델로 조각을 임베딩하고, attention MIL로 환자 단위 분류를 하며, SPS 증강으로 적은 조각만으로도 일반화한다 |
| 아직 모르는 것 | 양성 라벨(고 TF 환자의 변이 조각)에 섞인 오류는 어떻게 다루나? (Day 5) · 조각 점수를 어떻게 TF와 Z-score로 바꾸나? (Day 10) · 종양 조직 없이 plasma-only가 어떻게 가능한가? (Day 10, 13) | 참조 서열을 쓴다면 모델은 실제로 무엇을 읽나? 위치·길이·끝인가? (Day 6) · 폐암 105명으로 학습했는데 왜 17개 암종에 일반화되나? (Day 12) · attention이 고른 조각이 실제 ctDNA인가? (Day 11) |

**처음 답에서 고친 것** (2026-12-04 세션, 흔한 실수로 남긴다)
- 입력을 ctDNA라고 적었다 → cfDNA다.
- 출력을 이진이라고 적었다 → 연속값이다. 이 실수는 Day 2 복습에서 한 번 더 나왔다.
- "패널은 아주 깊어야 한다", "혈장이 너무 많이 필요하다" 같은 답을 난점 칸에 적었다 → 이건 문제의 난점이 아니라 기존 해법의 한계 칸에 들어간다.

## 5. 오늘 쓴 배경지식

| 개념 | 한 줄 | 정리된 곳 |
|---|---|---|
| Cancer and somatic mutations (암과 체세포 변이) | 태어난 뒤 한 세포에 쌓인 변이가 통제 없는 증식을 만든다 | `genomics-101/04-variants-vaf.md` |
| cfDNA / ctDNA | 혈액에 떠다니는 DNA 조각 / 그중 암세포에서 온 것 | `genomics-101/02-cfdna-biology.md` |
| Tumor fraction, TF (종양 분율) | cfDNA 중 ctDNA 비율 | `genomics-101/02-cfdna-biology.md` |
| MRD, liquid biopsy (미세잔존질환, 액체생검) | 치료 후 영상에 안 보이게 남은 암 / 피로 하는 검사 | `genomics-101/09-clinical.md` |
| Tumor-informed vs plasma-only (종양 정보 기반 vs 혈장 단독) | 종양 조직의 변이 목록을 쓰나, 혈액만 보나 | `genomics-101/04-variants-vaf.md` |
| Targeted panel vs WGS (표적 패널과 WGS) | 좁고 깊게 vs 넓고 얕게. 한계는 표본 | `genomics-101/03-sequencing-formats.md` |
| Error suppression vs signal enrichment (오류 억제 vs 신호 강화) | 노이즈만 배우나, 진짜 신호까지 배우나 | `genomics-101/05-sequencing-errors.md` |
| MIL, multiple-instance learning (다중 인스턴스 학습) | 환자 = bag, 조각 = instance | `genomics-101/08-dna-lm-mil.md` |
| Continuous score and threshold (연속 점수와 고정 특이도 임계값) | 출력은 연속값, 판정은 대조군 기준 임계값 | `genomics-101/09-clinical.md` |

DNA·염색체·시퀀싱·포맷 기초(01, 03)는 Day 1 질답으로 정리했다.

## 6. 마지막 퀴즈

오늘 3문항 + 기초 1문항. 먼저 답해 보고 펼친다.

1. MRD-EDGE가 말하는 표적 패널의 민감도 장벽은 깊이 문제인가, 표본 문제인가? 이유를 한 줄로.
<details><summary>답</summary>

표본 문제. 채혈한 시험관 안에 표적 위치의 ctDNA 조각이 몇 개 없으면 아무리 깊게 읽어도 못 본다.
</details>

2. (ML) 변이 의존 접근은 조각 단위 지도학습이 되고, 변이 비의존 접근은 MIL이 된다. 라벨 관점에서 이유를 한 문장으로.
<details><summary>답</summary>

변이가 조각 단위 라벨(이 조각은 ctDNA) 역할을 하는데, 변이를 안 쓰면 조각 라벨이 없고 환자 라벨만 남기 때문이다.
</details>

3. 두 논문의 모델 출력은 각각 무엇이고, 이진 판정은 어떻게 만드나?
<details><summary>답</summary>

MRD-EDGE: TF 추정치·Z-score. Fragmentia: 암 점수. 둘 다 연속값이고, 대조군 기준 95% 특이도 임계값으로 잘라 판정한다.
</details>

4. (기초) 두 모델의 입력은 ctDNA인가, cfDNA인가? 왜 그것이 중요한가?
<details><summary>답</summary>

cfDNA. 어느 조각이 ctDNA인지 모르는 것이 바로 풀어야 할 문제이기 때문이다.
</details>
