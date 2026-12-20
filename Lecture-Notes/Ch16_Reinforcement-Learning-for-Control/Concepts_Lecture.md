# Chapter 16 — Reinforcement Learning for Control

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Express a control problem with the components of a Markov decision process and explain value functions and the Bellman optimality equation
> 2. Find the optimal values and an optimal policy of the grid world by value iteration
> 3. Compute action values with the Q-learning update and explain how exploration affects learning
> 4. Explain the ideas and update rules of policy gradient, actor-critic, and proximal policy optimization
> 5. Compare the sample efficiency of a model-based method and policy gradient on the same LQR problem, and explain the relation to the neural network control of Week 14

---

## Table of Contents

- [1. Markov Decision Processes](#1-markov-decision-processes)
  - [1.1 Formulating the Control Problem](#11-formulating-the-control-problem)
  - [1.2 Value Functions and the Bellman Equation](#12-value-functions-and-the-bellman-equation)
  - [1.3 Bellman Optimality Equation](#13-bellman-optimality-equation)
- [2. Dynamic Programming](#2-dynamic-programming)
  - [2.1 Value Iteration](#21-value-iteration)
  - [2.2 Value Iteration on the Grid World](#22-value-iteration-on-the-grid-world)
  - [2.3 Policy Iteration](#23-policy-iteration)
- [3. Value-Based Learning](#3-value-based-learning)
  - [3.1 Q-Learning](#31-q-learning)
  - [3.2 Exploration and Exploitation](#32-exploration-and-exploitation)
  - [3.3 Q-Learning on the Grid World](#33-q-learning-on-the-grid-world)
  - [3.4 Function Approximation and Deep Q-Networks](#34-function-approximation-and-deep-q-networks)
- [4. Policy-Based Learning](#4-policy-based-learning)
  - [4.1 Policy Gradient and REINFORCE](#41-policy-gradient-and-reinforce)
  - [4.2 Actor-Critic](#42-actor-critic)
  - [4.3 Proximal Policy Optimization](#43-proximal-policy-optimization)
- [5. Reinforcement Learning and Control](#5-reinforcement-learning-and-control)
  - [5.1 Model-Based and Model-Free Methods](#51-model-based-and-model-free-methods)
  - [5.2 Comparison on an LQR Problem](#52-comparison-on-an-lqr-problem)
  - [5.3 Relation to Neural Network Control](#53-relation-to-neural-network-control)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Markov Decision Processes

Week 12 Section 3.9 defined reinforcement learning as learning a policy that maximizes the sum of rewards while an agent interacts with an environment, and Section 3.11 computed discounted returns on a grid world. This chapter puts that material into equations (Section 1), covers dynamic programming, which finds an optimal policy when the model is known (Section 2), value-based methods (Section 3) and policy-based methods (Section 4), which learn from experience without a model, and then compares reinforcement learning with control design on the LQR problem of Chapter 15 (Section 5). The topics here are the basics of current reinforcement learning courses and learning-based control courses [1], [2], [3].

### 1.1 Formulating the Control Problem

> **Definition:** A **Markov decision process (MDP)** is a sequential decision problem defined by a state set $\mathcal{S}$, an action set $\mathcal{A}$, the probability $p(s', r \mid s, a)$ of state transitions and rewards, and a discount factor $\gamma$.

$p(s', r \mid s, a)$ is the probability that the next state is $s'$ and the reward is $r$ after action $a$ in state $s$. The assumption that the next state and reward depend only on the current state and action and not on the earlier history is called the **Markov property** [1]. The discounted return from time $t$ is $G_t = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \cdots$, as in Week 12 Section 3.9.

The grid world of Week 12 Section 3.11 is an MDP whose states are the cell numbers $\lbrace 1, \ldots, 9 \rbrace$, whose actions are up, down, left, right, and stay, and which ends with reward 100 on entering cell 9. The transitions are deterministic, so $p$ gives probability 1 to a single next state.

The control problem of Chapter 15 fits the same frame. The state is $x(k)$, the action is the input $u(k)$, and the transition is $x(k+1) = A_d x(k) + B_d u(k)$, and to turn cost minimization into reward maximization we set the reward to $r = -\big(x^TQx + u^TRu\big)$. That control lowers a cost while reinforcement learning raises a reward is only a difference of sign [4].

### 1.2 Value Functions and the Bellman Equation

A policy $\pi$ is the probability $\pi(a \mid s)$ of choosing action $a$ in state $s$. Value functions are the measure for evaluating a policy.

> **Definition:** The **state-value function** $v_\pi(s)$ of a policy $\pi$ is the expected return $\mathbb{E}_\pi[G_t \mid s_t = s]$ when starting in state $s$ and following $\pi$.

> **Definition:** The **action-value function** $q_\pi(s, a)$ of a policy $\pi$ is the expected return $\mathbb{E}_\pi[G_t \mid s_t = s, a_t = a]$ when taking action $a$ in state $s$ and then following $\pi$.

> **[Probability and Statistics]** The conditional expectation $\mathbb{E}[G \mid S = s]$ is the average of the values $G$ can take under the condition $S = s$, weighted by their conditional probabilities. When the transitions are deterministic and the policy picks a single action, the expectation equals the return of that single path.

Since $G_t = r_{t+1} + \gamma G_{t+1}$, a value function satisfies the **Bellman equation**, which expresses it through the value of the next state [1].

```math
v_\pi(s) = \sum_{a} \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma\, v_\pi(s') \,\big]
```

When the transitions and the policy are deterministic, as in the grid world, only one term remains and $v_\pi(s) = r + \gamma\, v_\pi(s')$. Under the policy of Week 12 Figure 31, the next state of state 4 is 5, that of state 5 is 8, and that of state 8 is the terminal state 9, so $v_\pi(8) = 100$, $v_\pi(5) = 0 + 0.9 \times 100 = 90$, $v_\pi(4) = 0.9 \times 90 = 81$, and $v_\pi(1) = 0.9 \times 81 = 72.9$. These equal the returns computed along the paths in Week 12 Section 3.11.

### 1.3 Bellman Optimality Equation

The policy with the largest value in every state is called an optimal policy $\pi_{\ast}$, and its value functions are written $v_{\ast}$ and $q_{\ast}$. The optimal values satisfy the following **Bellman optimality equation** [1].

```math
v_{\ast}(s) = \max_{a} \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma\, v_{\ast}(s') \,\big], \qquad q_{\ast}(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma \max_{a'} q_{\ast}(s', a') \,\big]
```

If $q_{\ast}$ is known, choosing in each state the action with the largest $q_{\ast}(s, a)$ is an optimal policy. Because the action value already contains the value of the next state, this choice needs neither a one-step lookahead nor a model of the environment. When only $v_{\ast}$ is known, the one-step lookahead must be computed with the model, as in Section 2.2.

The LQR of Chapter 15 Section 3.2 is one case of this equation. Written as a cost without discounting ($\gamma = 1$), the optimal cost $x^TPx$ satisfies the following.

```math
x^T P x = \min_{u} \Big[\, x^TQx + u^TRu + (A_d x + B_d u)^T P\, (A_d x + B_d u) \,\Big]
```

Setting the derivative of the bracket with respect to $u$ to zero gives $u = -(R + B_d^TPB_d)^{-1}B_d^TPA_d\,x$, and substituting it back and simplifying gives the DARE of Chapter 15. The Bellman optimality equation of dynamic programming is thus solved by a table in an MDP with finitely many states and by a Riccati equation for a linear system with quadratic cost.

---

<br>

## 2. Dynamic Programming

### 2.1 Value Iteration

When the transition probability $p$ is known, the Bellman optimality equation can be solved by repeated substitution. Starting from any $V_0$ and repeating the following update for every state is called **value iteration** [1].

```math
V_{k+1}(s) = \max_{a} \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma\, V_k(s') \,\big]
```

If $\gamma < 1$, $V_k$ converges to $v_{\ast}$ [1]. It has the same structure as the Riccati recursion of Chapter 15 Section 3.2, which updated $P_j$ while adding one remaining step at a time.

### 2.2 Value Iteration on the Grid World

The code of this chapter was written and run in Python 3 (NumPy 2.3, SciPy 1.17) instead of MATLAB. The code below builds the grid world of Week 12 Section 3.11 and runs five rounds of value iteration. The cells are numbered 1-3 in the bottom row, 4-6 in the middle row, and 7-9 in the top row, and actions that leave the map are not allowed. The value of the terminal state 9 is fixed at 0.

```python
import numpy as np

MOVES = {'up': (1, 0), 'down': (-1, 0), 'left': (0, -1),
         'right': (0, 1), 'stay': (0, 0)}

def step(s, a):
    row, col = divmod(s - 1, 3)
    dr, dc = MOVES[a]
    if not (0 <= row + dr < 3 and 0 <= col + dc < 3):
        return None                  # off the map
    s2 = 3 * (row + dr) + (col + dc) + 1
    return s2, (100.0 if s2 == 9 else 0.0)

ACTS = {s: [a for a in MOVES if step(s, a)]
        for s in range(1, 10)}
gamma = 0.9

V = np.zeros(10)                     # V[9] stays 0
for k in range(1, 6):
    Vn = V.copy()
    for s in range(1, 9):
        Vn[s] = max(r + gamma * V[s2] for s2, r in
                    (step(s, a) for a in ACTS[s]))
    V = Vn
    print(k, V[1:9].round(1))
```

```text
1 [  0.   0.   0.   0.   0. 100.   0. 100.]
2 [  0.   0.  90.   0.  90. 100.  90. 100.]
3 [  0.  81.  90.  81.  90. 100.  90. 100.]
4 [ 72.9  81.   90.   81.   90.  100.   90.  100. ]
5 [ 72.9  81.   90.   81.   90.  100.   90.  100. ]
```

- `step` is the model of the MDP. It takes a state and an action and returns the next state and the reward, and it returns `None` for an action that leaves the map.
- `ACTS[s]` is the list of actions available in state `s`.
- Each output line holds $V_k$ for states 1-8.

In the first round only states 6 and 8, which reach the treasure in one move, get 100. In round $k$ the values of the states that need $k$ moves to the treasure are settled, and state 1, which needs four moves, becomes $0.9^3 \times 100 = 72.9$ in round four. The values do not change in round five, so $V_4 = v_{\ast}$, and these values equal the returns of Week 12 Section 3.11.

An optimal policy looks one step ahead with respect to $v_{\ast}$ and picks the best action.

```python
def q_of(s, a, V):
    s2, r = step(s, a)
    return r + gamma * V[s2]

pi = {s: max(ACTS[s], key=lambda a: q_of(s, a, V))
      for s in range(1, 9)}
print(pi)
```

```text
{1: 'up', 2: 'up', 3: 'up', 4: 'up', 5: 'up', 6: 'up', 7: 'right', 8: 'right'}
```

Among actions with equal values, `max` picks the one that comes first in the list. In state 2, up (to 5) and right (to 3) both have value 81, so it picked up; this differs from the right of Week 12 Figure 31, but both are optimal. As Week 12 Section 3.11 showed, the optimal policy is not unique.

### 2.3 Policy Iteration

**Policy iteration** alternates two steps [1].

1. **Policy evaluation:** Solve the Bellman equation of the current policy $\pi$ to find $v_\pi$.
2. **Policy improvement:** Build a new policy that picks, in each state, the action with the largest $\sum_{s', r} p(s', r \mid s, a)[r + \gamma v_\pi(s')]$.

The improved policy is no worse than the previous one, and a finite MDP has finitely many policies, so the process converges to an optimal policy and the optimal value function in a finite number of iterations [1]. Value iteration can be seen as policy iteration whose policy evaluation is cut to a single update.

> **Caution:** Both value iteration and policy iteration require the transition probability $p$, that is, a model of the environment. This is the same as LQR in Chapter 15 needing the model $(A_d, B_d)$ to solve the Riccati equation. Without a model, the agent must learn from experience gained by interacting with the environment, as in Sections 3 and 4.

---

<br>

## 3. Value-Based Learning

### 3.1 Q-Learning

Without a model, the expectation in the Bellman optimality equation cannot be computed. Instead, one experienced transition $(s, a, r, s')$ serves as a sample of the expectation, and the current estimate moves a little toward it. The update of **Q-learning** is as follows [1], [5].

```math
Q(s, a) \leftarrow Q(s, a) + \alpha \Big[\, r + \gamma \max_{a'} Q(s', a') - Q(s, a) \,\Big]
```

> **Definition:** The **temporal-difference error (TD error)** is the difference between the target $r + \gamma \max_{a'} Q(s', a')$, formed from one step's reward and the estimated value of the next state, and the current estimate $Q(s, a)$.

$\alpha$ is the learning rate, and if $s'$ is terminal, $\max_{a'} Q(s', a')$ is taken as 0. Q-learning approximates $q_{\ast}$ directly, independently of the policy that chooses the actions, and if every state-action pair keeps being updated and the learning rate decreases suitably, it converges to $q_{\ast}$ with probability 1 [1], [5].

On the grid world, set every $Q$ to 0 and apply a few updates with $\alpha = 0.5$ and $\gamma = 0.9$.

1. Moving up from state 6 reaches 9 with $r = 100$, and 9 is terminal, so $Q(6, \text{up}) = 0 + 0.5(100 + 0 - 0) = 50$.
2. In the next episode, moving up from state 3 arrives at 6 with $r = 0$ and $\max_{a'} Q(6, a') = 50$, so $Q(3, \text{up}) = 0 + 0.5(0 + 0.9 \times 50 - 0) = 22.5$.
3. Moving up again from 6 then gives $Q(6, \text{up}) = 50 + 0.5(100 - 50) = 75$.

The information of reward 100 travels backward one step at a time from the states near the treasure, as in the value iteration of Section 2.2. The difference is that instead of updating all states at once with a model, only the pairs the agent actually visits are updated.

### 3.2 Exploration and Exploitation

If the agent always picks the action with the largest current $Q$ (the greedy policy), it repeats whichever action happened to pay off first, and the values of untried actions are never updated. The simplest remedy is the **$\varepsilon$-greedy policy**, which picks a random action with probability $\varepsilon$ and the greedy action otherwise [1]. Gaining new information through random actions is called **exploration**, and using the best action learned so far is called **exploitation**. A large $\varepsilon$ explores more but earns less reward while learning, and a small $\varepsilon$ does the opposite.

### 3.3 Q-Learning on the Grid World

The code below reuses `step` and `ACTS` of Section 2.2 and does not look into the model directly; it uses only the transitions `step` returns as experience. Each episode starts at a random state among 1-8 and ends on reaching 9.

```python
rng = np.random.default_rng(0)
alpha, eps = 0.5, 0.5
Qt = {(s, a): 0.0 for s in range(1, 9) for a in ACTS[s]}

def greedy(s):
    return max(ACTS[s], key=lambda a: Qt[(s, a)])

for episode in range(500):
    s = int(rng.integers(1, 9))      # start in 1..8
    while s != 9:
        if rng.random() < eps:       # explore
            a = ACTS[s][rng.integers(len(ACTS[s]))]
        else:                        # exploit
            a = greedy(s)
        s2, r = step(s, a)
        best = 0.0 if s2 == 9 else max(
            Qt[(s2, b)] for b in ACTS[s2])
        Qt[(s, a)] += alpha * (r + gamma * best - Qt[(s, a)])
        s = s2

print({s: greedy(s) for s in range(1, 9)})
print({a: round(Qt[(1, a)], 2) for a in ACTS[1]})
```

```text
{1: 'up', 2: 'up', 3: 'up', 4: 'up', 5: 'right', 6: 'up', 7: 'right', 8: 'right'}
{'up': 72.9, 'right': 72.9, 'stay': 65.61}
```

After 500 episodes the greedy policy picks an optimal action in every state. In state 5 both up and right are optimal. The action values of state 1 equal $q_{\ast}(1, \text{up}) = q_{\ast}(1, \text{right}) = 72.9$ and $q_{\ast}(1, \text{stay}) = 0.9 \times 72.9 = 65.61$. Staying delays the reward by one step, so its value is smaller by the discount factor.

To see the effect of $\varepsilon$, we trained for 500 episodes with $\varepsilon$ set to 0.1, 0.3, and 0.5, 20 times each with random seeds 0-19. Table 1 and Figure 1 show the results. The error is $\max \vert Q - q_{\ast}\vert$ over all state-action pairs.

| $\varepsilon$ | Runs that found an optimal policy | Runs whose error fell below 1 | Median of those episode counts | Median error after 500 episodes |
|:-----|:-----|:-----|:-----|:-----|
| 0.1 | 13 / 20 | 0 / 20 | - | 76.95 |
| 0.3 | 20 / 20 | 1 / 20 | 497 | 4.18 |
| 0.5 | 20 / 20 | 19 / 20 | 254 | 0.001 |

*Table 1. Results of grid-world Q-learning for different exploration probabilities*

![Figure 1. Decrease of the Q-learning error for different exploration probabilities](../../images/Ch16_Q-Learning-Error.png)

*Figure 1. Decrease of the Q-learning error for different exploration probabilities*

With $\varepsilon = 0.1$, 7 of the 20 runs did not even reach an optimal policy within 500 episodes, because they repeat the first path they found and rarely try other actions. With $\varepsilon = 0.3$ every policy became optimal, but the $Q$ of actions that are rarely chosen is still far from $q_{\ast}$. This is why the convergence condition of Section 3.1 requires that every pair keep being updated. For a problem that only needs the greedy policy, finding an optimal policy is enough, but knowing the value of every action accurately requires enough exploration.

### 3.4 Function Approximation and Deep Q-Networks

The grid world has only 30 state-action pairs, so $Q$ fits in a table. When the state is continuous, as for the mass-spring-damper of Chapter 15, or is a whole screen, as in the Atari games of Week 12 Section 3.10, no table can be built. In that case $Q(s, a)$ is approximated by a function $Q_\theta(s, a)$ with parameters $\theta$, and $\theta$ is trained to reduce the squared TD error.

The DQN of Week 12 Section 3.10 is Q-learning with this function built as the neural network of Week 13. Receiving only the screen pixels and the game score as input, it reached a level comparable to a professional human games tester on 49 Atari 2600 games with the same algorithm, network architecture, and hyperparameters [6]. Making Q-learning with neural network approximation train stably is a major topic of deep reinforcement learning courses [2].

---

<br>

## 4. Policy-Based Learning

### 4.1 Policy Gradient and REINFORCE

Value-based methods learn values and then derive a policy from them. **Policy gradient** methods keep a policy $\pi_\theta(a \mid s)$ with parameters $\theta$ and change $\theta$ directly in the direction that increases the expected return $J(\theta) = \mathbb{E}_{\pi_\theta}[G_0]$ [1], [2]. With the states and actions of an episode written $(s_0, a_0, s_1, a_1, \ldots)$, the gradient can be estimated from samples as follows.

```math
\nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta}\Big[\, (G_0 - b) \sum_{t} \nabla_\theta \log \pi_\theta(a_t \mid s_t) \,\Big]
```

$\nabla_\theta \log \pi_\theta(a_t \mid s_t)$ is the direction that raises the probability of choosing that action again. Actions from episodes whose return exceeds the baseline $b$ become more likely, and actions from episodes with a smaller return become less likely. The baseline $b$ reduces the variance of the samples without changing the expected gradient, and the mean return is a common choice. The method that estimates the gradient from episode returns in this way and performs gradient ascent is called **REINFORCE**, and it amounts to stochastic gradient ascent on the expected reward [7], [1].

Policy gradient suits control problems with continuous actions. For example, for a Gaussian policy that sets the input to $u = -Kx + \sigma w$ ($w$ a standard normal random number), $\log \pi_K(u \mid x) = -(u + Kx)^2/(2\sigma^2) + \text{const}$, so the following holds. Section 5.2 uses this expression to learn the LQR gain of Chapter 15.

```math
\frac{\partial}{\partial K} \log \pi_K(u \mid x) = -\frac{(u + Kx)\,x}{\sigma^2} = -\frac{w\,x}{\sigma}
```

> **Caution:** Sample estimates of the policy gradient have very high variance. The return varies widely from episode to episode even under the same policy, so the direction of the gradient can be trusted only after subtracting a baseline and collecting many episodes. The comparison of Section 5.2 shows this price.

### 4.2 Actor-Critic

REINFORCE knows the return $G_0$ only when the episode ends, and that return mixes in all the later randomness. **Actor-critic** methods keep an **actor**, which handles the policy, together with a **critic**, which learns the state value $V(s)$ [1].

```mermaid
flowchart LR
    E["environment"] -- "state s" --> AC["actor: policy"]
    AC -- "action a" --> E
    E -- "reward r, next state s'" --> CR["critic: value function V"]
    CR -- "TD error δ" --> AC
```

*Figure 2. Actor-critic structure*

At every step the critic computes the TD error $\delta = r + \gamma V(s') - V(s)$ to update $V$ and passes the same $\delta$ to the actor. If $\delta > 0$, the action just taken was better than expected, so its probability is raised, and if $\delta < 0$, it is lowered [1]. Using one step's reward and the critic's estimate instead of the whole return allows updates before the episode ends and lowers the variance. In exchange, the gradient becomes biased to the extent that the critic's estimate is wrong.

### 4.3 Proximal Policy Optimization

Maximizing an objective that multiplies the probability ratio by the advantage without any constraint leads to an excessively large policy update at once [8]. **Proximal policy optimization (PPO)** maximizes the following objective, which clips the ratio $\rho_t(\theta) = \pi_\theta(a_t \mid s_t) / \pi_{\theta_{\text{old}}}(a_t \mid s_t)$ of the probabilities under the new policy and the old policy that collected the data [8].

```math
L^{\text{CLIP}}(\theta) = \hat{\mathbb{E}}_t\Big[\, \min\big( \rho_t(\theta)\hat{A}_t,\ \mathrm{clip}(\rho_t(\theta), 1 - \epsilon, 1 + \epsilon)\,\hat{A}_t \big) \,\Big]
```

$\hat{A}_t$ is the advantage, an estimate of how much better than average the action was, and $\epsilon$ is a small value such as the 0.2 the paper gives as an example [8]. Moving the ratio outside $[1 - \epsilon, 1 + \epsilon]$ does not improve the objective, which removes the incentive for a large policy change. Because it takes the smaller of the clipped and unclipped values, the objective is a pessimistic lower bound on the unclipped objective [8]. This objective allows multiple epochs of minibatch updates on the same data [8].

We compute three cases with $\epsilon = 0.2$.

| Case | $\hat{A}_t$ | $\rho_t$ | $\rho_t\hat{A}_t$ | $\mathrm{clip}(\rho_t)\,\hat{A}_t$ | $L^{\text{CLIP}}$ term |
|:-----|:-----|:-----|:-----|:-----|:-----|
| Probability of a good action raised a lot | 2 | 1.5 | 3.0 | 2.4 | 2.4 |
| Probability of a bad action lowered a lot | $-2$ | 0.5 | $-1.0$ | $-1.6$ | $-1.6$ |
| Probability of a good action lowered a little | 2 | 0.9 | 1.8 | 1.8 | 1.8 |

*Table 2. PPO objective terms under clipping*

In the first case, raising the ratio beyond 1.2 does not increase the objective beyond 2.4. In the second case, lowering the ratio below 0.8 does not increase the objective beyond $-1.6$. In both cases the gradient for moving further in that direction becomes 0, which limits the policy change. The third case is inside the range, so a gradient toward raising the ratio remains, as in ordinary policy gradient.

---

<br>

## 5. Reinforcement Learning and Control

### 5.1 Model-Based and Model-Free Methods

Reinforcement learning methods fall into two groups depending on whether they use a model [4].

- **Model-based methods:** First estimate a model of the environment from data, then design the controller by dynamic programming or the LQR and MPC of Chapter 15 as if that model were true. The estimated model is called the nominal model, and this design is called nominal control or certainty-equivalence control [4]. Estimating the model is the same task as system identification in control.
- **Model-free methods:** Do not estimate a model, and instead learn values as in the Q-learning of Section 3 or change the policy parameters directly as in the policy gradient of Section 4.

When the structure of the model is right, model-based methods obtain a good controller from little data. Model-free methods assume no model structure and so also apply to problems whose model is hard to build, but they need far more data. A 2019 survey reports that in a double-integrator LQR experiment nominal control found a nearly optimal controller from only ten observations, whereas policy gradient needed thousands of times as many samples [4].

### 5.2 Comparison on an LQR Problem

We check the same conclusion on a scalar LQR problem. The true system is $x(k+1) = 1.1\,x(k) + 0.5\,u(k) + 0.1\,w(k)$ ($w$ a standard normal random number), and the costs are $q = 1$ and $r = 0.1$. Since $\vert 1.1\vert > 1$, the open loop is unstable. We first find the optimal gain with the model known, then, treating the model as unknown, estimate $a$ and $b$ by least squares from five runs of ten steps (50 transitions) and find the LQR gain of that model.

```python
from scipy.linalg import solve_discrete_are

a, b, q, r = 1.1, 0.5, 1.0, 0.1    # true system and cost

def lqr_gain(a, b):
    P = solve_discrete_are([[a]], [[b]], [[q]], [[r]])[0, 0]
    return a * b * P / (r + b * b * P)

print(round(lqr_gain(a, b), 3))

rng = np.random.default_rng(1)
X, U, Y = [], [], []
for ep in range(5):                # 5 runs of 10 steps
    x = rng.standard_normal()
    for t in range(10):
        u = rng.standard_normal()  # random excitation
        x2 = a * x + b * u + 0.1 * rng.standard_normal()
        X.append(x)
        U.append(u)
        Y.append(x2)
        x = x2
ah, bh = np.linalg.lstsq(np.c_[X, U], Y, rcond=None)[0]
print(round(ah, 3), round(bh, 3), round(lqr_gain(ah, bh), 3))
```

```text
1.704
1.105 0.511 1.689
```

The optimal gain is $K = 1.704$. The model estimated from 50 transitions is $\hat{a} = 1.105$ and $\hat{b} = 0.511$, and its LQR gain of 1.689 differs from the optimum by 0.015. The input is random in order to excite the system enough that every parameter of the model shows up in the data.

Next is code that learns the same gain by REINFORCE with the Gaussian policy of Section 4.1. One update uses 20 episodes of 20 steps, that is, 400 transitions. Since the problem lowers a cost, $K$ moves against the gradient, and the size of each move is clipped to at most the learning rate.

```python
def reinforce(K, iters, batch=20, T=20, sig=0.2, lr=0.02):
    for it in range(iters):
        J, S = np.zeros(batch), np.zeros(batch)
        for e in range(batch):
            x = rng.standard_normal()
            for t in range(T):
                w = rng.standard_normal()
                u = -K * x + sig * w       # Gaussian policy
                J[e] += q * x * x + r * u * u
                S[e] += -w * x / sig       # d log(pi) / dK
                x = a * x + b * u + 0.1 * rng.standard_normal()
        g = np.mean((J - J.mean()) * S)    # mean baseline
        K -= lr * g / max(1.0, abs(g))     # clipped step
    return K

print(round(reinforce(1.0, 200), 3))       # 80,000 steps
```

```text
1.358
```

Starting from $K = 1$, the 200 updates used 80,000 transitions, yet the gain is 1.358 and has not reached the optimum 1.704. Figure 3 shows both methods repeated 10 times with different seeds. The dots are medians, and the shaded bands span the minimum to the maximum.

![Figure 3. Gains of model-based design and REINFORCE versus the number of transitions](../../images/Ch16_Sample-Efficiency.png)

*Figure 3. Gains of model-based design and REINFORCE versus the number of transitions*

| Method | Transitions used | Median gain $K$ | Range |
|:-----|:-----|:-----|:-----|
| Least-squares model + LQR | 10 | 1.702 | 1.598-1.859 |
| Least-squares model + LQR | 500 | 1.699 | 1.694-1.713 |
| REINFORCE | 40,000 | 1.260 | 0.956-1.551 |
| REINFORCE | 160,000 | 1.531 | 1.452-1.735 |

*Table 3. Gains of model-based design and REINFORCE over 10 repetitions (optimal gain 1.704)*

Model-based design puts the median gain close to the optimum with only 10 transitions, and the range narrows as transitions increase. REINFORCE does not reach the optimum in median even with more than ten thousand times as many transitions. Policy gradient finds its direction only from differences in cost, so it must average many noisy gradients, whereas model-based design exploits the structure that the system is linear and needs to estimate only two parameters. Conversely, when the model structure is unknown or wrong, model-based design returns the optimal controller of a wrong model, while model-free methods improve the policy on the real cost without such assumptions.

### 5.3 Relation to Neural Network Control

The neural network control of Week 14 can be reread in the terms of this chapter.

| Method of Week 14 | View of this chapter |
|:-----|:-----|
| System identification (Sections 1.2, 2.4) | It is the model learning of a model-based method, an extension of the least-squares estimation of Section 5.2 to neural networks. |
| Neural network predictive control (Section 2.5) | It is model-based control that plans at every sample with a learned model, the MPC with a learned model of Chapter 15 Section 4.4. |
| Imitation control (Section 1.5) | It is behavioral cloning, which copies an expert's actions by supervised learning. It uses only demonstration data and no reward. |
| Model reference control (Section 3.4) | It trains the controller network by backpropagating the error through a learned plant model, so it can be seen as policy optimization that uses a differentiable model. |

*Table 4. Correspondence between the neural network control of Week 14 and reinforcement learning*

Like AlphaGo in Week 12 Section 1.6, real systems often mix these methods. They initialize a policy by behavioral cloning, improve it by reinforcement learning, and add planning with a model or search. Deep reinforcement learning courses also cover imitation learning, policy gradient, actor-critic, value-based methods, and model-based methods in turn [2].

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Markov decision process | It is a sequential decision problem defined by states, actions, the probability $p(s', r \mid s, a)$ of transitions and rewards, and a discount factor $\gamma$, and a control problem fits this frame with the reward set to the negative cost. |
| Value function | $v_\pi(s)$ and $q_\pi(s, a)$ are expected returns under the policy $\pi$ and satisfy the Bellman equation $v_\pi(s) = \mathbb{E}[r + \gamma v_\pi(s')]$. |
| Bellman optimality equation | The optimal value expresses itself through a maximum over actions, and for LQR this equation becomes the DARE. |
| Value iteration | With a known model it finds $v_{\ast}$ by repeated substitution into the Bellman optimality equation, reaching 72.9, 81, 90, and 100 on the grid world in four rounds. |
| Policy iteration | It alternates policy evaluation and greedy policy improvement and converges to an optimal policy in finitely many iterations for a finite MDP. |
| Q-learning | It updates $Q(s, a) \leftarrow Q(s, a) + \alpha[r + \gamma \max_{a'} Q(s', a') - Q(s, a)]$ with experienced transitions to approximate $q_{\ast}$ without a model. |
| Exploration and exploitation | Mixing in random actions with an $\varepsilon$-greedy policy keeps the values of all actions updated, and too little exploration can miss the optimal policy. |
| Policy gradient | It changes the policy parameters directly by weighting $\nabla \log \pi$ with the return minus a baseline, and REINFORCE is its basic form. |
| Actor-critic | It updates the actor's policy with a TD error built from the value the critic learns, reducing variance. |
| PPO | It limits each policy change with an objective that clips the probability ratio to $[1 - \epsilon, 1 + \epsilon]$. |
| Model-based and model-free methods | On a linear LQR problem a least-squares model with LQR gave a near-optimal gain from 10 transitions, while the median gain of REINFORCE did not reach it with 160,000. |
| Relation to neural network control | System identification is model learning, neural network predictive control is MPC with a learned model, and imitation control is behavioral cloning. |

---

<br>

## Self-Check Questions

1. **Bellman equation:** In the grid world of Week 12 Figure 31, if the discount factor is changed to $\gamma = 0.8$, what are the values of states 1, 2, and 6 under an optimal policy?

   <details>
   <summary>Answer</summary>

   The numbers of moves to the treasure are 4 for state 1, 3 for state 2, and 1 for state 6. The reward 100 arrives on the last move, so $v_{\ast}(6) = 100$, $v_{\ast}(2) = 0.8^2 \times 100 = 64$, and $v_{\ast}(1) = 0.8^3 \times 100 = 51.2$.

   </details>

2. **Value iteration:** In the value iteration of Section 2.2, in which round does the value of state 2 first become nonzero, and what is it? Answer with the reason.

   <details>
   <summary>Answer</summary>

   In round three, with value 81. State 2 needs three moves to the treasure, so after its neighbors 3 and 5 get 90 in round two, it becomes $0 + 0.9 \times 90 = 81$ in round three. Round $k$ carries the reward information as far as the states that need $k$ moves to the treasure.

   </details>

3. **Q-learning update:** Every $Q$ is 0, with $\alpha = 0.5$ and $\gamma = 0.9$. The agent moves right from state 8 and reaches 9, and in the next episode it moves right from state 7 and arrives at 8. After the two updates, what are $Q(8, \text{right})$ and $Q(7, \text{right})$?

   <details>
   <summary>Answer</summary>

   The first update goes to the terminal state, so $Q(8, \text{right}) = 0 + 0.5(100 + 0 - 0) = 50$. The second update has $r = 0$ and $\max_{a'} Q(8, a') = 50$, so $Q(7, \text{right}) = 0 + 0.5(0 + 0.9 \times 50 - 0) = 22.5$.

   </details>

4. **Exploration:** In Table 1, every run with $\varepsilon = 0.3$ found an optimal policy, yet the error was as large as 4.18. Why is the policy right while the $Q$ values are wrong?

   <details>
   <summary>Answer</summary>

   The greedy policy is optimal as long as the action with the largest $Q$ is right in each state. A bad action that is rarely chosen is updated few times, so its $Q$ may not reach $q_{\ast}$, but the policy does not change as long as that $Q$ stays below the best action's. The error is the maximum over all pairs, so such actions make it large.

   </details>

5. **PPO clipping:** With $\epsilon = 0.2$, find the $L^{\text{CLIP}}$ term for $\hat{A}_t = 3$, $\rho_t = 1.1$ and for $\hat{A}_t = 3$, $\rho_t = 1.4$, and explain the difference between the two cases.

   <details>
   <summary>Answer</summary>

   In the first case $\rho_t = 1.1$ lies within $[0.8, 1.2]$, so the term is $\min(3.3, 3.3) = 3.3$. In the second it is $\min(1.4 \times 3, 1.2 \times 3) = \min(4.2, 3.6) = 3.6$. In the first case raising the ratio further increases the objective, so a gradient remains, but in the second the ratio already exceeds 1.2 and the clipped value is used, so there is no incentive to raise it further.

   </details>

6. **Model-based design:** If the LQR gain 1.689 of the model $\hat{a} = 1.105$, $\hat{b} = 0.511$ estimated in Section 5.2 is applied to the true system, what is the closed-loop pole, and is it stable?

   <details>
   <summary>Answer</summary>

   The closed-loop pole of the true system is $a - bK = 1.1 - 0.5 \times 1.689 \approx 0.256$. Its magnitude is less than 1, so the system is stable. It is also almost the same as the pole $1.1 - 0.5 \times 1.704 = 0.248$ of the optimal gain 1.704.

   </details>

7. **Correspondence with Week 14:** Which reinforcement learning methods do the neural network predictive control and the imitation control of Week 14 correspond to? How does the data they use differ?

   <details>
   <summary>Answer</summary>

   Neural network predictive control is a model-based method that learns a model from the plant's input-output data and plans with that model. Imitation control is behavioral cloning, which copies the actions an expert chose by supervised learning. Neural network predictive control uses the plant's response data and imitation control uses the expert's state-action pairs, and neither uses a reward signal.

   </details>

---

<br>

## References

1. R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. Cambridge, MA, USA: MIT Press, 2018.
2. S. Levine, "CS 285: Deep reinforcement learning," University of California, Berkeley. https://rail.eecs.berkeley.edu/deeprlcourse/
3. M. Pavone and D. Gammelli, "AA 203: Optimal and learning-based control," Stanford University, Spring 2025. https://stanfordasl.github.io/aa203/sp2425
4. B. Recht, "A tour of reinforcement learning: The view from continuous control," *Annual Review of Control, Robotics, and Autonomous Systems*, vol. 2, pp. 253-279, 2019.
5. C. J. C. H. Watkins and P. Dayan, "Q-learning," *Machine Learning*, vol. 8, no. 3-4, pp. 279-292, 1992.
6. V. Mnih et al., "Human-level control through deep reinforcement learning," *Nature*, vol. 518, no. 7540, pp. 529-533, 2015.
7. R. J. Williams, "Simple statistical gradient-following algorithms for connectionist reinforcement learning," *Machine Learning*, vol. 8, no. 3-4, pp. 229-256, 1992.
8. J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov, "Proximal policy optimization algorithms," arXiv:1707.06347, 2017.
