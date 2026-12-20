# Course Information

[Repository Guide](README.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **Last Updated:** 2026-12-20

## Table of Contents

- [1. Instructor and Research Lab](#1-instructor-and-research-lab)
- [2. Schedule and Class Format](#2-schedule-and-class-format)
- [3. Assessment](#3-assessment)
- [4. Course Policies](#4-course-policies)
- [5. Weekly Plan and Progress](#5-weekly-plan-and-progress)
- [6. References](#6-references)

---

<br>

## 1. Instructor and Research Lab

- **Instructor:** Prof. Unggi Lee
- **Office Hours:** Thursday 14:00 ~ 15:00, in the instructor's office, Room 401, Industry-Academic Cooperation Building.

---

<br>

## 2. Schedule and Class Format

- **Course Description:** The course explores the modeling of engineering systems, including mechanical and electrical systems, and control methods based on artificial neural networks. Students learn why system modeling and control are needed through feedback control system examples, and build the ability to analyze and control a given system by learning general system analysis and control methodologies as well as control methodologies that use artificial neural networks.
- **Course Type:** Major elective
- **Department:** Department of Autonomous Mobility (offered as a shared course; the course code in the Autonomous Driving Systems major of the DSC shared university is `DSC-211031`)
- **Intended For:** Third-year students
- **Prerequisites:** Basic Calculus and Exercises, General Calculus and Exercises (recommended prior courses)
- **Credits:** 3 credits (3 hours per week)
- **Class Times:** Tuesday 14:00 ~ 14:50, Wednesday 10:00 ~ 11:50
- **Classroom:** Science and Technology Building 1, Room 227A
- **Class Format:** The course is taught through theory lectures, distributed every week as three videos, each accompanied by lecture slides of the same title. MATLAB is required.

---

<br>

## 3. Assessment

| Item | Weight |
|:-----|-----:|
| Midterm Exam | 35% |
| Final Exam | 35% |
| Assignments | 20% |
| Attendance | 10% |

- **Grading:** Assessment scores are made public.
- **Assignments:** There were four assignments in total, and the assignment handouts and explanations are in the [`Coursework` index](Coursework/README.md).
- **Midterm Exam:** Held in week 8.
- **Midterm Exam Scope:** from the `1-1. 인공신경망 제어시스템` deck through the `7-3. 2차 시스템의 과도 성능 응답` deck, that is, Weeks 1-7.
- **Final Exam:** Held in week 15.
- **Final Exam Scope:** from the `9-1. 응답 속도 변화` deck through the `14-3. 인공신경망 제어기 II` deck, that is, Weeks 9-14.

---

<br>

## 4. Course Policies

- The syllabi state no separate course policies.

---

<br>

## 5. Weekly Plan and Progress

| Week | Class Dates (Tue, Wed) | Planned Topic | Lecture Decks Covered |
|:-----|:-----|:-----|:-----|
| W01 | 9/2, 9/3 | Introduction | 1-1. 인공신경망 제어시스템<br>1-2. 제어 이론<br>1-3. 제어시스템 |
| W02 | 9/9, 9/10 | Basics of Control Systems | 2-1. 개방루프 및 폐쇄루프 제어시스템<br>2-2. 복소수<br>2-3. 미분방정식 |
| W03 | 9/16, 9/17 | Fundamental Engineering Mathematics | 3-1. 라플라스 변환 I<br>3-2. 라플라스 변환 II<br>3-3. 행렬<br>HW#1 (due 9/26) |
| W04 | 9/23, 9/24 | Control System Modeling I | 4-1. 직선 운동<br>4-2. 회전 운동<br>4-3. 전기 회로 |
| W05 | 9/30, 10/1 | Control System Modeling II | 5-1. 전달 함수<br>5-2. 특성방정식<br>5-3. 블록선도 |
| W06 | 10/7, 10/8 | Control System Modeling III | 6-1. 신호 흐름도<br>6-2. 1, 2차 상태 변수 방정식<br>6-3. n차 상태 변수 방정식<br>HW#2 (due 10/14) |
| W07 | 10/14, 10/15 | Control System Performance I | 7-1. 제어시스템 성능 개요<br>7-2. 1차 시스템의 과도 성능 응답<br>7-3. 2차 시스템의 과도 성능 응답 |
| W08 | 10/21, 10/22 | Midterm | - |
| W09 | 10/28, 10/29 | Control System Performance II | 9-1. 응답 속도 변화<br>9-2. 극점의 위치에 따른 응답<br>9-3. 제어시스템 안정도 |
| W10 | 11/4, 11/5 | Control System Performance III | 10-1. 정상 상태 성능<br>10-2. 시스템 타입 개요<br>10-3. 시스템 타입 조건<br>HW#3 (due 11/14) |
| W11 | 11/11, 11/12 | Optimization-Based PID Control | 11-1. PID 제어 개요<br>11-2. PID 제어<br>11-3. 최적화 및 PID 제어 |
| W12 | 11/18, 11/19 | Introduction to Artificial Intelligence | 12-1. 인공지능의 역사<br>12-2. 학습 타입 I<br>12-3. 학습 타입 II<br>HW#4 (due 12/5) |
| W13 | 11/25, 11/26 | Basics of Artificial Neural Networks | 13-1. 인공뉴런<br>13-2. 인공신경망 학습 I<br>13-3. 인공신경망 학습 II |
| W14 | 12/2, 12/3 | Neural Network Control System | 14-1. 인공신경망 제어 개요<br>14-2. 인공신경망 제어기 I<br>14-3. 인공신경망 제어기 II |
| W15 | 12/9, 12/10 | Final exam | - |

`Ch15` and `Ch16` are supplementary units on state-space control design (state feedback, LQR, model predictive control) and on reinforcement-learning-based control, which the classes did not cover, so they correspond to no week in the progress table above.

---

<br>

## 6. References

| Type | Contents |
|:-----|:-----|
| Main Textbook | Class handouts (lecture notes) |
| Lecture Materials | Weekly lecture videos and slides provided by the instructor (lecture materials of the DSC shared university) |
| Reference Book | 임동진, *제어 시스템 공학*, 개정판. 파주: 생능출판사, 2019. (source of some figures and examples in the Week 7, 9, and 10 slides) |
| Reference Documents | The MathWorks Deep Learning Toolbox documentation on designing neural network predictive controllers and model reference controllers (cited in the Week 14 slides) |
| Supplementary-Unit Reference | Chapter 15: K. J. Åström and R. M. Murray, *Feedback Systems: An Introduction for Scientists and Engineers*, 2nd ed. Princeton, NJ, USA: Princeton University Press, 2021. J. B. Rawlings, D. Q. Mayne, and M. M. Diehl, *Model Predictive Control: Theory, Computation, and Design*, 2nd ed. Santa Barbara, CA, USA: Nob Hill Publishing, 2017. Massachusetts Institute of Technology, "6.310: Dynamic system modeling and control design," Fall 2025. https://introcontrol.mit.edu/fall25 M. Pavone and D. Gammelli, "AA 203: Optimal and learning-based control," Stanford University, Spring 2025. https://stanfordasl.github.io/aa203/sp2425<br>Chapter 16: R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. Cambridge, MA, USA: MIT Press, 2018. S. Levine, "CS 285: Deep reinforcement learning," University of California, Berkeley. https://rail.eecs.berkeley.edu/deeprlcourse/ B. Recht, "A tour of reinforcement learning: The view from continuous control," *Annual Review of Control, Robotics, and Autonomous Systems*, vol. 2, pp. 253-279, 2019. |
