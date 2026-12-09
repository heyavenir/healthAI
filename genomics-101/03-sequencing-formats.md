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

## Duplicates, UMI, and overlapping fragments (중복, UMI, 겹치는 조각)

- **한 줄**: 같은 위치를 덮는 조각이 여러 개인 것은 정상이다. 서로 다른 세포에서 나온 서로 다른 분자이기 때문이다. 지우는 것은 **같은 분자가 PCR로 복사된 것**(PCR duplicate)뿐이다.
- **왜 복사본이 생기나** [배경]: 라이브러리 준비 때 양을 늘리려고 PCR로 분자를 복사한다. 그러면 원래 분자 하나가 리드 여러 개로 읽힌다. 이걸 그대로 세면 조각 하나를 여러 번 센 셈이라 개수와 변이 빈도가 왜곡된다.
- **어떻게 구분하나**: (1) 시작·끝 좌표가 정확히 같으면 복사본으로 본다. cfDNA는 조각 길이가 비슷해서 서로 다른 분자가 우연히 같은 좌표를 가질 수 있다는 약점이 있다. (2) UMI(unique molecular identifier): 복사하기 전에 분자마다 무작위 바코드를 붙인다. 좌표와 UMI가 같으면 같은 분자의 복사본이다. 복사본끼리 모아 합의 서열(consensus)을 만들면 시퀀싱 오류도 줄어든다. 깊은 표적 패널에서 특히 중요하다.
- **Fragmentia에서는 (Day 2 질답)**: [논문] 본 논문은 정렬 후 "duplicate removal"을 하고, UMI로 같은 위치의 read pair를 consensus read family로 묶는다고만 쓴다 (Methods "Panel sample preprocessing"). 학습 데이터를 "3.7 billion different/unique cfDNA sequences"라고 부른다. 림프종 후속 논문은 Picard로 PCR 중복을 지운다. "참조 서열과 확장 좌표가 같은 조각을 지운다"는 문장은 두 논문 본문에서 찾지 못했다 (보충자료는 확인 필요). [해석] 참조 서열을 쓰면 시작·끝이 같은 서로 다른 두 분자는 모델 입력이 완전히 같아진다. 이를 지웠는지 남겼는지에 따라 "같은 위치에 조각이 많다"는 정보가 입력에 남는지가 달라진다.
- **ML 비유**: 중복 제거 = 같은 레코드가 재시도로 여러 번 들어온 것을 dedup하는 것. UMI = 원본 레코드 ID. 다른 레코드가 같은 키(좌표)를 가진 것은 지우면 안 된다.
- **조각 수는 중요한가**: 분석에 따라 다르다. CNV는 창별 조각 수 자체가 신호라서, 중복을 지운 뒤의 정확한 개수가 중요하다 (→ 06). Fragmentia는 조각을 무작위로 뽑아 하나씩 모델에 넣으니, "이 위치에 조각이 몇 개인가"를 피처로 직접 쓰지는 않는다. 다만 조각이 많은 구간에서 더 자주 뽑히니 간접적으로는 반영된다 [해석].
- **논문에서는**: [논문] Fragmentia-AI 패널 데이터: cfDNA에 UMI를 붙이고, 정렬 후 중복 제거, 같은 위치의 read pair를 UMI로 묶어 consensus read family를 만든다. ULP-WGS는 PCR-free 라이브러리다 (Methods). MRD-EDGE: NovoSort MarkDuplicates로 중복을 표시한다 (Methods "Preprocessing, quality control..."). (처음 나온 곳: Day 2 질답)

## Sequencing assay types: WGS, low-pass WGS, WES, panel, CGP (시퀀싱 검사 종류)

- **한 줄**: 모두 NGS(차세대 시퀀싱)다. 차이는 **어디를 읽나(너비)**와 **몇 번 읽나(깊이)**다. 같은 예산이면 너비와 깊이는 반비례한다.
- **표** [배경, 대략값]:

| Assay (검사) | 읽는 범위 | 보통 깊이 | 주 용도 | 두 논문 |
|---|---|---|---|---|
| NGS, next-generation sequencing (차세대 시퀀싱) | 아래 전부를 아우르는 기술 이름 | | | |
| WGS, whole-genome sequencing (전장 유전체) | 30억 bp 전체 | 30x (종양은 60~100x) | 모든 변이, CNV, 구조 변이 | MRD-EDGE 혈장·종양·정상 |
| Low-pass WGS (저심도 WGS) | 전체 | 약 0.5~5x | CNV, fragmentomics (DELFI 등) | |
| ULP-WGS, ultra-low-pass (초저심도 WGS) | 전체 | 약 0.1x | 종양 분율 추정, fragmentomics | Fragmentia 확장 검증 (0.1x) |
| WES, whole-exome sequencing (전장 엑솜) | 단백질을 만드는 부분(엑솜)만, 유전체의 약 1~2% | 약 100x 이상 | 유전자 안 변이 | |
| Targeted panel (표적 패널) | 정한 유전자 수십~수천 개 | 1,000~30,000x 이상 | 알려진 변이를 깊게 | Fragmentia 학습 (2,365개 유전자, 646 kb, 30,000x) |
| CGP, comprehensive genomic profiling (포괄적 유전체 프로파일링) | 큰 표적 패널 (수백 개 암 유전자) | 수백~수천x | 치료 약 선택용 변이 찾기 | |
| Tumor-informed custom panel (맞춤 패널) | 환자 종양에서 찾은 변이 수십 곳 | 매우 깊게 | 환자별 MRD 추적 | MRD-EDGE가 한계로 지적 |

- **용어 풀이 (Day 2 질답)**:
  - ULP = ultra-low-pass, 즉 "아주 얕게".
  - Exome (엑솜): 유전자는 RNA로 옮겨 적힌 뒤 일부(인트론)가 잘려 나가고, 남은 부분(엑손)이 단백질 설계도가 된다. 엑손 전체가 엑솜이다. 위치는 유전자 주석 데이터베이스(GENCODE, RefSeq 등)에 참조 좌표로 정해져 있고, WES는 그 좌표를 잡아내는 탐침(probe)을 미리 만들어 쓴다 [배경].
  - 표적 패널의 "유전자 N개"는 유전자 전체가 아니라 미리 정한 **좌표 구간 목록**(BED 파일)이다. 보통 그 유전자의 엑손이나 변이가 자주 나는 자리만 담는다. Fragmentia 패널이 유전자 2,365개인데 646 kb뿐인 이유다 (유전자 하나당 평균 약 270 bp).
  - CGP의 "큰 패널": 암에서 자주 변하는 유전자 수백 개를 담은 **고정** 패널이다 (상용 예: FoundationOne CDx 약 300개 유전자 [배경]). 모든 환자에게 같은 패널을 쓰니 tumor-informed가 아니다. 주로 종양 조직이나 혈액에서 "어떤 약이 들을 변이가 있나"를 찾는 데 쓴다. tumor-informed는 그 환자의 종양을 먼저 시퀀싱해 **환자마다 다른** 변이 목록을 만드는 것이다. CGP 결과를 그 목록 만들기에 쓸 수는 있다.
- **주의**: "low pass"는 "깊이가 낮다(얕게 읽는다)"는 뜻이다. 0.1x면 유전체의 대부분 위치는 한 번도 안 읽힌다. 위치 하나하나는 못 보지만, 조각 수천만 개의 길이·위치 분포나 넓은 구간의 개수는 볼 수 있다.
- **ML 비유**: 너비 = 피처 수, 깊이 = 피처당 샘플 수. MRD에서 신호가 희소하면 "피처당 샘플 수"보다 "총 양성 샘플 수"가 중요해서 너비가 이긴다 (MRD-EDGE의 논리).
- **논문에서는**: [논문] Fragmentia-AI 패널 SHIELDING ULTRA: 2,365개 암 관련 유전자, 646 kb, cfDNA 평균 30,000x, 백혈구 9,000x. 대장암 소형 패널 65 kb. ULP-WGS 0.1x (Methods). MRD-EDGE 혈장 WGS 목표 30x. (처음 나온 곳: Day 2 질답. Day 3에서 계산으로 다시 본다)

