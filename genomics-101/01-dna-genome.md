# 01. DNA, Genome, Reference Genome (DNA와 유전체, 참조 유전체)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Cell → Nucleus → Chromosome → DNA → Base pair (세포 → 핵 → 염색체 → DNA → 염기쌍)

- **한 줄**: 세포(cell) 안의 핵(nucleus)에 염색체(chromosome)가 있다. 염색체 하나는 긴 DNA 분자 하나가 단백질에 감겨 압축된 것이다. DNA는 염기쌍(base pair, bp)이 이어진 이중 나선이다.
- **조금 더**: 염색체를 실타래로 보면 DNA는 실, 감는 실패는 히스톤 단백질이다. DNA가 히스톤에 감긴 단위를 뉴클레오솜(nucleosome)이라고 한다. 이 구조가 cfDNA 조각 길이를 정한다 (→ 02).
- **주의**: DNA 대부분은 핵에 있지만, 미토콘드리아에도 작은 DNA(약 16.6 kb)가 따로 있다. 이 DNA는 엄마에게서만 물려받는다.
- **논문에서는**: 두 논문 모두 이 구조를 전제로 깔고 따로 설명하지 않는다. (처음 나온 곳: Day 1, 질답)
- **그림**: [Wikimedia: Chromosome DNA Gene](https://commons.wikimedia.org/wiki/File:Chromosome_DNA_Gene.svg) (세포→염색체→DNA→유전자) · [Wikimedia: Basic units of chromatin structure](https://commons.wikimedia.org/wiki/File:Basic_units_of_chromatin_structure.svg) (DNA→뉴클레오솜→염색체 압축) · [NCI Visuals: DNA Structure](https://visualsonline.cancer.gov/details.cfm?imageid=10062) (세포·핵·염색체·뉴클레오솜·히스톤·유전자·염기쌍을 한 장에. Terese Winslow 저작권이라 링크만)
- **더 보기**: [NHGRI Talking Glossary](https://www.genome.gov/genetics-glossary) (용어마다 공개 그림이 있다) · [Shalom Education: 진핵·원핵세포](https://www.shalom-education.com/courses/gcse-biology/lessons/cell-biology/topic/eukaryotes-and-prokaryotes/) (세포 구조와 DNA 위치, 그림 포함)

![세포핵, 염색체, DNA와 유전자 (Cleveland Clinic)](https://my.clevelandclinic.org/-/scassets/images/org/health/articles/dna.jpg)

*출처: [Cleveland Clinic, "DNA: The Story of You"](https://my.clevelandclinic.org/health/body/dna). 세포핵 → 염색체 → DNA, 유전자 위치 표시. 저작권은 Cleveland Clinic에 있다. 원본 주소를 그대로 불러오므로 원본이 바뀌면 안 보일 수 있다.*

## Chromosomes: 46 = 23 pairs (염색체 46개 = 23쌍)

- **한 줄**: 사람의 체세포에는 염색체가 46개 있다. 1~22번 상염색체가 2개씩, 그리고 성염색체 2개(여성 XX, 남성 XY)다. 각 쌍의 하나는 엄마에게서, 하나는 아빠에게서 왔다.
- **ML 비유**: 같은 스키마를 가진 테이블 두 벌(엄마 판, 아빠 판). 컬럼(위치)은 같고 일부 값만 다르다.
- **주의**: 남성의 X와 Y는 크기도 내용도 많이 달라서, 엄밀한 의미의 "같은 쌍"은 아니다. 정자·난자(생식세포)는 23개만 가진다.
- **그림**: [Wikimedia: Human karyotype](https://commons.wikimedia.org/wiki/File:Human_karyotype.svg) (46개 염색체를 번호대로 늘어놓은 핵형)
- **논문에서는**: (처음 나온 곳: Day 1, 질답)

## Genome size: ~3 Gb vs ~6 Gb (유전체 크기: 30억 bp와 60억 bp)

- **한 줄**: "사람 유전체 약 30억 bp"는 한 벌(염색체 23개) 기준이다. 체세포 하나에는 두 벌이 있으니 약 60억 bp가 들어 있다.
- **조금 더**: 참조 유전체(→ 아래)도 한 벌 기준이다. 그래서 시퀀싱 깊이 "30x"는 한 벌 30억 bp를 평균 30번 덮는다는 뜻이다. 두 벌 각각으로는 평균 약 15번씩 덮는다.
- **논문에서는**: [논문] MRD-EDGE 혈장 WGS 목표 깊이 30x. (처음 나온 곳: Day 1, 질답 / MRD-EDGE Methods)
- **Haploid / diploid (반수체 / 이배체) (Day 3 질답)**: 23개 한 벌이 반수체(haploid), 두 벌을 다 가진 보통의 몸 세포가 이배체(diploid)다. "반수체 유전체 한 벌" = 염색체 23개 = 약 31억 bp. 질량으로는 약 3.3 pg(피코그램, 10⁻¹² g)이고, 세포 하나(두 벌)는 약 6.6 pg다 [배경]. cfDNA 양을 이 단위로 센 것이 GE다 (→ [02 GE](02-cfdna-biology.md#genome-equivalents-ge-게놈-당량-시험관-속-분자-수의-상한)).
- **주의 (Day 2 질답)**: 30억 bp 참조를 만들 때 엄마 판과 아빠 판을 골라낸 것이 아니다. 같은 번호의 두 판은 서열이 약 99.9% 같아서 [배경, 근사], 한 벌만 있으면 둘 다 그 좌표에 맞춰 놓을 수 있다. 그래서 참조는 처음부터 판을 구분하지 않은 "대표 한 벌"로 만든다. GRCh38은 익명 기증자 여러 명의 DNA를 이어 붙인 모자이크다 [배경]. 내 리드를 정렬할 때도 엄마 판 조각과 아빠 판 조각이 같은 좌표에 함께 쌓인다. 두 판이 다른 위치(이형접합)에서만 리드의 약 절반씩 다른 염기가 보인다 (VAF 약 50%). 어느 판인지 꼭 알아야 할 때만 phasing을 한다 (→ 02 Both parental haplotypes).

## Double helix and complementary base pairing (이중 나선과 상보 결합)

- **한 줄**: DNA는 두 가닥이 꼬인 이중 나선이다. 마주 보는 염기는 A–T, G–C로만 짝을 짓는다. 이 짝 하나가 염기쌍(bp)이다.
- **주의**: 이중 나선의 두 가닥은 "엄마 가닥, 아빠 가닥"이 아니다. 엄마 유래 염색체 하나 안에 이중 나선 하나(가닥 두 개)가 있고, 아빠 유래 염색체에도 따로 하나가 있다.
- **조금 더**: 시퀀싱 데이터에서 리드는 두 가닥 중 어느 쪽에서도 올 수 있다. 정렬 도구는 역상보(reverse complement)까지 맞춰 본다 (→ 03).
- **그림**: [Wikimedia: DNA double helix](https://commons.wikimedia.org/wiki/File:DNA_double_helix.svg)
- **논문에서는**: (처음 나온 곳: Day 1, 질답)

## 5′ and 3′ ends (DNA의 방향, 5′ 끝과 3′ 끝)

- **한 줄**: DNA 한 가닥에는 방향이 있다. 시작 쪽을 5′(파이브 프라임), 끝 쪽을 3′(쓰리 프라임)이라 부른다. 서열은 관례상 5′ → 3′ 방향으로 왼쪽에서 오른쪽으로 쓴다.
- **ML 비유**: 문자열의 앞(index 0)과 뒤(index −1). 두 가닥은 서로 반대 방향이라, 같은 이중 나선을 반대 가닥에서 읽으면 뒤집힌 상보 서열(reverse complement)이 된다.
- **주의**: 이름의 숫자는 DNA 뼈대를 이루는 당 분자의 탄소 번호에서 왔다 [배경]. 분석에서는 "왼쪽 끝 / 오른쪽 끝"으로 이해하면 충분하다. 조각 논문에서 5′ 끝 motif라 하면 조각 시작 몇 글자를 말한다.
- **논문에서는**: [논문] Fragmentia-AI Fig 6C–D: 5′ 끝 토큰과 3′ 끝 토큰의 attention 차이. (처음 나온 곳: Day 2 질답)
- **그림**: [NHGRI: Double Helix](https://www.genome.gov/genetics-glossary/Double-Helix)

## Homologous chromosomes, allele, heterozygous (상동염색체, 대립유전자, 이형접합)

- **한 줄**: 같은 번호의 두 염색체(엄마 판, 아빠 판)를 상동염색체라 한다. 같은 위치에 있는 서로 다른 버전을 대립유전자(allele)라 한다. 한 위치에서 두 판의 염기가 다르면 이형접합(heterozygous), 같으면 동형접합(homozygous)이다.
- **ML 비유**: 같은 키에 대해 두 레플리카의 값이 다른 경우가 이형접합이다.
- **조금 더**: 두 사람의 유전체는 대략 0.1% 정도 다르다 [배경, NHGRI]. 개인 안에서 엄마 판과 아빠 판도 비슷한 수준으로 다르다.
- **용어 구분**:
  - SNP: 인구 집단에서 흔하게 보이는 한 글자 차이다. 그래서 "엄마 판은 C, 아빠 판은 T"인 위치는 보통 "이형접합 SNP"라고 부른다.
  - SNV: 흔한지와 상관없이 한 글자 차이 전부를 부른다. 암세포에만 새로 생긴 한 글자 변이는 SNP가 아니라 체세포 SNV다 (→ 04).
- **주의**: 엄마 판 23개는 엄마 몸의 염색체를 그대로 복사한 것이 아니다. 엄마의 두 판(외조부·외조모 유래)이 교차(crossing over)로 섞여서 만들어진다.
- **논문에서는**: [논문] MRD-EDGE_CNV는 혈장에서 생식세포 SNP의 대립유전자 불균형(B-allele frequency)을 ctDNA 신호로 쓴다 (Results, CNV 부분). 이형접합 위치에서 엄마 판:아빠 판 비율이 50:50에서 벗어나면 종양의 복제수 변화를 의심한다 (→ 06). (처음 나온 곳: Day 1, 질답)
- **그림**: [NHGRI: Allele](https://www.genome.gov/genetics-glossary/Allele) · [NHGRI: Homozygous](https://www.genome.gov/genetics-glossary/homozygous) · [NHGRI: Crossing Over](https://www.genome.gov/genetics-glossary/Crossing-Over)
- **더 보기**: [NHGRI: Polymorphism](https://www.genome.gov/genetics-glossary/Polymorphism) · [NHGRI: Human Genomic Variation](https://www.genome.gov/about-genomics/educational-resources/fact-sheets/human-genomic-variation)

## Reference genome (참조 유전체)

- **한 줄**: 좌표계로 쓰는 표준 사람 유전체 한 벌이다. 판이 여럿이고(GRCh37 = hg19, GRCh38 = hg38), 판마다 좌표가 다르다.
- **ML 비유**: 스키마와 기준 버전. 모든 리드는 이 기준에 대한 diff로 표현된다. 판이 다른 데이터를 섞으면 조인 키가 어긋난다(liftover 필요).
- **주의**: 참조 유전체는 실제 한 사람의 유전체가 아니라, 여러 사람에게서 모은 대표 서열이다. 그래서 내 정상 DNA도 참조와 수백만 곳이 다르다. 참조와 다르다고 해서 다 암 변이는 아니다. 아무 두 사람도 한 글자 변이 기준으로 약 99.9% 같다 (약 1,000 bp에 1곳, 유전체 전체로 수백만 곳 차이) [배경, 근사]. 큰 구조 차이까지 세면 차이는 조금 더 커진다. 참조는 공개 파일 하나라 누구의 샘플을 분석하든 같은 파일을 쓴다. Fragmentia가 "참조 서열"을 쓴다는 것은 내 리드에서는 좌표만 얻고, 글자는 이 공개 파일에서 가져온다는 뜻이다 (Day 2 질답).
- **논문에서는**: [논문] MRD-EDGE는 GRCh38(hg38), Fragmentia-AI는 GRCh37에 정렬한다 (각 Methods). 두 결과를 직접 비교하려면 좌표 변환이 필요하다. (처음 나온 곳: Day 1, 질답)
- **더 보기**: 포맷은 FASTA (→ 03)

## Reference sequence vs read sequence (참조 서열 vs 실제로 읽은 서열)

- **한 줄**: 조각 하나에 대해 서열이 두 가지 있다. 시퀀서가 실제로 읽은 서열(read)과, 그 조각이 정렬된 좌표를 참조 유전체에서 잘라 온 서열(reference)이다. 둘은 대부분 같고, 다른 곳이 변이(또는 오류)다.
- **ML 비유**: 관측값 vs 좌표로 조회한 기준값. 참조 서열만 쓰면 입력은 "이 조각이 어디서 시작해 어디서 끝났나"(위치·길이·끝 서열)만 담고, 조각 고유의 내용(변이·오류)은 빠진다.
- **조금 더**: 유전자(gene)와 유전체(genome)는 다르다. 유전체는 30억 bp 전체이고, 유전자는 그중 단백질 등을 만드는 일부 구간(약 2만 개)이다. 참조 "유전체"는 전체 한 벌이다. 표적 패널은 그중 일부 유전자 구간만 읽는다.
- **논문에서는**: [논문] Fragmentia-AI Methods "Sample processing for modeling": MAPQ ≥30 리드로 조각의 시작·끝 좌표를 정하고, 양쪽으로 6 bp씩 늘린 뒤, 그 좌표의 "unmutated cfDNA sequences"를 GRCh37 참조에서 가져온다. ≤250 bp만 쓴다. 그래서 Fragmentia는 변이를 아예 볼 수 없고, 모양만 본다 (Day 6에서 자세히). MRD-EDGE는 반대로 읽은 서열(R1·R2)과 참조를 나란히 넣어 차이를 본다. (처음 나온 곳: Day 2 질답)
- **그림**: [NHGRI: Reference genome](https://www.genome.gov/genetics-glossary/Reference-Genome)

