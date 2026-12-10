# 02. cfDNA Biology (cfDNA 생물학)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Origin of cfDNA (cfDNA는 어디서 오나)

- **한 줄**: 몸의 세포가 죽거나 교체될 때 DNA가 잘려 혈장으로 나온다. 건강한 사람의 cfDNA는 대부분 혈액세포에서 오고, 간 등 다른 조직에서도 일부 온다.
- **ML 비유**: 여러 서비스의 로그가 한 스트림으로 섞여 들어온다. 소스 태그는 없다.
- **조금 더**: 기원 조직마다 염색질 구조가 달라서 조각이 잘리는 위치도 다르다. 그래서 조각 패턴으로 기원 조직(tissue of origin)을 거꾸로 추정할 수 있다. Fragmentia Introduction이 말하는 fragmentomics의 근거가 바로 이것이다.
- **논문에서는**: [논문] Fragmentia-AI Introduction: "the fragmentome reflects the chromatin accessibility and nucleosomal organization of the tissue of origin". (처음 나온 곳: Day 1, 질답 / Fragmentia-AI Introduction 2문단)
- **그림**: [Fragmentia-AI Fig 1A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (PMC 전문의 Figure 1, CC BY-NC-ND 4.0; [저장소 PDF 2쪽](../papers/fragmentia-ai-2026/paper.pdf#page=2)) (cfDNA 중 일부만 ctDNA, 그중 일부만 변이 보유)
- **더 보기**: [Snyder 2016 (PMC4715266)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/)

## ctDNA, circulating tumor DNA (순환 종양 DNA)

- **한 줄**: cfDNA 중 암세포에서 온 것. 암세포의 체세포 변이를 그대로 담고 있다.
- **조금 더**: ctDNA 조각은 정상 cfDNA와 섞여 있고 꼬리표가 없다. 변이 위치를 덮은 조각이면 변이로, 아니면 길이·끝 서열 같은 모양으로만 구분할 수 있다. 변이를 담은 ctDNA는 ctDNA 중에서도 일부다.
- **논문에서는**: 두 논문 모두 첫 문장이 ctDNA다. [논문] Fragmentia-AI Introduction: 변이를 가진 ctDNA 분자는 소수라 대부분의 시퀀싱 정보가 버려진다. (처음 나온 곳: Day 1, MRD-EDGE Abstract / Fragmentia-AI Introduction 1–2문단)
- **그림**: [Fragmentia-AI Fig 1A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (PMC 전문의 Figure 1, CC BY-NC-ND 4.0; [저장소 PDF 2쪽](../papers/fragmentia-ai-2026/paper.pdf#page=2))
- **더 보기**: [Snyder 2016 (PMC4715266)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/)

## Tumor fraction, TF (종양 분율)

- **한 줄**: 혈장 cfDNA 중 ctDNA의 비율.
- **ML 비유**: 샘플 안의 양성 클래스 사전확률. MRD 상황에서는 10⁻⁴~10⁻⁶이라 백만 개 중 하나를 찾는 문제가 된다.
- **조금 더**: TF는 종양 크기와 종양이 DNA를 얼마나 내놓는지(shedding)에 따라 다르다. 같은 크기여도 암종마다 차이가 크다.
- **논문에서는**: [논문] MRD-EDGE가 잰 수술 전 TF 중앙값은 3기 대장암 1.1×10⁻⁴, 선종 8.0×10⁻⁶ (Results, Fig. 4c 문단). MRD-EDGE의 출력 자체가 TF 추정치다. (처음 나온 곳: Day 1, MRD-EDGE Abstract)

## Both parental haplotypes in cfDNA (cfDNA에는 엄마 판과 아빠 판이 모두 있다)

- **한 줄**: cfDNA를 내놓는 세포는 모두 내 세포다. 그 세포마다 엄마 판과 아빠 판이 함께 있으니, 혈장 cfDNA에도 두 판에서 온 조각이 섞여 있다.
- **ML 비유**: 레플리카 두 개에서 나온 로그가 섞인 것.
- **주의**: 조각 하나가 어느 판에서 왔는지는 대부분 알 수 없다. 조각이 이형접합 위치를 덮을 때만 그 위치의 염기로 판을 구분할 수 있다. 사람 유전체에서 이형접합 위치는 대략 1 kb당 1개 안팎이라 [배경, 근사], 약 167 bp 조각 대부분은 그런 위치를 덮지 않는다. 판을 이어 붙이는 작업을 phasing, 한 판의 염기 조합을 haplotype이라 부른다.
- **논문에서는**: [논문] MRD-EDGE_CNV의 BAF가 이 원리를 쓴다. 이형접합 위치에서 엄마 판:아빠 판 조각 비율이 50:50에서 벗어나는지 본다 (→ 06). (처음 나온 곳: Day 1, 질답)
- **그림**: [NHGRI: Haplotype](https://www.genome.gov/genetics-glossary/haplotype)

## Fragment length ~167 bp and the nucleosome (조각 길이 약 167 bp와 뉴클레오솜)

- **한 줄**: DNA는 히스톤 단백질 덩어리에 약 147 bp씩 감겨 있다(뉴클레오솜). 그 사이 연결 부분(linker)은 효소에 잘리기 쉽다. 그래서 감긴 부분 + 짧은 linker인 약 167 bp 조각이 가장 많다.
- **ML 비유**: 길이 분포가 구조적 사전 분포를 가진다. 피크가 하나 뚜렷하고 약 10 bp 주기의 잔물결이 있는 히스토그램이다.
- **주의**: 167 bp는 최빈값이지 모든 조각의 길이가 아니다. 더 짧은 조각(100~150 bp)과 두 뉴클레오솜 길이(약 330 bp) 조각도 있다. 종양 유래 조각은 평균적으로 더 짧은 쪽으로 치우친다는 보고가 많다.
- **논문에서는**: [논문] MRD-EDGE는 조각 길이 40~240 bp를 쓰고 길이를 피처로 넣는다. Fragmentia-AI는 모델 점수 상위 1% 조각이 더 짧다고 보고한다 (학습셋 154.53 vs 166.15 bp, Fig 6A; 테스트셋 154.73 vs 166.17 bp, Figure S9A). Discussion은 그 이유로 종양 염색질의 뉴클레오솜 배치와 DNA 감김 차이를 가설로 든다. (처음 나온 곳: Day 1, 질답)
- **그림**: [NHGRI: Nucleosome](https://www.genome.gov/genetics-glossary/Nucleosome) · [Wikimedia: Basic units of chromatin structure](https://commons.wikimedia.org/wiki/File:Basic_units_of_chromatin_structure.svg) · Snyder 2016의 조각 길이 분포 그림
- **더 보기**: 07 fragmentomics

## Fragment position, overlap, coverage (조각은 유전체 여기저기서 오고, 서로 겹친다)

- **한 줄**: 조각마다 유전체의 다른 위치에서 오고, 같은 구간을 덮는 조각끼리 일부 겹치는 것이 정상이다. 한 위치를 덮는 조각 수가 그 위치의 깊이(coverage)다.
- **ML 비유**: 긴 문자열에서 길이 약 167인 부분 문자열을 무작위에 가깝게 대량 샘플링한 것. 각 샘플이 어디서 왔는지는 정렬로 복원한다 (→ 03).
- **주의**: 위치가 완전히 무작위는 아니다. 뉴클레오솜이 자주 놓이는 자리는 보호되고, 열린 염색질 자리는 잘 잘린다. 그래서 조각의 시작·끝 위치와 끝 서열(end motif)에 기원 조직의 흔적이 남는다. 또 시작과 끝이 정확히 같은 조각 두 개는 PCR로 복제된 중복(duplicate)일 수 있다 (→ 03, UMI).
- **논문에서는**: [논문] Fragmentia-AI는 조각 좌표를 ±6 bp 넓혀 참조 서열을 잘라 입력으로 쓴다. 조각의 위치·길이·끝이 곧 신호다. (처음 나온 곳: Day 1, 질답)

## Signal sources in cfDNA (cfDNA 속 암 신호의 종류)

- **한 줄**: 혈장 cfDNA에서 암을 알아보는 단서는 크게 넷이다. 내용(체세포 변이), 양(구간별 복제 수, CNV), 화학 표지(메틸화), 모양(조각 길이·끝 서열·위치, fragmentomics).
- **ML 비유**: 레코드의 값(변이)을 볼지, 구간별 레코드 수(CNV)를 볼지, 레코드의 메타데이터(모양)를 볼지의 선택이다. 무엇을 고르느냐에 따라 양성 instance의 정의와 개수가 바뀐다.
- **조금 더**: 변이는 조각 하나로도 강한 증거지만 변이 위치를 덮은 조각에만 있다. 모양은 모든 조각에 있지만 조각 하나의 증거력은 약하다. CNV와 메틸화는 그 중간이다. 여러 조각을 구간 단위로 모아야 보인다(CNV), 또는 특정 위치에서만 읽힌다(메틸화).
- **논문에서는**: [논문] MRD-EDGE는 SNV(변이)와 CNV(read depth, BAF, 조각 길이 엔트로피)를 쓴다. Fragmentia-AI Introduction은 기존 MRD 검사가 체세포 변이나 메틸화를 깊게 읽는다고 쓰고, 대안으로 fragmentome을 쓴다. (처음 나온 곳: Day 2, MRD-EDGE Introduction·Fig 2 / Fragmentia-AI Introduction 2문단, Fig 1A)
- **그림**: [Fragmentia-AI Fig 1A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (변이 의존 vs 비의존) · [MRD-EDGE Fig 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/) (CNV 피처 세 가지)
- **더 보기**: 06 CNV, 07 fragmentomics

## DNA methylation (DNA 메틸화)

- **한 줄**: DNA 글자 C 위에 작은 화학 표지(메틸기, CH₃)가 붙는 것. 글자(서열)는 바뀌지 않는다. 주로 C 바로 뒤에 G가 오는 자리(CpG)에서 일어난다.
- **무슨 역할인가** [배경]: 유전자 앞쪽(프로모터)에 메틸화가 많으면 그 유전자는 보통 꺼진다. 몸의 모든 세포는 같은 DNA를 가졌는데, 간세포와 혈액세포가 다른 일을 하는 이유 중 하나가 어떤 유전자를 켜고 끄는지, 즉 메틸화 패턴이 다르기 때문이다.
- **ML 비유**: 같은 코드베이스에 세포 종류마다 다른 feature flag 설정이 붙어 있는 것. 서열은 같고 설정만 다르다. 그래서 설정(메틸화)을 읽으면 그 DNA가 어떤 종류의 세포에서 왔는지 알 수 있다.
- **왜 MRD·암 검출 신호인가** [배경]:
  1. 암세포는 메틸화 패턴이 정상과 다르게 바뀐다. 특정 유전자 프로모터는 과하게 메틸화되고(암 억제 유전자가 꺼짐), 유전체 전반은 메틸화가 줄어든다.
  2. 조직마다 패턴이 다르니 cfDNA가 어느 조직에서 왔는지도 알 수 있다 (기원 조직 추정).
  3. 변이는 환자마다 다르지만, 암 특이적 메틸화 자리는 여러 환자가 공유하는 경우가 많다. 그래서 종양 조직 없이(tumor-naive) 미리 정한 자리만 봐도 된다.
  4. 한 조각 안에 CpG가 여러 개 있어서, 조각 하나에도 패턴(여러 자리가 함께 메틸화됐나)이 담긴다. 변이처럼 조각 하나로 꽤 강한 증거가 된다.
- **"조직마다 패턴이 다르다"는 뜻 (Day 2 질답)**: 유전체에는 CpG 자리가 수천만 개 있고, 각 자리는 참조 좌표로 이름이 붙는다 [배경]. 같은 좌표의 CpG가 간세포에서는 대부분 메틸화되어 있고 혈액세포에서는 대부분 비어 있는 식이다. 조직마다 "어느 좌표가 켜져 있나"의 프로필이 다르고, 이 프로필을 조직별로 모은 것을 메틸화 아틀라스(atlas)라 한다.
- **그럼 내 조각만 보면 되나**: 반은 맞다. 환자마다 종양 조직을 시퀀싱할 필요는 없다. 대신 "어느 자리가 암에서 바뀌나"라는 일반 지식(여러 환자·조직으로 미리 만든 자리 목록이나 모델)이 있어야 한다. 검사할 때는 내 조각에서 그 자리들의 메틸화 상태를 읽어 목록과 비교한다. 즉 tumor-naive이지만 사전 지식이 없는 것은 아니다. 학습된 모델 가중치를 쓰는 것과 같다.
- **주의**: 일반 시퀀싱은 메틸화를 못 읽는다. 시퀀서는 C에 표지가 붙었든 아니든 C로 읽는다. 메틸화를 보려면 시퀀싱 전에 bisulfite 처리(표지 없는 C를 T로 바꿈)나 효소 변환을 따로 해야 한다. 그래서 두 논문의 데이터(일반 WGS, 일반 패널)에는 메틸화 정보가 없다. 처리 과정에서 DNA가 손상되거나 줄어드는 비용도 있다.
- **논문에서는**: [논문] Fragmentia-AI Introduction: 현재 MRD 검사는 "somatic mutations or methylation signatures"를 깊은 표적 시퀀싱으로 찾는다. 두 논문 모두 메틸화는 쓰지 않는다. (처음 나온 곳: Day 2, Fragmentia-AI Introduction 2문단. Day 2 질답에서 보강)
- **그림**: [NHGRI: Methylation](https://www.genome.gov/genetics-glossary/Methylation)

## Why tumor fragments are shorter (종양 조각은 왜 더 짧은가)

- **한 줄**: 종양 유래 cfDNA는 정상 cfDNA(약 167 bp)보다 평균적으로 짧은 쪽에 몰린다. 뉴클레오솜에 감긴 방식과 잘리는 방식이 다르기 때문으로 본다.
- **ML 비유**: 길이는 클래스별 분포가 겹치는 약한 피처다. 평균이 10 bp쯤 다르지만 표준편차가 20 bp 넘게 크다. 조각 하나로는 거의 못 가르고, 많이 모아야 분포 차이가 드러난다.
- **주의**: "짧으면 암"이 아니다. 정상 조각도 짧은 것이 많고, 종양 조각도 167 bp짜리가 많다. 짧은 조각만 골라 쓰면 ctDNA 비율이 조금 올라가는(enrichment) 정도다.
- **논문에서는**: [논문] Fragmentia-AI 모델 점수 상위 1% 조각 154.53 ± 22.15 bp vs 무작위 166.15 ± 25.25 bp (학습셋, Fig 6A). Discussion은 원인으로 "differences in nucleosome positioning and DNA helix wrapping in tumor chromatin"을 든다. [논문] MRD-EDGE는 조각 길이를 SNV 조각의 피처로, 구간별 길이 엔트로피를 CNV 피처로 쓴다 ("ctDNA is associated with more heterogenous fragment lengths than normal cfDNA", Fig 2d). (처음 나온 곳: Day 2, Fragmentia-AI Fig 6A·Discussion / MRD-EDGE Fig 2d)
- **그림**: [Fragmentia-AI Fig 6A](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/)
- **더 보기**: [Underhill 2016, PLoS Genet "Fragment Length of Circulating Tumor DNA"](https://doi.org/10.1371/journal.pgen.1006162) (Fragmentia 참고문헌 34)

## Genome equivalents, GE (게놈 당량): 시험관 속 분자 수의 상한

- **한 줄**: 반수체 유전체(30억 bp) 한 벌의 질량은 약 3.3 pg다. 그래서 cfDNA 질량(ng)을 3.3 pg로 나누면 "유전체 몇 벌어치"가 들어 있는지 나온다. 이것이 GE이고, **한 위치를 덮는 서로 다른 분자 수의 상한**이다 [배경].
- **단위와 3.3 pg의 출처 (Day 3 질답)** [배경]: 1 ng(나노그램) = 10⁻⁹ g = 1,000 pg(피코그램). 1 pg = 10⁻¹² g. 염기쌍 하나의 평균 질량은 약 650 g/mol이라, 31억 bp × 650 g/mol ÷ 6.02×10²³(아보가드로 수) ≈ 3.3×10⁻¹² g = 3.3 pg.
- **왜 반수체 한 벌 단위로 세나**: 위치 하나를 보면 세포 하나에 그 위치가 두 개(엄마 판, 아빠 판) 있다. 세포 단위로 세면 2를 곱해야 하니, 처음부터 한 벌 단위로 세면 "GE = 그 위치의 최대 조각 수"가 된다. 10 ng = 10,000 pg ÷ 3.3 ≈ 3,000 GE = 세포 약 1,500개어치.
- **조각인데 왜 "벌"로 세나 (Day 3 질답)**: 시험관에 온전한 유전체는 없다. 모두 조각이다. GE는 "무게로 환산하면 몇 벌어치"라는 **환산 단위**다. 조각에서 출발해도 같은 값이 나온다 [해석, 계산]: 167 bp 조각 하나 ≈ 167 × 650 / 6.02×10²³ g ≈ 1.8×10⁻⁷ pg → 10 ng = 10,000 pg ≈ 5.5×10¹⁰개 조각 → 총 길이 약 9.2×10¹² bp → 31억 bp로 나누면 약 3,000. 즉 시험관 속 분자 자체의 "깊이"가 약 3,000x다. 죽은 세포 수천 개의 DNA가 유전체 전체에서 잘려 나오므로 조각이 곳곳에서 대체로 고르게 온다는 가정이다. 실제로는 고르지 않고(뉴클레오솜이 보호한 자리는 많고 열린 자리는 적다, → 07), 추출·라이브러리 과정에서 일부를 잃으므로 3,000은 평균이자 상한이다.
- **ML 비유**: 모집단 크기 N. 시퀀싱은 이 N개 분자를 복원 추출하는 것이라, 아무리 많이 읽어도 서로 다른 분자는 N개를 넘지 못한다. 깊이를 N보다 키우면 같은 분자를 다시 뽑을 뿐이다 (중복).
- **숫자로 보면** [해석, 계산]: cfDNA 10 ng → 10,000 pg / 3.3 ≈ **약 3,000 GE**. 위치 하나에 서로 다른 조각이 약 3,000개 있다는 뜻이다. TF 10⁻⁴면 그중 ctDNA는 0.3개, 종양 변이를 가진 조각은 그 절반(이형접합)인 0.15개다. 깊이를 30,000x로 올려도 이 0.15는 변하지 않는다.
- **조금 더**: 건강한 사람 혈장의 cfDNA는 대략 mL당 수 ng이고, 사람·상황(운동, 염증, 수술 직후)에 따라 크게 다르다 [배경]. 그래서 채혈량(mL)이 표본 크기를 정한다. "깊이가 아니라 표본"(Day 1)의 숫자 버전이 이 항목이다.
- **논문에서는**: [논문] MRD-EDGE는 혈장 1 mL의 cfDNA를 썼다 (Aarhus 코호트는 2 mL). 5 ng 이상이면 그대로, 5 ng 미만이면 PCR 7–10 사이클로 라이브러리를 만들었다 (Methods). Fragmentia-AI의 혈장 부피와 cfDNA 질량은 본문에서 찾지 못했다 (`확인 필요`, 보충자료). (처음 나온 곳: Day 3, MRD-EDGE Methods)
- **더 보기**: [Snyder 2016 (PMC4715266)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/)
