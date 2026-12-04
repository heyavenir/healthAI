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
