# 04. Variants and VAF (변이와 VAF)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Cancer and somatic mutations (암과 체세포 변이)

- **한 줄**: 암은 한 세포에 체세포 변이가 쌓여 통제 없이 증식하고, 그 자손(클론)이 퍼지는 병이다. 그래서 같은 종양의 세포들은 같은 변이 집합을 공유한다.
- **조금 더**: 이 "공유된 변이 집합"이 종양의 지문이다. tumor-informed MRD는 이 지문을 혈액에서 찾는다. 종양 안에도 하위 클론이 있어 일부 변이는 일부 세포에만 있다.
- **논문에서는**: MRD-EDGE가 추적하는 신호가 바로 이 체세포 SNV와 CNV다. (처음 나온 곳: Day 1, MRD-EDGE Abstract)
- **그림**: [NHGRI: Mutation](https://www.genome.gov/genetics-glossary/Mutation)

## Germline variant vs somatic mutation (생식세포 변이 vs 체세포 변이)

- **한 줄**: 생식세포 변이(germline variant)는 부모에게 물려받아 몸의 모든 세포에 있다. 체세포 변이(somatic mutation)는 태어난 뒤 특정 세포에서 새로 생겨, 그 세포의 자손에게만 있다. 암은 체세포 변이가 쌓여 생긴다.
- **ML 비유**: 생식세포 변이 = 모든 레코드에 공통인 개인 baseline. 체세포 변이 = 일부 레코드(종양 클론)에만 생긴 이벤트. 탐지하려면 개인 baseline을 먼저 빼야 한다.
- **조금 더**: 참조 유전체와 다르다고 다 암 변이가 아니다. 대부분은 그 사람의 생식세포 변이다. 그래서 종양 조직과 함께 정상 조직(보통 혈액 백혈구)도 시퀀싱해서, 정상에도 있는 변이를 뺀다.
- **논문에서는**: [논문] MRD-EDGE는 종양 조직과 matched germline DNA(PBMC 또는 인접 정상 조직)를 함께 WGS 한다 (Methods, "Germline and tumor DNA processing"). (처음 나온 곳: Day 1, 질답)
- **그림**: [NHGRI: Mutation](https://www.genome.gov/genetics-glossary/Mutation)
- **더 보기**: [GDC DNA-Seq 파이프라인](https://docs.gdc.cancer.gov/Data/Bioinformatics_Pipelines/DNA_Seq_Variant_Calling_Pipeline)

## Tumor mutations differ by patient (종양 변이는 환자마다 다르다)

- **한 줄**: 같은 폐암이라도 환자마다 종양 변이 목록이 다르다. 다만 TP53, KRAS, EGFR처럼 여러 환자에게 반복해서 나오는 유전자(driver)도 있다.
- **ML 비유**: 대부분의 피처는 환자별 고유 ID처럼 희소하고, 일부만 공유된다. 공유 피처만 쓰면 범용 모델이 되고(tumor-naive 패널), 환자별 피처를 쓰면 환자마다 맞춤 탐지기가 된다(tumor-informed).
- **조금 더**: WGS로 보면 한 종양의 체세포 SNV는 수천~수만 개다. driver는 그중 몇 개뿐이고, 나머지 대부분은 기능 없는 passenger다. MRD-EDGE가 합산하는 것은 이 passenger까지 포함한 전체다.
- **논문에서는**: [논문] MRD-EDGE는 종양 유전체 전체의 SNV·CNV 수천 개를 통합한다 (Introduction 3문단). 반면 Fragmentia-AI Introduction은 유방암의 환자 간·환자 내 이질성을 변이 기반 검사의 어려움으로 꼽는다. (처음 나온 곳: Day 1, 질답)

## SNP, SNV, and variant calling (SNP, SNV, 그리고 변이 호출)

- **한 줄**: SNV는 한 글자 차이 전부, SNP는 그중 인구 집단에서 흔한 생식세포 차이다. 변이 호출(variant calling)은 정렬된 리드에서 참조와 다른 위치를 찾아 VCF로 내는 과정이다.
- **ML 비유**: 변이 호출 = 위치별로 "대체 염기를 지지하는 리드 수"를 보고 노이즈인지 진짜인지 판정하는 분류기. 체세포 변이 호출은 종양 vs 정상의 차이를 보는 대조 분류기다.
- **SNP vs SNV 정리 (Day 2 질답)**:

| | SNP, single nucleotide polymorphism (단일 염기 다형성) | SNV, single nucleotide variant (단일 염기 변이) |
|---|---|---|
| 뜻 | 사람들 사이에 흔하게 갈리는 한 글자 위치 (보통 인구의 1% 이상이 가진 것) | 참조와 다른 한 글자 전부를 가리키는 넓은 말 |
| 어디서 왔나 | 부모에게 물려받음 (생식세포) | 물려받은 것일 수도, 몸에서 새로 생긴 것(체세포)일 수도 |
| 몸 안 분포 | 모든 세포에 똑같이 있음 | 생식세포면 모든 세포, 체세포면 그 클론에만 |
| 예 | 어떤 위치에서 인구 70%는 A, 30%는 G | 종양에만 생긴 C→T |
| 두 논문에서 | BAF를 재는 이형접합 위치 (→ 06). 정상 조직으로 미리 거름 | MRD-EDGE가 추적하는 종양 체세포 SNV |

  암에 새로 생긴 한 글자 변이는 SNP라 부르지 않고 "체세포 SNV"라 부른다.
- **이형접합 SNP는 어떻게 찾나 (Day 2 질답)**: 부모 DNA는 필요 없다. 내 정상 조직(혈액 백혈구 등)을 시퀀싱하면 두 판이 섞여서 읽힌다. 어떤 위치에서 리드의 약 절반이 A, 절반이 G면 그 위치는 이형접합이다 (VAF 약 50%). 거의 전부가 G면 동형접합이다. 이때 "A와 G가 있다"는 알지만 어느 쪽이 엄마 판인지는 모른다. 그걸 정하는 작업이 phasing이다 (→ 02).
- **BAF에서 판 정보가 필요한가** [해석]: 위치 하나만 보면 필요 없다. 그런데 여러 위치를 합칠 때는 "같은 판에 있는 글자끼리" 더해야 기울기가 상쇄되지 않는다. tumor-informed 설계에서는 종양 시퀀싱이 이를 알려 준다. 종양이 한쪽 판을 잃은 구간에서는 위치마다 종양에 남은 글자가 보이니, 혈장에서 어느 글자 쪽으로 기울어야 하는지 위치별로 미리 안다. MRD-EDGE가 이 정보를 정확히 어떻게 쓰는지는 Day 11에서 확인한다 (확인 필요).
- **주의**: 혈장에서 암 변이를 새로 "호출"하기는 매우 어렵다. 한 위치를 덮는 리드가 30개 정도인데, 그중 암 조각은 TF만큼(예: 10⁻⁴)뿐이기 때문이다. 그래서 tumor-informed 방식은 조직에서 호출한 목록을 혈장에서 "조회"한다.
- **논문에서는**: [논문] MRD-EDGE는 종양·정상 WGS에서 MuTect2, Strelka2, Lancet으로 변이를 호출한다 (Methods). (처음 나온 곳: Day 1, 질답)
- **더 보기**: [GATK Mutect2](https://gatk.broadinstitute.org/hc/en-us/articles/360035894731-Mutect2)

## Tumor-informed vs plasma-only (종양 정보 기반 vs 혈장 단독)

- **한 줄**: 종양 조직을 먼저 시퀀싱해 그 환자의 변이 목록을 만들고 혈액에서 추적하면 tumor-informed, 혈액만 보면 plasma-only(tumor-naive)다.
- **ML 비유**: 환자별 prior가 있는 탐지 vs prior 없는 범용 분류기. 전자는 환자마다 조직 시퀀싱이라는 비싼 feature 수집이 필요하다.
- **조금 더**: tumor-naive 방식이 쓰는 신호는 여러 가지다. 암에서 흔한 변이(공유 driver), DNA 메틸화 패턴, 복제수 변이(CNV), 조각 길이·위치·끝 서열(fragmentomics)이 있다 (→ 06, 07).
- **논문에서는**: MRD-EDGE는 기본이 tumor-informed이고, 신호 대 잡음이 충분히 커져서 흑색종·폐암에서는 plasma-only도 해 보였다. Fragmentia-AI는 처음부터 변이에 의존하지 않는다. (처음 나온 곳: Day 1, MRD-EDGE Abstract / Fragmentia-AI Fig 1A)
- **그림**: [Fragmentia-AI Fig 1A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (PMC 전문의 Figure 1, CC BY-NC-ND 4.0; [저장소 PDF 2쪽](../papers/fragmentia-ai-2026/paper.pdf#page=2))

## Why a variant fragment is strong evidence, and its false positives (변이 조각이 강한 증거인 이유와 가짜 양성)

- **한 줄**: 환자 종양에서 확인한 변이와 같은 염기를 가진 조각은, 정상 세포에서 나오기 어렵다. 그래서 조각 하나만으로도 강한 증거다. 단, 같은 염기가 다른 이유로도 나올 수 있다.
- **ML 비유**: 거의 결정적인 피처지만 오양성의 출처가 여러 개다. 판정기는 "이 변이 조각이 진짜인가"를 가르는 precision 문제가 된다.
- **조금 더**: 변이처럼 보이는 조각의 출처는 넷이다. (1) 진짜 종양 변이(신호). (2) 시퀀싱·PCR 오류: 가장 많다 (→ 05). (3) 생식세포 변이: 정상 조직 시퀀싱으로 걸러 낸다. (4) CHIP, clonal hematopoiesis (클론성 조혈): 나이 들며 혈액세포에 생긴 체세포 변이. cfDNA 대부분이 혈액세포에서 오므로 혈장에서 진짜 변이처럼 보인다 [배경].
- **주의**: 변이 조각은 "변이 위치를 덮은 ctDNA 조각"에서만 나온다. 위치 하나를 덮는 조각 수는 대략 깊이(30x면 약 30개)이고, 그중 ctDNA는 TF 비율이다. 그래서 변이 위치를 수천 곳으로 넓혀야 한다.
- **논문에서는**: [논문] MRD-EDGE 품질 필터는 cfDNA 인공물의 약 90%를 제거한다 (Results 1소절). plasma-only 분석에서는 혈장 WGS 하나에 변이를 담은 조각이 약 10⁸개다 (Results "Plasma-only"). 대부분이 오류다 [해석]. (처음 나온 곳: Day 2, MRD-EDGE Results)

## Expected mutant fragments and VAF ≈ TF/2 (기대 변이 조각 수와 VAF ≈ TF/2)

- **한 줄**: 종양 변이 하나는 보통 두 판(엄마·아빠) 중 한 판에만 있다(이형접합). 그래서 그 위치의 ctDNA 조각 중 절반만 변이를 가진다. 혈장 VAF는 대략 TF의 절반이다 [배경].
- **공식** [해석]: 기대 변이 조각 수 ≈ (추적하는 변이 수) × (위치당 서로 다른 조각 수) × TF × ½.
  - "위치당 서로 다른 조각 수"는 깊이와 GE 중 **작은 쪽**이다 (→ [02 GE](02-cfdna-biology.md#genome-equivalents-ge-게놈-당량-시험관-속-분자-수의-상한), [03 unique depth](03-sequencing-formats.md#raw-depth-vs-unique-depth-원시-깊이-vs-고유-깊이)).
  - ½은 단순화다. 종양이 이수성이면 변이 판이 여러 벌일 수 있고(배수가 다름), 종양 일부 세포에만 있는 변이(subclonal)는 더 작아진다.
- **숫자로 보면** [해석, 계산]: TF 10⁻⁵에서 SNV 10,000곳 × 30 × 10⁻⁵ × ½ = **1.5개**. 패널 변이 5곳 × 고유 깊이 3,000 × 10⁻⁵ × ½ = **0.075개**. 포아송으로 보면 기대값 1.5면 하나 이상 볼 확률이 약 78%, 0.075면 약 7%다.
- **주의**: Day 2 강의의 대략 계산(10,000 × 30 × 10⁻⁵ ≈ 3개)에는 ½이 빠져 있었다. Day 3에서 고쳤다.
- **논문에서는**: [논문] Fragmentia-AI는 "VAF"로 학습 환자를 골랐다 (중앙값 8.32% ± 8.81%, 개발 세트는 VAF > 1%). 위 관계로 보면 TF는 대략 그 두 배다 [해석]. MRD-EDGE 학습 양성은 TF 8–37% 환자다 (ichorCNA 기준, Results 1소절). (처음 나온 곳: Day 3)
