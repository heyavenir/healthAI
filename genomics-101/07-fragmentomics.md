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
