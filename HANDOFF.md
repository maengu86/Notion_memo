# Notion TIL 작업 인수인계

최종 업데이트: 2026-06-23  
작업 대상: Notion TIL 데이터베이스 정리 자동화/대행 작업

## 현재 상태

- 이 저장소는 다른 컴퓨터에서 Notion 정리 작업을 이어가기 위한 인수인계용입니다.
- 로컬 Codex 세션에서는 Notion 플러그인을 사용해 TIL 데이터베이스에 새 페이지를 생성해 왔습니다.
- GitHub 커넥터는 2026-06-23 기준 재인증이 필요하다고 응답했습니다.
  - 오류: `reauthentication required`
  - 로컬에서는 Git을 직접 사용했습니다.

## 사용자 커뮤니케이션 규칙

- 반드시 존댓말을 사용합니다.
- 반말을 사용하지 않습니다.
- 기존 Notion 페이지를 수정하거나 삭제해야 할 경우, 먼저 근거와 함께 수정 목록을 사용자에게 보여줍니다.
- 사용자가 최종적으로 진행하라고 말하기 전에는 기존 페이지를 임의 수정/삭제하지 않습니다.
- 새 페이지 생성은 사용자가 요청한 경우 진행 가능합니다.
- 제목, 날짜, 과목 태그는 기존 데이터베이스 형식과 번호 흐름을 확인한 뒤 생성합니다.

## Notion TIL 데이터베이스

데이터 소스:

```text
collection://eb2f1f90-4bc6-82e0-b9fb-0717c714d73f
```

주요 속성:

- `날짜`: date
- `과목`: multi_select
- `제목`: title

확인된 과목 태그:

- `bubble`
- `aws`
- `AI비즈니스`
- `figma`
- `python`
- `muchineLearning`
- `deepLearning`
- `naturalLanguageProcessing`
- `computerVision`

TIL 기본 섹션:

```markdown
## 📝 오늘 배운 내용 요약
## 💭 오늘의 회고
## 📚 참고자료
## 🔍 내일 학습 예정
```

## 최근 생성된 페이지

### 자연어처리

- `자연어처리 #6`
  - 날짜: 2026-06-18
  - 태그: `naturalLanguageProcessing`
  - 링크: https://app.notion.com/p/383f1f904bc681b4aa9dfa8173d4d3bd
  - 내용: Hugging Face, Transformer, KoELECTRA 감성분석, zero-shot classification

- `자연어처리 #7`
  - 날짜: 2026-06-19
  - 태그: `naturalLanguageProcessing`
  - 링크: https://app.notion.com/p/384f1f904bc68135b438f151fc1d4921
  - 내용: Hugging Face 내부 구성 요소, KoELECTRA 토큰화/모델 출력, 네이버 영화 리뷰 감성분류 전처리, 인코딩, 패딩, Transformer/BERT 계열 정리

### 컴퓨터비전

- `컴퓨터비전 #5`
  - 날짜: 2026-06-17
  - 태그: `computerVision`
  - 링크: https://app.notion.com/p/383f1f904bc681529e58fcbf2ab138ec
  - 내용: 이미지 URL과 base64 이미지 처리 등

- `컴퓨터비전 #6`
  - 날짜: 2026-06-18
  - 태그: `computerVision`
  - 링크: https://app.notion.com/p/383f1f904bc681f79a02dfa207e4f003
  - 내용: YOLO 이미지 세그멘테이션, Semantic/Instance/Panoptic Segmentation, 차량 파손 범위 예측 실습 흐름

- `컴퓨터비전 #7`
  - 날짜: 2026-06-19
  - 태그: `computerVision`
  - 링크: https://app.notion.com/p/384f1f904bc681e2a69dcf8d4a893d2a
  - 내용: YOLO 세그멘테이션 추가 실습, 차량 파손 모델 학습, 동물 세그멘테이션 개인 실습, Ultralytics Tracking

## 최근 작업 파일 출처

사용자 파일은 주로 아래 경로에서 전달됐습니다.

```text
C:\Users\aica02\Downloads
```

최근 사용한 파일:

- `ex03_Hugging_face_Transformer_library_맛보기.ipynb`
- `ex03_Hugging_face_Transformer_library_맛보기 (1).ipynb`
- `(배포용)_ex04_자연어처리_프로젝트010_네이버영화댓글감성분류_LSTM_BiLSTM_Attension_BERT_260618 (1).ipynb`
- `ex03_YOLO_이미지_세그먼트_실습.ipynb`
- `ex03_YOLO_이미지_세그먼트_실습 (1).ipynb`
- `실습__이미지_세그멘테이션(맹라현).ipynb`
- `ex04_트래킹.ipynb`

## 다음 컴퓨터에서 이어서 작업하는 방법

1. Codex에서 Notion 플러그인이 연결되어 있는지 확인합니다.
2. Notion 검색으로 대상 과목의 최신 번호를 확인합니다.
   - 예: `자연어처리`, `컴퓨터비전`
3. 사용자 요청의 날짜를 확인합니다.
   - "오늘"이라고 하면 현재 세션의 날짜와 timezone을 확인합니다.
4. 첨부된 `.ipynb`, `.pdf` 파일을 읽고 핵심 학습 내용을 추출합니다.
5. 기존 제목 흐름에 맞춰 새 제목을 정합니다.
   - 예: 기존 최신이 `컴퓨터비전 #7`이면 다음은 `컴퓨터비전 #8`
6. 새 Notion 페이지를 생성합니다.
7. 생성 후 반드시 다시 fetch해서 아래 항목을 검증합니다.
   - 제목
   - 날짜
   - 과목 태그
   - 본문 주요 내용
8. 사용자에게 생성 완료 링크를 간단히 보고합니다.

## Notion 작성 스타일

사용자 기존 문체에 맞춰 아래 형태를 유지합니다.

- 번호 목록 중심으로 정리합니다.
- 큰 섹션은 위 TIL 기본 섹션을 유지합니다.
- 이론과 실습 흐름을 함께 적습니다.
- 실습 코드의 목적, 주요 파라미터, 결과 해석을 적습니다.
- 회고에는 다음 항목을 자주 사용합니다.
  - `배운 점`
  - `어려운 점/개선할 점`
  - `액션 플랜`
  - `함께 나누고 싶은 점`

## 주의사항

- 사용자가 "추가로 한 것만"이라고 하면 이전 파일과 비교해서 추가된 셀/내용만 정리합니다.
- 사용자가 날짜를 직접 지정하면 오늘 날짜보다 사용자 지정 날짜를 우선합니다.
- 과목 태그는 한국어 제목과 별개로 영어/기존 태그를 사용합니다.
  - 자연어처리: `naturalLanguageProcessing`
  - 컴퓨터비전: `computerVision`
  - 딥러닝: `deepLearning`
  - 머신러닝: `muchineLearning`
- 기존 페이지를 고치는 작업은 사용자 승인 전까지 실행하지 않습니다.

## Git 관련

이 저장소 원격:

```text
https://github.com/maengu86/Notion_memo.git
```

2026-06-23 현재 이 문서는 로컬에서 작성됐고, GitHub 커넥터는 재인증이 필요했습니다. Git CLI가 PATH에는 없지만 아래 경로에 설치되어 있었습니다.

```text
C:\Program Files\Git\cmd\git.exe
```

사용한 로컬 작업 경로:

```text
C:\Users\aica02\Documents\Codex\Notion_memo
```
