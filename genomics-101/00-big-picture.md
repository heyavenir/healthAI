# 00. 큰 그림: 암, ctDNA, MRD

> 이 파일은 14일 학습 중 실제로 필요했던 배경지식이 쌓이는 곳이다. 항목은 등장한 순서대로 추가된다.

## cfDNA와 ctDNA

- **한 줄**: 세포가 죽을 때 DNA가 잘려 혈액으로 나온 조각이 cfDNA다. 그중 암세포에서 온 것이 ctDNA다.
- **ML 비유**: 수많은 서버(세포)가 섞어 내보내는 로그 스트림. ctDNA는 그중 고장 난 서버 하나가 남긴 로그 줄이다.
- **조금 더**: 건강한 사람의 cfDNA는 대부분 혈액세포에서 온다. DNA가 단백질(히스톤)에 감긴 부분이 잘리지 않고 남아서 조각 길이는 약 167 bp에 몰린다 (Day 2, 02에서 자세히).
- **논문에서는**: 두 논문 모두 첫 문장이 ctDNA다. (처음 나온 곳: Day 1, MRD-EDGE Abstract / Fragmentia-AI Introduction 1문단)
- **더 보기**: [Snyder 2016 (PMC4715266)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4715266/)

## Tumor fraction (TF)

- **한 줄**: 혈장 cfDNA 중 ctDNA의 비율.
- **ML 비유**: 샘플 안의 양성 클래스 비율. MRD 상황에서는 10⁻⁴~10⁻⁶ 수준이라, 백만 개 중 하나를 찾는 문제다.
- **논문에서는**: [논문] MRD-EDGE가 잰 수술 전 TF 중앙값은 3기 대장암 1.1×10⁻⁴, 선종 8.0×10⁻⁶. (처음 나온 곳: Day 1, MRD-EDGE Abstract. 수치는 Results "Fig. 4c" 문단)

## MRD (미세잔존질환)

- **한 줄**: 수술이나 항암 뒤 영상에는 안 보이지만 몸에 남아 있는 암. 재발의 원인이다.
- **ML 비유**: 환자 단위 이진 판정. 다만 양성 증거가 거의 없는 극단적 불균형 이상 탐지다.
- **왜 중요한가**: MRD 양성이면 보조 치료(adjuvant)를 더 하고, 음성이면 불필요한 치료를 줄일 수 있다. 오판정의 비용이 양쪽 다 크다.
- **논문에서는**: [논문] 맞춤 표적 패널로 ctDNA 음성이 나온 요로상피암 환자의 약 40%가 재발했다. 민감도가 부족하다는 근거로 쓰인다. (처음 나온 곳: Day 1, MRD-EDGE Introduction 1문단)
- **더 보기**: [NCI: MRD 정의](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/minimal-residual-disease)

## Tumor-informed와 plasma-only

- **한 줄**: 종양 조직을 먼저 시퀀싱해 그 환자의 변이 목록을 만들고 혈액에서 추적하면 tumor-informed, 혈액만 보면 plasma-only(tumor-naive)다.
- **ML 비유**: 환자별 prior가 있는 탐지 vs prior 없는 범용 분류기.
- **논문에서는**: MRD-EDGE는 기본이 tumor-informed이고, 신호 대 잡음이 충분히 커져서 흑색종·폐암에서는 plasma-only도 해 보였다. Fragmentia-AI는 처음부터 변이에 의존하지 않는다. (처음 나온 곳: Day 1, MRD-EDGE Abstract / Fragmentia-AI Fig 1A)
- **조금 더**: tumor-naive 방식이 쓰는 신호는 여러 가지다. 암에서 흔한 변이(공유 driver), DNA 메틸화 패턴, 복제수 변이(CNV), 조각 길이·위치·끝 서열(fragmentomics)이 있다. 환자별 변이 목록 대신 "암 유래 조각이 정상 조각과 통계적으로 다른 점"을 쓰는 셈이다 (→ 04, 06, 07).
- **그림**: [Fragmentia-AI Fig 1A](../papers/fragmentia-ai-2026/paper.pdf) (변이 의존 vs 비의존)

## 표적 패널과 WGS

- **한 줄**: 정해진 위치만 수만 번 읽는 방식(표적 패널)과 게놈 전체를 수십 번 읽는 방식(WGS).
- **ML 비유**: 일부 컬럼만 깊게 인덱싱 vs 전체 테이블을 얕게 스캔.
- **핵심 함정**: 표적 패널은 아무리 깊게 읽어도, 채혈한 혈액 안에 그 위치의 암 조각이 없으면 볼 수 없다. 깊이가 아니라 표본 수가 한계다.
- **논문에서는**: [논문] MRD-EDGE는 이 한계를 "너비가 깊이를 대체한다"로 푼다. Fragmentia-AI는 깊은 패널과 넓은 WGS 모두 비용과 확장성 문제가 있다고 보고, 아주 적은 입력(약 0.1%–1%)으로 푼다. (처음 나온 곳: Day 1, MRD-EDGE Introduction 2–3문단 / Fragmentia-AI Introduction 2문단)
