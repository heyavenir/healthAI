# 08. DNA Language Models and MIL (DNA 언어 모델과 MIL)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## MIL, multiple-instance learning (다중 인스턴스 학습)

- **한 줄**: 라벨이 instance 하나하나가 아니라 instance 묶음(bag)에만 붙는 약지도학습이다. 표준 가정은 "bag 안에 양성 instance가 하나라도 있으면 양성"이다.
- **ML 비유**: 병리 슬라이드 분류. 슬라이드에는 "암" 라벨만 있고, 수만 개 패치 중 어느 것이 암인지는 모른다.
- **도메인에서 특이한 점**: 환자 = bag, cfDNA 조각 = instance. bag 하나에 수백만 조각이 있고, 양성 instance 비율은 TF(10⁻⁴ 이하일 수 있음)만큼 낮다. 조각 하나만 보고는 ctDNA인지 알 수 없어서 조각 라벨을 만들 수 없다. 그래서 변이에 의존하지 않는 접근은 자연스럽게 MIL이 된다.
- **논문에서는**: [논문] Fragmentia-AI는 조각을 transformer로 인코딩한 뒤 attention 기반 pooling으로 모아 MLP로 분류한다. 저자들은 이를 "permutation-invariant, weakly supervised" 모델이라 부른다. 대조로 MRD-EDGE는 조각 단위 라벨(종양 변이 조각 vs 오류 조각)을 만들어 지도학습한다. (처음 나온 곳: Day 1, Fragmentia-AI Introduction 마지막 문단 / Results "Study rationale and design")
- **더 보기**: [Ilse et al. 2018, Attention-based Deep MIL (arXiv 1802.04712)](https://arxiv.org/abs/1802.04712)
