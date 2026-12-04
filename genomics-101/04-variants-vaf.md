# 04. 변이와 VAF

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## 생식세포 변이 vs 체세포 변이

- **한 줄**: 생식세포 변이(germline variant)는 부모에게 물려받아 몸의 모든 세포에 있다. 체세포 변이(somatic mutation)는 태어난 뒤 특정 세포에서 새로 생겨, 그 세포의 자손에게만 있다. 암은 체세포 변이가 쌓여 생긴다.
- **ML 비유**: 생식세포 변이 = 모든 레코드에 공통인 개인 baseline. 체세포 변이 = 일부 레코드(종양 클론)에만 생긴 이벤트. 탐지하려면 개인 baseline을 먼저 빼야 한다.
- **조금 더**: 참조 유전체와 다르다고 다 암 변이가 아니다. 대부분은 그 사람의 생식세포 변이다. 그래서 종양 조직과 함께 정상 조직(보통 혈액 백혈구)도 시퀀싱해서, 정상에도 있는 변이를 뺀다.
- **논문에서는**: [논문] MRD-EDGE는 종양 조직과 matched germline DNA(PBMC 또는 인접 정상 조직)를 함께 WGS 한다 (Methods, "Germline and tumor DNA processing"). (처음 나온 곳: Day 1, 질답)
- **그림**: [NHGRI: Mutation](https://www.genome.gov/genetics-glossary/Mutation)
- **더 보기**: [GDC DNA-Seq 파이프라인](https://docs.gdc.cancer.gov/Data/Bioinformatics_Pipelines/DNA_Seq_Variant_Calling_Pipeline)

## 종양 변이는 환자마다 다르다

- **한 줄**: 같은 폐암이라도 환자마다 종양 변이 목록이 다르다. 다만 TP53, KRAS, EGFR처럼 여러 환자에게 반복해서 나오는 유전자(driver)도 있다.
- **ML 비유**: 대부분의 피처는 환자별 고유 ID처럼 희소하고, 일부만 공유된다. 공유 피처만 쓰면 범용 모델이 되고(tumor-naive 패널), 환자별 피처를 쓰면 환자마다 맞춤 탐지기가 된다(tumor-informed).
- **조금 더**: WGS로 보면 한 종양의 체세포 SNV는 수천~수만 개다. driver는 그중 몇 개뿐이고, 나머지 대부분은 기능 없는 passenger다. MRD-EDGE가 합산하는 것은 이 passenger까지 포함한 전체다.
- **논문에서는**: [논문] MRD-EDGE는 종양 유전체 전체의 SNV·CNV 수천 개를 통합한다 (Introduction 3문단). 반면 Fragmentia-AI Introduction은 유방암의 환자 간·환자 내 이질성을 변이 기반 검사의 어려움으로 꼽는다. (처음 나온 곳: Day 1, 질답)

## SNP, SNV, 그리고 변이 호출

- **한 줄**: SNV는 한 글자 차이 전부, SNP는 그중 인구 집단에서 흔한 생식세포 차이다. 변이 호출(variant calling)은 정렬된 리드에서 참조와 다른 위치를 찾아 VCF로 내는 과정이다.
- **ML 비유**: 변이 호출 = 위치별로 "대체 염기를 지지하는 리드 수"를 보고 노이즈인지 진짜인지 판정하는 분류기. 체세포 변이 호출은 종양 vs 정상의 차이를 보는 대조 분류기다.
- **주의**: 혈장에서 암 변이를 새로 "호출"하기는 매우 어렵다. 한 위치를 덮는 리드가 30개 정도인데, 그중 암 조각은 TF만큼(예: 10⁻⁴)뿐이기 때문이다. 그래서 tumor-informed 방식은 조직에서 호출한 목록을 혈장에서 "조회"한다.
- **논문에서는**: [논문] MRD-EDGE는 종양·정상 WGS에서 MuTect2, Strelka2, Lancet으로 변이를 호출한다 (Methods). (처음 나온 곳: Day 1, 질답)
- **더 보기**: [GATK Mutect2](https://gatk.broadinstitute.org/hc/en-us/articles/360035894731-Mutect2)
