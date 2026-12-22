# 🤖 ML Project Roadmap

> 머신러닝 입문서를 **직접 코딩하며** 끝까지 공부하고, 배운 내용으로 **나만의 머신러닝 프로젝트**를 완성하는 과정을 기록하는 저장소입니다.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-blue)

---

## 🎯 목표

1. 입문서의 예제를 **직접 타이핑하고 실행**하며 머신러닝의 기본 흐름(데이터 → 학습 → 평가)을 이해한다.
2. 각 개념을 **내 말로 정리**해서 설명할 수 있다.
3. 직접 고른 데이터로 **문제 정의부터 결과 공유까지** 하는 프로젝트를 완성한다.

## 🗺️ 진행 과정

```mermaid
flowchart LR
    A[📘 Phase 1<br/>입문서 학습] --> B[💡 Phase 2<br/>프로젝트 기획]
    B --> C[🔍 데이터 수집 · EDA]
    C --> D[⚙️ 전처리 · 모델링]
    D --> E[📊 평가 · 개선]
    E --> F[🚀 결과 공유 · 회고]
```

| Phase | 내용 | 결과물 | 진행 |
|---|---|---|---|
| 1 | 머신러닝 입문서 학습 (예제 실습 + 개념 정리) | [01-study](./01-study) 노트북 + 정리 노트 | 🟨 |
| 2 | 개인 머신러닝 프로젝트 기획 → 개발 → 공유 | [02-project](./02-project) 기획서 + 노트북 + 결과 | ⬜ |

> ⬜ 예정 · 🟨 진행 중 · ✅ 완료

## 📂 폴더 구조

```
ml-project-roadmap/
├── 01-study/
│   ├── notebooks/   # 책 예제 실습 (.ipynb)
│   └── notes/       # 챕터별 개념 정리 (.md)
├── 02-project/      # 프로젝트 기획 · 진행 기록
└── docs/
    └── study-log.md # 주간 학습 기록 (회고)
```

## 📝 기록 방식

- 챕터를 끝낼 때마다 `01-study/notebooks`에 실습 노트북, `01-study/notes`에 정리 노트를 올립니다.
- 매주 [docs/study-log.md](./docs/study-log.md)에 **배운 것 · 막힌 것 · 다음 주 목표**를 남깁니다.
- 주간 목표는 GitHub Issue(`주간 목표` 템플릿)로 만들고, 끝나면 닫습니다.

### 커밋 메시지 규칙

| 태그 | 의미 | 예시 |
|---|---|---|
| `study` | 책 예제 실습 | `study: 1장 생선 분류 실습` |
| `notes` | 개념 정리 | `notes: k-최근접 이웃 정리` |
| `project` | 프로젝트 작업 | `project: 데이터 전처리` |
| `docs` | 문서·회고 | `docs: 1주차 회고 작성` |

## 🙋 About

- 🎓 (소속 · 학년을 직접 적어 주세요)
- 📚 함께 진행 중: [winter-backend-roadmap](https://github.com/sxxhyx04/winter-backend-roadmap)
