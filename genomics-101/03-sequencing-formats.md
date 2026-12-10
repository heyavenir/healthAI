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

## PCR, polymerase chain reaction (중합효소 연쇄 반응)

- **한 줄**: DNA 복사기. 사이클 한 번에 분자가 두 배가 된다. 시퀀서가 읽을 만큼 분자 수를 불리려고 라이브러리 준비 때 쓴다 [배경].
- **한 사이클** (그림은 Day 3 질답):

```
① 가열 (약 95°C): 두 가닥이 떨어진다
② 식힘 (약 60°C): 프라이머(짧은 시작 조각)가 양 끝 어댑터에 붙는다
③ 72°C: 중합효소가 짝 글자(A-T, G-C)를 채워 가닥마다 새 짝을 만든다
→ 분자 1개가 2개. n 사이클이면 2ⁿ개 (10 사이클 약 1,000개)
```

- **생기는 문제 셋**: (1) 중복: 리드는 늘지만 분자는 그대로다 (→ 아래 중복·UMI 항목). (2) 복사 오류: 효소가 가끔 글자를 틀린다. 복사본 일부에만 있으면 UMI 다수결로 지우지만, 첫 사이클 오류는 퍼진다. (3) 편향: GC가 많거나 긴 조각은 덜 복사돼 조각 분포가 실험마다 달라진다 (→ 07 GC content).
- **ML 비유**: 행 복제(oversampling) + 복제 중 노이즈 주입. 정보는 늘지 않고 노이즈와 편향만 생긴다.
- **논문에서는**: [논문] MRD-EDGE는 cfDNA 5 ng 미만이면 PCR 7–10 사이클로 라이브러리를 만들었다 (Methods). Fragmentia-AI ULP-WGS는 PCR-free 라이브러리다 (Methods). (처음 나온 곳: Day 3 질답)
- **그림**: [Wikipedia: Polymerase chain reaction](https://en.wikipedia.org/wiki/Polymerase_chain_reaction) · [Commons: PCR.svg](https://commons.wikimedia.org/wiki/File:PCR.svg)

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
- **UMI 예시와 한계 (Day 3 질답)**: 복사 전 분자 A에 `ACGTTGCA`, 분자 B에 `GGATCCTA`(보통 8~12글자 무작위 염기)를 붙인다. PCR 뒤 A의 복사본은 모두 같은 UMI를 단다. 좌표 + UMI가 같은 리드를 한 묶음(read family)으로 모으면 묶음 하나 = 원래 분자 하나다. 묶음 안에서 위치마다 다수결로 합의 서열을 만들면, 복사본 일부에만 있는 변이(오류)는 지워지고 원본에 있던 진짜 변이는 남는다. 한계: 첫 PCR 사이클에서 생긴 오류는 이후 복사본에 퍼져 다수결로 못 지운다. 그래서 두 가닥을 따로 읽어 맞추는 duplex 방식도 쓴다 [배경]. ULP-WGS처럼 PCR-free 라이브러리는 복사본이 거의 없어 UMI가 덜 필요하다.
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


## Raw depth vs unique depth (원시 깊이 vs 고유 깊이)

- **한 줄**: 원시 깊이는 한 위치를 덮는 **리드** 수다. 고유 깊이는 중복을 합친 뒤 남는 **서로 다른 분자** 수다. 고유 깊이는 GE를 넘을 수 없다 (→ [02 GE](02-cfdna-biology.md#genome-equivalents-ge-게놈-당량-시험관-속-분자-수의-상한)).
- **ML 비유**: 원시 깊이 = 로그 줄 수, 고유 깊이 = dedup 후 고유 이벤트 수. 학습 샘플 수로 세야 하는 것은 후자다.
- **조금 더** [해석]: 
  - 깊이 ≪ GE (예: WGS 30x, GE 약 3,000): 거의 모든 리드가 서로 다른 분자다. 대신 시험관 속 분자의 약 1%만 읽는다.
  - 깊이 ≫ GE (예: 패널 30,000x): 같은 분자를 평균 여러 번 읽는다. UMI로 복사본을 묶어 합의 서열을 만들면 오류는 줄지만, 고유 깊이는 GE 근처에서 멈춘다. 남는 리드는 "같은 분자를 여러 번 읽어 오류를 지우는 데" 쓰인다.
  - **"30,000번 읽어도 0.15는 그대로"의 뜻 (Day 3 질답)**: 0.15는 시험관 안에 실제로 있는 변이 조각의 기대 개수다. 분자는 0개 아니면 1개이니, 같은 사람을 100번 채혈하면 약 86번은 그 위치에 변이 조각이 아예 없다 (포아송, e^−0.15 ≈ 0.86). 시퀀싱은 분자를 새로 만들지 못하고 PCR 복사본을 무작위로 읽을 뿐이라, 없는 시험관에서는 몇 번을 읽어도 0이다. 있는 시험관에서는 그 1개를 약 10번 읽지만 중복을 합치면 증거는 1개다. 행을 복제해도 정보가 늘지 않는 것과 같다. 늘리려면 혈액을 더 뽑거나(GE) 위치를 넓혀야 한다.
  - Library complexity (라이브러리 복잡도): 라이브러리에 서로 다른 분자가 얼마나 있나. 시퀀싱을 더 해도 새 분자가 안 나오면 복잡도가 바닥난 것이다 (saturation).
- **논문에서는**: [논문] Fragmentia-AI 패널은 cfDNA 평균 30,000x, UMI로 consensus read family를 만든다. 학습 코호트 샘플당 cfDNA 조각 수 중앙값은 약 1,200만 개다 (Methods "Sample processing for modeling"). [해석] 1,200만 × 167 bp / 646 kb ≈ 고유 깊이 약 3,100x. 원시 30,000x 중 서로 다른 분자는 약 10분의 1이라는 뜻이고, GE 약 3,000과 맞는다. (처음 나온 곳: Day 3)

## Fragments per sample by assay (검사별 샘플당 조각 수)

- **한 줄**: 샘플 하나에서 얻는 조각 수 ≈ 깊이 × 읽은 영역 크기 / 조각당 읽은 염기 수.
- **숫자로 보면** [해석, 계산. 2×150 bp paired-end, 유전체 31억 bp, 조각 167 bp 가정]:

| 설정 | 계산 | 샘플당 조각 수 |
|---|---|---|
| 혈장 WGS 30x (MRD-EDGE) | 30 × 3.1×10⁹ / 300 | 약 3×10⁸ |
| ULP-WGS 0.1x (Fragmentia 확장) | 0.1 × 3.1×10⁹ / 300 | 약 1×10⁶ |
| 패널 646 kb, 고유 깊이 약 3,000x (Fragmentia 학습) | 3,000 × 646,000 / 167 | 약 1.2×10⁷ (논문 중앙값 약 1,200만과 일치) |

- **조금 더**: 조각 수가 많다고 쓸모 있는 조각이 많은 것은 아니다. 변이 기반 방법에 쓸모 있는 것은 **변이 위치를 덮은** 조각뿐이고, 모양 기반 방법은 모든 조각을 쓴다 (→ [04 기대 변이 조각 수](04-variants-vaf.md#expected-mutant-fragments-and-vaf--tf2-기대-변이-조각-수와-vaf--tf2)).
- **논문에서는**: [논문] Fragmentia-AI는 학습 때 epoch마다 샘플당 3,000개, 추론 때 128,000개만 쓴다. 128개 AUC 0.638, 1,280개 0.947, 128,000개 0.988에서 평탄해진다 (Results). 즉 패널 조각의 약 1%, ULP-WGS 조각의 약 10%만 쓴다 [해석]. (처음 나온 곳: Day 3)

## SAM/BAM record: one line per read (BAM 레코드 한 줄 = 리드 하나)

- **한 줄**: BAM의 한 줄은 조각이 아니라 **리드 하나**다. paired-end면 조각 하나가 두 줄(R1, R2)이다. 필수 필드는 11개다 [배경, SAM 명세].

| 필드 | 뜻 | pysam 속성 | 두 논문에서 |
|---|---|---|---|
| QNAME | 리드 이름. R1과 R2가 같다 | `query_name` | 짝 맞추기 |
| FLAG | 상태 비트 (아래 항목) | `flag`, `is_read1` 등 | 필터 |
| RNAME, POS | 염색체, 시작 위치 | `reference_name`, `reference_start` | 조각 좌표 |
| MAPQ | 정렬 신뢰도 | `mapping_quality` | Fragmentia ≥30 |
| CIGAR | 정렬 모양 (아래 항목) | `cigartuples` | clip 제외 |
| RNEXT, PNEXT | 짝 리드의 염색체, 위치 | `next_reference_start` | |
| TLEN | 조각 길이 (부호 있음) | `template_length` | 조각 길이 |
| SEQ, QUAL | 읽은 염기, 염기 품질 | `query_sequence`, `query_qualities` | MRD-EDGE 텐서, BQ 필터 |

- **조금 더**: 필수 필드 뒤에 태그(`MQ` 짝의 MAPQ, `NM` edit distance, UMI 태그 등)가 붙는다. MRD-EDGE의 edit distance 피처는 `NM` 같은 값에서 온다 [해석].
- **주의**: 좌표계가 둘이다. SAM 텍스트의 POS는 1부터 센다(1-based). pysam과 BED는 0부터 세고 끝은 포함하지 않는다(0-based half-open). 한 칸 어긋나면 변이 위치의 염기가 옆 글자로 바뀐다.
- **논문에서는**: [논문] MRD-EDGE는 pysam(v0.15.2)으로 변이를 담은 alignment를 뽑는다 (Methods). Fragmentia-AI는 BAM에서 MAPQ ≥30 paired-end 리드로 조각 시작·끝 좌표를 정한다 (Methods "Sample processing for modeling"). (처음 나온 곳: Day 4)
- **그림**: [SAM 명세 PDF 1.4절 예시](https://samtools.github.io/hts-specs/SAMv1.pdf)
- **더 보기**: [pysam API](https://pysam.readthedocs.io/en/latest/api.html)

## SAM FLAG (상태 비트)

- **한 줄**: 리드 상태를 비트로 묶은 정수 하나다. 필터의 대부분이 이 비트로 한다 [배경].

| 비트 | 값 | 뜻 | 보통 처리 |
|---|---|---|---|
| 0x1 | 1 | paired | |
| 0x2 | 2 | proper pair: 두 리드가 예상 방향·거리로 붙음 | 조각 좌표는 proper pair만 |
| 0x4 / 0x8 | 4 / 8 | 이 리드 / 짝이 정렬 안 됨 | 제외 |
| 0x10 / 0x20 | 16 / 32 | 이 리드 / 짝이 역방향 | 방향 판단 |
| 0x40 / 0x80 | 64 / 128 | R1 / R2 | R1·R2 비교 |
| 0x100 | 256 | secondary (다른 후보 위치) | 제외 |
| 0x400 | 1024 | PCR/광학 중복 | 제외 |
| 0x800 | 2048 | supplementary (리드가 쪼개져 다른 곳에도 붙음) | 제외 |

- **예**: FLAG 99 = 1+2+32+64 (paired, proper, 짝이 역방향, R1). FLAG 147 = 1+2+16+128 (paired, proper, 자신이 역방향, R2). cfDNA 조각 하나의 전형적인 짝이다.
- **더 보기**: [Explain SAM flags](https://broadinstitute.github.io/picard/explain-flags.html)
- (처음 나온 곳: Day 4)

## CIGAR and soft clipping (CIGAR와 soft clip)

- **한 줄**: CIGAR는 리드의 각 글자가 참조에 어떻게 붙었는지를 압축한 문자열이다. `M` 정렬됨, `I` 삽입, `D` 삭제, `S` soft clip(리드에는 있지만 참조에 안 붙은 끝 부분) 등 [배경].
- **예**: `5S140M5S` = 앞 5글자와 뒤 5글자는 참조에 안 붙었고, 가운데 140글자만 정렬됨.
- **조금 더**: soft clip은 어댑터 잔재, 구조 변이 경계, 정렬 실패에서 생긴다. clip된 부분의 "변이"는 믿을 수 없다. 또 리드 시작 좌표 `reference_start`는 clip을 뺀 첫 정렬 위치라, 조각 끝 좌표를 정할 때 clip을 어떻게 다루는지가 결과를 바꾼다 [해석].
- **논문에서는**: [논문] MRD-EDGE는 변이가 리드의 **정렬된 부분**에 있고 그 위치에 clip이나 soft mask가 없는 리드만 쓴다. 텐서에서 indel과 soft mask는 N으로 채운다 (Methods). (처음 나온 곳: Day 4)

## Fragment coordinates from a read pair (리드 쌍에서 조각 좌표 얻기)

- **한 줄**: proper pair에서 왼쪽 리드의 시작 = 조각 시작, 시작 + TLEN = 조각 끝(0-based half-open)이다. TLEN의 절댓값이 조각 길이(insert size)다 [배경].
- **조금 더**: TLEN은 왼쪽 리드에서 양수, 오른쪽 리드에서 음수다. 두 리드를 다 세면 조각을 두 번 센다. 그래서 TLEN > 0인 리드만 보면 조각을 한 번씩 센다. 조각이 리드보다 짧으면 어댑터까지 읽히고(read-through), 정렬기가 그 끝을 clip한다.
- **ML 비유**: 두 줄을 조각 하나로 묶는 group-by(QNAME). TLEN > 0 필터는 그 group-by를 스트리밍으로 피하는 요령이다.
- **논문에서는**: [논문] MRD-EDGE는 insert size 40–240 bp 밖의 조각을 버린다 (genomic DNA 오염 감소, Methods). Fragmentia-AI는 조각 좌표를 ±6 bp 넓혀 참조 서열을 가져오고 ≤250 bp만 남긴다 (Methods). (처음 나온 곳: Day 4)

## Pileup (파일업)

- **한 줄**: 위치 하나를 기준으로, 그 위치를 덮는 모든 리드의 염기를 세로로 모은 것. 변이 위치에서 "누가 무슨 염기를 가졌나"를 볼 때 쓴다 [배경].
- **조금 더**: pysam의 `pileup()`은 기본으로 중복·저품질 리드를 거르고, R1·R2가 겹치면 한쪽 품질을 낮추는 등 **보이지 않는 필터**가 있다. 직접 필터하려면 `stepper="nofilter"`, `ignore_overlaps=False`, `min_base_quality=0`으로 끄고 코드에서 거른다.
- **논문에서는**: MRD-EDGE식 변이 조각 추출은 변이 위치의 pileup에서 시작한다 [해석]. 실습: [study/day04.md](../study/day04.md) 4절. (처음 나온 곳: Day 4)
