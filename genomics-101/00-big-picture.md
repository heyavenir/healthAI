# 00. Big Picture (큰 그림): 두 논문이 푸는 문제

> 이 파일은 지도다. 개념 본문은 두지 않고, 두 논문이 깔고 가는 전제를 한 흐름으로 잇고 각 개념의 본문 파일로 연결한다.

## 한 문단으로

암은 체세포 변이가 쌓인 세포가 통제 없이 자라는 병이다 ([04](04-variants-vaf.md#cancer-and-somatic-mutations-암과-체세포-변이)). 수술로 종양을 떼어 내도 영상에 안 보이는 암이 남을 수 있고, 이것이 재발로 이어진다. 이를 MRD라 한다 ([09](09-clinical.md#mrd-minimal-residual-disease-미세잔존질환)). 조직을 다시 떼는 대신 혈액을 반복해서 보는 것이 액체생검이다 ([09](09-clinical.md#liquid-biopsy-액체생검)). 혈액에는 몸의 세포가 죽으며 내놓은 DNA 조각(cfDNA)이 떠다니고, 그중 암세포에서 온 것이 ctDNA다 ([02](02-cfdna-biology.md#ctdna-circulating-tumor-dna-순환-종양-dna)). MRD 상황에서는 ctDNA 비율(TF)이 10⁻⁴~10⁻⁶까지 떨어진다 ([02](02-cfdna-biology.md#tumor-fraction-tf-종양-분율)). 그래서 무엇을 얼마나 읽을지(표적 패널 vs WGS, [03](03-sequencing-formats.md#targeted-panel-vs-wgs-표적-패널과-wgs)), 어떤 단서로 암 조각을 고를지(tumor-informed vs plasma-only, [04](04-variants-vaf.md#tumor-informed-vs-plasma-only-종양-정보-기반-vs-혈장-단독))가 방법을 가른다.

## 전제와 본문 위치

| Premise (전제) | 두 논문에서의 역할 | 본문 |
|---|---|---|
| Cancer, somatic mutation (암과 체세포 변이) | MRD-EDGE가 추적하는 신호의 정체 | [04](04-variants-vaf.md) |
| MRD, relapse, adjuvant therapy (MRD, 재발, 보조 치료) | 왜 이 검사가 필요한가 | [09](09-clinical.md) |
| Liquid biopsy (액체생검) | 혈액으로 반복 측정한다는 설정 | [09](09-clinical.md) |
| cfDNA, ctDNA | 모델 입력의 정체 | [02](02-cfdna-biology.md) |
| Tumor fraction, TF (종양 분율) | 양성 비율. 문제의 난이도 | [02](02-cfdna-biology.md) |
| Targeted panel vs WGS (표적 패널과 WGS) | 데이터를 어떻게 얻나 | [03](03-sequencing-formats.md) |
| Genome equivalents, GE (게놈 당량) | 시험관 속 분자 수. 어떤 깊이로 읽어도 넘을 수 없는 천장 | [02](02-cfdna-biology.md#genome-equivalents-ge-게놈-당량-시험관-속-분자-수의-상한), [04](04-variants-vaf.md#expected-mutant-fragments-and-vaf--tf2-기대-변이-조각-수와-vaf--tf2) |
| BAM → model input (BAM에서 모델 입력까지) | 무엇을 버리고 남기나 | [03](03-sequencing-formats.md#sambam-record-one-line-per-read-bam-레코드-한-줄--리드-하나), [05](05-sequencing-errors.md#filters-for-variant-fragments-변이-조각-필터) |
| Tumor-informed vs plasma-only (종양 정보 기반 vs 혈장 단독) | 사전 정보를 쓰나 | [04](04-variants-vaf.md) |
| Signal sources in cfDNA (cfDNA 속 암 신호의 종류) | 변이·복제 수·메틸화·조각 모양 중 무엇을 보나 | [02](02-cfdna-biology.md#signal-sources-in-cfdna-cfdna-속-암-신호의-종류), [06](06-cnv-aneuploidy.md), [07](07-fragmentomics.md) |

## 두 논문의 선택

- **MRD-EDGE**: WGS로 넓게 읽고, 종양 조직의 변이 목록으로 암 조각을 고른다. 남은 문제는 시퀀싱 오류다.
- **Fragmentia-AI**: 아주 적게 읽고, 변이 대신 조각 모양으로 암 신호를 찾는다. 남은 문제는 조각 하나의 신호가 약하다는 것이다.
- **그림**: [Fragmentia-AI Fig 1A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (PMC 전문의 Figure 1, CC BY-NC-ND 4.0; [저장소 PDF 2쪽](../papers/fragmentia-ai-2026/paper.pdf#page=2)) (변이 의존 vs 비의존)
