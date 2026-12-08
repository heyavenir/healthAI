# genomics-101

ML 엔지니어를 위한 유전체 기초입니다. 목표는 교과서를 떼는 게 아니라 **MRD-EDGE와 Fragmentia-AI를 혼자 읽을 수 있게 되는 것**입니다.
그래서 순서는 두 논문의 그림과 Methods에 실제로 나오는 개념에서 거꾸로 뽑았습니다. 괄호 안 숫자는 두 논문 PDF에서 그 용어가 나온 횟수입니다.

> 본문은 미리 쓰지 않습니다. 14일 동안 두 논문을 읽다가 필요한 개념이 나오면 Claude가 해당 주제 파일에 [_template.md](_template.md) 형식으로 추가합니다 ([CLAUDE.md](../CLAUDE.md) 4번). 형식은 쓰면서 바꿔도 됩니다.

## 학습 순서

주제가 어느 날 나오는지는 [onboarding/plan.md](../onboarding/plan.md)의 "쌓일 배경지식" 열에 있습니다.

| # | 주제 | 왜 필요한가 (논문 연결) | 핵심 개념 | ML 비유 | 상태 |
|---|---|---|---|---|---|
| 00 | Big picture (큰 그림, 지도) | 두 논문의 Introduction 전체 | 암과 재발, 액체생검, MRD, 수술 후 보조치료(adjuvant) | 문제 정의, 비즈니스 맥락 | [Day 1 시작](00-big-picture.md) |
| 01 | DNA, genome, reference genome (DNA와 유전체, 참조 유전체) | 모든 그림의 전제 | 염기, 염색체, 유전자, hg38, 좌표계 | 데이터 모델, 스키마, 기준 버전 | [Day 1 시작](01-dna-genome.md) |
| 02 | cfDNA biology (cfDNA 생물학) | 왜 조각이 약 167 bp인지가 두 논문의 출발점 | 세포 사멸, 뉴클레오솜(nucleosome), 혈액 속 cfDNA의 기원, ctDNA 비율 | 여러 소스가 섞인 로그 스트림 | [Day 1 시작](02-cfdna-biology.md) |
| 03 | Sequencing and data formats (시퀀싱과 데이터 포맷) | MRD-EDGE의 WGS 파이프라인, Fragmentia의 입력 | NGS, read, paired-end, FASTQ→BAM, 정렬(BWA), depth (read depth 43회), 중복(duplicate), UMI (14회) | 노이즈 있는 샘플링 센서, ETL | [Day 1 시작](03-sequencing-formats.md) |
| 04 | Variants and VAF (변이와 VAF) | MRD-EDGE의 tumor-informed 설계 (59회) | germline vs somatic, SNV, VAF (38회), tumor fraction, CHIP, 변이 호출(GATK/Mutect) | 라벨 생성 파이프라인 | [Day 1 시작](04-variants-vaf.md) |
| 05 | Sequencing error and denoising (시퀀싱 오류와 노이즈 제거) | MRD-EDGE_SNV의 핵심 (신호 대 잡음비 약 300배) | base quality, 오류 유형, trinucleotide context, 복제 시점, 염색질, panel of normals | 라벨 노이즈, 희귀 양성 탐지, 사전 확률 피처 | [Day 1 시작](05-sequencing-errors.md) |
| 06 | CNV and aneuploidy (복제수 변이와 이수성) | MRD-EDGE_CNV (aneuploidy 21회, copy number 21회) | CNV, aneuploidy, read depth, B-allele frequency, ichorCNA | 구간별 카운트 이상치 탐지 | [Day 2 시작](06-cnv-aneuploidy.md) |
| 07 | Fragmentomics (조각체학) | 두 논문 공통 (fragment length 42회), Fragmentia의 근거 | 조각 길이 분포, 짧은 종양 조각, 말단 서열(end motif), GC 편향, 뉴클레오솜 위치 | 메타데이터 feature engineering | [Day 2 시작](07-fragmentomics.md) |
| 08 | DNA language models and MIL (DNA 언어 모델과 MIL) | Fragmentia-AI의 모델 구조 | BPE 토큰화, DNABERT-2, CLS, attention MIL, LoRA | (ML 쪽이라 빠르게) 도메인 특이점만 | [Day 1 시작 (MIL)](08-dna-lm-mil.md) |
| 09 | Clinical context and metrics (임상 맥락과 평가 지표) | 두 논문의 결과 그림 전부 | 민감도/특이도 (AUC 34회씩), 고정 특이도에서의 민감도, lead time, Kaplan-Meier, hazard ratio, 재발 | 평가 지표, 생존 분석 | [Day 1 시작](09-clinical.md) |

## 왜 이 순서인가

- 00을 먼저 두는 이유: 동기 없이 기초부터 보면 지치기 쉽습니다. 30분 정도로 "무엇을 왜 푸는가"만 잡고 들어갑니다.
- 01~04는 두 논문 모두의 전제입니다. 이걸 모르면 그림의 축 이름도 안 읽힙니다.
- 05~06은 MRD-EDGE, 07~08은 Fragmentia-AI를 위한 것입니다. 05와 07을 끝내면 두 논문의 차이가 보입니다.
- 09는 결과 그림을 비판적으로 읽기 위한 것입니다. 이미 아는 ML 지표와 다른 부분(고정 특이도, 생존 분석)만 봅니다.
- 08은 ML 경험이 있으니 가장 짧을 겁니다. 도메인 특이점(왜 BPE인지, 조각을 instance로 보는 이유)만 정리합니다.

## 주제별 자료

시작점 하나(★)를 먼저 보고, 부족하면 나머지를 봅니다. 전체 목록은 [onboarding/resources.md](../onboarding/resources.md).

| # | 주제 | 자료 |
|---|---|---|
| 00 | 큰 그림 | ★ [NCI: MRD 정의](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/minimal-residual-disease) · *암: 만병의 황제의 역사* · 두 논문의 Introduction |
| 01 | DNA와 유전체 | ★ [Khan Academy Biology](https://www.khanacademy.org/science/biology) · [NHGRI Talking Glossary](https://www.genome.gov/genetics-glossary) · [Rosalind](https://rosalind.info/) · [Shalom: 진핵·원핵세포](https://www.shalom-education.com/courses/gcse-biology/lessons/cell-biology/topic/eukaryotes-and-prokaryotes/) |
| 02 | cfDNA 생물학 | ★ [Snyder 2016 (PMC4715266)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/) · [Khan Academy: DNA와 염색질](https://www.khanacademy.org/science/ap-biology/gene-expression-and-regulation/regulation-of-gene-expression-and-cell-specialization/v/dna-and-chromatin-regulation) |
| 03 | 시퀀싱과 데이터 포맷 | ★ [Illumina NGS Tutorials](https://www.illumina.com/science/technology/next-generation-sequencing/beginners/tutorials.html) · [SBS 영상](https://www.illumina.com/company/video-hub/fCd6B5HRaZ8.html) · [SAM 명세](https://github.com/samtools/hts-specs) · [pysam](https://pysam.readthedocs.io/) · [Coursera Genomic Data Science](https://www.coursera.org/specializations/genomic-data-science) |
| 04 | 변이와 VAF | ★ [GDC DNA-Seq 파이프라인](https://docs.gdc.cancer.gov/Data/Bioinformatics_Pipelines/DNA_Seq_Variant_Calling_Pipeline) · [GATK Mutect2](https://gatk.broadinstitute.org/hc/en-us/articles/360035894731-Mutect2) · [Zviran 2020 (PMC8108131)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8108131/) |
| 05 | 시퀀싱 오류와 노이즈 제거 | ★ [Zviran 2020 (PMC8108131)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8108131/) · [COSMIC 변이 시그니처](https://cancer.sanger.ac.uk/signatures/) · [Illumina SBS 영상](https://www.illumina.com/company/video-hub/fCd6B5HRaZ8.html) |
| 06 | CNV와 이수성 | ★ [ichorCNA](https://github.com/broadinstitute/ichorCNA) · [NHGRI Glossary: copy number variation](https://www.genome.gov/genetics-glossary) |
| 07 | Fragmentomics | ★ [Fragmentomics 리뷰 (PubMed 41043439)](https://pubmed.ncbi.nlm.nih.gov/41043439/) · [DELFI (PubMed 31142840)](https://pubmed.ncbi.nlm.nih.gov/31142840/) · [Snyder 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/) |
| 08 | DNA 언어 모델과 MIL | ★ [DNABERT-2 (arXiv)](https://arxiv.org/abs/2306.15006) · [GitHub](https://github.com/MAGICS-LAB/DNABERT_2) · [cfDNA AI/ML 리뷰 (Genome Research)](https://genome.cshlp.org/content/35/1/1.full) |
| 09 | 임상 맥락과 평가 지표 | ★ [Kaplan-Meier 가이드 (PMC3932959)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3932959/) · [NCI: 무재발 생존](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/relapse-free-survival) |

## 주제별 완료 기준

각 주제를 끝냈다고 보려면:
1. 관련 논문 그림 한 개를 남에게 설명할 수 있다.
2. 핵심 개념이 [glossary.md](../glossary.md)에 있고 ML 비유가 붙어 있다.
3. 퀴즈 3문항을 다음 세션 시작 때 맞힌다.

## 파일 규칙

- 주제당 1파일: `NN-<주제>.md` (예: `02-cfdna-biology.md`). 첫 항목이 생길 때 만들어집니다.
- 형식: [_template.md](_template.md)
