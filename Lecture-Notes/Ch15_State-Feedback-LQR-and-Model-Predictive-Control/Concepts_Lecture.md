# Chapter 15 — State Feedback, LQR, and Model Predictive Control

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Decide with the reachability matrix whether state feedback can move the poles, and find the state feedback gain and the feedforward gain by matching coefficients
> 2. Discretize a continuous-time state-space model with a zero-order hold and explain how continuous-time poles map to discrete-time poles
> 3. Explain the cost function, the Riccati equation, and the optimal gain of discrete-time LQR, and interpret how the response changes with the weights
> 4. Explain the receding-horizon principle and the finite-horizon optimization problem of model predictive control, and compare it with saturated LQR when constraints are present
> 5. Interpret the neural network predictive control of Week 14 as model predictive control with a learned model

---

## Table of Contents

- [1. State Feedback and Pole Placement](#1-state-feedback-and-pole-placement)
  - [1.1 State Feedback](#11-state-feedback)
  - [1.2 Reachability](#12-reachability)
  - [1.3 Pole Placement Example](#13-pole-placement-example)
  - [1.4 Feedforward Gain and State Estimation](#14-feedforward-gain-and-state-estimation)
- [2. Discrete-Time Models](#2-discrete-time-models)
  - [2.1 Zero-Order-Hold Discretization](#21-zero-order-hold-discretization)
  - [2.2 Discrete-Time Poles and Stability](#22-discrete-time-poles-and-stability)
- [3. Linear Quadratic Regulator](#3-linear-quadratic-regulator)
  - [3.1 Cost Function](#31-cost-function)
  - [3.2 Riccati Equation and Optimal Gain](#32-riccati-equation-and-optimal-gain)
  - [3.3 Choosing the Weights](#33-choosing-the-weights)
- [4. Model Predictive Control](#4-model-predictive-control)
  - [4.1 Receding-Horizon Principle](#41-receding-horizon-principle)
  - [4.2 Finite-Horizon Optimization Problem](#42-finite-horizon-optimization-problem)
  - [4.3 Example with Constraints](#43-example-with-constraints)
  - [4.4 Learned Models and Model Predictive Control](#44-learned-models-and-model-predictive-control)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. State Feedback and Pole Placement

The PID controller of Week 11 sets the input from one output error and its integral and derivative. When the system is written as state variable equations, as in Sections 2 and 3 of Week 6, and every state can be measured, the input can be set from the whole state. This chapter covers how to place the poles of such a controller where we want them (Section 1), the discrete-time model needed to implement it on a computer (Section 2), the optimal gain that minimizes a cost function (Section 3), and model predictive control, which handles constraints directly (Section 4). Current control courses still treat these topics as the core of state-space design [1], [2].

### 1.1 State Feedback

The state variable equations of a linear time-invariant system are as follows (Week 6 Section 2.6).

```math
\dot{x} = Ax + Bu, \qquad y = Cx
```

We set the input as a linear combination of the states plus the reference input $r$.

```math
u = -Kx + k_f r
```

> **Definition:** **State feedback** is a control method that forms the control input by multiplying the whole measured state vector by a gain matrix $K$.

With one input and $n$ states, $K$ is a $1 \times n$ row vector, and $k_f$ is the **feedforward gain** that multiplies the reference input [3]. Substituting this input into the state equation gives the closed-loop system.

```math
\dot{x} = (A - BK)x + Bk_f\,r, \qquad y = Cx
```

As Week 6 Section 3.6 showed, the poles of a state equation are the eigenvalues of its state matrix, so the closed-loop poles are the eigenvalues of $A - BK$. Choosing $K$ is therefore choosing the closed-loop poles. Since the pole locations set the maximum overshoot and the settling time, as seen in Week 9, we first choose poles that give the desired transient response and then find the $K$ that produces them. This is called **pole placement**.

The example of this chapter is the mass-spring-damper system of Week 11 Section 2.1 ($m = 1$ kg, $b = 10$ N s/m, $k = 20$ N/m). Taking the displacement as $x_1$ and the velocity as $x_2 = \dot{x}_1$, the equation of motion $\ddot{x}_1 = u - 10\dot{x}_1 - 20x_1$ gives the following state equation. The input $u$ is the external force $f$ (N).

```math
\dot{x} = \begin{bmatrix} 0 & 1 \\ -20 & -10 \end{bmatrix} x + \begin{bmatrix} 0 \\ 1 \end{bmatrix} u, \qquad y = \begin{bmatrix} 1 & 0 \end{bmatrix} x
```

Since $\det(sI - A) = s^2 + 10s + 20$, the open-loop poles are $-5 \pm \sqrt{5}$, about $-2.76$ and $-7.24$, the same as the plant poles found in Week 11 Section 2.2.

### 1.2 Reachability

To move the poles anywhere with state feedback, the input must be able to affect every state. The matrix that tests this property is the **reachability matrix**.

```math
W_r = \begin{bmatrix} B & AB & A^2B & \cdots & A^{n-1}B \end{bmatrix}
```

> **Definition:** **Reachability** is the property that for any initial state and any target state there is an input that moves the system from one to the other in finite time. Discrete-time texts sometimes call the same definition **controllability** [4].

A linear system is reachable when $W_r$ has rank $n$, and with one input this condition is the same as $W_r$ being nonsingular [3]. For a reachable single-input system, state feedback can make the closed-loop characteristic polynomial any desired polynomial of degree $n$ [3].

> **[Linear Algebra]** The rank of a matrix is the largest number of linearly independent columns. A square matrix has an inverse when its rank equals its size, that is, when its determinant is not zero.

In the example $AB = [1 \ \ {-10}]^T$, so $W_r = \begin{bmatrix} 0 & 1 \\ 1 & -10 \end{bmatrix}$ and $\det W_r = -1 \ne 0$. The system is therefore reachable, and both poles can be placed anywhere.

> **Caution:** If the input cannot reach some state, the pole of that state does not move under feedback. For example, with $A = \mathrm{diag}(-1, -2)$ and $B = [1 \ \ 0]^T$, $W_r = \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix}$ has rank 1, and the second state follows $\dot{x}_2 = -2x_2$ whatever the input, so no $K$ changes the pole $-2$.

### 1.3 Pole Placement Example

With $K = [k_1 \ \ k_2]$, the closed-loop matrix and characteristic polynomial are as follows.

```math
A - BK = \begin{bmatrix} 0 & 1 \\ -20 - k_1 & -10 - k_2 \end{bmatrix}, \qquad \det(sI - A + BK) = s^2 + (10 + k_2)s + (20 + k_1)
```

To place the closed-loop poles at $-10 \pm 10j$, the desired characteristic polynomial is $(s + 10)^2 + 100 = s^2 + 20s + 200$, so matching coefficients gives $10 + k_2 = 20$ and $20 + k_1 = 200$, that is, $k_2 = 10$ and $k_1 = 180$. Matching coefficients in this way is the direct method for problems with few states [3].

These poles correspond to $\omega_n = \sqrt{200} \approx 14.1$ rad/s, $\zeta\omega_n = 10$, and $\zeta = 1/\sqrt{2} \approx 0.707$ (Week 7). By the formula of Week 9 Section 1.5 the maximum overshoot is $e^{-\zeta\pi/\sqrt{1 - \zeta^2}} = e^{-\pi} \approx 4.3\%$, and by the estimate of Week 11 Section 2.3 the 2% settling time is $4/(\zeta\omega_n) = 0.4$ s.

The code of this chapter was written and run in Python 3 (NumPy 2.3, SciPy 1.17) instead of MATLAB. The code below checks the reachability, the closed-loop poles, and the feedforward gain of Section 1.4.

```python
import numpy as np

A = np.array([[0.0, 1.0], [-20.0, -10.0]])
B = np.array([[0.0], [1.0]])
C = np.array([[1.0, 0.0]])

Wr = np.hstack([B, A @ B])         # reachability matrix
print(np.linalg.matrix_rank(Wr))   # 2: reachable

K = np.array([[180.0, 10.0]])
Acl = A - B @ K
print(np.linalg.eigvals(Acl))      # closed-loop poles
kf = -1.0 / (C @ np.linalg.solve(Acl, B))[0, 0]
print(kf)                          # feedforward gain
```

```text
2
[-10.+10.j -10.-10.j]
200.0
```

Figure 1 compares the unit step response with that of a design with poles at $-5 \pm 5j$ ($K = [30 \ \ 0]$, $k_f = 50$). The two designs have the same $\zeta$, so their maximum overshoot is the same 4.3%, and the $-10 \pm 10j$ design, whose poles are twice as far from the origin, is twice as fast. The simulated 2% settling times are 0.84 s and 0.42 s.

![Figure 1. Closed-loop unit step responses for two pole placements](../../images/Ch15_Pole-Placement-Step.png)

*Figure 1. Closed-loop unit step responses for two pole placements*

Because $u = -k_1x_1 - k_2x_2 + k_fr$ multiplies the position and the velocity by gains, it has the same structure as the PD control of Week 11 Section 2.4, which multiplies the error and its derivative by gains. For a constant reference, PD control is the case $k_f = k_1$ and leaves a steady-state error, whereas state feedback sets $k_f$ separately and removes that error.

### 1.4 Feedforward Gain and State Estimation

We choose $k_f$ so that the final value of $y$ for a step input equals $r$. At steady state $\dot{x} = 0$, so $x = -(A - BK)^{-1}Bk_f\,r$, and setting $y = Cx = r$ gives the following [3].

```math
k_f = \frac{-1}{C(A - BK)^{-1}B}
```

The closed-loop transfer function of the example is $k_f/(s^2 + 20s + 200)$, so the final value theorem of Week 10 Section 1.2 also gives $k_f = 200$.

State feedback assumes that every state is measured. If only the position of the example is measured, we build an **observer**, which estimates the state from the measured output and the model, and use the estimated state $\hat{x}$ in $u = -K\hat{x} + k_f r$. Observer design and the choice of its gain are treated together with state feedback as basic topics of state-space design [1].

---

<br>

## 2. Discrete-Time Models

### 2.1 Zero-Order-Hold Discretization

A controller that implements LQR in practice and the model predictive control of Section 4 are computed on a computer every sample period $T$, so they need a discrete-time model. If we assume a **zero-order hold (ZOH)**, which holds the input constant over one period as in the note box of Week 14 Section 2.1, the solution of the continuous-time model gives a discrete-time model that links the states at the sample times exactly.

```math
x(k+1) = A_d\,x(k) + B_d\,u(k), \qquad A_d = e^{AT}, \qquad B_d = \int_0^T e^{A\tau}\,d\tau\;B
```

$A_d$ and $B_d$ are the $\mathbf{\Phi}$ and $\mathbf{\Gamma}$ of Week 14 Section 2.1. SciPy's `cont2discrete` performs this computation when `method='zoh'` and returns the discretized $(A_d, B_d, C_d, D_d, T)$ [5]. We discretize the example with $T = 0.05$ s.

```python
from scipy.signal import cont2discrete

D = np.array([[0.0]])
T = 0.05
Ad, Bd, Cd, Dd, dt = cont2discrete((A, B, C, D), T,
                                   method='zoh')
print(Ad.round(4))
print(Bd.round(5))
print(np.linalg.eigvals(Ad))
print(np.exp(np.linalg.eigvals(A) * T))
```

```text
[[ 0.9788  0.039 ]
 [-0.7804  0.5886]]
[[0.00106]
 [0.03902]]
[0.87092745 0.69641927]
[0.87092745 0.69641927]
```

### 2.2 Discrete-Time Poles and Stability

The last two lines of the output agree because the eigenvalues of $A_d = e^{AT}$ are $e^{pT}$ for the eigenvalues $p$ of $A$. Zero-order-hold discretization thus maps a continuous-time pole $p$ to the discrete-time pole $z = e^{pT}$.

A continuous-time system is stable when every pole has a negative real part (Week 9 Section 3.2). Since $\vert z\vert = e^{\mathrm{Re}(p)\,T}$ for $z = e^{pT}$, a pole with a negative real part maps to a $z$ of magnitude less than 1. A discrete-time system is therefore stable when every pole lies inside the unit circle of the complex plane.

The open-loop poles $-2.76$ and $-7.24$ of the example map to $0.871$ and $0.696$, and the closed-loop poles $-10 \pm 10j$ of Section 1.3 map to $e^{(-10 \pm 10j)(0.05)} = 0.532 \pm 0.291j$, whose magnitude is $e^{-0.5} \approx 0.607$. The smaller the pole magnitude, the more the state shrinks per sample and the faster the response.

---

<br>

## 3. Linear Quadratic Regulator

### 3.1 Cost Function

Pole placement leaves the choice of pole locations to the designer, and its equations do not show the price that the input grows as the poles move farther out. If we choose a cost function instead of poles and find the gain that minimizes the cost, one expression weighs the speed of the response against the size of the input [3]. The cost function of a discrete-time system is as follows.

```math
J = \sum_{k=0}^{\infty} \Big( x(k)^T Q\, x(k) + u(k)^T R\, u(k) \Big)
```

> **Definition:** The **linear quadratic regulator (LQR)** is the state feedback controller that minimizes the sum $J$ of quadratic state and input costs for a linear system.

$Q$ is a positive semidefinite and $R$ a positive definite symmetric matrix. A larger $Q$ puts more weight on driving the state to 0 quickly, and a larger $R$ puts more weight on saving input. The roles that the tracking-error term and the input-increment term multiplied by $\rho$ play in the performance index of Week 14 Section 2.5 are played here by $Q$ and $R$.

The problem of this chapter is a regulation problem. The mass is pulled to $x_1 = 1$ m and released from rest at $x(0) = [1 \ \ 0]^T$, and the goal is to return it quickly to the origin $x = 0$. The weight $Q = \mathrm{diag}(100, 1)$ penalizes the position error more than the velocity, and $R$ is varied in Section 3.3.

### 3.2 Riccati Equation and Optimal Gain

Showing backward, one step at a time from the last step, that the minimum cost with $j$ steps remaining is a quadratic form $x^T P_j\, x$ of the state gives the **Riccati recursion** that updates $P_j$ and the optimal input $u = -K_j x$ of each step. Computing the optimal cost backward from the end in this way is **dynamic programming**, and discrete-time LQR is its standard application [2], [4]. When the horizon is infinitely long, $P_j$ converges to a constant matrix $P$, which solves the following **discrete-time algebraic Riccati equation (DARE)** [6].

```math
P = Q + A_d^T P A_d - A_d^T P B_d \big( R + B_d^T P B_d \big)^{-1} B_d^T P A_d
```

The optimal input is state feedback with a fixed gain, $u(k) = -Kx(k)$ [4], and the gain is as follows [7].

```math
K = \big( R + B_d^T P B_d \big)^{-1} B_d^T P A_d
```

SciPy's `solve_discrete_are(a, b, q, r)` returns the solution $P$ of the equation above [6]. The code below finds the gain for $R = 0.01$ and shows how the Riccati recursion converges to the same $P$. Here the weight of the last step is set to $P_0 = Q$ to start the recursion [4].

```python
from scipy.linalg import solve_discrete_are

Q = np.diag([100.0, 1.0])
R = np.array([[0.01]])
P = solve_discrete_are(Ad, Bd, Q, R)
Kd = np.linalg.solve(R + Bd.T @ P @ Bd, Bd.T @ P @ Ad)
print(Kd.round(2))
print(np.abs(np.linalg.eigvals(Ad - Bd @ Kd)).round(3))

Pk = Q.copy()                      # terminal weight
for k in range(1, 101):
    G = np.linalg.solve(R + Bd.T @ Pk @ Bd, Bd.T @ Pk @ Ad)
    Pk = Q + Ad.T @ Pk @ (Ad - Bd @ G)
    if k in (1, 5, 20, 100):
        print(k, G.round(2))
```

```text
[[61.7   6.99]]
[0.624 0.624]
1 [[6.31 2.33]]
5 [[55.84  6.45]]
20 [[61.7   6.99]]
100 [[61.7   6.99]]
```

The optimal gain is $K = [61.7 \ \ 6.99]$, and the closed-loop poles have magnitude 0.624. The gain with only one step remaining, $[6.31 \ \ 2.33]$, is small, but after about 20 steps it equals the infinite-horizon gain. Finite-horizon controllers with short horizons can even give an unstable closed loop [4], so the model predictive control of Section 4 approximates the cost beyond the horizon with $P$.

The optimal cost from $x(0)$ is $J^{\ast} = x(0)^T P\, x(0)$. The function below simulates 40 steps (2 s) under a given control law while adding up the cost, and Section 4 uses it again.

```python
def simulate(policy, steps=40):
    x = np.array([1.0, 0.0])
    X, U, J = [x], [], 0.0
    for k in range(steps):
        u = policy(x)
        J += x @ Q @ x + R[0, 0] * u * u
        x = Ad @ x + Bd[:, 0] * u
        X.append(x)
        U.append(u)
    return np.array(X), np.array(U), J

lqr = lambda x: float((-Kd @ x)[0])
X, U, J = simulate(lqr)
x0 = X[0]
print(round(J, 1), round(x0 @ P @ x0, 1))
```

```text
402.5 402.5
```

The simulated cost equals $x(0)^T P\, x(0)$, which confirms that $P$ represents the minimum infinite-horizon cost.

### 3.3 Choosing the Weights

Table 1 shows the results obtained with the code of Section 3.2 and `simulate`, keeping $Q = \mathrm{diag}(100, 1)$ fixed and varying $R$. The settling time is the first time after which $\vert x_1\vert \le 0.02$ m holds for good.

| $R$ | Gain $K$ | Closed-loop pole magnitudes | First input $u(0)$ (N) | 2% settling time (s) | Peak speed (m/s) |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 1 | $[2.20 \ \ 0.27]$ | 0.855, 0.699 | $-2.2$ | 1.45 | 1.64 |
| 0.1 | $[15.58 \ \ 1.85]$ | 0.741, 0.741 | $-15.6$ | 0.95 | 2.27 |
| 0.01 | $[61.70 \ \ 6.99]$ | 0.624, 0.624 | $-61.7$ | 0.55 | 3.92 |

*Table 1. LQR gain and response for different input weights $R$*

![Figure 2. LQR position and input for different input weights](../../images/Ch15_LQR-Weights.png)

*Figure 2. LQR position and input for different input weights*

Lowering $R$ makes input cheap, so the gain grows, the closed-loop poles move toward the origin, and the state converges faster. The price is that the first input grows from $-2.2$ N to $-61.7$ N and the peak speed of the mass also grows (Figure 2). Released with no input, the system settles in 1.6 s, so with $R = 1$ the controller does very little. A real actuator has a force limit, so $R$ is chosen by comparing this price.

A starting point for the weights is to make $Q$ and $R$ diagonal and set each element to the inverse of the square of the largest allowed value of its variable (Bryson's rule) [3]. The elements are then adjusted while watching the response time, the damping, and the input size.

Week 11 Section 3 found PID gains iteratively by gradient-based optimization under rise-time and overshoot constraints. LQR uses the structure of a linear model and a quadratic cost to solve the same kind of trade-off with one Riccati equation. In exchange, indicators such as rise time or maximum overshoot cannot be specified directly and are matched indirectly by changing the weights.

---

<br>

## 4. Model Predictive Control

### 4.1 Receding-Horizon Principle

Because the LQR input is set by $-Kx$, it knows nothing of constraints such as the force limit of the actuator or a speed limit. Clipping the input at its limit (saturation) keeps the input constraint, but guarantees neither that the result is optimal nor that state constraints are kept.

> **Definition:** **Model predictive control (MPC)** is a control method that, at every sample, solves a finite-horizon optimal control problem from the current state with the model and constraints included, and applies only the first input of the resulting input sequence.

The neural network predictive control of Week 14 Section 2.5 is one example of this method, and it uses the receding-horizon principle defined there. Replanning from the newly measured state at every sample corrects model errors and disturbances through feedback, and putting the constraints into the plan selects inputs that keep them. Current optimal control courses teach MPC together with dynamic programming and LQR [2].

```mermaid
flowchart LR
    M["measure state x(k)"] --> O["N-step optimization with model and constraints"]
    O --> F["apply first input u(k)"]
    F --> S["next sample k + 1"]
    S --> M
```

*Figure 3. Receding-horizon loop of model predictive control*

### 4.2 Finite-Horizon Optimization Problem

Let $x_0 = x(k)$ be the state measured at time $k$, and choose the next $N$ inputs $u_0, \ldots, u_{N-1}$ by the following problem. The subscript $j$ is the step within the prediction horizon.

```math
\min_{u_0, \ldots, u_{N-1}} \ \sum_{j=0}^{N-1} \Big( x_j^T Q\, x_j + R\,u_j^2 \Big) + x_N^T P\, x_N
```

```math
\text{subject to} \quad x_{j+1} = A_d x_j + B_d u_j, \qquad \vert u_j\vert \le u_{\max}, \qquad \vert x_{2,j+1}\vert \le v_{\max}
```

- The sum on the first line is the cost of Section 3.1 cut at $N$ steps.
- The last term $x_N^T P\, x_N$ is the **terminal cost**, which approximates the cost beyond the horizon with the $P$ of Section 3.2. With the solution of the DARE as the terminal cost and no constraints, the control law this problem gives equals the LQR law $u = -Kx$ whatever the horizon length [4].
- The second line holds the model, the bound on the input, and the bound on the speed $x_2$.

When constraints are active, the solution cannot be written as one formula, so the problem is solved numerically at every sample. Since the cost is quadratic and the constraints are linear, the problem is a **quadratic program (QP)**. This chapter uses SciPy's `minimize` with the SLSQP (sequential least squares programming) method. The method accepts variable bounds (`bounds`) together with inequality constraints, and an inequality constraint function must be non-negative [8], [9].

### 4.3 Example with Constraints

We add a force limit $\vert u\vert \le 30$ N and a speed limit $\vert x_2\vert \le 2$ m/s to the problem of Section 3.2 ($R = 0.01$, $x(0) = [1 \ \ 0]^T$). The prediction horizon is $N = 20$ steps (1 s). The saturated LQR used for comparison clips $-Kx$ at $\pm 30$ N.

```python
from scipy.optimize import minimize

umax, vmax, N = 30.0, 2.0, 20

def rollout(U, x):
    xs = []
    for u in U:
        x = Ad @ x + Bd[:, 0] * u
        xs.append(x)
    return np.array(xs)

def cost(U, x):
    xs = rollout(U, x)
    J = x @ Q @ x + sum(s @ Q @ s for s in xs[:-1])
    J += R[0, 0] * np.sum(U ** 2)
    return J + xs[-1] @ P @ xs[-1]

def mpc(x):
    v = lambda U: rollout(U, x)[:, 1]
    cons = {'type': 'ineq',
            'fun': lambda U: np.r_[vmax - v(U), vmax + v(U)]}
    res = minimize(cost, np.zeros(N), args=(x,),
                   method='SLSQP',
                   bounds=[(-umax, umax)] * N,
                   constraints=[cons])
    return res.x[0]

sat = lambda x: float(np.clip(lqr(x), -umax, umax))
for policy in (sat, mpc):
    X, U, J = simulate(policy)
    late = np.nonzero(np.abs(X[:, 0]) > 0.02)[0][-1] + 1
    print(round(J, 1), round(np.abs(X[:, 1]).max(), 2),
          round(late * T, 2), U[:3].round(1))
```

```text
421.5 3.58 0.55 [-30.  -30.  -29.2]
480.6 2.0 0.7 [-30.   -2.9  -4.1]
```

- `rollout` feeds the input sequence `U` into the model and predicts $x_1, \ldots, x_N$.
- `cost` is the cost of Section 4.2. The first term is the cost of the current state $x_0$, and the last predicted state `xs[-1]` uses the terminal weight $P$ instead of $Q$.
- The constraint function of `mpc` stacks $v_{\max} - x_2 \ge 0$ and $v_{\max} + x_2 \ge 0$ into one vector. At every sample it solves the problem starting from zeros and returns only the first input `res.x[0]`.
- Each output line gives the cost over 2 s, the peak speed, the 2% settling time, and the first three inputs.

| Controller | Cost $J$ | Peak speed (m/s) | 2% settling time (s) | First three inputs (N) |
|:-----|:-----|:-----|:-----|:-----|
| Saturated LQR | 421.5 | 3.58 | 0.55 | $-30$, $-30$, $-29.2$ |
| MPC ($N = 20$) | 480.6 | 2.00 | 0.70 | $-30$, $-2.9$, $-4.1$ |

*Table 2. Saturated LQR and MPC with force and speed constraints*

![Figure 4. Position, velocity, and input of saturated LQR and MPC](../../images/Ch15_MPC-vs-Saturated-LQR.png)

*Figure 4. Position, velocity, and input of saturated LQR and MPC*

The dashed lines in Figure 4 are the constraint bounds. Saturated LQR uses nearly the full force for the first three samples, and the speed rises to 3.58 m/s, beyond the speed constraint. Saturation keeps only the input constraint and knows nothing of the state constraint. MPC predicts 20 steps ahead, so it uses 30 N only at the first sample and from the second sample on uses just enough force to keep the speed at 2 m/s, moving along the bound. The price is that the settling time grows from 0.55 s to 0.70 s and the cost from 421.5 to 480.6. The cost is larger not because MPC is worse but because it keeps a constraint that saturated LQR does not.

> **Caution:** MPC must solve an optimization problem at every sample, so its computation is far larger than that of LQR. The solution must finish within one sample period, so for fast systems the prediction horizon $N$, the complexity of the model, and the speed of the solver all become design conditions. This is also why Week 14 Section 2.5 noted the heavy online computation of neural network predictive control.

### 4.4 Learned Models and Model Predictive Control

The performance of MPC depends on the model used for prediction. The neural network predictive control of Week 14 Section 2.4 first goes through a system identification stage that trains a neural network model on input-output data of the plant, and Section 2.5 solves the receding-horizon optimization with that model. In the terms of this chapter, neural network predictive control is MPC with a learned nonlinear model. With a nonlinear model, the problem of Section 4.2 is no longer a quadratic program and must be solved by general nonlinear optimization.

The reinforcement learning literature calls the approach that first estimates a model from data and then designs the controller as if that model were true a model-based method [7]. A 2018 study put a dynamics model learned by a deep neural network into MPC of this kind and produced locomotion for simulated robots [10]. Conversely, there are also methods that improve the controller directly from trial results without a model, and Chapter 16 compares the two approaches on the same LQR problem.

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| State feedback | Setting the input as $u = -Kx + k_f r$ makes the closed-loop poles the eigenvalues of $A - BK$. |
| Reachability | If the reachability matrix $W_r = [B \ \ AB \ \cdots \ A^{n-1}B]$ has rank $n$, state feedback can place the poles anywhere. |
| Pole placement | Form the characteristic polynomial from the desired poles and match it with the coefficients of $\det(sI - A + BK)$ to find $K$. |
| Feedforward gain | Setting $k_f = -1/\big(C(A - BK)^{-1}B\big)$ makes the steady-state error for a step input zero. |
| Zero-order-hold discretization | $A_d = e^{AT}$ and $B_d = \int_0^T e^{A\tau}d\tau\,B$, and a continuous-time pole $p$ maps to $z = e^{pT}$. |
| Discrete-time stability | The system is stable when every pole has magnitude less than 1. |
| LQR | It is the state feedback that minimizes the quadratic cost $\sum (x^TQx + u^TRu)$, with gain $K = (R + B_d^TPB_d)^{-1}B_d^TPA_d$ from the DARE solution $P$. |
| Choosing the weights | Lowering $R$ enlarges the gain and the input and speeds up the response, and Bryson's rule serves as a starting point. |
| Model predictive control | At every sample it solves an $N$-step optimization with the model and constraints and applies only the first input. |
| Terminal cost | With the cost at the end of the horizon set to $x_N^TPx_N$, MPC equals LQR when no constraints are active. |
| Learned models and MPC | Neural network predictive control is MPC with a model learned by system identification. |

---

<br>

## Self-Check Questions

1. **Testing reachability:** Is the system with $A = \mathrm{diag}(-1, -2)$ and $B = [1 \ \ 1]^T$ reachable? How does it differ from $B = [1 \ \ 0]^T$ in the caution box of Section 1.2?

   <details>
   <summary>Answer</summary>

   $AB = [-1 \ \ {-2}]^T$, so $W_r = \begin{bmatrix} 1 & -1 \\ 1 & -2 \end{bmatrix}$ and $\det W_r = -2 + 1 = -1 \ne 0$. The system is therefore reachable. With $B = [1 \ \ 0]^T$ the input did not reach the second state and the rank was 1, but with $B = [1 \ \ 1]^T$ the input enters both states and the two poles differ, so the two directions are linearly independent.

   </details>

2. **Pole placement:** For the mass-spring-damper system of Section 1.1, find $K$ and $k_f$ that place the closed-loop poles at $-6 \pm 8j$, and find the expected maximum overshoot.

   <details>
   <summary>Answer</summary>

   The desired characteristic polynomial is $(s + 6)^2 + 64 = s^2 + 12s + 100$. From $10 + k_2 = 12$ and $20 + k_1 = 100$, $K = [80 \ \ 2]$. The closed-loop transfer function is $k_f/(s^2 + 12s + 100)$, so $k_f = 100$. Since $\omega_n = 10$ and $\zeta = 0.6$, the maximum overshoot is $e^{-0.6\pi/0.8} \approx 0.095$, about 9.5%.

   </details>

3. **Zero-order-hold discretization:** Find $A_d$ and $B_d$ for the scalar system $\dot{x} = -2x + u$ discretized with $T = 0.1$ s. Is the discrete-time system stable?

   <details>
   <summary>Answer</summary>

   $A_d = e^{-2(0.1)} = e^{-0.2} \approx 0.819$, and $B_d = \int_0^{0.1} e^{-2\tau}d\tau = (1 - e^{-0.2})/2 \approx 0.0906$. The pole $0.819$ has magnitude less than 1, so the system is stable, the same conclusion as the negative continuous-time pole $-2$.

   </details>

4. **Scalar DARE:** Find $P$, $K$, and the closed-loop pole of LQR for $x(k+1) = x(k) + u(k)$ with $Q = R = 1$.

   <details>
   <summary>Answer</summary>

   The DARE is $P = 1 + P - P^2/(1 + P)$, so $P^2/(1 + P) = 1$, that is, $P^2 - P - 1 = 0$. The positive solution is $P = (1 + \sqrt{5})/2 \approx 1.618$. $K = P/(1 + P) \approx 0.618$, and the closed-loop pole is $1 - K \approx 0.382$. The open-loop pole 1 lies on the unit circle and is not stable, but LQR moves the pole inside the unit circle.

   </details>

5. **Interpreting the weights:** In Table 1, how did the gain, the first input, and the settling time change when $R$ went from 1 to 0.01? Why?

   <details>
   <summary>Answer</summary>

   The gain grew from $[2.20 \ \ 0.27]$ to $[61.70 \ \ 6.99]$, the size of the first input from 2.2 N to 61.7 N, and the settling time changed from 1.45 s to 0.55 s. $R$ is the cost of input, so the smaller $R$ is, the more a large input that shrinks the state quickly lowers the cost $J$.

   </details>

6. **Saturated LQR and MPC:** Why did saturated LQR exceed the speed constraint in Section 4.3 while MPC did not? How do the two controllers behave from a small initial state at which no constraint becomes active?

   <details>
   <summary>Answer</summary>

   Saturation only clips $-Kx$ at the input limit and does not predict future speeds, so it knows nothing of the state constraint. MPC predicts the speed over 20 steps with the model and puts the constraint into the optimization problem, so it chooses inputs that stay within the bound. When no constraint is active, the terminal cost is the DARE solution $P$, so the first input of MPC equals the LQR input $-Kx$, and no saturation occurs either, so the two controllers give the same input.

   </details>

7. **Neural network predictive control and MPC:** Compare the neural network predictive control of Week 14 with the MPC of this chapter, and give one similarity and one difference.

   <details>
   <summary>Answer</summary>

   The similarity is that both use the receding-horizon method: at every sample they predict the future with a model, find the input sequence that minimizes a performance index, and apply only the first input. The difference is the model. Section 4.3 uses a linear model built from physical laws and solves a quadratic program, whereas neural network predictive control uses a nonlinear neural network model learned from data and must solve a general nonlinear optimization at every sample.

   </details>

---

<br>

## References

1. Massachusetts Institute of Technology, "6.310: Dynamic system modeling and control design," Fall 2025. https://introcontrol.mit.edu/fall25
2. M. Pavone and D. Gammelli, "AA 203: Optimal and learning-based control," Stanford University, Spring 2025. https://stanfordasl.github.io/aa203/sp2425
3. K. J. Åström and R. M. Murray, *Feedback Systems: An Introduction for Scientists and Engineers*, 2nd ed. Princeton, NJ, USA: Princeton University Press, 2021.
4. J. B. Rawlings, D. Q. Mayne, and M. M. Diehl, *Model Predictive Control: Theory, Computation, and Design*, 2nd ed. Santa Barbara, CA, USA: Nob Hill Publishing, 2017.
5. The SciPy community, "scipy.signal.cont2discrete," *SciPy v1.18.0 Manual*. https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.cont2discrete.html
6. The SciPy community, "scipy.linalg.solve_discrete_are," *SciPy v1.18.0 Manual*. https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.solve_discrete_are.html
7. B. Recht, "A tour of reinforcement learning: The view from continuous control," *Annual Review of Control, Robotics, and Autonomous Systems*, vol. 2, pp. 253-279, 2019.
8. The SciPy community, "scipy.optimize.minimize," *SciPy v1.18.0 Manual*. https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize.html
9. The SciPy community, "minimize(method='SLSQP')," *SciPy v1.18.0 Manual*. https://docs.scipy.org/doc/scipy/reference/optimize.minimize-slsqp.html
10. A. Nagabandi, G. Kahn, R. S. Fearing, and S. Levine, "Neural network dynamics for model-based deep reinforcement learning with model-free fine-tuning," in *Proceedings of the 2018 IEEE International Conference on Robotics and Automation (ICRA)*, 2018, pp. 7559-7566.
