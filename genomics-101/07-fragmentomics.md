# 07. Fragmentomics (조각체학)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## Fragmentome (조각체)

- **한 줄**: 한 샘플의 cfDNA 조각이 가진 길이 분포, 끝 서열, 유전체상 시작·끝 위치 패턴 전체.
- **ML 비유**: 레코드 내용이 아니라 메타데이터의 분포로 소스를 추정하는 것. 조각 하나의 메타데이터는 약한 증거라, 판정은 분포(샘플) 단위로 해야 한다.
- **조금 더**: 조각이 잘리는 자리는 기원 세포의 염색질 구조(뉴클레오솜 위치, 열린 정도)를 따른다 (→ 02 Origin of cfDNA). 그래서 암세포에서 온 조각이 섞이면 분포가 조금 바뀐다. 기존 방법(DELFI 등)은 이 분포를 구간별 요약 피처로 만들고, Fragmentia는 조각 단위로 학습한다.
- **논문에서는**: [논문] Fragmentia-AI Introduction: "the fragmentome reflects the chromatin accessibility and nucleosomal organization of the tissue of origin". DELFI, Griffin, FRAGMA, FDI는 WGS와 미리 정한 피처가 필요하다고 지적한다. Discussion은 이를 "needles in a haystack" 대신 "texture"를 본다고 표현한다. (처음 나온 곳: Day 2, Fragmentia-AI Introduction 2문단, Discussion)
- **그림**: [Fragmentia-AI Fig 6](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/) (상위 조각의 길이·GC·attention)
- **더 보기**: [DELFI (PubMed 31142840)](https://pubmed.ncbi.nlm.nih.gov/31142840/) · [Fragmentomics 리뷰 (PubMed 41043439)](https://pubmed.ncbi.nlm.nih.gov/41043439/)

## End motif (끝 서열)

- **한 줄**: cfDNA 조각 양 끝 몇 염기(보통 4개)의 서열. DNA를 자른 효소와 잘린 자리의 흔적이 남는다.
- **조금 더**: 정상 조각과 종양 조각은 자주 나오는 끝 서열의 비율이 다르다는 보고가 있다. 끝 서열을 보려면 조각의 정확한 시작·끝 좌표가 필요하다 (paired-end로 복원, → 03).
- **논문에서는**: [논문] Fragmentia-AI는 5′ 끝 토큰(0–3)에 attention이 몰리고, 암 샘플에서 3′ 끝 쪽 attention이 약 20 토큰에 걸쳐 퍼진다고 보고한다 (Fig 6C–D). 상위 조각의 끝 서열 motif도 제시한다 (Fig 6G). Introduction은 끝 서열 기반 LLM 분석(AUC 0.886–0.912)을 선행 연구로 든다. (처음 나온 곳: Day 2, Fragmentia-AI Introduction 3문단)
- **Breakpoint motif와 ±6 bp (Day 2 질답)**: 끝 서열(end motif)은 조각 안쪽 몇 글자만 본다. 그런데 효소가 DNA를 자를 때는 자른 자리 양쪽 서열을 함께 본다. 자른 자리 바깥 글자는 이 조각에 없고 옆 조각(대부분 분해되어 사라짐)에 있다. 자른 자리 안팎을 함께 본 서열을 breakpoint motif라 한다. [논문] Fragmentia-AI Methods "Sample processing for modeling": 조각 시작 좌표 앞 6 bp, 끝 좌표 뒤 6 bp를 늘려 참조에서 서열을 가져온다. 목적은 (1) 효소 절단 특이성을 보여 주는 "break point motifs"를 잡고, (2) self-attention이 조각 끝과 바깥 문맥의 상호작용을 배우게 하는 것이다. 같은 연구진의 선행 연구(Guo 2022, EBioMedicine, 참고문헌 39)가 breakpoint motif로 1기 폐선암을 검출했다. 왜 6 bp인지는 논문에 없다 (확인 필요). 림프종 후속 논문(Dai 2026, Methods)은 다른 이유를 하나 더 쓴다: "to account for potential variability at fragment ends", 즉 조각 끝 좌표가 몇 bp 흔들릴 수 있는 것(정렬 오차, 끝 다듬기)을 흡수하려고 6 bp를 늘렸다. [해석] 바깥 글자는 리드에 없으니, 참조 서열을 쓰기 때문에 가능한 설계다.
- **예시: "바깥 문맥"이 뭔가 (Day 2 질답)** [해석]. 염색체 위에 `...GGCTAA|CCAGT......TTGCA|ATCGGA...`가 있고, 효소가 `|` 두 곳을 잘라 조각 `CCAGT......TTGCA`가 혈액에 나왔다고 하자. 조각에는 `|` 안쪽만 있다. 바깥 문맥은 `|` 바깥에 붙어 있던 `GGCTAA`와 `ATCGGA`다. Fragmentia 입력은 `GGCTAA` + `CCAGT......TTGCA` + `ATCGGA`가 된다. 그러면 모델은 "잘린 자리 왼쪽이 AA, 오른쪽이 CC"처럼 경계를 가로지르는 패턴을 볼 수 있다. 입력이 조각만이면 오른쪽 `CC...`만 보여서 이런 패턴은 배울 수 없다. 잘린 자리는 항상 입력 양 끝에서 6 bp 안쪽이라 위치도 일정하다. 다만 BPE 토큰이 경계를 걸쳐 묶일 수 있어, 모델이 경계를 정확히 몇 번째 글자로 아는지는 Day 6에서 본다.
- **그림**: [Fragmentia-AI Fig 6C–G](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/)

## Fragment length heterogeneity (조각 길이 이질성, 엔트로피)

- **한 줄**: 정상 cfDNA는 약 167 bp에 날카롭게 몰리고, ctDNA는 길이가 더 흩어져 있다. 그래서 길이 분포의 엔트로피가 높으면 ctDNA가 섞였다는 신호다.
- **ML 비유**: 평균이 아니라 분포의 퍼짐(엔트로피)을 피처로 쓰는 것. 평균 차이가 작아도 분산 차이가 신호가 될 수 있다.
- **논문에서는**: [논문] MRD-EDGE_CNV는 구간별 조각 길이 엔트로피를 쓴다 (AUC 0.73 at TF 5×10⁻⁵, Fig 2d). [논문] Fragmentia-AI는 암 샘플에서 3′ 끝 쪽 attention이 약 20 토큰에 걸쳐 퍼진다고 보고하고, 이를 "fragment length heterogeneity and disorganized cleavage"로 해석한다 (Fig 6C–D). 서로 다른 길로 같은 신호에 닿는다 (Day 11). (처음 나온 곳: Day 2, MRD-EDGE Fig 2d / Fragmentia-AI Fig 6C–D)

## GC content (GC 함량)

- **한 줄**: 서열 중 G와 C의 비율. 조각의 GC 비율은 시퀀싱 효율(GC bias)과 염색질 위치 둘 다에 영향을 받는다.
- **주의**: GC는 생물학 신호이면서 실험 배치 효과이기도 하다. GC가 다르다는 결과는 두 해석을 다 의심해야 한다.
- **논문에서는**: [논문] Fragmentia-AI 상위 1% 조각은 GC 함량이 더 낮다 (Fig 6B). (처음 나온 곳: Day 2, Fragmentia-AI Fig 6B)
- **그림**: [Fragmentia-AI Fig 6B](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/)

## Model-based ctDNA enrichment (모델 점수로 ctDNA 후보 조각 고르기)

- **한 줄**: 조각 라벨이 없는 MIL 모델에서도 조각마다 점수를 매겨 "ctDNA일 가능성이 높은 조각"을 골라낼 수 있다. Fragmentia는 이렇게 고른 상위 1% 조각을 무작위 조각과 비교해 모델이 무엇을 배웠는지 확인한다.
- **ML 비유**: attention MIL의 instance retrieval. 병리 슬라이드 MIL에서 attention 상위 패치를 꺼내 보는 것과 같다. 정답 라벨로 검증한 것이 아니라 사후 해석이다.
- **조금 더**: 고르는 법 [논문 Methods "ctDNA enrichment"]. 조각 하나를 DNABERT-2로 768차원 벡터로 만든 뒤 두 점수를 본다. (1) attention pooling 점수: 환자 판정에서 이 조각을 얼마나 무겁게 보나. (2) 그 벡터 하나만 MLP에 넣은 점수: 이 조각 혼자 얼마나 암 같아 보이나. attention 상위 10% 중 MLP 상위 10%를 고르면 전체의 상위 1%가 된다.
- **주의**: 고른 조각이 진짜 ctDNA인지는 확인할 수 없다 (조각 정답이 없다). 길이 차이는 평균 약 12 bp인데 표준편차가 약 22–25 bp라 분포가 크게 겹친다. "짧으면 암"이 아니라 "모델이 고른 무리가 평균적으로 짧다"는 뜻이다. 모델에 길이를 직접 넣지 않았는데 알려진 ctDNA 특징(짧은 길이)을 찾아냈다는 점이 이 결과의 의미다.
- **논문에서는**: [논문] 상위 1% 154.53 ± 22.15 bp vs 무작위 1% 166.15 ± 25.25 bp (학습셋 치료 전 암 샘플, Fig 6A), 테스트셋 154.73 vs 166.17 bp (Figure S9A). GC도 더 낮다 (Fig 6B). 끝 서열 motif 분석도 이 상위 1%를 양성 집합으로 쓴다 (Fig 6G). Discussion은 이를 "digital enrichment" 단계로 보고, 후속 연구에서 기원 조직 추정에 쓰겠다고 한다. (처음 나온 곳: Day 2 질답, Fragmentia-AI Results "Model interpretability", Methods "ctDNA enrichment")
- **그림**: [Fragmentia-AI Fig 6A–B](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/)

