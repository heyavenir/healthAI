# 추천 자료

genomics-101 주제 번호와 연결했습니다. 전부 볼 필요는 없고, 막힐 때 해당 주제의 자료를 찾아 쓰세요.
주제별로 모아 본 목록은 [genomics-101/README.md](../genomics-101/README.md#주제별-자료)에 있습니다.

## 교양서 (출퇴근, 주말)

| 자료 | 주제 | 왜 |
|---|---|---|
| 싯다르타 무케르지, *유전자의 내밀한 역사* (The Gene) | 01, 04 | 유전학의 큰 흐름을 이야기로. 용어에 익숙해지기 좋음 |
| 싯다르타 무케르지, *암: 만병의 황제의 역사* (The Emperor of All Maladies) | 00 | 암 치료와 재발의 역사. MRD가 왜 중요한지 감이 옴 |

## 웹 101

| 자료 | 링크 | 주제 | 왜 |
|---|---|---|---|
| Khan Academy Biology | [Biology 전체](https://www.khanacademy.org/science/biology), [유전자 발현과 조절 단원](https://www.khanacademy.org/science/ap-biology/gene-expression-and-regulation), [DNA와 염색질 조절 영상](https://www.khanacademy.org/science/ap-biology/gene-expression-and-regulation/regulation-of-gene-expression-and-cell-specialization/v/dna-and-chromatin-regulation) | 01, 02 | 짧은 영상. 고등학교 생물을 빠르게 복구 |
| Shalom Education GCSE Biology: 진핵·원핵세포 | [Eukaryotes and Prokaryotes](https://www.shalom-education.com/courses/gcse-biology/lessons/cell-biology/topic/eukaryotes-and-prokaryotes/) | 01 | 세포 구조와 DNA가 어디 있는지(진핵세포는 핵 안). 그림 있음. 무료는 월 10개 노트 제한 |
| NHGRI Talking Glossary | [genome.gov/genetics-glossary](https://www.genome.gov/genetics-glossary) | 전체 | 용어 하나당 짧은 설명, 그림, 음성. glossary.md를 채울 때 참고 |
| NCI 암 용어 사전 | [MRD 정의](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/minimal-residual-disease), [무재발 생존](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/relapse-free-survival) | 00, 09 | 임상 용어를 정확한 정의로 확인 |
| Illumina NGS 입문 | [NGS Tutorials](https://www.illumina.com/science/technology/next-generation-sequencing/beginners/tutorials.html), [Sequencing by Synthesis 3D 영상](https://www.illumina.com/company/video-hub/fCd6B5HRaZ8.html) | 03, 05 | 리드가 어떻게 만들어지고 오류가 어디서 생기는지 |
| Coursera *Genomic Data Science* (Johns Hopkins) | [특화 과정](https://www.coursera.org/specializations/genomic-data-science) | 03, 04 | 파이프라인 전체를 체계적으로. 필요한 강의만 골라 듣기 (청강 가능 여부는 페이지에서 확인) |
| Rosalind | [rosalind.info](https://rosalind.info/) | 01, 03 | 생물정보학 문제를 코드로 푸는 연습. 엔지니어에게 가장 빠른 입문 |

## 도구와 데이터 포맷 문서

| 자료 | 링크 | 주제 |
|---|---|---|
| SAM/BAM 포맷 명세 | [hts-specs 저장소 (SAMv1 명세 포함)](https://github.com/samtools/hts-specs) | 03 |
| pysam 문서 | [pysam.readthedocs.io](https://pysam.readthedocs.io/) | 03 (14일 가이드 Day 5 실습) |
| GDC DNA-Seq 변이 호출 파이프라인 | [docs.gdc.cancer.gov](https://docs.gdc.cancer.gov/Data/Bioinformatics_Pipelines/DNA_Seq_Variant_Calling_Pipeline) | 03, 04 |
| GATK Mutect2 (체세포 변이 호출) | [gatk.broadinstitute.org](https://gatk.broadinstitute.org/hc/en-us/articles/360035894731-Mutect2) | 04, 05 |
| COSMIC 변이 시그니처 | [cancer.sanger.ac.uk/signatures](https://cancer.sanger.ac.uk/signatures/) | 05 |
| ichorCNA (저심도 WGS 종양 비율 추정) | [GitHub](https://github.com/broadinstitute/ichorCNA) | 06 |
| DNABERT-2 | [논문 (arXiv 2306.15006)](https://arxiv.org/abs/2306.15006), [GitHub](https://github.com/MAGICS-LAB/DNABERT_2) | 08 |

## 논문 배경 (논문 읽기 전후)

| 자료 | 링크 | 주제 | 왜 |
|---|---|---|---|
| Zviran et al., Nature Medicine 2020 (MRDetect) | [무료 전문 PMC8108131](https://pmc.ncbi.nlm.nih.gov/articles/PMC8108131/) | 04, 05 | MRD-EDGE의 전작. "깊이 대신 폭" 아이디어의 출발점 |
| Snyder et al., Cell 2016 (cfDNA nucleosome footprints) | [무료 전문 PMC4715266](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/) | 02, 07 | cfDNA 조각 패턴이 조직 기원을 담고 있다는 대표 논문 |
| Cristiano et al., Nature 2019 (DELFI) | [PubMed 31142840](https://pubmed.ncbi.nlm.nih.gov/31142840/) | 07 | 저심도 WGS 조각 길이로 암 검출. Fragmentia의 선행 연구 |
| Cell-free DNA fragmentomics in cancer (리뷰) | [PubMed 41043439](https://pubmed.ncbi.nlm.nih.gov/41043439/) | 07 | fragmentomics 분야 전체 지도 |
| AI and machine learning in cfDNA-based diagnostics (Genome Research 리뷰) | [전문](https://genome.cshlp.org/content/35/1/1.full) | 07, 08 | cfDNA에 ML을 쓰는 방식 정리. ML 엔지니어 관점에 가장 가까움 |
| Rich et al., A practical guide to understanding Kaplan-Meier curves | [무료 전문 PMC3932959](https://pmc.ncbi.nlm.nih.gov/articles/PMC3932959/) | 09 | 결과 그림의 생존 곡선 읽는 법 |
| DNABERT-2 (ICLR 2024) | [arXiv](https://arxiv.org/abs/2306.15006) | 08 | Fragmentia 계열이 쓰는 DNA 언어 모델 |

> 링크는 2026-12-04에 검색으로 확인했습니다. 깨진 링크를 발견하면 고쳐 주세요.
