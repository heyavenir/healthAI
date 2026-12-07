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
