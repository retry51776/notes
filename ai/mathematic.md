# Mathematic

List all mathematic tools relate to AI.

- Leiden Declaration on AI & Mathematics
  - Autoformalisation to LEAN by AI often has mistakes: agent assume mistake & silently changed true formula.
  - Existed math prove documents often has ambiguities that AI has freedom to assume.

## Principle

- Central Limit Theorem (CLT) ~ distribution probability / network stability
- Information Theory ~ rare event contain more information, require more bits to encode
- Calculus ~ divide & conquer
- Equal marginal principle ~ general heuristic for minimizing the sum of various costs, sub items often should roughly equals.
- Balance Locality between Information vs Compute.
  - Slide window ~ in-place execution. Good compute locality but bad information locality.
  - MOE ~ gate(assume Information Locality) vs expert(Compute Locality).
- represent continuously, decide sparsely.
- Category Theory ~ structures + relationships between structures

## Linear Algebra

- Vector
  - vector addition -> linear combination
  - vector multiplication to scaler -> Alignment/Similarity
- Matrix / Linear Transformation `line still line after transformation; preserve relationship`
  - Not Commutativity `AB != BA`
  - Associativity `A(BC) = (AB)C`
  - matrix dot -> combined transformation
  - Basic matrix properties
    - rank
    - trace
    - determinant
    - transpose
  - Orthogonal matrices intuitions
    - Length & angle(information) preservation
    - Inverse = transpose; typical Inverse is expensive op, but transpose is cheap
    - Columns = orthonormal basis; independent features
    - best possible numerical stability
    - orthogonal ≈ “no learning”, only rearrange
- M, N, K
  - A: M × K,	each A's element reuses N
  - B: K × N,	each B's element reuses M
  - C: M × N, each C's result accumulated K

### eigenvalues & eigenvector
> Square matrix can have multiple or none combinations eigenvalues & eigenvectors:
- eigenvector: matrix's core directions
- eigenvalues: scale factor of eigenvector; when > 1 causes exploding training
- Sinkhorn-Balanced(double stochastic matrix): normalizing rows and columns


### Singular Value Decomposition
> Singular Value Decomposition (SVD): rotate → stretched → stretched.
> > SVD more generalized method used for non-square matrices

- V (Right Singular Vectors): `orthonormal basis for the input space; square matrix match with x'col; rotation input perverse input length.`
- U (Left Singular Vectors): `orthonormal basis for the output space; square matrix match with x'row; rotation Σ perverse Σ length.`
- Σ (Singular Values): `how much each of these basis directions is stretched or scaled during the transformation. same shape x matrix; change length! Higher Singular Values means critical dimension!`

> **lower rank approximation**: subset V, U, Σ according top-k Σ values. Similar to MMA m, n, k where shrink k WON'T change output's shape. M ~ V; N ~ U; **K ~ Σ**;
- whole row i represent node i, whole column j represent node j. matrix[i][j] element value represent node 1 connection to node j.


```md
                     K = 256
A
       K →
     ┌────┬────┬────┬────┬────┬────┬────┬────┐
M    │ A0 │ A1 │ A2 │ A3 │ A4 │ A5 │ A6 │ A7 │
128  │    │    │    │    │    │    │    │    │
     └────┴────┴────┴────┴────┴────┴────┴────┘
       each A_k = 128 × 32


B          N = 128
       ┌──────────────┐
       │      B0      │ 32
       ├──────────────┤
       │      B1      │ 32
       ├──────────────┤
 K     │      B2      │ 32
256    ├──────────────┤
       │      ...     │
       ├──────────────┤
       │      B7      │ 32
       └──────────────┘

       each B_k = 32 × 128

Tile Scheduler ~ How to split M N K matrix
Mainloop ~ K reduction ~ Σ A[m,k]B[k,n] ~ Aggregation Tile Loop `256 / 32 = 8`
  Each Thread calculate tile: A[m,k]*B[k,n]
Epilogue ~ post-processing
  Activation Function or Scale
```

### Jacobian Matrix
- Jacobian Matrix ~ matrix(represent multi variables)'s derivative;
  - Linear Transformations: all Jacobian Matrix values are scaler
  - Nonlinear Transformations: some Jacobian Matrix values has x, y variables
- determinant Jacobian ~ area scale factor

Five functional properties of a global workspace:
- Verbal report.
- Directed modulation.
- Internal reasoning. 
- Flexible generalization. 
- Selectivity.

> Jacobian lens corrects for representational changes that take place across layers

## Calculus

- **chain rule** ~ backprops's foundation & prerequisites. 
- multivariable calculus `uses in back propagation`

## Category Theory
> Foundation for Tensor Memory Management, CuTe layout.

- category theory
  - categories
    - Tupole
    - Nest
    - FinSet
  - morphisms
  - functors
  - Operads
- Fast Fourier Transform
- tensor contraction


layout = (shape):(stride) = `(row, column):(row_increment: col_increment)`

- Tensor = iterator + layout
- Scopes:
  - modes:
  - entries
  - rank: numbers of modes
  - length: length all entries
  - size: produce all entries
- **layout operations**:
  - composed: able refined/convert sub layouts
  - compliment: give everything layout not return.
  - concatenation
  - coalesce: combining adjacent modes


## Entropy

- Entropy ~ randomness distribution;
  - High entropy ~ pure random; Low entropy ~ fixed result;
- Cross Entropy ~ distribution differences ~ KL Divergence
  - why `sum(-log(q))`; sum is for add up different buckets; -log because some math reason.


## Dynamic System

system dynamics modeling softwares:

- AnyLogic(Discrete)
- Vensim(Continuous)
  - shadow variable
- Arena(Event)

equilibrium solver：

- separation of variables
- partial fractions
- Jacobian

系统动态学

d/dt.x = f(x, t, u; beta) + d

- x: state
- f(): dynamics forces
- t: time | evolution index
- u: control input
- beta: system parameter
- d: noise/disturbance

Inference dynamics(inner loop):
> An LLM is a high-dimensional, discrete-time, controlled nonlinear dynamical system whose parameters are optimized by a separate gradient-flow system.

>> LLM learn by observe token transition. Transformer is token transition to another token, while Diffusion is noise transition to tokens.

>> The problem Transformer train data are "final version", transformer did NOT observe from "draft" transition to "final version".

- f(): LLM
- x: kv cache
  - 1. Previous Tokens convert to kv cache;
  - 1. KV cache apply dynamics force on Current Token(residual stream);
  - 1. Current Token(residual stream) transform/get moved to the Predict Token;
- t: LLM time/evolution unit is token.
- u: token embedding | Q | residual stream
- beta: weight & bias
- d: sampling, quantization
  - uses proper prompt avoid LLM confusion;

Learning dynamics(outer loop):

- f(): loss gradient | correction
  - correction are arbitrary per LLM, no common structure info; structure exists in x
- x: All learnable parameters: LLM's weight & bias, dynamic lr & decay
- t: training unit is batch
- u: data / minibatch / labels
- beta: optimizer hyper parameters: hardcoded lr, decay
- d: label noise, sampling distribution
  - use better data lead to good gradient signal

Notes:

- Maybe add more learning beta allows more controls.
  - user not only want right answer, but better steering. Ex: google
- Learning loop optimizer: how gradient converge/evolute to global min;
- inefficient converge speed must paid either at training(lose adaptability for inference speed) or at inference(slow reaction)

FAQ:

- f() is most often
  - unknown or too complicated need simplification
  - nonlinear, hard to solve
  - high dimensional
- u ~ LLM weight & bias
- x: input token | residual stream

`NN is dynamic system we created with our desired behavior.`

- Trajectories
- Equilibria
- Chaos: sensitive dependence on initial conditions
- Oscillations / cycles

convergence vs expressivity trade-offs
> Maybe coverage speed always cost wrong trajectory. Diffusion rapid coverage cost accuracy.

Common Dynamics System

- continuous-time
- discrete-time
- Residual / incremental systems; That's why residual connection.
- equilibrium systems (DEQs)
- Hybrid systems (continuous + discrete)
- Stochastic dynamical systems (diffusion)
- Tessellation/Fractal ~ `scale invariance`, but usually no control.

### Dynamic Mode Decomposition

Enforce constrain into model

DMD to probe stability of residual blocks:

1. collection activations on RS
2. Uses DMD solve $X’ \approx A X$
3. calculate eigenvalues of A

- Lyapunov Exponent (LLE) measures how fast nearby trajectories diverge

## Network Control Theory

- Matrix has x rows, y columns; Then represent x nodes, y nodes. Element value [i][j] represent i node SINGLE DIRECTION to j node.
  - If `i to j` != `j to i`, then different matrix needed. 

Network = Structure(Connection) + State(Activation)

### Network sensitivity
> Factory: low redundancy + high coupling + high amplification
> Foodchain: high redundancy + low coupling + local absorption

> IMO when neuron receives a rare activation state, make the neuron more plastic.

Controllability: Can we reach every possible state?

- Variance control dimensions
  - Weight
  - Input
  - Activation
  - Logit
  - Gradient

Ex:
**dynamical isometry** - Both Activation & Gradient variance need center around 1, otherwise signals will explode or vanish through depth.
Mean control - avg block ~ 0.
BatchNorm - Input Variance control.

Structure: Architecture design

- Attention: enforce one way causality.
- Position Encoding: break symmetry

degree centrality, clustering coefficient, characteristic path length, and modularity

Network Constraints:

- Topology
  - Sparsity
  - Directionality
- State
  - Capacity
  - Robustness
  - Resource
- Evolve Dynamics
  - Budget
  - Stability
  - Energy
    - Safety: Forbidden states
  - Time
- Observability

## Kolmogorov–Arnold Networks
> Learnable function replace neuron's learnable weight.

> B-spline KANs is break apart single complex function into sections. Each section has its derivative. Then we both has resolution control and flexibility.
> > Each section ~ single Relu neuron.


- **Activation Function** conditionally compress unimportant information while preserving important information, with the **weights deciding where that preserved region is**.
    - problem w sigmoid, tanh...; has 2 fixed compress sections, that restrict preserve info range. Yet weight only control one.
    - problem w Relu, it's delete, not compress.

- matrix multiplication can think as rotation, previous diagonal direction rotate into axis-aligned direction.
  - Different MOE Experts rotate its unique direction, extra info differently.


## Limited Exploration
> Many problems are sequential decision-making under uncertainty with limited exploration.

```md
Decision / Search Problems
│
├── 1. Static optimization
│      "I know the options and their values. Find the best."
│      └── optimization, shortest path, linear programming
│
├── 2. Search under uncertainty
│      "I don't know what each option is worth until I investigate."
│      ├── Pandora's Box problem
│      ├── optimal stopping
│      └── sequential search
│
├── 3. Explore vs. exploit
│      "Trying an option teaches me something,
│       but I also need to benefit from my choices."
│      ├── Multi-Armed Bandit
│      ├── contextual bandit
│      └── Bayesian optimization
│
├── 4. Sequential decision-making
│      "Today's choice changes what choices/states I have tomorrow."
│      ├── Markov Decision Process (MDP)
│      ├── POMDP
│      └── reinforcement learning
│
└── 5. Adversarial decision-making
       "Other decision-makers react to what I do."
       ├── game theory
       ├── non-stationary distribution
       ├── minimax
       └── stochastic games
```

terms:
- regret: `chosen strategy - theoretical maximum reward`


## LEAN

Original theorem -> Tactic engine: Induction, rewrite, apply, cases -> Proof obligation

> The goal is make some desired properties project/carry to theorem.
> > Ex: 欧拉乘积公式(Euler Product Formula) links infinite sum to prime numbers. So many integer's properties now can project to prime numbers. Use recursors 反复 乘infinite sum函数，然后减，把所有质数逐个排除于infinite sum函数。
>
> > Ex: If we want some constance/consistency, we design some forces cancel each other.

- definitions
  - theorem: about to prove
  - inductive types
    - Nat: Nature Numbers
    - Int
    - Ordering
    - Bool
    - Subtype
- rule books
  - recursors
  - Induction
  - rewrite
  - apply
  - cases
- arithmetic law
  - math lean: prebuilt public library
  - tactic: import 3rd party methods to resolve
- kernel: a small, trusted program responsible for verifying the validity of a mathematical proof


- lemma check ~ lean check
  - prove or refute

LEAN don't support:
- Bayesian: maintain and update uncertain
- Paraconsistent reasoning: human can tolerated contradiction but LEAN can't
- Analogical
- Temporal/time logic: hypothesis survived through time without contradiction is HARD
- Resource-sensitive reasoning
- Adversarial reasoning