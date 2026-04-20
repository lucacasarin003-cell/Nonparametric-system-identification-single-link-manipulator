# Nonparametric System Identification of a Single-Link Manipulator
## Overview
This project addresses the nonparametric Bayesian identification of the inverse dynamics of a single-link robotic manipulator.
A Gaussian Process regression model with a Cauchy kernel is used to estimate the nonlinear mapping between angular position, velocity, acceleration and applied torque.
The model is trained on experimental/simulated data and validated on a separate dataset, and later used for feedforward control design.
## System Description
We consider a single-link manipulator where:
- $\( q_m(t) \)$: angular position of the rotor
- $\( \dot{q}_m(t) \)$: angular velocity
- $\( \tau(t) \)$: applied torque
The system dynamics are nonlinear and include:
- inertia effects
- gravity term
- friction effects
The goal is to learn the inverse mapping:
$(q_m, \dot{q}_m, \ddot{q}_m) \rightarrow \tau$
## Dataset Description
Two datasets are provided in manipulator1.mat.
### Dataset 1 (Training)
- Inputs:
  - $\( u_1 = q_m \)$
  - $\( \dot{u}_1 = \dot{q}_m \)$
- Output:
  - $\( y_1 = \tau \)$
### Dataset 2 (Validation)
- Inputs:
  - $\( u_2 = q_m \)$
  - $\( \dot{u}_2 = \dot{q}_m \)$
- Output:
  - $\( y_2 = \tau \)$
![Inputs](Nonparametric-system-identification-single-link-manipulator/figures/inputs.png)
![Outputs](Nonparametric-system-identification-single-link-manipulator/figures/outputs.png)
### Sampling
- Number of samples: $\( N = 201 \)$
- Sampling time: $\( T_s = 0.1s \)$
## Acceleration Computation
Since acceleration is not directly available, it is estimated numerically using backward Euler differentiation:
$\ddot{q}_m(t) \approx \texttt{derivative}(\dot{q}_m, T_s)$
To reduce noise, a first-order low-pass filter is applied.
![Acceleration](Nonparametric-system-identification-single-link-manipulator/figures/Acceleration.png)
## Model Formulation
### Input vector
Each sample is represented as:
x(t) = [ q_m(t), q̇_m(t), q̈_m(t) ]ᵀ ∈ ℝ³
### Gaussian Process model
The torque is modeled as:
$y_1(t) = h(x(t)) + w(t)$
where:
- $\(h(\cdot)\)$ is a Gaussian Process
- $\(w(t) \sim \mathcal{N}(0, \sigma^2)\)$, with $\(\sigma^2 = 4.2\)$
## Kernel Definition
A Cauchy kernel is used:
$K_C(x_i, x_j) = \frac{1}{1 + \beta^{-1} \|x_i - x_j\|^2}$
The full kernel is:
$K(x_1, x_2) = \lambda K_C(x_1, x_2)$
## MAP Estimation
The MAP estimate of the function is:
$\hat{g}(x) = K(x, x_1)(K(x_1, x_1) + \sigma^2 I)^{-1} y_1$
## Model Validation
The model is validated on Dataset 2:
$\hat{y}_2 = K(x_2, x_1)(K(x_1, x_1) + \sigma^2 I)^{-1} y_1$
Performance is evaluated by comparing:
- true torque $\(y_2\)$
- predicted torque $\(\hat{y}_2\)$
## Hyperparameter Analysis
Three configurations are tested:

| Case | λ | β |
|------|---|---|
| 1 | 10 | 100 |
| 2 | 0.1 | 100 |
| 3 | 10 | 1 |

# case 1
$\lambda =10$ and $\beta = 100$
![MAP_Estimate](Nonparametric-system-identification-single-link-manipulator/figures/MAP_Estimate.png)

# case 2
small $\lambda$
![MAP_Estimate_small_beta](Nonparametric-system-identification-single-link-manipulator/figures/MAP_Estimate_small_beta.png)

# case 3 
small $\beta$
![MAP_Estimate_small_lambda](Nonparametric-system-identification-single-link-manipulator/figures/MAP_Estimate_small_lambda.png)

### Purpose:
- $\lambda$ controls kernel amplitude
- $beta$ controls smoothness / locality
## Feedforward Control
A feedforward control action is designed using the learned model.
### Reference signal:
$$
w(t) =
\begin{cases}
0, & 1 \leq t \leq 10 \\
10, & 11 \leq t \leq N
\end{cases}
$$
### Feedforward model
The feedforward torque is computed as:
$\hat{y}_f = K(x_f, x_1)(K(x_1, x_1) + \sigma^2 I)^{-1} y_1$
where:
x_f(t) = [ w(t), ẇ(t), ẅ(t) ]ᵀ
## Simulink Control Scheme
A Simulink model (scheme.slx) implements:
- proportional feedback controller
- optional feedforward action
- switch to enable/disable feedforward
The system is tested with:
- feedforward OFF
- feedforward ON
- different hyperparameters $(\lambda, \beta)$
## Main Results
The analysis evaluates:
### 1. Model accuracy
- ability to reconstruct torque from state variables
### 2. Role of hyperparameters
- effect of $\lambda$ and $\beta$ on smoothness and generalization
### 3. Feedforward control performance
- improvement in tracking behavior
- reduction of tracking error
## Key Conclusions
- The Gaussian Process model successfully captures nonlinear inverse dynamics.
- The Cauchy kernel provides a flexible similarity measure in state space.
- $\lambda$ and $beta$ strongly influence bias-variance trade-off.
- Feedforward control improves tracking performance when the model is accurate.
## tools
- Matlab
- simulink
