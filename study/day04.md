# Day 04: 전처리, BAM에서 모델 입력까지

> 오늘의 질문: 두 논문은 같은 종류의 BAM에서 시작한다. 각자 무엇을 버리고 무엇을 남기나?
> 오늘의 결론: MRD-EDGE는 **종양 변이 위치를 덮은 리드만** 남기고, 그 리드의 **실제 염기·품질·R1/R2**를 끝까지 들고 간다. 오류와 싸워야 하니 리드 단위 정보가 필요하다. Fragmentia는 **모든 조각의 좌표만** 남기고 읽은 염기는 버린 뒤 **참조 서열**로 바꾼다. 오류는 저절로 사라지지만 변이 정보도 같이 사라진다. 전처리가 곧 "모델이 볼 수 있는 세계"를 정한다.

## 0. 쉽게 다시 보기 (먼저 읽기)

Day 4를 "BAM 파일 한 개에서 모델 입력까지" 이야기로 먼저 푼다. 처음엔 이 절만 읽고, 막히면 강의로 내려간다.

### 0.1 BAM 파일은 무엇인가

시퀀서는 조각 하나를 양 끝에서 한 번씩 읽는다 (R1, R2). 그 두 줄을 유전체의 어느 자리에서 왔는지 찾아(정렬) 붙여 둔 것이 BAM이다.

```
유전체      ...ACGTTAGCCATGACCTTAGGCATCGATCGGATC...
조각 하나       ▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬ (167 bp)
R1 (앞에서)     ━━━━━━━━━━━━━━▶
R2 (뒤에서)              ◀━━━━━━━━━━━━━━
```

BAM의 한 줄 = 리드 하나. 조각 하나는 두 줄이다. 줄마다 "어디에 붙었나(위치), 얼마나 확실한가(MAPQ), 실제로 읽은 글자, 글자마다 얼마나 확실한가(품질), 조각 길이(TLEN)"가 적혀 있다.

### 0.2 두 논문은 BAM에서 정반대로 출발한다

```
MRD-EDGE:   종양 변이 목록 ──▶ 그 자리로 가서 ──▶ 변이 가진 리드만 모음
            (자리 1만 곳)                          (전체 조각의 약 0.1%)

Fragmentia: BAM 전체를 훑음 ──▶ 모든 조각의 시작·끝 좌표 ──▶ 무작위로 뽑음
                                                          (128,000개)
```

### 0.3 MRD-EDGE가 남기는 것: 읽은 글자 그대로

MRD-EDGE의 숙제는 진짜 변이 조각과 시퀀싱 오류를 가르는 것이다 (Day 2). 오류는 "시퀀서가 글자를 잘못 읽은 흔적"이라, 그 흔적을 다 남겨야 가를 수 있다.

```
자리 1,000,000의 종양 변이 G→C

조각 A   R1: ...TTC★AG...  R2: ...TTC★AG...   둘 다 C, 품질 높음   → 남김 (진짜 같음)
조각 B   R1: ...TTC★AG...  R2: ...TTGGAG...   R1만 C              → 의심 (오류 같음)
조각 C   R1: ...TTC★AG...  (품질 10)          흐릿한 글자          → 버림
조각 D   길이 300 bp                          너무 긺 (백혈구 DNA)  → 버림
```

규칙으로 가짜의 약 90%를 먼저 버리고, 남은 것을 분류기가 가른다.

### 0.4 Fragmentia가 남기는 것: 좌표만

Fragmentia는 변이를 안 본다. 조각이 **어디서 어떻게 잘렸나**만 본다. 그래서 읽은 글자는 버리고, 좌표로 참조 유전체에서 글자를 다시 가져온다.

```
BAM의 조각        시작 1,000,000  끝 1,000,167   (읽은 글자: 버림)
양쪽 6 bp 넓힘    시작   999,994  끝 1,000,173
참조에서 가져옴   "GATCCA|ACGTTAGC......GGCATC|GATCGG"
                   바깥6   조각 167 bp           바깥6
→ 이 글자열이 모델 입력 (토큰으로 잘라 DNABERT-2에)
```

읽은 글자를 버리면 시퀀싱 오류도 같이 사라진다. 대신 변이도 사라진다.

### 0.5 한 장 요약

| | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 출발점 | 종양 변이 자리 | BAM 전체의 조각 |
| 남기는 것 | 읽은 글자, 품질, R1·R2, 길이 | 좌표 (→ 참조 글자), 길이, 끝 모양 |
| 버리는 것 | 변이 자리를 안 덮는 조각 (99.9%) | 읽은 글자 (변이·오류 모두) |
| 왜 | 오류를 가르려면 오류의 흔적이 필요 | 잘린 모양만 보니 글자는 노이즈 |

**외울 것 두 가지**
1. 무엇을 남기느냐가 모델이 볼 수 있는 세상을 정한다.
2. MRD-EDGE는 오류와 싸우니 글자를 남기고, Fragmentia는 오류를 피하려고 글자를 버린다.

## 1. 강의

### 1.1 BAM 한 줄은 조각이 아니라 리드다

[배경] BAM의 한 줄(레코드)은 리드 하나다. paired-end면 조각 하나가 R1, R2 두 줄이다. 두 줄은 이름(QNAME)이 같다 ([03 BAM 레코드](../genomics-101/03-sequencing-formats.md#sambam-record-one-line-per-read-bam-레코드-한-줄--리드-하나)).

조각 단위로 일하려면 두 줄을 조각 하나로 묶어야 한다. 필요한 필드는 다섯 개다.
- **FLAG**: proper pair인가, R1인가 R2인가, 중복인가, secondary·supplementary인가 ([03 SAM FLAG](../genomics-101/03-sequencing-formats.md#sam-flag-상태-비트)).
- **POS와 TLEN**: 왼쪽 리드 시작이 조각 시작, 시작 + TLEN이 조각 끝 ([03 조각 좌표](../genomics-101/03-sequencing-formats.md#fragment-coordinates-from-a-read-pair-리드-쌍에서-조각-좌표-얻기)).
- **MAPQ**: 위치 신뢰도 ([03 MAPQ](../genomics-101/03-sequencing-formats.md#mapq-mapping-quality-정렬-신뢰도)).
- **CIGAR**: 어느 글자가 실제로 참조에 붙었나. soft clip된 끝은 믿지 않는다 ([03 CIGAR](../genomics-101/03-sequencing-formats.md#cigar-and-soft-clipping-cigar와-soft-clip)).
- **SEQ, QUAL**: 읽은 염기와 염기 품질 ([05 Base quality](../genomics-101/05-sequencing-errors.md#base-quality-phred-score-염기-품질)).

**좌표계 주의**. pysam은 0부터 세고 끝을 포함하지 않는다(Python 슬라이스와 같다). VCF와 SAM 텍스트는 1부터 센다. VCF의 변이 위치를 pysam에 넣을 때 1을 빼야 한다. 한 칸 어긋나면 변이 위치의 염기가 옆 글자가 된다.

### 1.2 공통 앞단, 갈라지는 지점

두 논문 모두 BAM까지는 표준 파이프라인이다 [논문 Methods].

| 단계 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 정렬 | BWA-MEM, GRCh38 | GRCh37 (정렬기는 본문에 "uniform bioinformatics pipeline"으로만 씀) |
| 중복 | NovoSort MarkDuplicates (표시) | 중복 제거 + UMI consensus (패널), PCR-free (ULP-WGS) |
| 기타 | 어댑터 트리밍 Skewer, GATK 등 | 품질 필터, local realignment |

BAM 다음부터 완전히 갈라진다. MRD-EDGE는 **위치에서 출발**하고(종양 변이 목록의 각 위치로 가서 리드를 모은다), Fragmentia는 **조각에서 출발**한다(BAM 전체를 훑어 조각을 모두 모은다).

### 1.3 MRD-EDGE: 변이 위치에서 리드를 모은다

[논문 Methods] 단계별로 보면 이렇다.

| # | 단계 | 내용 | 왜 |
|---|---|---|---|
| 1 | 후보 위치 | 종양 SNV 목록과 위치·치환이 같은 혈장 위치 (plasma-only는 혈장 전체의 후보 변이) | tumor-informed의 핵심 |
| 2 | 리드 추출 | pysam(v0.15.2)으로 변이를 담은 alignment 추출. 리드가 유일하게 정렬되고, 변이가 리드의 정렬된 부분에 있고, 그 자리에 clip·soft mask가 없어야 함 | 정렬 오류 제거 |
| 3 | 품질 필터 | base quality < 25 제거. insert size 40–240 bp 밖 제거 | 시퀀싱 오류, genomic DNA 오염 |
| 4 | 생식세포 필터 | 혈장 VAF > 0.2 제거 (ichorCNA TF > 0.2면 예외). gnomAD 빈도 > 1/100 제거 | 놓친 생식세포 변이 |
| 5 | blacklist | 단순 반복, 센트로미어, 혈장·종양 반복 인공물 위치 | 늘 문제 되는 자리 |
| 6 | R1·R2 일치 | plasma-only는 겹치는 R1·R2 둘 다 변이여야 함. tumor-informed는 R1 또는 R2 | 한쪽만의 변이는 오류일 가능성이 큼 |
| 7 | 인코딩 | 조각 하나 → 18×240 텐서 (참조 vs R1·R2 one-hot, 길이·위치, 변이 위치 표시). 겹치지 않는 구간은 0.2로 채움 | Day 6 |
| 8 | regional 피처 | 조각 주변 창에서 복제 시점, ChromHMM 염색질 상태, DNase·ATAC, Hi-C, PCAWG 변이 밀도, 대조군 오류 밀도 등. 0–1로 정규화 | Day 7 |

필터 3~6을 합치면 인공물의 약 90%가 사라진다 (Results 1소절). 남은 10%를 분류기가 가른다 ([05 변이 조각 필터](../genomics-101/05-sequencing-errors.md#filters-for-variant-fragments-변이-조각-필터)).

[해석] **무엇을 남겼나**. 리드의 실제 염기(SEQ), 염기 품질, R1·R2 각각의 서열, 변이가 리드 안 어디에 있는지(PIR), 조각 길이. 즉 "시퀀서가 이 글자를 어떻게 읽었나"의 흔적을 모두 남긴다. 오류를 가려야 하니 오류의 흔적이 곧 피처다.

[해석] **무엇을 버렸나**. 종양 변이 위치를 덮지 않는 조각 전부(SNV 쪽). 30x WGS의 조각 약 3×10⁸개 중, 변이 위치 1만 곳을 덮는 조각은 약 1만 × 30 = 30만 개, 즉 0.1%다. 나머지 99.9%는 CNV 분석(구간별 개수, BAF, 길이 엔트로피)에서만 쓰인다.

### 1.4 Fragmentia-AI: 모든 조각의 좌표만 남긴다

[논문 Methods "Sample processing for modeling"]

| # | 단계 | 내용 | 왜 |
|---|---|---|---|
| 1 | 리드 필터 | MAPQ ≥30 paired-end 리드 | 위치가 확실한 조각만 |
| 2 | 조각 좌표 | 조각 시작·끝 좌표 계산 | 조각 = instance |
| 3 | blacklist | 저복잡도 구간, 알려진 반복 서열 제거 | 위치가 애매한 구간 |
| 4 | 좌표 확장 | 시작 6 bp 앞, 끝 6 bp 뒤로 넓힘 | 절단점 양쪽 문맥(breakpoint motif)을 보게 함 |
| 5 | 참조 서열 | 확장 좌표로 GRCh37에서 "변이 없는" 서열을 가져옴 | 입력 = 참조 서열 |
| 6 | 길이 | ≤250 bp만 남김 | 단일 뉴클레오솜 근처 조각 |
| 7 | 샘플링 | 학습: epoch마다 샘플당 3,000개 무작위 (SPS). 추론: 128,000개 | Day 9 |
| 8 | 토큰화 | BPE → DNABERT-2 | Day 6, 8 |

[해석] **무엇을 남겼나**. 조각의 위치(어느 염색체 어디), 길이, 양 끝과 그 바깥 6 bp의 참조 서열. 조각 안쪽 서열도 참조에서 오니, 결국 **"어디서 어떻게 잘렸나"**만 남는다.

[해석] **무엇을 버렸나**. 읽은 염기 전부(변이와 오류 모두), 염기 품질, R1·R2 구분, MAPQ < 30 조각(반복 구간), 250 bp 넘는 조각(두 뉴클레오솜 이상 조각, 일부 genomic DNA). 그리고 샘플링에서 조각의 약 99%(패널 1,200만 개 중 128,000개).

**모호한 점 하나**. "Reference fragments of ≤250 bp"가 ±6 bp 확장 전 길이인지 후 길이인지 본문으로는 알 수 없다 (`확인 필요`, 코드 저장소). 확장 후라면 원래 조각 기준 ≤238 bp가 된다. 167 bp 봉우리에서는 차이가 작지만 긴 조각 꼬리가 조금 달라진다.

### 1.5 버린 것과 남긴 것, 한 표로

| 정보 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 읽은 염기 (변이·오류) | **남김** (핵심) | 버림 (참조로 대체) |
| 염기 품질, PIR, edit distance | 남김 | 버림 |
| R1·R2 구분 | 남김 (텐서에 따로, 일치 검사) | 버림 |
| 조각 길이 | 남김 (텐서 + CNV 엔트로피) | 남김 (서열 길이에 암묵적으로) |
| 조각 끝 서열 | 일부 (텐서 안 서열) | **남김** (±6 bp 확장으로 강조) |
| 조각 위치 | 변이 위치 주변의 regional 피처로 | 참조 서열 내용으로 암묵적으로 |
| 변이 위치를 안 덮는 조각 | SNV 쪽은 버림 (CNV 쪽은 씀) | **남김** (전부 후보) |
| 반복 구간 조각 | blacklist로 일부 버림 | MAPQ ≥30 + blacklist로 버림 |
| 조각 수 | 변이 위치를 덮는 것만 (약 0.1%) | 무작위 3,000 / 128,000개 |

### 1.6 ML 관점: 전처리가 문제를 정한다

[해석] 네 가지를 짚는다.

1. **입력에서 오류를 지우면 오류에 강해지지만, 신호도 지운다.** Fragmentia는 참조 서열을 써서 시퀀싱 오류·플랫폼별 염기 편향이 입력에 들어올 길을 막았다. 패널로 학습해 ULP-WGS로 옮길 수 있었던 이유 중 하나로 보인다. 대가로 변이라는 가장 강한 신호를 포기했다.
2. **필터는 분포를 바꾼다.** MAPQ ≥30은 반복 구간 조각을 빼고, ≤250 bp는 긴 조각을 뺀다. ctDNA는 짧은 쪽에 몰려 있으니(Day 2), 긴 조각을 빼면 양성 비율이 아주 조금 올라간다. 필터는 학습과 추론에서 똑같아야 한다. 하나라도 다르면 train/serve skew가 된다.
3. **규칙 필터와 학습 모델의 분업.** MRD-EDGE는 규칙으로 쉬운 90%를 먼저 지우고, 어려운 10%를 분류기에 맡긴다. 분류기의 학습 분포는 "필터를 통과한 조각"이다. 필터를 바꾸면 분류기를 다시 학습해야 한다.
4. **누수 지점.** MRD-EDGE의 반복 인공물 blacklist와 오류 밀도 피처는 대조군 혈장에서 만든다. 같은 대조군으로 평가하면 누수다. 논문은 학습에 쓴 대조군 혈장을 임상 분석에 쓰지 않았다고 쓴다 (Methods). Fragmentia는 blacklist가 외부 표준이라 이 위험은 작다. 대신 GC·길이 같은 실험 배치 효과가 조각 모양에 그대로 남는다 (Day 12).

## 2. 나란히 보기

| | MRD-EDGE (Nat Med 2024) | Fragmentia-AI (Cell Rep Med 2026) |
|---|---|---|
| 읽을 곳 | Methods: preprocessing, "SNV fragment extraction" 부분, filters, tensor, regional features | STAR Methods "Sample processing for modeling" |
| 출발점 | 위치 (종양 변이 목록) | 조각 (BAM 전체) |
| 핵심 필터 [논문] | 유일 정렬 + 정렬된 부분, BQ ≥25, insert 40–240 bp, VAF ≤0.2, gnomAD ≤1%, blacklist, R1·R2 일치 | MAPQ ≥30, blacklist, ≤250 bp |
| 모델 입력 [논문] | 18×240 텐서 (읽은 염기 포함) + regional 피처 | ±6 bp 확장 좌표의 참조 서열 (GRCh37) → BPE |
| 핵심 숫자 [논문] | 필터로 인공물 약 90% 제거 | 학습 3,000 / 추론 128,000 조각 |
| 도구 [논문] | pysam 0.15.2, samtools, Keras 2.3.0, TensorFlow 1.14.0 | DNABERT-2, LoRA (전처리 도구 이름은 본문에 없음) |

## 3. 문제와 답

**Q1. FLAG 99와 147은 무엇인가? 조각을 한 번만 세려면 둘 중 무엇을 고르나?**
A. 99 = paired, proper pair, 짝이 역방향, R1. 147 = paired, proper pair, 자신이 역방향, R2. 조각을 한 번만 세려면 TLEN > 0인 쪽(왼쪽 리드)만 본다. 보통 99 쪽이지만, 조각 방향에 따라 R2가 왼쪽일 수도 있으니 FLAG가 아니라 TLEN 부호로 고른다.

**Q2. VCF에 chr1:1,000,000 G>C가 있다. pysam pileup에서 어느 위치를 보나?**
A. 0-based로 999,999다. `bam.pileup("chr1", 999999, 1000000, truncate=True)`.

**Q3. MRD-EDGE가 insert size 240 bp 넘는 조각을 버리는 이유는?**
A. 논문은 genomic DNA 오염을 줄이려고라고 쓴다. 채혈 후 백혈구가 깨지면 긴 DNA가 섞인다. 이 DNA는 정상 세포에서 왔으니 TF를 희석하고, 오류 조각만 늘린다. ctDNA는 짧은 쪽에 몰려 있으니 긴 조각을 버려도 신호 손실이 작다.

**Q4. plasma-only 모드는 R1·R2 일치를 필수로 하고, tumor-informed는 R1 또는 R2만 있어도 된다. 왜 다르게 하나?**
A. [해석] tumor-informed는 종양 조직이 "이 위치, 이 치환"을 이미 알려 준다. 사전확률이 높으니 조각 하나도 아깝다. plasma-only는 그런 사전 정보가 없어 후보가 약 10⁸개이고 대부분 오류다. 더 강한 증거(두 번 독립적으로 읽혀야 함)를 요구해 precision을 지킨다.

**Q5. Fragmentia 입력은 참조 서열이다. 그러면 같은 위치에서 잘린 두 조각(한쪽은 종양, 한쪽은 정상)의 입력은 같은가?**
A. 좌표가 정확히 같으면 완전히 같다. 모델은 둘을 구분할 수 없다. Fragmentia가 쓰는 신호는 "어디서 어떻게 잘리는 조각이 많은가"라는 분포의 차이다. 조각 하나의 정체가 아니다.

**Q6. MAPQ ≥30 필터는 어떤 구간의 조각을 주로 빼나? 이 때문에 생길 수 있는 편향은?**
A. 반복 서열 구간이다. 그런 구간에 고유한 cfDNA 절단 패턴이 있다면 모델은 그것을 볼 수 없다. 또 참조 유전체 판(GRCh37 vs GRCh38)에 따라 반복 구간 정의가 달라져, 같은 BAM이라도 남는 조각 집합이 다를 수 있다 [해석].

**Q7. (ML) MRD-EDGE의 규칙 필터를 바꾸면 분류기는 그대로 써도 되나?**
A. 안 된다. 분류기의 음성 클래스는 "필터를 통과한 오류 조각"이다. 필터가 느슨해지면 분류기가 본 적 없는 오류 유형이 들어오고(분포 이동), 엄격해지면 양성도 같이 줄어 기대 변이 조각 수(Day 3)가 바뀐다. 필터와 분류기는 하나의 파이프라인으로 함께 검증해야 한다.

## 4. 결과물: pysam으로 조각 레코드 뽑기 (완성본)

두 함수를 만든다. 실제로 돌려 확인했다 (pysam 0.24.1, 아래 장난감 BAM).

- `fragmentia_records`: Fragmentia식. BAM 전체에서 조각 좌표 → ±6 bp 확장 → 참조 서열.
- `mrdedge_variant_fragments`: MRD-EDGE식. 변이 위치 pileup에서 변이를 가진 조각만, 품질·길이·R1/R2 필터.

공개 cfDNA BAM이 없으면 아래 `<details>`의 장난감 데이터로 돌린다. 실제 BAM은 `toy.bam`, `toy.fa`를 자기 파일로 바꾸면 된다 (BAM은 `.bai` 인덱스, FASTA는 `.fai` 인덱스가 필요).

```python
import random
import pysam

def fragmentia_records(bam_path, fasta_path, min_mapq=30, flank=6, max_len=250):
    """Fragmentia식 조각 레코드: 좌표 -> ±6 bp 확장 -> 참조 서열."""
    bam = pysam.AlignmentFile(bam_path)
    fa = pysam.FastaFile(fasta_path)
    for r in bam.fetch():
        # 한 쌍에서 한 번만 센다: 왼쪽 리드(TLEN > 0)만 본다
        if (r.is_unmapped or r.mate_is_unmapped or not r.is_proper_pair
                or r.is_secondary or r.is_supplementary or r.is_duplicate or r.is_qcfail):
            continue
        if r.mapping_quality < min_mapq or r.template_length <= 0:
            continue
        # 짝 리드의 MAPQ도 확인 (MQ 태그가 있을 때)
        if r.has_tag("MQ") and r.get_tag("MQ") < min_mapq:
            continue
        chrom = r.reference_name
        start = r.reference_start                 # 0-based, 포함
        end = start + r.template_length           # 0-based, 미포함 (half-open)
        s, e = max(0, start - flank), end + flank
        seq = fa.fetch(chrom, s, e).upper()
        if end - start > max_len:                 # 길이 기준은 확인 필요 (본문 7.1 참고)
            continue
        yield {"chrom": chrom, "start": start, "end": end,
               "length": end - start, "ref_seq": seq}

def mrdedge_variant_fragments(bam_path, chrom, pos, ref, alt,
                              min_bq=25, min_len=40, max_len=240, require_concordant=True):
    """MRD-EDGE식: 종양 변이 위치에서 변이를 가진 조각만 모은다."""
    bam = pysam.AlignmentFile(bam_path)
    seen = {}  # query_name -> {is_read1: base}
    for col in bam.pileup(chrom, pos, pos + 1, truncate=True, stepper="nofilter",
                          ignore_overlaps=False, min_base_quality=0):
        for pr in col.pileups:
            if pr.is_del or pr.is_refskip or pr.query_position is None:
                continue                          # 정렬된 구간 안의 염기만 (clip 제외)
            r = pr.alignment
            if r.is_duplicate or r.is_secondary or r.is_supplementary:
                continue
            base = r.query_sequence[pr.query_position]
            bq = r.query_qualities[pr.query_position]
            flen = abs(r.template_length)
            if bq < min_bq or not (min_len <= flen <= max_len):
                continue
            seen.setdefault(r.query_name, {})[r.is_read1] = (base, flen)
    out = []
    for name, obs in seen.items():
        bases = {b for b, _ in obs.values()}
        has_alt = alt in bases
        concordant = len(obs) == 2 and bases == {alt}
        if has_alt and (concordant or not require_concordant):
            out.append({"name": name, "n_reads": len(obs), "concordant": concordant,
                        "length": next(iter(obs.values()))[1]})
    return out

if __name__ == "__main__":
    recs = list(fragmentia_records("toy.bam", "toy.fa"))
    print("조각 수:", len(recs))
    print("예시:", {k: (v if k != "ref_seq" else v[:20] + "...") for k, v in recs[0].items()})
    inner = [r for r in recs if r["start"] >= 6]
    print("ref_seq 길이 = length + 12:", all(len(r["ref_seq"]) == r["length"] + 12 for r in inner))
    random.seed(1)
    bag = random.sample(recs, 50)                 # SPS: epoch마다 K개 무작위
    print("bag 크기:", len(bag))
    print("--- 변이 조각 (plasma-only처럼 R1·R2 일치 요구)")
    for f in mrdedge_variant_fragments("toy.bam", "chrT", 2500, "G", "C"): print(f)
    print("--- 변이 조각 (tumor-informed처럼 R1 또는 R2)")
    for f in mrdedge_variant_fragments("toy.bam", "chrT", 2500, "G", "C", require_concordant=False): print(f)
```

**실행 결과** (장난감 BAM: 304쌍, 그중 6쌍 중복, 약 4분의 1은 MAPQ 10, 300 bp 조각 1개)

```
조각 수: 235
예시: {'chrom': 'chrT', 'start': 0, 'end': 150, 'length': 150, 'ref_seq': 'TTAGTTGTGCCGCAGCGAAG...'}
ref_seq 길이 = length + 12: True
bag 크기: 50
--- 변이 조각 (plasma-only처럼 R1·R2 일치 요구)
{'name': 'tum2', 'n_reads': 2, 'concordant': True, 'length': 145}
{'name': 'tum1', 'n_reads': 2, 'concordant': True, 'length': 150}
--- 변이 조각 (tumor-informed처럼 R1 또는 R2)
{'name': 'tum2', 'n_reads': 2, 'concordant': True, 'length': 145}
{'name': 'tum1', 'n_reads': 2, 'concordant': True, 'length': 150}
{'name': 'err1', 'n_reads': 1, 'concordant': False, 'length': 167}
```

**읽는 법**
- 304쌍 중 235개만 남았다. 중복, MAPQ < 30, 250 bp 초과가 빠졌다.
- `ref_seq`는 조각 길이 + 12다 (양쪽 6 bp). 유전체 맨 앞(start < 6)에서는 잘린다. 실제 데이터에서는 염색체 끝 처리를 정해야 한다.
- `err1`은 R1에만 변이가 있다. 이 장난감은 리드가 100 bp라 변이 위치가 R1·R2 겹침 밖에 있어, R2로 확인할 수 없다. plasma-only 규칙(둘 다 변이)이면 버려지고, tumor-informed 규칙이면 남는다. 실제 cfDNA는 2×150 bp로 167 bp 조각을 읽으니 대부분 겹침 안에 있다.
- 300 bp 조각 `long`은 240 bp 기준에 걸려 두 함수 모두에서 빠졌다.

**실제 데이터로 옮길 때 주의** [해석]
- `pileup()`의 기본 필터(중복, 품질, 겹침 보정)를 끄고 직접 거른 이유는, 어떤 필터를 썼는지 코드에 다 보이게 하려는 것이다.
- `MQ` 태그(짝의 MAPQ)가 없는 BAM도 있다. 그러면 짝의 MAPQ를 확인하려면 두 리드를 모두 읽어 QNAME으로 묶어야 한다.
- 대용량 BAM은 `bam.fetch(chrom)`으로 염색체별로 나눠 병렬 처리한다. 조각 레코드는 Parquet 같은 열 형식으로 저장하면 길이·위치 집계가 빠르다.
- Fragmentia는 GRCh37, MRD-EDGE는 GRCh38이다. BAM의 `@SQ` 헤더로 어느 참조인지 먼저 확인한다 (`chr1` vs `1` 표기도 다르다).

<details><summary>장난감 BAM 만들기 (make_toy.py)</summary>

```python
# 실습용 가짜 참조 + BAM 만들기
import random, pysam
random.seed(0)
L = 5000
ref = "".join(random.choice("ACGT") for _ in range(L))
with open("toy.fa", "w") as f:
    f.write(">chrT\n")
    for i in range(0, L, 60): f.write(ref[i:i+60] + "\n")
pysam.faidx("toy.fa")
VAR_POS = 2500  # 0-based. 종양 변이 위치
alt = {"A":"T","C":"G","G":"C","T":"A"}[ref[VAR_POS]]
header = {"HD": {"VN": "1.6", "SO": "coordinate"}, "SQ": [{"SN": "chrT", "LN": L}]}
recs = []
def pair(name, start, flen, mapq=60, mutate=False, dup=False, err_r2=False):
    s1 = ref[start:start+100]; s2 = ref[start+flen-100:start+flen]
    if mutate:
        if start <= VAR_POS < start+100: s1 = s1[:VAR_POS-start] + alt + s1[VAR_POS-start+1:]
        o = start+flen-100
        if o <= VAR_POS < o+100 and not err_r2: s2 = s2[:VAR_POS-o] + alt + s2[VAR_POS-o+1:]
    for i, (seq, pos, mpos, flag) in enumerate([(s1, start, start+flen-100, 99), (s2, start+flen-100, start, 147)]):
        a = pysam.AlignedSegment()
        a.query_name = name; a.query_sequence = seq; a.flag = flag | (1024 if dup else 0)
        a.reference_id = 0; a.reference_start = pos; a.mapping_quality = mapq
        a.cigar = ((0, 100),); a.next_reference_id = 0; a.next_reference_start = mpos
        a.template_length = flen if i == 0 else -flen
        a.query_qualities = pysam.qualitystring_to_array("I" * 100)
        recs.append(a)
for k in range(300):
    st = random.randint(0, L-300); fl = random.choice([140, 150, 160, 167, 167, 170, 180, 200])
    pair(f"n{k}", st, fl, mapq=random.choice([60, 60, 60, 10]), dup=(k % 50 == 0))
pair("tum1", 2440, 150, mutate=True)                 # 진짜: R1·R2 모두 변이
pair("tum2", 2420, 145, mutate=True)
pair("err1", 2450, 167, mutate=True, err_r2=True)    # R1만 변이 -> 오류 의심
pair("long", 2300, 300, mutate=True)                 # 240 bp 초과
recs.sort(key=lambda a: a.reference_start)
with pysam.AlignmentFile("toy.bam", "wb", header=header) as out:
    for a in recs: out.write(a)
pysam.index("toy.bam")
print("VAR_POS", VAR_POS, "ref", ref[VAR_POS], "alt", alt)
```
</details>

## 5. 오늘 쓴 배경지식

| 개념 | 한 줄 | 정리된 곳 |
|---|---|---|
| SAM/BAM record (BAM 레코드) | 한 줄 = 리드 하나. 필수 필드 11개 | `genomics-101/03-sequencing-formats.md` |
| SAM FLAG (상태 비트) | proper pair, R1/R2, 중복, secondary 등 | `genomics-101/03-sequencing-formats.md` |
| CIGAR, soft clip | 글자별 정렬 상태. clip된 끝은 믿지 않음 | `genomics-101/03-sequencing-formats.md` |
| Fragment coordinates, TLEN (조각 좌표) | 왼쪽 리드 시작 + TLEN. 0-based half-open | `genomics-101/03-sequencing-formats.md` |
| Pileup (파일업) | 한 위치를 덮는 리드의 염기 모음 | `genomics-101/03-sequencing-formats.md` |
| Base quality, Phred (염기 품질) | Q25 ≈ 1/316 | `genomics-101/05-sequencing-errors.md` |
| Filters for variant fragments, blacklist, gnomAD (변이 조각 필터) | 규칙으로 인공물 약 90% 제거 | `genomics-101/05-sequencing-errors.md` |

## 6. 마지막 퀴즈

오늘 3문항 + Day 3 복습 1문항 + 다시 보는 문항 1개 (Day 3 퀴즈에서 틀린 것). 먼저 답해 보고 펼친다.

1. MRD-EDGE는 리드의 실제 염기와 품질을 남기고, Fragmentia는 버린다. 각자 그 선택이 왜 필요했나?
<details><summary>답</summary>

MRD-EDGE는 진짜 변이 조각과 시퀀싱 오류를 가르는 것이 목적이라, 오류의 흔적(염기 품질, R1·R2 불일치, 리드 안 위치)이 곧 피처다. Fragmentia는 변이를 안 쓰고 조각이 잘린 방식만 보려 하므로, 읽은 염기는 오류·플랫폼 편향을 들여올 뿐이다. 참조 서열로 바꿔 그 길을 막았다.
</details>

2. (ML) 규칙 필터(MRD-EDGE의 BQ, insert size, R1·R2 일치 등)를 바꿀 때 분류기를 다시 학습해야 하는 이유는?
<details><summary>답</summary>

분류기의 학습 분포가 "필터를 통과한 조각"이기 때문이다. 필터를 바꾸면 입력 분포가 바뀐다(분포 이동, train/serve skew). 양성 조각 수도 바뀌어 검출 한계가 달라진다.
</details>

3. pysam에서 조각을 한 번씩만 세려면 어떤 리드를 고르나? 조각 길이는 어디서 얻나?
<details><summary>답</summary>

proper pair이고 중복·secondary·supplementary가 아닌 리드 중 TLEN > 0인 리드(왼쪽 리드). 조각 길이는 TLEN, 좌표는 `reference_start`부터 `reference_start + TLEN`까지 (0-based half-open).
</details>

4. (Day 3 복습) 혈장 cfDNA 10 ng에서 위치당 서로 다른 조각은 최대 몇 개이고, 패널을 30,000x로 읽으면 나머지 리드는 무엇인가?
<details><summary>답</summary>

10,000 pg / 3.3 pg ≈ 3,000 GE, 즉 위치당 약 3,000개. 30,000x의 나머지는 같은 분자의 PCR 복사본이다. UMI로 묶어 합의 서열을 만들 때 오류를 줄이는 데 쓰인다.
</details>

5. (다시 보기, Day 3 퀴즈 3·4번) "TF 10⁻⁵에서 MRD-EDGE 기대 변이 조각 약 1.5개"의 계산식을 쓰고, 숫자마다 어떤 가정인지 말하라. 그리고 변이 신호와 모양 신호를 두 축(증거력, 조각 수)으로 비교하라.
<details><summary>답</summary>

1만 × 30 × 10⁻⁵ × ½ ≈ 1.5. 1만 = 종양 SNV 자리 수 (예시, 논문은 "수천"). 30 = 자리당 서로 다른 조각 수 (30x ≪ GE 약 3,000이라 리드가 모두 다른 분자). ½ = 이형접합. 숨은 가정: 필터·분류기가 진짜 조각을 버리지 않음. 변이 = 증거력 강함·조각 수 적음. 모양 = 증거력 약함·조각 수 많음.
</details>
