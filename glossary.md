# 용어집

정의는 짧게, ML 비유는 이해를 돕는 근사치입니다. 처음 나온 곳은 노트 경로나 논문 이름입니다.

## 기본

| Term (용어) | 한 줄 정의 | ML 비유 | 처음 나온 곳 |
|---|---|---|---|
| DNA | A, C, G, T 네 글자로 된 이중 나선 분자. 유전 정보를 담음 | 4글자 알파벳 문자열 | 기본 |
| Base pair, bp (염기쌍) | DNA 길이 단위. 사람 유전체는 약 30억 bp | 문자 수 | 기본 |
| Reference genome, hg38 (참조 유전체) | 표준으로 쓰는 사람 유전체 서열 | 기준 스키마, diff의 기준 버전 | 기본 |
| Reference sequence vs read sequence (참조 서열 vs 읽은 서열) | 조각 좌표로 참조에서 잘라 온 서열 vs 시퀀서가 실제로 읽은 서열. 차이가 변이·오류 | 기준값 조회 vs 관측값 | Day 2 질답, Fragmentia-AI Methods |
| Gene vs genome (유전자 vs 유전체) | 유전자는 기능 단위 구간(약 2만 개), 유전체는 30억 bp 전체 | | Day 2 질답 |
| Chromosome (염색체) | 유전체를 나눠 담은 큰 덩어리. 사람은 23쌍 | 샤드 | 기본 |
| Haploid / diploid (반수체 / 이배체) | 염색체 23개 한 벌(약 31억 bp, 약 3.3 pg) / 두 벌(몸 세포, 약 6.6 pg) | | Day 3 질답 |
| ng, pg (나노그램, 피코그램) | 10⁻⁹ g, 10⁻¹² g. 1 ng = 1,000 pg. cfDNA 양의 단위 | | Day 3 질답 |
| Nucleus (세포핵) | 세포 안에서 DNA 대부분을 보관하는 공간 | 스토리지 | Day 1, 질답 |
| Homologous chromosomes (상동염색체) | 같은 번호의 염색체 두 개. 하나는 엄마, 하나는 아빠 유래 | 같은 스키마의 테이블 두 벌 | Day 1, 질답 |
| Allele (대립유전자) | 같은 위치에 있는 서로 다른 버전 | 같은 키의 다른 값 | Day 1, 질답 |
| Heterozygous / homozygous (이형접합 / 동형접합) | 한 위치에서 두 판의 염기가 다름 / 같음 | 레플리카 값 불일치 / 일치 | Day 1, 질답 |
| Karyotype (핵형) | 한 사람의 염색체 전체를 번호대로 늘어놓은 것 | 샤드 목록 | Day 1, 질답 |
| Nucleosome (뉴클레오솜) | DNA 약 147 bp가 히스톤 단백질에 감긴 단위. cfDNA 약 167 bp의 원인 | 저장 블록 단위 | Day 1, 질답 |
| Haplotype / phasing (하플로타입 / 위상 결정) | 한 판(엄마 또는 아빠) 위 염기 조합 / 변이를 판별로 나눠 잇는 작업 | 레코드를 출처별로 다시 묶기 | Day 1, 질답 |
| Liftover (좌표 변환) | 참조 유전체 판 사이(GRCh37 ↔ GRCh38) 좌표 변환 | 스키마 마이그레이션 | Day 1, 질답 |
| Somatic mutation (체세포 변이) | 태어난 후 특정 세포에서 생긴 변이. 암의 원인 | 일부 레코드에만 생긴 데이터 오염 | 기본 |
| Germline variant (생식세포 변이) | 부모에게 물려받아 모든 세포에 있는 변이 | 모든 레코드에 공통인 값, 배경 | 기본 |

## 시퀀싱과 데이터

| Term (용어) | 한 줄 정의 | ML 비유 | 처음 나온 곳 |
|---|---|---|---|
| Sequencing, NGS (시퀀싱) | DNA를 잘게 읽어 짧은 문자열(리드)로 만드는 기술 | 원본을 샘플링해 읽는 노이즈 있는 센서 | 기본 |
| Read (리드) | 시퀀서가 읽어 낸 짧은 서열 하나 (보통 150 bp) | 관측 샘플 하나 | 기본 |
| Alignment (정렬) | 리드가 참조 유전체의 어디에서 왔는지 찾는 과정 | 문자열 검색, 조인 키 찾기 | 기본 |
| Library prep (라이브러리 준비) | 조각 양 끝에 어댑터(와 UMI)를 붙여 시퀀서가 읽게 만드는 과정 | 입력 직렬화, 헤더 붙이기 | Day 1, 질답 |
| SBS, sequencing by synthesis (합성하며 읽기) | 형광 표지 염기 네 종류를 함께 넣고, 사이클마다 한 글자씩 색으로 읽는 Illumina 방식 | 병렬 OCR | Day 1, 질답 |
| Paired-end, R1/R2 (양 끝 읽기) | 한 조각을 양 끝에서 한 번씩 읽어 리드 두 개를 얻음 | 같은 샘플의 독립 관측 두 개 | Day 1, 질답 |
| MAPQ, mapping quality (정렬 신뢰도) | 리드 위치가 틀렸을 확률의 −10 log10. 30이면 1/1,000. 0이면 위치를 정할 수 없음 | 검색 결과의 confidence | Day 1, 질답 |
| FASTA | 서열만 담는 포맷. 참조 유전체에 씀 | 기준 테이블 | Day 1, 질답 |
| FASTQ | 리드 서열 + 글자별 품질 점수. 시퀀서 출력 | 원시 이벤트 로그 | Day 1, 질답 |
| VCF | 위치별 변이 목록 | diff 리포트 | Day 1, 질답 |
| Variant calling (변이 호출) | 정렬된 리드에서 참조와 다른 위치를 찾아내는 과정 | 위치별 노이즈 vs 신호 분류 | Day 1, 질답 |
| BAM | 정렬된 리드를 저장하는 바이너리 파일 형식 | 위치로 인덱싱된 컬럼 저장소 | 14일 가이드 Day 5 |
| Depth / coverage, 30x (깊이) | 한 위치를 평균 몇 개의 리드가 덮는지 | 위치당 샘플 수 | MRD-EDGE |
| WGS, whole-genome sequencing (전장 유전체 시퀀싱) | 전장 유전체 시퀀싱. 유전체 전체를 읽음 | 전수 스캔 | MRD-EDGE |
| Targeted panel (표적 패널) | 정해진 유전자만 골라 깊게 읽음 | 일부 컬럼만 깊게 인덱싱 | Fragmentia-AI |
| ULP-WGS, ultra-low-pass WGS (초저심도 WGS) | 초저심도 WGS (약 0.1x). 넓고 아주 얕게 읽음 | 전체를 아주 희박하게 샘플링 | Fragmentia-AI |
| Low-pass WGS (저심도 WGS) | 유전체 전체를 약 0.5~5x로 얕게 읽음 | 전체를 희박하게 샘플링 | Day 2 질답 |
| WES, whole-exome sequencing (전장 엑솜 시퀀싱) | 단백질을 만드는 부분(유전체의 약 1~2%)만 깊게 읽음 | 일부 컬럼만 전수 | Day 2 질답 |
| Exome / exon (엑솜 / 엑손) | 유전자 중 단백질 설계도로 남는 부분(엑손)과 그 전체(엑솜). 유전체의 약 1~2% | | Day 2 질답 |
| BED file (BED 파일) | 표적 구간을 참조 좌표로 적은 목록 (염색체, 시작, 끝) | 쿼리할 키 범위 목록 | Day 2 질답 |
| CGP, comprehensive genomic profiling (포괄적 유전체 프로파일링) | 수백 개 암 유전자를 담은 큰 표적 패널. 치료 약 선택용 | | Day 2 질답 |
| PCR, polymerase chain reaction (중합효소 연쇄 반응) | 가열·식힘·합성 사이클로 DNA를 2배씩 복사. 중복·복사 오류·GC 편향의 원인 | 행 복제 + 노이즈 주입 | Day 3 질답 |
| PCR duplicate (PCR 중복) | 같은 분자가 PCR로 복사되어 여러 리드로 읽힌 것. 제거 대상 | 재시도로 중복 적재된 레코드 | Day 2 질답 |
| UMI, unique molecular identifier (분자 바코드) | 복사 전 분자마다 붙이는 무작위 바코드. 중복 판별과 오류 보정에 씀 | 원본 레코드 ID | Day 2 질답 |
| Base quality (염기 품질) | 시퀀서가 각 글자에 매긴 신뢰도 점수 | 관측별 confidence | MRD-EDGE |
| Sequencing error (시퀀싱 오류) | 시퀀서나 실험 과정이 만든 가짜 변이 | 라벨 노이즈, 센서 노이즈 | MRD-EDGE |
| Genome equivalent, GE (게놈 당량) | cfDNA 질량 / 3.3 pg. 한 위치를 덮는 서로 다른 분자 수의 상한. 10 ng ≈ 3,000 GE | 모집단 크기 N | Day 3 |
| Raw depth vs unique depth (원시 깊이 vs 고유 깊이) | 위치를 덮는 리드 수 vs 중복을 합친 뒤 서로 다른 분자 수. 고유 깊이 ≤ GE | 로그 줄 수 vs 고유 이벤트 수 | Day 3 |
| Library complexity (라이브러리 복잡도) | 라이브러리 속 서로 다른 분자 수. 바닥나면 더 읽어도 중복만 늘어남 | 데이터셋의 고유 샘플 수 | Day 3 |
| Insert size / TLEN (조각 길이) | paired-end 두 리드 바깥 끝 사이 거리 = 조각 길이. BAM의 TLEN 필드 (부호 있음) | | Day 4 |
| SAM FLAG (상태 비트) | paired, proper pair, R1/R2, 중복, secondary 등을 담은 비트 필드 | 상태 비트마스크 | Day 4 |
| Proper pair (정상 짝) | 두 리드가 예상 방향과 거리로 정렬된 쌍 | 무결성 검사 통과 레코드 | Day 4 |
| CIGAR / soft clip (정렬 모양 / 끝 잘림) | 리드 글자별 정렬 상태 문자열. S는 참조에 안 붙은 끝 부분 | 정렬 diff 요약 | Day 4 |
| 0-based half-open (0부터, 끝 미포함 좌표) | pysam·BED 좌표계. SAM 텍스트 POS는 1-based | Python 슬라이스 | Day 4 |
| Pileup (파일업) | 한 위치를 덮는 모든 리드의 염기를 모은 것 | 키 하나로 group-by | Day 4 |
| Phred score (Phred 점수) | 오류 확률의 −10 log10. Q30 = 1/1,000 | log-scale confidence | Day 4 |
| Blacklist (블랙리스트) | 분석에서 빼는 문제 구간 좌표 목록 (반복 서열, 센트로미어, 반복 인공물) | 고정 마스크 | Day 4 |
| gnomAD | 수십만 명의 생식세포 변이 빈도 데이터베이스. 흔한 변이 거르기에 씀 | 외부 참조 테이블 | Day 4, MRD-EDGE Methods |

## 액체생검

| Term (용어) | 한 줄 정의 | ML 비유 | 처음 나온 곳 |
|---|---|---|---|
| cfDNA, cell-free DNA (세포 유리 DNA) | 혈액에 떠다니는 세포 밖 DNA 조각. 주로 죽은 혈액세포에서 나옴 | 여러 소스가 섞인 로그 스트림 | 두 논문 |
| ctDNA, circulating tumor DNA (순환 종양 DNA) | cfDNA 중 종양세포에서 나온 부분 | 스트림 속 희귀 이벤트 | 두 논문 |
| Liquid biopsy (액체생검) | 조직 대신 혈액으로 암을 검사 | 직접 조회 대신 로그로 추론 | 기본 |
| Fragment (조각) | cfDNA 분자 하나. 보통 약 167 bp | 시퀀스 하나, MIL의 instance | 두 논문 |
| Fragmentomics (조각체학) | 조각의 길이, 끝 서열, 위치 패턴을 분석하는 분야 | 내용 대신 메타데이터로 하는 feature engineering | 두 논문 |
| Tumor fraction, TF (종양 분율) | cfDNA 중 ctDNA의 비율 | 양성 클래스 비율 | MRD-EDGE |
| Fragmentome (조각체) | 한 샘플의 조각 길이·끝 서열·위치 패턴 전체 | 메타데이터 분포 | Day 2, Fragmentia-AI Introduction |
| End motif (끝 서열) | 조각 양 끝 몇 염기의 서열. 잘린 방식의 흔적 | 경계 토큰 | Day 2, Fragmentia-AI Introduction |
| Breakpoint motif (절단점 모티프) | 조각이 잘린 자리 안팎 몇 글자. Fragmentia는 양쪽 6 bp를 참조에서 덧붙여 봄 | 경계 양쪽 문맥 토큰 | Day 2 질답, Fragmentia-AI Methods |
| 5′ / 3′ end (5′ 끝 / 3′ 끝) | DNA 가닥의 시작 쪽 / 끝 쪽. 서열은 5′→3′로 씀 | 문자열 index 0 / −1 | Day 2 질답 |
| IUPAC code (IUPAC 염기 코드) | 여러 글자 중 하나를 뜻하는 문자. R = A/G, Y = C/T, N = 아무거나 | 정규식 문자 클래스 | Day 2 질답, Fragmentia-AI Fig 6G |
| Fragment length entropy (조각 길이 엔트로피) | 구간 안 조각 길이 분포의 퍼짐. ctDNA가 섞이면 높아짐 | 분산 피처 | Day 2, MRD-EDGE Fig 2d |
| GC content (GC 함량) | 서열 중 G·C 비율. 생물학 신호이자 실험 편향 | 교란 변수 | Day 2, Fragmentia-AI Fig 6B |
| ctDNA enrichment, digital (디지털 ctDNA 농축) | 모델 점수로 ctDNA일 가능성이 높은 조각만 골라내는 것 | MIL instance retrieval | Day 2 질답, Fragmentia-AI Methods |
| DNA methylation (DNA 메틸화) | C 위에 붙는 화학 표지(CH₃). 글자는 그대로, 유전자 켜고 끄기에 관여. 조직·암마다 패턴이 다름. 일반 시퀀싱으로는 안 읽힘 | 세포 종류별 feature flag 설정 | Day 2, Fragmentia-AI Introduction |
| Methylation atlas (메틸화 아틀라스) | 조직별로 어느 CpG 좌표가 메틸화돼 있는지 모은 참조 프로필 | 클래스별 피처 프로필 | Day 2 질답 |

## 변이와 신호

| Term (용어) | 한 줄 정의 | ML 비유 | 처음 나온 곳 |
|---|---|---|---|
| SNV, single nucleotide variant (단일 염기 변이) | 한 글자가 바뀐 변이 | 한 문자 치환 | MRD-EDGE |
| SNP, single nucleotide polymorphism (단일 염기 다형성) | SNV 중 인구 집단에서 흔한 생식세포 차이. 암에 새로 생긴 변이는 SNP라 부르지 않음 | 흔한 값 vs 희귀 이벤트 | Day 1, 질답 |
| CNV, copy number variant (복제수 변이) | 유전체 구간의 복제 수가 늘거나 줄어든 변이 | 구간별 카운트 이상치 | MRD-EDGE |
| Aneuploidy (이수성) | 염색체나 큰 구간의 복제 수가 비정상인 상태. 암에 흔함 | 넓은 구간 카운트의 기대값 이동 | Day 2, MRD-EDGE Abstract |
| Copy-neutral LOH, cnLOH (복제수 중립 이형접합성 소실) | 복제 수는 2개 그대로인데 한쪽 판만 두 벌 남은 상태. depth로는 안 보이고 BAF로만 보임 | 카운트는 같고 비율만 바뀐 경우 | Day 2, MRD-EDGE Fig 2c |
| CHIP, clonal hematopoiesis (클론성 조혈) | 나이 들며 혈액세포에 생긴 체세포 변이. 혈장에서 종양 변이로 오인될 수 있음 | 진짜처럼 보이는 오양성 소스 | Day 2, 배경 |
| VAF, variant allele frequency (변이 대립유전자 빈도) | 한 위치의 리드 중 변이를 가진 리드 비율 | 위치별 양성 비율 | 두 논문 |
| VAF ≈ TF/2 | 이형접합 종양 변이는 ctDNA 조각의 절반에만 있어 혈장 VAF는 대략 TF의 절반 | 양성 instance 중 표지된 비율 | Day 3 |
| B-allele frequency, BAF (B 대립유전자 빈도) | 이형접합 위치에서 한쪽 대립유전자의 비율 | 두 클래스의 균형 지표 | MRD-EDGE |
| Trinucleotide context (삼염기 문맥) | 변이 앞뒤 한 글자를 포함한 3글자 문맥 | 주변 토큰 문맥 피처 | MRD-EDGE |
| Mutational signature (변이 시그니처) | 원인(흡연, 자외선 등)별로 나타나는 변이 패턴 | 생성 과정의 지문 | MRD-EDGE |
| Replication timing (복제 시점) | 세포 분열 때 그 구간이 복제되는 순서. 변이 빈도와 관련 | 위치별 사전 확률 | MRD-EDGE |

## 임상과 연구 설계

| Term (용어) | 한 줄 정의 | ML 비유 | 처음 나온 곳 |
|---|---|---|---|
| MRD, minimal residual disease (미세잔존질환) | 치료 후 남아 있는 아주 적은 암세포. 재발의 원인 | 극단적 불균형 이상 탐지 | 두 논문 |
| Tumor-informed (종양 정보 기반) | 환자의 종양 조직을 먼저 시퀀싱해 찾은 변이를 혈액에서 추적 | 환자별 prior가 있는 탐지 | MRD-EDGE |
| Tumor-naive / plasma-only (혈장 단독) | 종양 조직 없이 혈액만으로 판단 | prior 없는 일반 분류기 | 두 논문 |
| Sensitivity / specificity (민감도 / 특이도) | 진짜 환자를 맞히는 비율 / 정상인을 맞히는 비율 | recall / TNR | 두 논문 |
| Threshold at fixed specificity (고정 특이도 임계값) | 대조군에서 특이도가 95% 등이 되도록 연속 점수를 자르는 기준 | operating point | Day 1, 두 논문 |
| Error suppression (오류 억제) | 시퀀싱 오류의 특징을 배워 가짜 변이를 걸러냄 | 노이즈 클래스 모델링, precision 올리기 | Day 1, MRD-EDGE Intro |
| Signal enrichment (신호 강화) | 진짜 ctDNA 변이의 특징까지 배워 신호를 키움 | 양성 클래스 모델링, 판별 피처 추가 | Day 1, MRD-EDGE Intro |
| MRDetect | MRD-EDGE의 전작. 혈장 WGS 변이 합산 + SVM 오류 억제 | 이전 버전 베이스라인 | Day 1, MRD-EDGE Intro |
| Mutation-dependent / -independent (변이 의존 / 비의존) | 변이를 가진 조각만 쓰나, 조각 구조로 모든 조각을 쓰나 | 라벨 붙은 소수 instance vs 라벨 없는 전체 instance | Day 1, Fragmentia-AI Fig 1A |
| Adjuvant / neoadjuvant (보조 / 선행 치료) | 수술 후 재발을 막는 보조 치료 / 수술 전 종양을 줄이는 치료 | (임상 맥락) | Day 1, MRD-EDGE Abstract |
| ICI, immune checkpoint inhibitor (면역관문억제제) | 면역세포의 브레이크를 풀어 암을 공격하게 하는 면역항암제 | (임상 맥락) | Day 1, MRD-EDGE Abstract |
| DRAGEN MRD | Illumina의 tumor-informed WGS MRD 분석 도구. 통계적 노이즈 모델 | 규칙/통계 기반 베이스라인 | 14일 가이드 |

## 모델

| Term (용어) | 한 줄 정의 | 처음 나온 곳 |
|---|---|---|
| MIL, multiple-instance learning (다중 인스턴스 학습) | 라벨이 bag(환자) 단위로만 있고 instance(조각) 라벨은 없는 학습 | Day 1, Fragmentia-AI Intro |
| SPS, stochastic pool sampling (확률적 풀 샘플링) | epoch마다 샘플당 조각을 새로 무작위 추출하는 증강 (학습 시 3,000개) | Day 1, Fragmentia-AI Intro |
| DNABERT-2 | DNA 서열용 사전학습 트랜스포머. BPE 토크나이저 사용 | Fragmentia-AI 림프종 |
