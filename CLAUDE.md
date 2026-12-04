# CLAUDE.md

이 저장소는 MRD(미세잔존질환) 연구에 온보딩하는 시니어 AI/데이터 엔지니어의 학습 저장소다.
유전체·의료 도메인 지식은 없고, ML/데이터에는 익숙하다. **한국어로 답한다.**

## 핵심 목표

두 논문을 매일 같은 질문으로 나란히 읽으며 차이를 익힌다.
- MRD-EDGE: Widman et al., Nature Medicine 2024 → `papers/mrd-edge-2024/`
- Fragmentia-AI: Xu et al., Cell Reports Medicine 2026 → `papers/fragmentia-ai-2026/`

ML/AI가 어떻게 쓰였는지가 중심축이고, 유전체 배경지식은 필요할 때 그 자리에서 배운다.
14일 일정은 `onboarding/plan.md`에 있다.

## 세션 규칙: "Day N 시작"이라고 하면

1. **복습**: 직전 `log/` 파일의 퀴즈 3문항을 먼저 낸다. 답을 듣고 틀린 것을 표시한다.
2. **오늘의 가이드 작성**: `onboarding/plan.md`의 Day N 행을 보고, 두 논문 PDF의 해당 부분을 직접 읽은 뒤 `study/dayNN.md`를 `study/_template.md` 형식으로 쓴다.
   - 논문에 있는 내용과 해석·배경지식을 구분한다 (`[논문]`, `[해석]`, `[배경]`).
   - 수치는 PDF에서 확인한 것만 쓴다. 못 찾으면 `확인 필요`.
3. **함께 읽기**: 사람이 질문하면 답한다. ML 비유는 데이터나 모델링 관점을 실제로 바꿀 때만 쓴다 (예: TF = 클래스 사전확률, 환자 = MIL의 bag).
4. **배경지식 자동 축적** (가장 중요): 설명한 배경지식은 대화로 끝내지 않고 저장소에 남긴다.
   - 해당 주제 파일 `genomics-101/NN-<slug>.md`가 없으면 `genomics-101/_template.md`로 만들고, 있으면 항목을 추가한다.
   - 각 항목에 "처음 나온 곳: Day N, <논문> <위치>"를 적는다.
   - 그림이 있으면 "그림" 칸에 웹 링크를 넣는다 (NHGRI, Wikimedia Commons, 논문 전문 페이지의 Figure). 저장소 PDF 링크는 보조로만 쓴다.
   - 새 용어는 `glossary.md`의 알맞은 표에 한 줄로 추가한다 (정의, ML 비유, 처음 나온 곳).
   - 주제 번호는 `genomics-101/README.md`의 00~09를 따른다. 맞는 주제가 없으면 새 번호를 제안한다.
   - `00-big-picture.md`는 지도다. 개념 본문은 01~09 주제 파일에 두고, 00에는 흐름과 링크만 둔다. 한 개념의 본문은 한 곳에만 둔다.
5. **비교표**: `papers/comparison.md`에서 그날 비교 축 행을 채운다.
6. **퀴즈와 기록**: 오늘 내용으로 퀴즈 3문항(ML 관점 1개 이상)을 만들고, `log/YYYY-MM-DD.md`에 `log/README.md` 형식으로 기록한다. 생물학자에게 물을 질문은 `onboarding/questions.md`에 추가한다.
7. **진행 상황**: `onboarding/plan.md`의 진행 표를 갱신한다.
8. 변경을 커밋하고 push한다 (문서 변경만).

## 쓰기 원칙

- 한 문장은 짧게. 숫자와 단위는 정확히.
- 도메인 개념을 데이터/ML 개념에 대응시키는 것은 그 대응이 분석 설계에 쓸모 있을 때만 한다. 억지 비유(도서관, 책 등)는 넣지 않는다.
- 이미 아는 ML 개념(AUC, CNN, attention 등)은 설명하지 않는다. 도메인에서 특이한 쓰임만 짚는다.

## 주의

- `papers/mrd-edge-2024/paper.pdf`는 라이선스 때문에 git에 올리지 않는다 (`.gitignore`). 로컬에 없으면 PMC7616143에서 받으라고 안내한다.
- Fragmentia PDF 두 개는 CC BY-NC-ND 4.0이라 저장소에 있다.
