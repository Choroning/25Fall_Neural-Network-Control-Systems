# [2025학년도 가을학기] 인공신경망제어시스템

![Last Commit](https://img.shields.io/github/last-commit/Choroning/25Fall_Neural-Network-Control-Systems)
![Languages](https://img.shields.io/github/languages/top/Choroning/25Fall_Neural-Network-Control-Systems)

이 레포지토리는 인공신경망제어시스템 과목의 강의 노트와 수업 결과물을 정리한 아카이브입니다.

*작성자: 박철원 (고려대학교(세종), 컴퓨터소프트웨어학과) - 2025년 기준 2학년*
<br><br>

## 📑 목차

- [레포지토리 소개](#about-this-repository)
- [강의 정보](#course-information)
- [사전 요구사항](#prerequisites)
- [레포지토리 구조](#repository-structure)
- [라이선스](#license)

---


<br><a name="about-this-repository"></a>
## 📝 레포지토리 소개

- `Lecture-Notes/`에는 주차별(`Week01`, `Week02` 등)로 그 주의 강의 세 편을 정리한 강의 노트가 있습니다. `Ch15`와 `Ch16`은 수업에서 다루지 않은 상태 공간 제어 설계(상태 피드백, LQR, 모델 예측 제어)와 강화 학습 기반 제어를 보충한 단원이며, 참고한 외부 자료는 각 단원의 참고 문헌에 있습니다.
- `Coursework/`에는 과제마다 문제를 옮긴 과제 안내문과, 문제마다 개념과 풀이 과정을 설명한 과제 해설이 있습니다.
- 모든 강의 노트와 해설 문서는 영어(`.md`)와 한국어(`.ko.md`) 파일이 짝을 이룹니다.

> **🤖 생성형 AI 도구 사용**
> 이 레포지토리는 문서화에 [Claude Code](https://claude.ai/download)를 사용합니다.

<br><a name="course-information"></a>
## 📚 강의 정보

- **학기:** 2025학년도 가을학기 (9월 - 12월)
- **소속:** 고려대학교(세종)

|학수번호      |강의명    |이수구분|교수자|개설학과|
|:----------:|:-------|:----:|:------:|:----------------|
|`DAMO335-00`|인공신경망제어시스템|전공선택|이웅기 교수|미래모빌리티학과|

### 과목 개요

기계 시스템과 전기 시스템을 포함하는 공학 시스템의 모델링과 인공신경망에 기반한 제어 방법을 배우는 전공선택 과목으로, 피드백 제어시스템의 해석과 성능, PID 제어, 인공지능과 인공신경망의 기초, 인공신경망 제어기를 다룹니다. 교수자, 수업 일정, 평가, 수업 운영 규정, 진도는 [강의 정보 문서](Course-Information.ko.md)에 정리했습니다.

<br><a name="prerequisites"></a>
## ✅ 사전 요구사항

- 기초미적분학및연습과 일반미적분학및연습 선수강 (권장)
- MATLAB 사용 능력 (강의계획서의 필수 요건)

- **💻 개발 환경**

| 도구 | 회사 |  운영체제  | 비고 |
|:-----|:-------:|:----:|:------|
|MATLAB|MathWorks|macOS|강의계획서의 필수 도구|

<br><a name="repository-structure"></a>
## 🗂 레포지토리 구조

```plaintext
25Fall_Neural-Network-Control-Systems
├── Lecture-Notes               Weekly lecture notes and supplementary units
├── Coursework                  Assignments and explanations
├── images                      Figures for all documents
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

단원 목록은 [`Lecture-Notes` 색인](Lecture-Notes/README.ko.md)에, 과제는 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.

<br><a name="license"></a>
## 🤝 라이선스

이 레포지토리의 문서(강의 노트, 해설, 요약지)는 [CC BY-NC-SA 4.0](LICENSE), 코드는 [PolyForm Noncommercial 1.0.0](LICENSE-CODE)에 따라 배포됩니다. 강의자료와 교재에서 가져온 그림과 예제 코드, 강의가 배포한 과제 원본과 템플릿 코드는 원저작자에게 권리가 있으며 이 라이선스의 대상이 아닙니다.

---
