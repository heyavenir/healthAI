# MRD-EDGE: Ultrasensitive plasma-based monitoring of tumor burden using machine learning-guided signal enrichment

- 저자: Adam J. Widman (1저자), Dan A. Landau (교신), Claus Lindbjerg Andersen, Nicolas Robine 등. Weill Cornell, NY Genome Center, MSKCC, Aarhus University Hospital
- 저널: Nature Medicine 30(6):1655-1666, 2024-06-14. DOI [10.1038/s41591-024-03040-4](https://doi.org/10.1038/s41591-024-03040-4), PMID 38877116
- 무료 원고: [PMC7616143](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/)
- 코드: Cornell 비상업용 라이선스 (상업적 사용 불가). 데이터: EGA 접근 통제
- PDF: 저장소에 없음 (라이선스). [PMC에서 다운로드](https://pmc.ncbi.nlm.nih.gov/articles/PMC7616143/pdf/nihms-2005923.pdf) 후 `paper.pdf`로 두면 로컬에만 보관됨

> 표시 규칙: 초록에서 확인한 내용은 그대로 적고, 본문을 아직 읽지 않아 확인하지 못한 내용은 `확인 필요`를 붙였습니다.

## 한 줄 요약

혈액 속 극미량의 종양 DNA를 찾기 위해, 전장 유전체 시퀀싱(WGS)의 모든 조각을 ML로 "진짜 종양 신호인지, 시퀀싱 노이즈인지" 분류해서 신호를 농축한다.

## 배경: 왜 이 논문이 나왔나

- 수술이나 치료 후에도 남아 있는 아주 적은 암세포(MRD)는 영상으로 안 보인다. 혈액의 ctDNA로 찾으려 한다.
- 기존 방식은 소수의 변이 부위를 아주 깊게 읽는다(targeted deep sequencing). 그런데 혈액 한 번에 들어 있는 DNA 분자 수가 적어서, 종양 비율이 아주 낮으면 그 부위에 종양 조각이 아예 없을 수 있다.
- 같은 연구실의 전작 MRDetect (Zviran et al., Nat Med 2020)는 방향을 바꿨다. 소수 부위를 깊게 보지 않고, 종양의 수천~수만 개 변이를 유전체 전체에서 얕게 보고 합산한다. "깊이 대신 폭".
- 문제는 폭을 넓히면 시퀀싱 오류도 같이 늘어난다는 것. MRD-EDGE는 이 오류를 ML로 걸러낸다.

## 문제 정의 (ML 관점)

- 입력: 혈장 cfDNA WGS의 리드/조각 (환자의 종양 조직 WGS로 찾은 변이 목록과 함께 쓰는 tumor-informed 모드, 혈장만 쓰는 모드 둘 다 있음)
- 조각 단위 출력: 이 조각의 변이가 진짜 종양 유래인가, 오류인가 (이진 분류)
- 환자 단위 출력: 종양 비율(tumor fraction) 추정과 ctDNA 검출 여부
- 불균형: 종양 비율(TF)이 아주 낮아 ctDNA 조각이 희소하다. 극단적 불균형에서의 이상 탐지와 같다. 검출 한계 수치는 `확인 필요`

## 방법

초록 기준 두 모듈로 구성된다.

1. **MRD-EDGE_SNV**: 점 변이(SNV) 신호 분류기
   - 조각 단위 CNN과 지역(region) 단위 MLP의 앙상블
   - tumor-informed 모드와 혈장만 쓰는 모드가 있음
   - 입력 피처: 조각 길이, 염기 품질, 리드 내 위치, 주변 염기 문맥(trinucleotide context), 염색질 상태·복제 시점 같은 지역 정보 `확인 필요`
2. **MRD-EDGE_CNV**: 복제수 변이(CNV) 신호
   - 리드 깊이(read depth), B-allele frequency, 조각 길이 엔트로피를 사용

## 데이터와 평가

- 대장암, 폐암, 유방암(TNBC 재발 모니터링), 흑색종 등
- 혈장만 쓰는 모드로 면역관문억제제 치료 반응 모니터링 (흑색종, 폐암)
- 코호트 크기, 민감도/특이도 수치, 재발 예측 리드타임: `확인 필요` (본문 읽고 채우기)

## 핵심 결과

- MRD-EDGE_SNV: 이전 WGS 오류 제거 방식보다 SNV 신호 대 잡음비를 약 300배 개선 (초록)
- MRD-EDGE_CNV: 초고감도 CNV 검출에 필요한 이수성(aneuploidy) 규모를 1 Gb에서 200 Mb로 낮춤 → 더 많은 고형암에 적용 가능 (초록)
- 응용: 여러 암종의 수술 후 MRD 검출, 폐암 선행 면역치료 중 TF 변화 추적, 대장 선종(전암 단계)의 ctDNA 검출 (초록)
- 종양 조직 없이 혈장만으로 진행성 흑색종·폐암의 면역관문억제제 치료 중 TF 모니터링 (초록)
- 상세 수치는 본문 확인 후 기록

## 한계와 의문점

- tumor-informed 모드는 환자마다 종양 조직 WGS가 필요하다. 비용과 시간이 든다.
- 혈장 WGS 깊이가 상당히 필요하다 (구체 깊이 `확인 필요`).
- 코드는 비상업 라이선스라 회사에서 그대로 쓸 수 없다.

## 우리 일에 쓸 수 있는 것

- "노이즈 모델을 ML로 학습한다"는 아이디어는 DRAGEN MRD 같은 통계적 노이즈 모델의 개선 방향이 될 수 있다.
- 조각 단위 분류 후 환자 단위로 합산하는 구조는 Fragmentia-AI와 같다. 비교는 [comparison.md](../comparison.md).

## 모르는 용어

SNV, CNV, VAF, tumor fraction, tumor-informed, B-allele frequency, trinucleotide context, replication timing → [glossary.md](../../glossary.md)
