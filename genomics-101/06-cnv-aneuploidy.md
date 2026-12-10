# 06. CNV and Aneuploidy (복제수 변이와 이수성)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Aneuploidy (이수성)

- **한 줄**: 염색체 전체나 큰 구간의 복제 수가 정상(2개)에서 벗어난 상태. 암세포에 흔하다.
- **ML 비유**: 구간별 카운트의 기대값이 바뀐다. 혈장에서는 그 구간을 덮는 조각 수가 TF에 비례해 아주 조금 늘거나 준다. 그래서 구간 하나가 아니라 넓은 구간을 합쳐야 신호가 잡음 위로 올라온다.
- **조금 더**: 바뀐 구간이 넓을수록(Mb 단위) 합칠 조각이 많아져 검출이 쉽다. 복제 수는 그대로인데 한쪽 판만 남는 경우(copy-neutral LOH)는 depth로는 안 보이고 BAF로만 보인다.
- **논문에서는**: [논문] MRD-EDGE_CNV는 read depth(robust PCA로 잡음 제거), BAF, 조각 길이 엔트로피를 쓴다. 이전 MRDetect_CNV는 TF 5×10⁻⁵ 검출에 >1 Gb의 이수성이 필요했고, MRD-EDGE_CNV는 약 200 Mb로 줄였다 (Abstract, Fig 2e). (처음 나온 곳: Day 2, MRD-EDGE Abstract·Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV")
- **"이수성이 넓다"는 뜻 (Day 2 질답)**: 복제 수가 정상(2벌)이 아닌 구간들의 길이를 모두 더한 값이 크다는 뜻이다. 예를 들어 1번 염색체 긴 팔 전체가 3벌이면 그것만으로 100 Mb가 넘는다 [배경, 근사]. "200 Mb의 이수성"은 유전체 30억 bp 중 약 7%의 복제 수가 바뀌었다는 뜻이다.
- **필요한 것**: (1) 참조 좌표: 조각을 창에 넣으려면 정렬 좌표가 있어야 한다. (2) 정상 기준선: 창마다 원래 조각 수가 다르다 (GC, 반복 서열 때문). 그래서 정상인 혈장 여러 명(PON)으로 "이 창은 원래 이만큼"을 먼저 정한다. (3) 조각 수: 창 하나가 아니라 바뀐 구간 전체의 조각을 합쳐야 신호가 보인다. 넓게 읽을수록(WGS), 깊게 읽을수록 유리하다.
- **Tumor-naive CNV도 되나**: 된다. 종양 정보 없이 모든 창을 훑어 기준선에서 벗어난 구간을 찾는다. ichorCNA가 대표 예로, 저심도 WGS만으로 TF를 추정한다 [배경]. 대신 어디를 볼지 모르니 신호를 모을 수 없어, TF가 몇 % 수준은 되어야 잡힌다. MRD-EDGE는 tumor-informed라 종양에서 바뀐 구간을 미리 알고 그 구간만 합치니 훨씬 낮은 TF까지 간다.
- **그림**: [MRD-EDGE Fig 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/) · [NHGRI: Aneuploidy](https://www.genome.gov/genetics-glossary/Aneuploidy)
- **더 보기**: [ichorCNA](https://github.com/broadinstitute/ichorCNA) (Day 11에서 자세히)

## Read depth as a CNV signal (read depth로 보는 CNV)

- **한 줄**: 종양에서 어떤 구간이 3개로 늘면, 혈장에서 그 구간을 덮는 조각이 TF에 비례해 조금 많아진다. 구간별 조각 수(read depth)의 미세한 기울기가 신호다.
- **ML 비유**: 구간별 카운트에서 배치 효과(GC, mappability, 실험 차이)를 먼저 빼고 남은 잔차를 보는 문제. MRD-EDGE는 정상인 혈장 패널(panel of normals)로 robust PCA를 학습해 배경을 뺀다.
- **조금 더**: 기대 변화량은 대략 TF × (복제 수 변화 / 2)다 [배경, 근사]. TF 10⁻⁴에서 한 구간이 1개 늘면 depth가 약 0.005% 늘 뿐이다. 그래서 바뀐 구간이 넓어야(수백 Mb) 합쳐서 잡힌다.
- **"구간"은 얼마나 긴가 (Day 2 질답)**: 조각(약 167 bp)보다 훨씬 길다. 먼저 유전체를 고정 크기 창(bin)으로 자르고 창마다 조각 수를 센다. 창 크기는 보통 10 kb~1 Mb다 (ichorCNA 같은 도구는 1 Mb를 흔히 쓴다 [배경]). 그다음 종양에서 복제 수가 바뀐 구간(보통 수 Mb~염색체 팔 전체)에 속한 창들을 합친다.
- **얼마나 많은 데이터를 봐야 하나** [해석, 대략 계산]: 30x WGS에서 10 kb 창 하나에 조각 약 1,000개가 떨어진다 (10,000 bp × 30 / 리드 쌍당 약 300 bp). 셀 때 생기는 우연 오차는 약 √1,000 ≈ 32개, 즉 약 3%다. 그런데 TF 10⁻⁴에서 2벌 → 3벌로 늘어난 구간의 기대 증가는 약 TF/2 = 0.005%다. 창 하나로는 신호가 오차보다 수백 배 작다. 창 N개를 합치면 오차가 √N배 줄어든다. 그래서 바뀐 구간이 넓을수록(수백 Mb~Gb) 잡히고, 필요한 이수성을 1 Gb → 200 Mb로 줄인 것이 MRD-EDGE_CNV의 성과다. 실제로는 GC·mappability 같은 배경 잡음이 우연 오차보다 커서, 그걸 지우는 것(rPCA + PON)이 핵심이다. 주의: 이 단순 계산만으로는 논문이 보고한 TF 5×10⁻⁵ 검출(고 TF 대장암 환자 CRC-930 혈장을 정상 혈장에 섞은 25회 반복 실험, Fig 2b)이 빠듯해 보인다. 그 환자의 이수성 범위와 혼합 샘플의 깊이를 Day 11에서 확인한다 (확인 필요).
- **논문에서는**: [논문] MRD-EDGE_CNV: read depth 잡음 제거 후 AUC 0.92 at TF 5×10⁻⁵ (Fig 2b). 정상인 혈장 패널(PON)에서 10 kb 창 단위로 중앙값 정규화한 read depth를 쓴다 (Methods "Plasma read depth denoising"). 종양 쪽 CNV는 1.5 Mb보다 큰 것만 쓴다 (Methods, Sequenza). (처음 나온 곳: Day 2, MRD-EDGE Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV")
- **그림**: [MRD-EDGE Fig 2a–b](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/)

## BAF and copy-neutral LOH (BAF와 복제수 중립 LOH)

- **한 줄**: 이형접합 위치에서 엄마 판:아빠 판 조각 비율은 보통 50:50이다. 종양에서 한쪽 판이 늘거나 없어지면 혈장에서 이 비율이 TF만큼 기운다. 이것이 BAF 신호다.
- **조금 더**: 복제 수는 2개 그대로인데 한쪽 판이 두 벌로 바뀐 경우(copy-neutral LOH)는 depth로는 안 보이고 BAF로만 보인다 (→ 02 Both parental haplotypes).
- **숫자 예시 (Day 2 질답)** [해석]: 이름의 B allele은 이형접합 위치 두 글자 중 한쪽(관례상 참조와 다른 글자)이고, BAF는 그 위치를 덮은 리드 중 B 글자 비율이다. 정상이면 약 50%다. TF 10%인 환자에서 종양이 어떤 구간의 아빠 판을 잃었다고 하자 (엄마 판 1벌만 남음). 정상 세포 90%는 엄마 1 : 아빠 1, 종양 10%는 엄마 1 : 아빠 0이다. 혈장의 엄마 판 비율 = (0.9 + 0.1) / (0.9 × 2 + 0.1) = 1.0 / 1.9 ≈ 52.6%. 50%에서 2.6%p 기울었다. TF 10⁻⁴이면 기울기가 약 0.0025%p라, 이형접합 위치 수십만 곳을 합쳐야 한다. MRD-EDGE는 BAF를 이형접합 SNP 50개 단위로 묶어 본다 (Methods "Evaluation of B-allele frequency in plasma").
- **"위치를 많이 합친다"는 뜻 (Day 2 질답)** [해석, 대략 계산]: 이형접합 위치 한 곳을 30x로 읽으면 리드 약 30개다. 동전 30번 던지기처럼 우연만으로도 B 비율이 50% ± 약 9%p 흔들린다 (√(0.25/30)). 찾는 기울기는 TF 10%에서도 2.6%p, TF 10⁻³이면 약 0.025%p다. 그래서 종양에서 같은 판을 잃은 구간 안의 이형접합 위치 수천~수십만 곳의 리드를 한꺼번에 세어 비율을 낸다. 리드가 M개면 흔들림이 약 50%/√M으로 준다. 결국 "이형접합 위치를 덮은 조각이 많아야 한다"는 뜻이고, 조각 수 = 위치 수 × 깊이다. 바뀐 구간이 넓을수록 위치가 많아져 유리하다. 사람 유전체에서 한 사람의 이형접합 위치는 대략 1 kb에 1곳, 200 Mb 구간이면 약 20만 곳이다 [배경, 근사].
- **어느 위치가 이형접합인지 어떻게 아나**: 그 사람의 정상 조직(혈액 백혈구 등)을 시퀀싱해 두 판의 글자가 다른 위치를 찾는다. 이런 위치는 대부분 인구에 흔한 SNP다 (→ 04 SNP). MRD-EDGE는 환자별 정상 WGS가 있어 이 목록을 바로 만든다.
- **논문에서는**: [논문] MRD-EDGE_CNV: BAF 피처 AUC 0.95 at TF 5×10⁻⁵ (Fig 2c). "Copy neutral LOH (cnLOH) cannot be captured by read depth skews." (처음 나온 곳: Day 2, MRD-EDGE Fig 2c)
- **그림**: [MRD-EDGE Fig 2c](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/)
