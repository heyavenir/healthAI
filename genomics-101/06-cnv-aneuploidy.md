# 06. CNV and Aneuploidy (복제수 변이와 이수성)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Aneuploidy (이수성)

- **한 줄**: 염색체 전체나 큰 구간의 복제 수가 정상(2개)에서 벗어난 상태. 암세포에 흔하다.
- **ML 비유**: 구간별 카운트의 기대값이 바뀐다. 혈장에서는 그 구간을 덮는 조각 수가 TF에 비례해 아주 조금 늘거나 준다. 그래서 구간 하나가 아니라 넓은 구간을 합쳐야 신호가 잡음 위로 올라온다.
- **조금 더**: 바뀐 구간이 넓을수록(Mb 단위) 합칠 조각이 많아져 검출이 쉽다. 복제 수는 그대로인데 한쪽 판만 남는 경우(copy-neutral LOH)는 depth로는 안 보이고 BAF로만 보인다.
- **논문에서는**: [논문] MRD-EDGE_CNV는 read depth(robust PCA로 잡음 제거), BAF, 조각 길이 엔트로피를 쓴다. 이전 MRDetect_CNV는 TF 5×10⁻⁵ 검출에 >1 Gb의 이수성이 필요했고, MRD-EDGE_CNV는 약 200 Mb로 줄였다 (Abstract, Fig 2e). (처음 나온 곳: Day 2, MRD-EDGE Abstract·Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV")
- **그림**: [MRD-EDGE Fig 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/) · [NHGRI: Aneuploidy](https://www.genome.gov/genetics-glossary/Aneuploidy)
- **더 보기**: [ichorCNA](https://github.com/broadinstitute/ichorCNA) (Day 11에서 자세히)

## Read depth as a CNV signal (read depth로 보는 CNV)

- **한 줄**: 종양에서 어떤 구간이 3개로 늘면, 혈장에서 그 구간을 덮는 조각이 TF에 비례해 조금 많아진다. 구간별 조각 수(read depth)의 미세한 기울기가 신호다.
- **ML 비유**: 구간별 카운트에서 배치 효과(GC, mappability, 실험 차이)를 먼저 빼고 남은 잔차를 보는 문제. MRD-EDGE는 정상인 혈장 패널(panel of normals)로 robust PCA를 학습해 배경을 뺀다.
- **조금 더**: 기대 변화량은 대략 TF × (복제 수 변화 / 2)다 [배경, 근사]. TF 10⁻⁴에서 한 구간이 1개 늘면 depth가 약 0.005% 늘 뿐이다. 그래서 바뀐 구간이 넓어야(수백 Mb) 합쳐서 잡힌다.
- **논문에서는**: [논문] MRD-EDGE_CNV: read depth 잡음 제거 후 AUC 0.92 at TF 5×10⁻⁵ (Fig 2b). (처음 나온 곳: Day 2, MRD-EDGE Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV")
- **그림**: [MRD-EDGE Fig 2a–b](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/)

## BAF and copy-neutral LOH (BAF와 복제수 중립 LOH)

- **한 줄**: 이형접합 위치에서 엄마 판:아빠 판 조각 비율은 보통 50:50이다. 종양에서 한쪽 판이 늘거나 없어지면 혈장에서 이 비율이 TF만큼 기운다. 이것이 BAF 신호다.
- **조금 더**: 복제 수는 2개 그대로인데 한쪽 판이 두 벌로 바뀐 경우(copy-neutral LOH)는 depth로는 안 보이고 BAF로만 보인다 (→ 02 Both parental haplotypes).
- **논문에서는**: [논문] MRD-EDGE_CNV: BAF 피처 AUC 0.95 at TF 5×10⁻⁵ (Fig 2c). "Copy neutral LOH (cnLOH) cannot be captured by read depth skews." (처음 나온 곳: Day 2, MRD-EDGE Fig 2c)
- **그림**: [MRD-EDGE Fig 2c](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/)
