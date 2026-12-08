# 09. Clinical Context and Metrics (임상 맥락과 평가 지표)

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## MRD, minimal residual disease (미세잔존질환)

- **한 줄**: 수술이나 항암 뒤 영상에는 안 보이지만 몸에 남아 있는 암. 재발의 원인이다.
- **ML 비유**: 환자 단위 판정인데, 양성 증거가 거의 없는 극단적 불균형 이상 탐지다.
- **왜 중요한가**: MRD 양성이면 보조 치료(adjuvant)를 더 하고, 음성이면 불필요한 치료를 줄일 수 있다. 오판정의 비용이 양쪽 다 크다. 위음성은 재발을 놓치고, 위양성은 불필요한 항암을 부른다.
- **논문에서는**: [논문] 맞춤 표적 패널로 ctDNA 음성이 나온 요로상피암 환자의 약 40%가 재발했다. 민감도가 부족하다는 근거로 쓰인다. (처음 나온 곳: Day 1, MRD-EDGE Introduction 1문단)
- **더 보기**: [NCI: MRD 정의](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/minimal-residual-disease)

## Liquid biopsy (액체생검)

- **한 줄**: 종양 조직을 떼어 내는 대신 혈액으로 하는 검사. 채혈은 반복하기 쉬워서 치료 중 변화를 시계열로 따라갈 수 있다.
- **조금 더**: 혈액에서 보는 대상은 cfDNA 외에도 순환 종양세포(CTC), RNA, 단백질 등이 있다. 두 논문은 cfDNA만 본다.
- **논문에서는**: 두 논문 Introduction 1문단의 출발점이다. (처음 나온 곳: Day 1, MRD-EDGE Introduction 1문단)

## Adjuvant / neoadjuvant therapy, ICI (보조 치료, 선행 치료, 면역항암제)

- **한 줄**: 보조 치료(adjuvant)는 수술 후 재발을 막으려는 치료, 선행 치료(neoadjuvant)는 수술 전에 종양을 줄이는 치료다. 면역관문억제제(ICI)는 면역세포의 브레이크를 풀어 암을 공격하게 하는 약이다.
- **논문에서는**: [논문] MRD-EDGE는 폐암 선행 면역치료 중 TF 변화, 흑색종·폐암 ICI 치료 중 plasma-only 모니터링을 보인다. Fragmentia-AI는 면역치료 받은 폐암 133명의 예후를 본다 (Fig 1C). (처음 나온 곳: Day 1, MRD-EDGE Abstract / Fragmentia-AI Fig 1C)

## Continuous score and threshold at fixed specificity (연속 점수와 고정 특이도 임계값)

- **한 줄**: MRD 모델은 "암 있음/없음"을 바로 내지 않는다. 먼저 연속값(TF 추정치, Z-score, 암 점수)을 내고, 대조군(비암)에서 특이도가 정해진 값(보통 95%)이 되도록 임계값을 잡아 자른다.
- **ML 비유**: 출력은 score, 판정은 operating point 선택. 임계값은 모델이 아니라 대조군 분포가 정한다. 그래서 대조군이 바뀌면(다른 병원, 다른 시퀀서) 같은 모델이라도 판정이 달라진다.
- **조금 더**: 용도에 따라 특이도를 다르게 잡는다. 무증상 선별검사는 위양성이 비싸서 98–99.5%처럼 높게, 수술 후 MRD는 재발을 놓치는 것이 더 비싸서 90%처럼 낮게 잡을 수 있다. 연속값 자체도 쓸모가 있다. TF가 줄면 치료가 듣는다는 뜻이라 시계열로 추적한다.
- **논문에서는**: [논문] MRD-EDGE는 TF 추정치와 대조군 노이즈 분포 대비 Z-score를 낸다. Fragmentia-AI는 MLP 암 점수를 95% 특이도 기준으로 자른다. Fragmentia Discussion은 선별에는 >98–99.5%, 치료 후 감시에는 90% 특이도를 제안한다. (처음 나온 곳: Day 1, 두 논문 Abstract·Results)

