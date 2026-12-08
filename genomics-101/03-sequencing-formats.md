# 03. Sequencing and Data Formats (시퀀싱과 데이터 포맷)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Illumina sequencing by synthesis (Illumina 시퀀싱이 DNA를 읽는 방식)

- **한 줄**: 30억 bp를 한 번에 읽지 않는다. 수억 개의 짧은 조각을 병렬로, 끝에서부터 한 글자씩 읽는다.
- **ML 비유**: 거대한 문서를 통째로 읽는 대신, 짧은 스니펫 수억 개를 병렬 OCR하는 것. 글자마다 신뢰도 점수(base quality)가 붙는다.
- **단계**:
  1. **추출**: 혈장을 분리하고 cfDNA를 뽑는다.
  2. **라이브러리 준비(library prep)**: 조각 양 끝에 어댑터(adapter)를 붙인다. 이때 분자 바코드(UMI)를 함께 붙이기도 한다. cfDNA는 이미 짧아서 일부러 자를 필요가 없다.
  3. **증폭**: 유리판(flow cell) 위에서 조각 하나를 같은 서열의 덩어리(cluster)로 복제해 신호를 키운다.
  4. **합성하며 읽기(sequencing by synthesis)**: 매 사이클마다 형광 표지된 A·C·G·T를 **네 가지 모두 함께** 넣는다. 각 가닥에는 한 글자만 붙는다. 카메라가 클러스터별 색을 찍어 그 글자를 판정한다.
- **주의**: "A, T, G, C를 하나씩 차례로 넣는다"는 설명은 정확하지 않다. 한 종류씩 넣는 것은 다른 플랫폼(pyrosequencing, Ion Torrent) 방식이다. Illumina는 네 종류를 동시에 넣고 색으로 구분한다.
- **논문에서는**: 두 논문 모두 Illumina 계열 paired-end 시퀀싱 BAM에서 시작한다. (처음 나온 곳: Day 1, 질답)
- **그림**: [Wikipedia: Illumina dye sequencing](https://www.Wikipedia.org/wiki/Illumina_sequencing) (단계별 그림, Commons 라이선스) · [Illumina SBS 영상](https://www.illumina.com/company/video-hub/fCd6B5HRaZ8.html)
- **더 보기**: [Illumina NGS Tutorials](https://www.illumina.com/science/technology/next-generation-sequencing/beginners/tutorials.html)

## Read and paired-end (리드와 paired-end)

- **한 줄**: 리드(read)는 조각 하나를 한쪽 끝에서 읽은 문자열이다. paired-end는 같은 조각을 양 끝에서 한 번씩 읽어 리드 두 개(R1, R2)를 만든다.
- **ML 비유**: 샘플 하나에 대한 두 개의 독립 관측. 두 관측이 겹치는 구간에서 서로 다르면 둘 중 하나는 오류다.
- **조금 더**: 리드 길이는 보통 100~150 bp다. cfDNA 조각은 약 167 bp라서 R1과 R2가 대부분 겹친다. 양 끝 좌표로 조각 길이도 바로 계산된다.
- **논문에서는**: [논문] MRD-EDGE는 R1과 R2가 겹치는 구간에서 같은 변이를 보인 조각만 남긴다 (paired read concordance, Methods). 입력 텐서 18×240도 참조 서열, R1, R2를 나란히 인코딩한다 (Fig 1d). (처음 나온 곳: Day 1, 질답)

## Alignment / mapping (정렬)

- **한 줄**: 리드가 참조 유전체의 어느 위치에서 왔는지 찾는 과정이다. 결과로 염색체, 시작 좌표, 방향, 정렬 신뢰도(MAPQ)가 붙는다.
- **ML 비유**: 짧은 쿼리 문자열로 30억 자 인덱스를 근사 검색하는 것. 반복 서열처럼 여러 곳에 잘 맞는 리드는 MAPQ가 낮다. 정답 위치가 애매한 것이다.
- **주의 (Day 2 질답)**: 정렬은 100% 일치를 찾는 것이 아니다. 몇 글자 다른 것(내 생식세포 변이, 종양 변이, 시퀀싱 오류)을 허용하고 가장 잘 맞는 곳을 찾는다. 150 bp 리드 두 개(paired-end)가 함께 맞아야 하니, 대부분의 리드는 맞는 곳이 사실상 한 곳뿐이다. 유전체의 반복 서열 구간은 비슷한 곳이 여러 개라 위치가 애매하고, 그래서 MAPQ가 낮아진다. 두 논문 모두 이런 리드나 구간(blacklist)을 버린다.
- **논문에서는**: [논문] MRD-EDGE는 BWA-MEM으로 GRCh38에 정렬한다. Fragmentia-AI는 GRCh37에 정렬하고 MAPQ≥30인 리드만 쓴다 (각 Methods). (처음 나온 곳: Day 1, 질답)

## MAPQ, mapping quality (정렬 신뢰도)

- **한 줄**: 정렬기가 "이 리드를 이 위치에 놓은 것이 틀렸을 확률"을 점수로 바꾼 값. MAPQ = −10 × log10(틀렸을 확률)이다 [배경, SAM 명세].
- **ML 비유**: 검색 결과의 confidence. 1등과 2등 후보 위치의 점수 차가 클수록 높다.
- **숫자로 보면**: MAPQ 10 → 틀릴 확률 1/10. MAPQ 20 → 1/100. MAPQ 30 → 1/1,000. MAPQ 60 → 1/1,000,000 (BWA의 최댓값). MAPQ 0은 똑같이 잘 맞는 곳이 여러 개라 위치를 정할 수 없다는 뜻이다 [배경].
- **주의**: MAPQ는 위치에 대한 신뢰도이고, 글자 하나하나의 신뢰도(base quality)와는 다르다. 정렬기마다 계산 방식이 조금씩 달라서, 같은 숫자라도 BWA와 다른 정렬기의 의미가 완전히 같지는 않다.
- **왜 중요한가**: 위치가 틀리면 조각의 위치·길이·끝 서열이 전부 틀린다. 특히 Fragmentia는 좌표로 참조 서열을 가져오니, 잘못 놓인 리드는 엉뚱한 글자를 입력으로 만든다. 반복 서열에서 낮은 MAPQ 리드가 몰리므로, 이 필터는 사실상 반복 구간을 빼는 효과도 있다.
- **논문에서는**: [논문] Fragmentia-AI는 MAPQ ≥30인 paired-end 리드만 써서 조각 좌표를 정하고, 저복잡도·반복 구간 blacklist를 뺀다 (Methods "Sample processing for modeling"). (처음 나온 곳: Day 1 질답, Day 2 질답에서 보강)
- **더 보기**: [SAM 명세 (hts-specs)](https://github.com/samtools/hts-specs)

## File formats: FASTA → FASTQ → BAM → VCF (포맷 순서)

- **한 줄**: 참조 유전체는 FASTA, 시퀀서가 낸 리드는 FASTQ, 정렬된 리드는 SAM/BAM, 찾아낸 변이 목록은 VCF에 담긴다.
- **ML 비유**: FASTA = 기준 테이블, FASTQ = 원시 이벤트 로그(문자열 + 글자별 confidence), BAM = 위치로 정렬·인덱싱된 로그, VCF = 집계된 diff 리포트.

| 포맷 | 담는 것 | 파이프라인 단계 |
|---|---|---|
| FASTA | 서열만 (참조 유전체) | 기준 |
| FASTQ | 리드 서열 + 글자별 품질 점수 | 시퀀서 출력 |
| SAM / BAM | 리드 + 정렬 위치·방향·MAPQ·CIGAR (BAM은 압축 바이너리) | 정렬 후 |
| VCF | 위치별 변이 (참조 염기, 대체 염기, 지지 리드 수 등) | 변이 호출 후 |

- **주의**: 질답에서 추천한 "Reference Genome → FASTQ → FASTA → BAM → VCF" 순서는 FASTA를 FASTQ 뒤에 둔다. 실제로는 FASTA가 참조 유전체의 포맷이므로 맨 앞에 온다.
- **논문에서는**: 두 모델 모두 BAM에서 입력을 만든다. MRD-EDGE는 종양·정상 조직 BAM에서 VCF(환자 변이 목록)를 만들고, 그 위치를 혈장 BAM에서 찾는다. (처음 나온 곳: Day 1, 질답. 실습은 Day 4)
- **더 보기**: [SAM/BAM/VCF 명세 (hts-specs)](https://github.com/samtools/hts-specs) · [pysam](https://pysam.readthedocs.io/)

## MRD data flow (MRD 데이터 흐름)

| 단계 | 생물학 | 계산 | MRD-EDGE | Fragmentia-AI |
|---|---|---|---|---|
| 1 | 채혈, 혈장 분리 | 입력 샘플 | ✓ | ✓ |
| 2 | cfDNA 추출, 라이브러리 준비 | | ✓ | ✓ (UMI 포함) |
| 3 | 시퀀싱 | FASTQ | 혈장 WGS 30x | 표적 패널 또는 ULP-WGS |
| 4 | 참조 유전체에 정렬 | BAM | ✓ | ✓ |
| 5 | 변이 확인 | 변이 호출 → VCF | 종양·정상 조직에서 호출, 혈장에서는 그 위치를 조회 | 하지 않음 |
| 6 | 암 신호 추출 | 피처 / 표현 학습 | 조각 텐서 + 위치 피처 | 조각 참조 서열의 BPE 토큰 |
| 7 | 판정 | 집계, 임계값 | TF, Z-score | 암 점수 |

- **주의**: 모든 MRD 방법이 이 단계를 다 거치지는 않는다. 특히 5단계는 Fragmentia처럼 통째로 빠질 수 있다. (처음 나온 곳: Day 1, 질답)

## Targeted panel vs WGS (표적 패널과 WGS)

- **한 줄**: 정해진 위치만 수천~수만 번 읽는 방식(표적 패널)과 유전체 전체를 수십 번 읽는 방식(WGS). 그 사이에 유전체 전체를 0.1x 수준으로 아주 얇게 읽는 ULP-WGS도 있다.
- **핵심 함정**: 표적 패널은 아무리 깊게 읽어도, 채혈한 혈액 안에 그 위치의 암 조각이 없으면 볼 수 없다. 깊이가 아니라 표본 수가 한계다.
- **조금 더**: 깊이(coverage) = 총 리드 길이 / 읽는 영역 크기. 같은 시퀀싱 예산이면 영역이 좁을수록 깊어진다.
- **논문에서는**: [논문] MRD-EDGE는 이 한계를 "너비가 깊이를 대체한다"로 풀고 혈장 WGS 30x를 쓴다. Fragmentia-AI는 표적 패널(학습)과 ULP-WGS(확장)를 쓰고, 입력을 기존의 약 0.1%–1%로 줄인다. (처음 나온 곳: Day 1, MRD-EDGE Introduction 2–3문단 / Fragmentia-AI Introduction 2문단)
- **더 보기**: Day 3에서 두 설정의 기대 암 조각 수를 직접 계산한다.
