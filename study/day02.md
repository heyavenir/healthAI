# Day 02: 신호의 원천, 혈액 속 DNA 조각

> 오늘의 질문: 암 신호는 조각의 "내용"(변이)에 있나, 조각의 "모양"(길이·끝·위치)에 있나? 그리고 그 선택이 쓸 수 있는 양성 조각 수를 어떻게 바꾸나?

## 나란히 보기

| | MRD-EDGE (Nat Med 2024) | Fragmentia-AI (Cell Rep Med 2026) |
|---|---|---|
| 읽을 곳 | Introduction 전체, Results 첫 소절 (Fig 1b–d), Results "Multiple features enhance ctDNA detection with MRD-EDGE_CNV" (Fig 2a–e) | Introduction 2문단, Results "Study rationale and design", Fig 1A, Discussion 2·4문단 |
| 핵심 내용 [논문] | 표적 패널의 민감도는 표적 위치에서 건지는 ctDNA 조각 수에 막힌다. 그래서 혈장 WGS로 "sequencing breadth supplants sequencing depth": 게놈 전체의 SNV 수천 개와 CNV를 합산한다. 신호는 두 갈래다. **SNV**: 종양 변이를 담은 조각 (SBS 패턴, 조각 길이, 품질, 복제 시점·크로마틴). **CNV**: 구간별 read depth, BAF, 조각 길이 엔트로피 | 변이를 가진 ctDNA 분자는 소수라 대부분의 시퀀싱 정보가 버려진다. 대안은 cfDNA 조각화 패턴(fragmentome)이다. fragmentome은 기원 조직의 염색질 접근성과 뉴클레오솜 배치를 반영한다. 기존 방법(DELFI, Griffin, FRAGMA, FDI)은 WGS와 손으로 만든 피처가 필요하다. Fragmentia는 변이 비의존 특징을 언어 모델로 직접 배운다 |
| 핵심 숫자 [논문] | 패널 ctDNA 음성 요로상피암 환자의 약 40%가 재발 (Intro). 품질 필터로 cfDNA 인공물 약 90% 제거 (Results 1소절). plasma-only에서 평가하는 변이 보유 조각은 혈장 WGS당 약 10⁸개 (Results "Plasma-only"). CNV 검출에 필요한 이수성 >1 Gb (MRDetect) → 약 200 Mb (Abstract, Fig 2e). CNV 피처별 AUC at TF 5×10⁻⁵: read depth 0.92, BAF 0.95, 조각 길이 엔트로피 0.73 (Fig 2b–d) | 입력은 기존 깊이의 약 0.1%–1% (Summary). 상위 1% 점수 조각의 길이 154.53 ± 22.15 bp vs 무작위 166.15 ± 25.25 bp (학습셋, Fig 6A). 상위 조각은 GC도 낮다 (Fig 6B). 미국 암의 14%만 권장 검진으로 발견 (Discussion) |
| 신호 위치 [해석] | 조각의 **내용**. "이 위치에 종양과 같은 염기가 있나" + 구간 단위 **양**(복제 수) | 조각의 **모양**. 길이, 양 끝 서열, 놓인 위치. 내용(변이)은 아예 보지 않는다 (참조 서열을 입력으로 쓰므로, Day 6) |

Fig 1A [논문]: cfDNA 전체 ⊃ ctDNA ⊃ 변이를 가진 ctDNA. 변이 의존 접근은 가장 안쪽 집합만, 변이 비의존 접근은 ctDNA 전체를 신호로 쓴다.
Discussion [논문]: "needles in a haystack"(희귀 변이 사냥)에서 cfDNA의 "texture"(조각 질감) 포착으로 옮겨 간다고 스스로 요약한다.

## ML 관점

- **무엇이 같은가**: 둘 다 신호를 여러 갈래로 모은다. MRD-EDGE는 SNV + CNV 두 모델을 따로 두고, CNV 안에서도 depth·BAF·길이를 합친다. Fragmentia는 길이·GC·끝 서열을 한 모델이 함께 본다. 그리고 둘 다 조각 길이를 신호로 쓴다 (Day 11에서 다시).
- **무엇이 다른가**:
  - **양성 instance의 정의가 다르다.** MRD-EDGE_SNV의 양성 조각은 "종양 변이 위치를 덮은 ctDNA 조각"이다. Fragmentia의 양성 조각은 "ctDNA 조각 전부"다. 즉 양성 비율이 TF × (변이 위치를 덮을 확률) vs TF다 (Day 1 퀴즈 2와 연결).
  - **판별력의 근원이 다르다.** 변이는 조각 하나만으로도 거의 결정적인 증거다 (오류만 아니면). 모양은 확률적 증거다. 167 bp짜리 정상 조각도, 150 bp짜리 정상 조각도 흔하다. 그래서 MRD-EDGE는 오류(가짜 양성)를 거르는 데 힘을 쓰고, Fragmentia는 약한 증거 수천~수십만 개를 모으는 데 힘을 쓴다.
  - **피처 출처가 다르다.** MRD-EDGE의 피처는 "종양에서 어떻게 변이가 생기나"(SBS, 복제 시점)와 "시퀀서가 어떻게 틀리나"(PIR, 품질)에서 온다. Fragmentia의 피처는 "세포가 죽을 때 DNA가 어떻게 잘리나"(뉴클레오솜, 효소)에서 온다.
- **[해석] 기대 양성 조각 수, 대략 계산** (숫자는 예시, Day 3에 실제 설정으로 다시 계산):
  - MRD-EDGE_SNV: 종양 SNV 10,000개 × 깊이 30 × TF 10⁻⁵ ≈ **3개**의 변이 보유 ctDNA 조각. 그 3개를 약 10⁸개의 변이 보유 조각(대부분 오류·생식세포 변이) 속에서 찾는다. 그래서 오양성률이 극히 낮아야 한다.
  - Fragmentia 추론: 샘플당 128,000 조각 × TF 10⁻⁵ ≈ **1.3개**의 ctDNA 조각. TF 10⁻²면 약 1,280개. 학습에 고 VAF(중앙값 약 8%) 환자를 쓴 이유와, MRD 영역의 극저 TF에서 어디까지 되는지가 Day 12·13의 핵심 질문이 된다.
- **내가 이 문제를 받았다면 어떻게 했을까**: (세션에서 직접 적기)

## 오늘 필요한 배경지식

| 개념 | 한 줄 | 정리된 곳 |
|---|---|---|
| Signal sources in cfDNA (cfDNA 속 암 신호의 종류) | 변이, 복제 수, 메틸화, 조각 모양 | `genomics-101/02-cfdna-biology.md` |
| Fragment length ~167 bp and the nucleosome | 뉴클레오솜 때문에 약 167 bp, 종양 조각은 더 짧은 쪽 | `genomics-101/02-cfdna-biology.md` (Day 1) |
| Hematopoietic background (혈액세포 배경) | 정상 cfDNA 대부분은 혈액세포에서 온다 | `genomics-101/02-cfdna-biology.md` |
| Fragmentome (조각체) | 한 샘플의 조각 길이·끝·위치 패턴 전체 | `genomics-101/07-fragmentomics.md` |
| End motif (끝 서열) | 조각 양 끝 몇 염기의 서열. 잘린 방식의 흔적 | `genomics-101/07-fragmentomics.md` |
| Aneuploidy (이수성) | 염색체나 큰 구간의 복제 수가 비정상인 상태 | `genomics-101/06-cnv-aneuploidy.md` |
| DNA methylation (DNA 메틸화) | 염기에 붙는 화학 표지. 조직마다 패턴이 다르다 | `genomics-101/02-cfdna-biology.md` |

## 읽으면서 답할 질문

- [ ] MRD-EDGE Intro의 "sequencing breadth supplants sequencing depth"는 Day 1의 "깊이 vs 표본" 논리와 어떻게 이어지나?
- [ ] MRD-EDGE가 쓰는 신호 원천을 SNV 쪽 3개, CNV 쪽 3개 적어 보기.
- [ ] Fragmentia Introduction이 말하는 fragmentome의 생물학적 근거는? (한 문장)
- [ ] 변이는 "결정적 증거", 조각 모양은 "확률적 증거"다. 이 차이가 각 모델의 집계 방식에 어떤 압력을 주나?
- [ ] 두 논문 모두 조각 길이를 쓴다. 각각 어느 단위(조각 / 구간 / 샘플)에서 쓰나?

## 결과물: 신호 원천 비교 메모

먼저 직접 채우고, Claude가 검토해 확정한다.

| 칸 | MRD-EDGE | Fragmentia-AI |
|---|---|---|
| 신호가 사는 곳 (내용 / 모양 / 양) | | |
| 쓰는 신호 원천 목록 | | |
| 조각 하나의 증거력 (결정적 / 확률적) | | |
| 양성 조각의 정의 | | |
| 버리는 정보 | | |
| 이 선택의 대가 | | |

## 퀴즈 (다음 세션 복습용)

1. MRD-EDGE가 쓰는 신호 원천 두 갈래(SNV, CNV)에서 각각 대표 피처 두 개씩을 말하라.
2. (ML) 변이는 조각 하나로도 강한 증거지만, 조각 모양은 약한 증거다. 이 차이 때문에 두 모델이 가장 신경 쓰는 문제는 각각 무엇인가? (오양성 / 집계)
3. 종양 유래 cfDNA가 더 짧은 경향의 생물학적 이유로 Fragmentia Discussion이 든 가설은?
