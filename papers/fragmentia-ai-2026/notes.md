# Fragmentia-AI: Toward generalizable prediction of cancer signal using a cell-free DNA language model

- 저자: Yang Xu (1저자), Hua Bao, ..., Xue Wu, Yang Shao (교신으로 추정). 15명 중 10명이 Nanjing Geneseeq Technology 소속 (상업 회사)
- 저널: Cell Reports Medicine 7(7):102866, 2026-07-21 (온라인 2026-06-12). DOI [10.1016/j.xcrm.2026.102866](https://doi.org/10.1016/j.xcrm.2026.102866), PMID 42285091
- 무료 전문: [PMC13400139](https://pmc.ncbi.nlm.nih.gov/articles/PMC13400139/)
- 코드 / 데이터: `확인 필요`
- PDF: `paper.pdf` (직접 받아 넣어야 함)
- 보조 논문: Fragmentia-AI lymphoma (Cell Commun Signal 2026, DOI [10.1186/s12964-026-03115-4](https://doi.org/10.1186/s12964-026-03115-4), 오픈 액세스)

> 표시 규칙: 초록과 그림 설명에서 확인한 내용은 그대로 적고, 추정한 내용은 `추정`, 아직 못 본 내용은 `확인 필요`를 붙였습니다.

## 한 줄 요약

cfDNA 조각의 염기서열 자체를 언어 모델로 읽어서, 변이 정보 없이 아주 얕은 시퀀싱만으로 암 신호를 찾는다.

## 문제 정의 (ML 관점)

- 입력: 혈장 cfDNA 조각들의 서열. 일반 시퀀싱 깊이의 약 0.1~1% (초록). 타깃 패널 데이터와 0.1x 초저심도 WGS 모두 사용
- 출력: 환자 단위 암 / 비암 분류, 치료 후 예후 층화
- 단위: 조각 하나가 instance, 환자 한 명이 bag인 multiple-instance learning `추정` (그림에 "MIL weights" 표기)
- 특징: 변이 독립적(mutation-independent). 변이가 검출되지 않은 샘플에서도 작동한다고 주장

## 방법

- 모델: 언어 모델 + CLS 토큰 + MLP 분류 헤드 (Figure 1B)
- 토큰: 토큰 하나가 평균 약 4 염기 (Figure 6). BPE 계열 토크나이저로 `추정`
- 기반 모델 / 사전학습 데이터 / 학습 목표: `확인 필요`
  - 림프종 후속 논문은 DNABERT-2에 LoRA 미세조정과 attention pooling을 붙였다고 함. 본 논문도 같은지 `확인 필요`
- 해석: CLS 토큰 기준 attention과 MIL 가중치로 어떤 조각이 중요한지 본다. 종양 신호 조각은 더 짧은 경향

## 데이터와 평가

| 세트 | 구성 |
|---|---|
| 학습 | 231명 (비암 147, 치료 전 폐암 84) |
| 내부 검증 | 58명 (비암 37, 폐암 21) |
| 독립 테스트 | 184명 (비암 118, 수술 전 폐암 50, 수술 후 저위험 폐암 16) |
| 낮은 VAF 부분집합 | 115명 (비암 59, 암 56) |
| 변이 미검출 부분집합 | 127명 (비암 52, 암 75) |
| 범암종 0.1x ULP-WGS | 17개 암종 |
| 예후 | 수술 후 폐암 66명, 면역항암 후 폐암 133명 (Kaplan-Meier) |

- 조각 수를 1.28×10^3 ~ 1.28×10^7개로 줄여 가며 성능 변화 확인 (Figure 3)
- AUC, 민감도 수치: `확인 필요` (그림 이미지에만 있음)

## 핵심 결과

- 여러 암종과 임상 상황(수술 후, 면역항암 후 모니터링)에서 작동 (초록)
- VAF가 낮거나 변이가 검출되지 않는 샘플에서도 암 신호 검출 (초록)
- 패널 크기가 달라도 어느 정도 작동 ("partially panel-agnostic")

## 한계와 의문점

- 학습 세트가 폐암 중심이고 규모가 작다 (231명). 일반화 주장은 독립 코호트로 더 봐야 한다.
- 주요 저자가 회사 소속. 상업 제품과 연결된 연구다.
- MRD 검증용 수술 후 코호트는 16명뿐이다. MRD 성능 주장은 약하다.
- "변이 독립적"인데 무엇을 학습했는지(조각 길이? 말단 서열? 조직 기원?) 해석이 핵심 질문.

## 우리 일에 쓸 수 있는 것

- 조각 서열을 토큰화하고 MIL로 모으는 구조는 그대로 따라 해 볼 수 있다. DNABERT-2는 공개 모델이다.
- 아주 얕은 WGS에서도 신호가 있다면, MRD-EDGE식 tumor-informed 신호와 결합하는 방향을 생각해 볼 수 있다.

## 모르는 용어

cfDNA, ULP-WGS, fragmentomics, VAF, targeted panel, MIL, DNABERT → [glossary.md](../../glossary.md)
