# 강의 노트

[레포지토리 안내](../README.ko.md) | [English](README.md) | [한국어](README.ko.md)

> **최종 수정일:** 2026-12-20

## 강의 단원

| 단원 | 주제 | 문서 |
|:-----|:-----|:-----|
| [1주차 인공신경망 제어시스템 소개](Week01_Introduction-to-Neural-Network-Control-Systems/) | 시스템과 제어시스템의 정의, 역사 속의 제어시스템, 인공신경망 제어시스템의 개요, 제어 이론의 주요 개념, 개루프와 폐루프 제어, 피드백 제어 구조와 드론 고도 제어 예제, P, PI, PID 제어 | [강의 노트](Week01_Introduction-to-Neural-Network-Control-Systems/Concepts_Lecture.ko.md) |
| [2주차 제어시스템 기초](Week02_Basics-of-Control-Systems/) | 개루프와 폐루프 제어시스템, 시스템 모델링, 복소수의 직각 좌표 형식과 극좌표 형식, Euler 공식, 복소수의 연산, 1계와 2계 미분방정식 | [강의 노트](Week02_Basics-of-Control-Systems/Concepts_Lecture.ko.md) |
| [3주차 기초 공학수학](Week03_Fundamental-Engineering-Mathematics/) | Laplace 변환의 정의와 성질, 역 Laplace 변환과 부분분수 전개, 행렬의 연산과 역행렬, 연립일차방정식의 풀이 | [강의 노트](Week03_Fundamental-Engineering-Mathematics/Concepts_Lecture.ko.md) |
| [4주차 제어시스템 모델링 I](Week04_Control-System-Modeling-I/) | 직선 운동 시스템의 모델링, 회전 운동 시스템과 기어, 전기 회로, 직류 서보 모터와 로봇의 모델링 | [강의 노트](Week04_Control-System-Modeling-I/Concepts_Lecture.ko.md) |
| [5주차 제어시스템 모델링 II](Week05_Control-System-Modeling-II/) | 전달함수, 임펄스 응답, 특성방정식, 극점과 영점, 블록선도와 그 간소화 | [강의 노트](Week05_Control-System-Modeling-II/Concepts_Lecture.ko.md) |
| [6주차 제어시스템 모델링 III](Week06_Control-System-Modeling-III/) | 신호 흐름도와 Mason의 이득 공식, 1차와 2차 상태 변수 방정식, n차 상태 변수 방정식 | [강의 노트](Week06_Control-System-Modeling-III/Concepts_Lecture.ko.md) |
| [7주차 제어시스템 성능 I](Week07_Control-System-Performance-I/) | 제어시스템의 성능과 시험 입력, 1차 시스템의 과도 응답, 2차 시스템의 과도 응답 | [강의 노트](Week07_Control-System-Performance-I/Concepts_Lecture.ko.md) |
| [9주차 제어시스템 성능 II](Week09_Control-System-Performance-II/) | 응답 속도의 변화, 최대 초과량과 정착 시간, 극점의 위치에 따른 응답, BIBO 안정도, Routh-Hurwitz 판별법 | [강의 노트](Week09_Control-System-Performance-II/Concepts_Lecture.ko.md) |
| [10주차 제어시스템 성능 III](Week10_Control-System-Performance-III/) | 정상 상태 성능과 정상 상태 오차, 시스템 타입, 시스템 타입의 조건과 오차 상수 | [강의 노트](Week10_Control-System-Performance-III/Concepts_Lecture.ko.md) |
| [11주차 최적화 기반 PID 제어](Week11_Optimization-Based-PID-Control/) | PID 제어의 개요, P, PD, PI, PID 제어기의 특성, 경사 기반 최적화를 이용한 PID 이득 조정 | [강의 노트](Week11_Optimization-Based-PID-Control/Concepts_Lecture.ko.md) |
| [12주차 인공지능 개론](Week12_Introduction-to-Artificial-Intelligence/) | 인공지능의 역사, 지도 학습과 비지도 학습, 학습, 검증, 시험 데이터의 분할, R 값과 RMSE, 교차 검증, 강화 학습 | [강의 노트](Week12_Introduction-to-Artificial-Intelligence/Concepts_Lecture.ko.md) |
| [13주차 인공신경망 개론](Week13_Introduction-to-Artificial-Neural-Networks/) | 인공뉴런과 퍼셉트론, 활성화 함수, 손실 함수와 기울기, 역전파와 경사 하강법, 과적합과 정규화 | [강의 노트](Week13_Introduction-to-Artificial-Neural-Networks/Concepts_Lecture.ko.md) |
| [14주차 인공신경망 기반 제어시스템](Week14_Neural-Network-Based-Control-Systems/) | 인공신경망 제어의 간접 방식과 직접 방식, 행동 복제와 분포 이동, 역동역학 제어, 신경망 예측 제어, NARMA-L2 제어, 모델 기준 제어 | [강의 노트](Week14_Neural-Network-Based-Control-Systems/Concepts_Lecture.ko.md) |

## 보충 단원

수업에서 다루지 않은 상태 공간 제어 설계(상태 피드백, LQR, 모델 예측 제어)와 강화 학습 기반 제어를 보충한 단원입니다.

| 단원 | 주제 | 문서 |
|:-----|:-----|:-----|
| [15장 상태 피드백, LQR, 모델 예측 제어](Ch15_State-Feedback-LQR-and-Model-Predictive-Control/) | 상태 피드백과 도달 가능성, 극점 배치와 앞먹임 이득, 영차 유지 이산화와 이산 시간 안정성, 이산 시간 LQR과 Riccati 방정식, 가중치의 선택, 모델 예측 제어의 이동 구간 원리와 제약 처리, 학습한 모델을 쓰는 모델 예측 제어 | [강의 노트](Ch15_State-Feedback-LQR-and-Model-Predictive-Control/Concepts_Lecture.ko.md) |
| [16장 강화 학습 기반 제어](Ch16_Reinforcement-Learning-for-Control/) | 마르코프 결정 과정, 가치 함수와 Bellman 최적 방정식, 가치 반복과 정책 반복, Q-학습과 탐색, 심층 Q-네트워크, 정책 경사와 REINFORCE, 행위자-비평자, PPO, 모델 기반 방법과 모델 없는 방법의 비교, 인공신경망 제어와의 관계 | [강의 노트](Ch16_Reinforcement-Learning-for-Control/Concepts_Lecture.ko.md) |
