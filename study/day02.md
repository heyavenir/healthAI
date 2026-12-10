# Day 02: 신호의 원천, 혈액 속 DNA 조각

> 오늘의 질문: 암 신호는 조각의 "내용"(변이)에 있나, 조각의 "모양"(길이·끝·위치)에 있나?
> 오늘의 결론: MRD-EDGE는 내용(SNV)과 양(CNV)을 보고, Fragmentia는 모양만 본다. 변이는 조각 하나로도 강한 증거지만 드물다. 모양은 모든 조각에 있지만 조각 하나로는 약한 증거다. 그래서 MRD-EDGE의 숙제는 **가짜 양성 걸러 내기**이고, Fragmentia의 숙제는 **약한 증거 많이 모으기**다.

## 1. 강의

### 1.1 혈액 속에 무엇이 있나

혈장에는 몸의 세포가 죽으며 내놓은 DNA 조각(cfDNA)이 떠다닌다. 건강한 사람의 cfDNA는 대부분 혈액세포에서 온다 ([02 Origin of cfDNA](../genomics-101/02-cfdna-biology.md#origin-of-cfdna-cfdna는-어디서-오나)). 조각은 약 167 bp에 몰려 있다. DNA가 뉴클레오솜에 약 147 bp씩 감겨 있고, 그 사이 linker가 잘리기 때문이다 ([02 Fragment length](../genomics-101/02-cfdna-biology.md#fragment-length-167-bp-and-the-nucleosome-조각-길이-약-167-bp와-뉴클레오솜)).

암 환자라면 이 중 TF 비율만큼이 암세포에서 온 조각(ctDNA)이다. MRD 상황에서 TF는 10⁻⁴~10⁻⁶이다. 문제는 ctDNA 조각에 "나는 암 조각"이라는 꼬리표가 없다는 것이다. 그래서 **무엇을 보고 암 조각을 알아보느냐**가 방법을 가른다.

### 1.2 암 조각을 알아보는 네 가지 단서

[배경] 단서는 넷이다 ([02 Signal sources](../genomics-101/02-cfdna-biology.md#signal-sources-in-cfdna-cfdna-속-암-신호의-종류)).

| 단서 | 무엇을 보나 | 단위 | 증거력 | 두 논문 |
|---|---|---|---|---|
| **내용**: 체세포 변이 (SNV) | 종양과 같은 염기가 있나 | 조각 하나 | 강함. 단, 변이 위치를 덮은 조각에만 있음 | MRD-EDGE_SNV |
| **양**: 복제 수 (CNV) | 구간별 조각 수, 엄마:아빠 판 비율 | 구간 (Mb) | 구간을 넓게 합쳐야 보임 | MRD-EDGE_CNV |
| **화학 표지**: 메틸화 | C에 붙은 표지 | 특정 위치 | 강함. 별도 실험 필요 | 둘 다 안 씀 |
| **모양**: fragmentomics | 길이, 끝 서열, 위치 | 조각 하나 | 약함. 모든 조각에 있음 | Fragmentia, MRD-EDGE 일부 |

이 표가 오늘의 전부다. 나머지는 이 표의 각 칸을 두 논문에서 확인하는 일이다.

### 1.3 MRD-EDGE: 내용과 양

**출발점** [논문 Intro]. 맞춤 표적 패널에서 ctDNA 음성이었던 요로상피암 환자의 약 40%가 재발했다. 원인은 깊이가 아니라 표본이다. 표적 위치 수십~수백 곳에서 건질 수 있는 ctDNA 조각이 몇 개 없다. 그래서 MRD-EDGE는 "sequencing breadth supplants sequencing depth", 즉 혈장 WGS로 게놈 전체의 변이 수천 개를 합산한다.

**신호 1: SNV (내용)**. 환자 종양에서 찾은 변이를 혈장 조각에서 찾는다. 종양과 같은 염기를 가진 조각은 정상 세포에서 나오기 어려우니 강한 증거다. 문제는 **가짜 변이 조각이 압도적으로 많다**는 것이다 ([04 변이 조각과 가짜 양성](../genomics-101/04-variants-vaf.md#why-a-variant-fragment-is-strong-evidence-and-its-false-positives-변이-조각이-강한-증거인-이유와-가짜-양성)).
- [논문] 혈장 WGS 하나에서 변이를 담은 조각은 약 10⁸개다 (Results "Plasma-only"). 대부분 시퀀싱 오류다 [해석].
- [논문] 품질 필터만으로 인공물의 약 90%를 지운다 (Results 1소절). 나머지를 CNN + MLP 분류기가 가른다.
- [논문] 분류기가 보는 피처: SBS 패턴(어떤 염기가 어떤 문맥에서 바뀌었나, Fig 1b–c), 조각 길이, 품질(read 안 위치 PIR, edit distance), 그리고 그 위치의 복제 시점·크로마틴 상태(regional MLP, Fig 1d). 앞의 둘은 "종양이 변이를 어떻게 만드나", 품질은 "시퀀서가 어떻게 틀리나", 마지막은 "어디에 종양 변이가 많이 생기나"에서 온다. Day 7에서 자세히 본다.

**신호 2: CNV (양)**. 종양은 염색체 구간이 늘거나 줄어 있다(이수성, [06 Aneuploidy](../genomics-101/06-cnv-aneuploidy.md#aneuploidy-이수성)). 혈장에서는 그 구간의 조각 수가 TF만큼 아주 조금 바뀐다. MRD-EDGE_CNV는 세 피처를 쓴다 [논문 Fig 2].
- Read depth: 정상인 혈장 패널로 배경을 빼고 본다. AUC 0.92 at TF 5×10⁻⁵ (Fig 2b). → [06 Read depth](../genomics-101/06-cnv-aneuploidy.md#read-depth-as-a-cnv-signal-read-depth로-보는-cnv)
- BAF: 이형접합 위치의 엄마:아빠 판 비율 기울기. 복제 수가 그대로인 LOH도 잡는다. AUC 0.95 (Fig 2c). → [06 BAF](../genomics-101/06-cnv-aneuploidy.md#baf-and-copy-neutral-loh-baf와-복제수-중립-loh)
- 조각 길이 엔트로피: ctDNA는 길이가 더 흩어져 있다. AUC 0.73 (Fig 2d). → [07 Length heterogeneity](../genomics-101/07-fragmentomics.md#fragment-length-heterogeneity-조각-길이-이질성-엔트로피)
- 결과: 이전 MRDetect_CNV는 TF 5×10⁻⁵ 검출에 >1 Gb의 이수성이 필요했고, MRD-EDGE_CNV는 약 200 Mb면 된다 (Abstract, Fig 2e).

**요약**: MRD-EDGE의 신호는 대부분 **종양 조직 시퀀싱이 알려 준 위치**에 있다. 그래서 tumor-informed다.

### 1.4 Fragmentia-AI: 모양만

**출발점** [논문 Intro]. 현재 MRD 검사는 체세포 변이나 메틸화를 깊은 표적 시퀀싱으로 찾는다. 그런데 변이를 가진 ctDNA 분자는 소수라, 시퀀싱 정보 대부분이 버려진다. 유방암은 종양 안팎 이질성이 크고, 전립선암은 ctDNA가 적고 구조 변이 위주라 변이로 잡기 어렵다.

**대안: fragmentome** [논문 Intro]. "the fragmentome reflects the chromatin accessibility and nucleosomal organization of the tissue of origin." 조각이 잘리는 자리는 기원 세포의 염색질 구조를 따른다. 그래서 암세포 조각이 섞이면 길이·끝 서열·위치 분포가 바뀐다 ([07 Fragmentome](../genomics-101/07-fragmentomics.md#fragmentome-조각체)).

**기존 방법의 한계** [논문 Intro]. DELFI, Griffin, FRAGMA, FDI 같은 방법은 WGS가 필요하고, 미리 정한 피처를 구간별로 요약한다. Fragmentia는 조각 하나하나를 언어 모델에 넣어 피처를 스스로 배운다.

**모델이 실제로 본 것** [논문 Fig 6]. 사후 분석으로 확인했다.
- 점수 상위 1% 조각은 더 짧다: 154.53 ± 22.15 bp vs 무작위 166.15 ± 25.25 bp (Fig 6A). 상위 1%는 attention 점수 상위 10% 중 조각 단독 MLP 점수 상위 10%로 고른 "ctDNA일 가능성이 높은 조각"이다 (Methods "ctDNA enrichment"). → [07 Model-based ctDNA enrichment](../genomics-101/07-fragmentomics.md#model-based-ctdna-enrichment-모델-점수로-ctdna-후보-조각-고르기) → [02 Why tumor fragments are shorter](../genomics-101/02-cfdna-biology.md#why-tumor-fragments-are-shorter-종양-조각은-왜-더-짧은가)
- GC가 낮다 (Fig 6B). → [07 GC content](../genomics-101/07-fragmentomics.md#gc-content-gc-함량)
- attention이 조각 끝에 몰린다. 5′ 끝 토큰 0–3에 집중하고, 암 샘플은 3′ 쪽이 약 20 토큰에 걸쳐 퍼진다 (Fig 6C–D). 끝 서열 motif도 제시한다 (Fig 6G). → [07 End motif](../genomics-101/07-fragmentomics.md#end-motif-끝-서열)

**요약** [논문 Discussion]: "needles in a haystack"(희귀 변이 사냥)에서 cfDNA의 "texture"(조각 질감)로 옮겨 간다. 종양 조직이 필요 없다.

### 1.5 ML 관점: 증거의 세기와 개수

두 신호의 차이를 ML 언어로 바꾸면 이렇다.

| | 변이 (MRD-EDGE_SNV) | 모양 (Fragmentia) |
|---|---|---|
| 양성 instance | 종양 변이 위치를 덮은 ctDNA 조각 | ctDNA 조각 전부 |
| 양성 비율 | TF × (변이 위치를 덮을 확률) | TF |
| 조각 하나의 증거 | 거의 결정적 (오류만 아니면) | 약함 (클래스 분포가 크게 겹침) |
| 주된 적 | 가짜 양성 (오류, 생식세포 변이, CHIP) | 분포 겹침, 실험 배치 효과 |
| 모델의 숙제 | precision: 진짜 변이 조각만 남기기 | 집계: 약한 증거 수천~수십만 개 모으기 |
| 라벨 | 조각 단위 라벨 가능 (변이 = 표지) | 조각 라벨 없음 → 환자 라벨 MIL |

[해석] **대략 계산**. 실제 설정은 Day 3에 다시 한다. 아래 SNV 수 10,000은 예시다 (논문은 "thousands"라고만 쓴다).
- MRD-EDGE_SNV: 종양 SNV 10,000곳 × 깊이 30 × TF 10⁻⁵ ≈ **3개**의 진짜 변이 조각 (Day 3에서 이형접합 ½을 넣어 약 1.5개로 고쳤다, [day03](day03.md#15-계산-실습-기대-암-조각-수)). 이 3개를 오류 조각 수억 개 속에서 골라야 한다. 오양성률이 10⁻⁶만 돼도 수백 개가 섞인다. 그래서 MRD-EDGE는 분류기로 오류를 걸러 신호 대 잡음비를 끌어올리고 (약 300배, Abstract), 결과를 대조군 노이즈 분포와 비교한다.
- Fragmentia: 샘플당 128,000 조각 × TF 10⁻⁵ ≈ **1.3개**의 ctDNA 조각. 그 1.3개도 약한 증거다. TF 10⁻²면 약 1,280개로 늘어난다. 그래서 Fragmentia는 학습에 중앙값 VAF 약 8%인 고 TF 환자를 골랐다 [논문 Results "Model performance"]. 극저 TF의 MRD에서 어디까지 되는지는 Day 12·13의 질문이다.

결론: 두 방식 모두 극저 TF에서는 "쓸 수 있는 암 조각이 몇 개뿐"이라는 같은 벽에 부딪힌다. MRD-EDGE는 위치를 넓혀(breadth) 벽을 밀고, Fragmentia는 모든 조각을 쓰되 조각당 증거가 약한 대가를 치른다.

### 1.6 두 논문의 접점: 조각 길이

두 논문 모두 조각 길이를 쓴다. 다만 단위가 다르다.
- MRD-EDGE: 변이 조각 하나의 길이(SNV 피처), 구간 안 길이 분포의 엔트로피(CNV 피처).
- Fragmentia: 피처로 넣지 않았다. 모델이 짧은 조각과 길이 이질성을 스스로 찾아냈다 (Fig 6).

손으로 넣은 피처와 학습된 피처가 같은 생물학 신호에 닿은 셈이다. Day 7(도메인 지식의 위치)과 Day 11(조각 길이)에서 이어진다.

## 2. 나란히 보기

| | MRD-EDGE (Nat Med 2024) | Fragmentia-AI (Cell Rep Med 2026) |
|---|---|---|
| 읽을 곳 | Introduction, Results 1소절 (Fig 1b–d), Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV" (Fig 2), Results "Plasma-only" | Introduction 2–3문단, Results "Study rationale and design", Fig 1A, Fig 6, Discussion |
| 핵심 내용 [논문] | 표적 패널의 한계는 표본(조각 수). WGS로 너비를 늘려 SNV 수천 개 + CNV를 합산. SNV는 분류기로 오류를 거르고, CNV는 depth·BAF·길이 엔트로피를 쓴다 | 변이를 가진 ctDNA는 소수라 정보 대부분이 버려진다. fragmentome은 기원 조직의 염색질 구조를 반영한다. 언어 모델이 조각 모양을 직접 배운다 |
| 핵심 숫자 [논문] | 패널 음성 환자 약 40% 재발 (Intro). 인공물 약 90% 필터 제거. 변이 조각 약 10⁸개/샘플. 이수성 >1 Gb → 약 200 Mb. CNV AUC at TF 5×10⁻⁵: depth 0.92, BAF 0.95, 길이 엔트로피 0.73 | 입력 기존 깊이의 약 0.1%–1%. 상위 1% 조각 154.53 vs 166.15 bp. 학습 환자 중앙값 VAF 약 8% (8.32% ± 8.81%) |
| 신호 위치 [해석] | 내용(변이) + 양(복제 수). 종양 조직이 위치를 알려 줌 | 모양(길이·끝·위치)만. 종양 조직 불필요 |

## 3. 문제와 답

**Q1. MRD-EDGE Intro의 "sequencing breadth supplants sequencing depth"는 Day 1의 "깊이 vs 표본" 논리와 어떻게 이어지나?**
A. 표적 위치 몇 곳을 깊게 읽어도 시험관에 그 위치의 ctDNA 조각이 몇 개 없으면 소용이 없다(표본 문제). 위치를 수천 곳으로 넓히면 위치마다 30x로 얕아도 전체 ctDNA 조각 수가 늘어난다. 깊이 대신 너비로 표본 수를 늘리는 것이다.

**Q2. MRD-EDGE가 쓰는 신호를 SNV 쪽 3개, CNV 쪽 3개 적어라.**
A. SNV: SBS 패턴(trinucleotide 문맥), 조각 길이, 품질(PIR·edit distance). 여기에 regional 피처(복제 시점·크로마틴)도 있다. CNV: read depth, BAF, 조각 길이 엔트로피.

**Q3. Fragmentia가 말하는 fragmentome의 생물학적 근거는?**
A. 조각이 잘리는 자리는 기원 세포의 염색질 접근성과 뉴클레오솜 배치를 따른다. 그래서 조각 모양에 기원 조직, 그리고 암세포 여부의 흔적이 남는다.

**Q4. 변이는 "결정적 증거", 모양은 "확률적 증거"다. 이 차이가 각 모델에 어떤 압력을 주나?**
A. 결정적 증거는 드물고 가짜가 섞인다. 그래서 MRD-EDGE는 가짜 양성 제거(precision)에 모든 힘을 쓴다. 확률적 증거는 흔하지만 하나로는 약하다. 그래서 Fragmentia는 집계(attention MIL, 많은 조각)에 힘을 쓴다.

**Q5. 두 논문 모두 조각 길이를 쓴다. 각각 어느 단위에서 쓰나?**
A. MRD-EDGE: 조각 단위(SNV 분류기의 입력)와 구간 단위(CNV의 길이 엔트로피). Fragmentia: 조각 단위 입력에 암묵적으로 들어 있고(조각 좌표로 참조 서열을 자르므로 길이가 반영됨 [해석]), 해석은 상위 조각 집합 단위로 했다.

**Q6. 혈장에서 변이처럼 보이지만 종양 신호가 아닌 것은?**
A. 시퀀싱·PCR 오류(가장 많음), 생식세포 변이(정상 조직 시퀀싱으로 거름), CHIP(혈액세포의 체세포 변이). cfDNA 대부분이 혈액세포에서 오므로 CHIP은 혈장에서 진짜 변이처럼 보인다 [배경].

**Q7. 왜 메틸화는 두 논문 모두 안 쓰나?**
A. 일반 WGS나 일반 패널로는 메틸화가 읽히지 않는다. bisulfite 같은 별도 실험이 필요하다. 두 논문 모두 일반 시퀀싱 데이터에서 신호를 뽑는 설계다 [해석].

## 4. 결과물: 신호 원천 비교 메모 (완성본)

| 칸 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 신호가 사는 곳 | 내용(SNV)과 양(CNV) | 모양(길이·끝 서열·위치) |
| 쓰는 신호 원천 | SNV: SBS 패턴, 조각 길이, 품질, 복제 시점·크로마틴. CNV: read depth, BAF, 길이 엔트로피 | 조각 서열 전체를 언어 모델에 넣음. 사후 분석으로 짧은 길이, 낮은 GC, 끝 서열 motif, 3′ 쪽 이질성 확인 |
| 조각 하나의 증거력 | 강함 (진짜 변이라면) | 약함 (분포가 크게 겹침) |
| 양성 조각의 정의 | 종양 변이 위치를 덮은 ctDNA 조각 | ctDNA 조각 전부 |
| 버리는 정보 | 변이 위치를 덮지 않는 조각 대부분 (SNV 쪽), 개별 조각 모양 (CNV는 구간 요약) | 실제로 읽은 염기 (변이) — 참조 서열을 입력으로 씀 (Day 6) |
| 이 선택의 대가 | 종양 조직 시퀀싱 필요, 오류와의 싸움, 30x WGS 비용 | 극저 TF에서 증거가 너무 적음, 고 TF 환자로만 학습, 배치 효과에 취약할 수 있음 |

## 5. 오늘 쓴 배경지식

| 개념 | 한 줄 | 정리된 곳 |
|---|---|---|
| Signal sources in cfDNA (cfDNA 속 암 신호의 종류) | 변이, 복제 수, 메틸화, 조각 모양 | `genomics-101/02-cfdna-biology.md` |
| Why tumor fragments are shorter (종양 조각은 왜 더 짧은가) | 뉴클레오솜 배치 차이. 분포는 크게 겹침 | `genomics-101/02-cfdna-biology.md` |
| DNA methylation (DNA 메틸화) | 조직별 화학 표지. 일반 WGS로는 안 읽힘 | `genomics-101/02-cfdna-biology.md` |
| Variant fragment and false positives (변이 조각과 가짜 양성) | 오류, 생식세포 변이, CHIP | `genomics-101/04-variants-vaf.md` |
| Aneuploidy (이수성) | 큰 구간의 복제 수 이상 | `genomics-101/06-cnv-aneuploidy.md` |
| Read depth, BAF, cnLOH | CNV를 혈장에서 보는 두 방법 | `genomics-101/06-cnv-aneuploidy.md` |
| Fragmentome, end motif (조각체, 끝 서열) | 조각 모양 분포 전체, 양 끝 서열 | `genomics-101/07-fragmentomics.md` |
| Fragment length heterogeneity, GC content | 길이 엔트로피, GC 함량 | `genomics-101/07-fragmentomics.md` |

## 6. 마지막 퀴즈

오늘 3문항 + Day 1 복습 1문항. 먼저 답해 보고 펼친다.

1. MRD-EDGE의 SNV 신호와 Fragmentia의 모양 신호를 "조각 하나의 증거력"과 "쓸 수 있는 조각 수"로 비교하라.
<details><summary>답</summary>

SNV: 증거력 강함, 조각 수 적음 (변이 위치를 덮은 ctDNA 조각만). 모양: 증거력 약함, 조각 수 많음 (ctDNA 조각 전부).
</details>

2. (ML) 1번의 차이 때문에 두 모델이 가장 신경 쓰는 문제는 각각 무엇인가?
<details><summary>답</summary>

MRD-EDGE: 가짜 양성 제거 (precision, 오류 조각이 약 10⁸개). Fragmentia: 약한 증거의 집계 (MIL, 많은 조각, 고 TF로 학습).
</details>

3. MRD-EDGE_CNV의 세 피처는 무엇이고, read depth로는 못 잡지만 BAF로 잡히는 경우는?
<details><summary>답</summary>

read depth, BAF, 조각 길이 엔트로피. copy-neutral LOH (복제 수는 2개 그대로, 한쪽 판만 두 벌).
</details>

4. (Day 1 복습) 두 모델의 출력은 이진값인가? 이진 판정은 어디서 만드나?
<details><summary>답</summary>

둘 다 연속값이다 (MRD-EDGE: TF 추정치·Z-score, Fragmentia: 암 점수). 이진 판정은 모델 다음 단계에서, 대조군 기준 95% 특이도 임계값으로 자른다.
</details>
