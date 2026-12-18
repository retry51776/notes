# Academic

## General

### History

Stage:

- pre 2018: Encoder + Decoder Components `There are different components of model, different task needs different components`
- 2020-2022: LLM beyond single node
- 2023: Post Training w Reinforcement Learning: General Model handle different tasks
- 2025: Async Model `Model can continuously take input, change action base off new input(observation) while its outputting; Not like current LLM is turn base.`
  - Parallel Output `paralyzed LLM output, maybe generate outline first, then generate each subsection by batch`
  - Hierarchical Reasoning Model (Recurring frequency vs Output frequency)
  - Decouple Input & Output
  - Output interruption & Input interruption
  - Improve LLM from understand to apply tools `aka from understand to doing`
- 2026: dynamic model & benchmark
  - pretrain:
    - better COT
      - compress COT
      - DAG COT
      - None Readable COT
    - muon matrix aware
  - RL:
    - KL divergence is ONLY logit vs logit level
    - ??? new lose function that trajectory level or tokens group?
    - 3D understand: blender, 3js
- 2027 ?? who knows, other data modality?
  - LIAR, SONAR, x-ray ....
  - replace `single-pass inference` to `branching → evaluate → merge`

### Modeling Steps

1. What are we modeling?
    - Human Modalities (Ex: text, audio, image, video)
    - None Human Modalities (Ex: X-ray, MRI, protein folding)
2. Curate Data
    - Formats:
       - Planning Domain Definition Language (PDDL)
       - Business Process Model and Notation (BPMN)
       - Knowledge Graph Triplets
       - Mathematical Proof (LEAN)
       - Temporal Logic of Actions (TLA)
    - Filter Data **Important**
      - Deduplication:
        - remove similar Locality Sensitive Hashing
        - Embedding similarity
      - Medium Perplexity filtering (too high often noise, too low often no value)
      - Distinct Gradient-based filtering
      - Keep examples where models disagree
    - Sort Data
      - Difficulty targeting: train on data with medium loss, push off high loss data til LLM loss shift to avg
      - Diversity targeting
        - Input embedding or both Input & output embedding
3. Design AI Architecture
    - Dark magic? Ask AI expert
    - Symmetry within model (Ex: time, left vs right, position,)
    - Kind like structure engineer
4. Craft Loss Function
    - Relates to #1, from which perspective?
    - Physic law can embed within lost function to ensure Model learn physic law.
5. Optimization
    - Shampoo
    - K-FAC
    - Muon - Take the gradient of a matrix, normalize it, orthogonalize it, then apply a clean step. (avoid singular direction dominates)
      - eigenvalue = 1
      - Hessian = second-order derivative information
    - Adaptive Moment Estimation (ADAM)
      - magnitude $v_t = \beta_2 \cdot v_{t-1} + (1 - \beta_2) \cdot g_t^2$
      - momentum $m_t = \beta_1 \cdot m_{t-1} + (1 - \beta_1) \cdot g_t$
        - Ideas is oscillation will cancel out momentum, while continue acceleration will accumulate momentum;
    - RMSprops
      - derivative ~ change direction; `dW = W - a(dW/sqrt(dW))` not adapt/learn when inconsistent direction/lose
    - This solution may be another AI itself?
      - `[lr, momentum, weight_decay]`
      - `params` groups parameters into many groups with different `lr`.
6. Evaluation
    - Ensure benchmark data not in training data.
    - Most critical yet overlook by noobs

### Neural Network Terms

- Mathematic Basic
  - numpy basic <https://github.com/RoyiAvital/Julia100Exercises>
  - activation functions
    - Relu: range 0 to x;
    - SiLU: GPT-OSS; likely range from -1 to 50
    - GELU: (Gaussian Error Linear Unit)
    - SwiGLU: `(X @ W_gate).sigmoid(X @ W_gate).(X @ W_up)` extra degree freedom from additional learnable Linear weights `W_up`; `W_gate` ~ when neuron is on; `W_up` ~ on how much;
    - SiTU-GLU: cap max positive to 100
  - distribution
    - variance stable: $fan_{in} \cdot \sigma^2 \approx 1
\quad\Rightarrow\quad
\sigma^2 \approx \frac{1}{fan_{in}}$
    - activation function's tendency to decrease the signal variance; (Ex: Relu drop all negative variance)
    - gain: how much matrix/weight need to compensate lost variance.
    - Explains why warn up period, as training continue, individual layer will lost variance stable, but cross layers(the whole network) stable.
- Basic General
  - Backward Propagation
    - Lost
    - ε (epsilon) `a tiny constant (typically 1e-5 or 1e-6); learning rate unit`
    - $J(\theta)$ `the loss function / objective function being minimized`
  - Tiling `calculation matrix multiplication by smaller block, each SM loads target block row & col to calculate small final result block`
  - Activation function 
  - Weight - Usually range from -1 to 1
  - Bias - Usually small; Doesn't uses in attention blocks;
  - Output - center around 0 because normalization layer;  Activations Density under 0.5%
  - Hill climbing `strong signal, LLM training`
  - Residual Stream `contaminated every head's output; size(RS) = n_head * size(head); The widest part of LLM`
    - Attention Hidden States `Each attention head state; size(hidden_state) = len(Q)`
      - Logit values `the token level raw scores before softmax`
      - Temperature `logit denominator; High temperature value shrink all logit value(shrink differences), small temperature enlarge logit differences.`

- Advance General
  - low-loss paths `small changes do not significantly increase the loss`
  - Auto Model Compression `pruning as reinforcement learning problem`
  - Tensor Parallelism `similar to tiling, but need sum to get final result(tilting need append to get final result)`
- architecture design
  - Tokenizer `prompt(str) → input_ids(list(int)) → embedding(list(list(double))) → logit(list(double)) → prob(list(double)) → token(int) → output(str)`
    - chat-template
      - different role/channel
      - special tokens
    - embedding space at layer 0 is often scrambled and highly non-semantic
  - Mixture of Expert(MOE)
  - dynamic MoE
  - Multi Query Attention `reduce attention head to output to increase speed`
- Training
  - AI R&D’s Critical Path
  - Activation checkpoint `Don't store Activation, recompute to save RAM`
  - pre-training objectives
    - full shifting
    - windowed loss
    - Last-token only loss
    - Multi-token prediction

- post-train
  - ~100mb/100k instruction dataset
  - Parameter Efficient Fine Tuning(PEFT)
    - google/IFEval
  - LoRa `Attach extra weight to original model feed forward layer, then train these extra weight; usually mb size`
    - In SVD, only keep topK V identity. So LORA keep most important values. Similar break large number into prime numbers, then only keep topK primes.
    - Problem arise when LoRa rank is NOT enough, cause weaker signals vanish.
  - On Policy Distillation `kl(student_prob - teach_prob)`
  - RLAIF (RL from AI Feedback)
  - intrinsic reward methods (won't learn new knowledge)
    - majority voting across multiple
rollouts
    - verbalized-base approach
      - reprompt
      - feedback
      - binary judgment (correct/wrong)

- L1 regularization `L1 regularization penalizes the sum of the absolute values of the weights in the network. This encourages the network to use a smaller number of weights, and it can also help to prevent over fitting.`
- L2 regularization `L2 regularization penalizes the sum of the squares of the weights in the network. This also encourages the network to use a smaller number of weights, and it can also help to improve the generalization performance of the network.`
- Weight decay `shrink weight by 0.9999 every iteration toward 0`
  - The easiest way to increase logit differences is to increase vector norms. To avoid this, we counter with weight decay.

- Groking `Training lost doesn't improve & Testing lost is huge. Continues training will sudden have testing lost improve, and stabilize testing lost.`

- Perplexity in LLMs is a metric for how well the model predicts a sequence of tokens
- Reward Shaping ~  partial credit
  - Proxy Loss & Proxy Reward
    - training reward model - BP proxy loss into Police, then generate New Police output, calculate new real loss changes, then compares to old loss, then adjust proxy loss.
- Test Time Training - just like Test Time Reasoning, but for RL.
- bias-variance tradeoff - overfitting training data. As LLM size increase, bais error is easy to reduce(aka training error), while variance(range of understanding) error domain, then variance error decrease.
  - The problem is human brain are similar, so default variance are small. But LLM are very different, larger variance relative to another human.
- gradient descent `Compute batch avg lose, nudge a little by batch avg lose direction. It works because unlike it stuck at local min, stuck requires all dimensions are at local minimum at the same time`
  - big batch size can support large learning rate, small batch size should able fine tune. RL ~ batch size = 1; Think as case specific knowledge can't be mixed.
  - Input Gradient(has dependence) VS Weight Gradient(with no dependence, can decouple)
  - loss scaling - avoid 0 gradient by shares small gradients.
- outlier features
- epoch, batch, slot

## Tokenizer

> Token is atomic unit of LLM input & output. Frequent words should encode into single token. Token map can both algorithm assign or learn by nn.

> Multiple segmentations are possible. Ex: "abc" -> "ab" + "c" or "a" + "bc"

> Tokenizer applies greedy longest-match-first rule

Modern Tokenizer usually

- ALL integer values from 0 to 999(improve LLM reasoning capability)
- All ASCII English characters
- Last resort: fall back to byte tokens(raw bytes 0–255); Worst-case 4 tokens per char

Tokenizer components:

- `normalizer` applies Unicode transformations before pre-tokenization.
- `pre_tokenizer` breaks raw text into initial chunks before BPE/Unigram encoding happens
- `model` (the core) defines:
  - vocabulary
  - token <-> id mapping
  - merge rules
  - Unigram probabilities`
- `decoder`
- `post_processor` Adds tokens after encoding
- `trainer`

No standard tokenizer reasons:

- Tokenizers must fit the training distribution
- Vocabulary size dramatically affects compute
  - 1B–7B → 50k vocab
  - 30B–70B → 200k vocab
  - 400B+ → 300k+ vocab (DeepSeek-V3, GPT-4 class models)
- Models use different internal control tokens
  - reserved space for future tokens (~10k slots)

Important notes:

- How to encode numbers will effect LLM reasoning
  - GPT-120 encodes from 0 to 999
- Whitespace handle important for coding
- all Unicode characters and sequences are encoded
- Keep trace of avg_token_bytes ratio

### Back Propagation
>
> There’s a mathematical result showing that a neural network with just two layers can approximate any function. The challenge, however, is that we don’t know how to efficiently optimize the weights to reach those solutions.

> The chain rule says: Total effect = (effect on intermediate) × (effect of intermediate on final)

> The chain rule is the mathematical foundation of standard backpropagation: nn is DAG(no Cyclic graph).

```md
ReLU: dead neuron when 0 gradient

y
│       /
│      /
│     /
│____/_______ x
     0
gradient:  0 | 1


round()

y
│       ┌────
│   ┌───┘
│───┘
└──────────── x
Discretization: gradient: 0 almost everywhere
```

> Often layer's output are component of derivative calculation. `backprops(grad_out, x, out)`

#### Implicit Differentiation
>
> Deep Equilibrium Models(DEQ) are Cyclic graph without unroll, just find equilibrium destination token.

> Standard backprops with chain rule is inefficient(unroll costs RAM & compute) to solve Cyclic graph(has loop).

Mathematic prerequisites:

- Explicit equation `y = f(x)` vs Implicit equation `g(x, y) = 5` describe relationship
  - Equilibrium Theorem @ Dynamical Systems `some condition will guarantee Equilibrium Set exists`
  - Equilibrium/Fix Point/Rest State `derivative(f(x)) ~ 0`
    - Stable
    - Unstable
      - unstable equilibria naturally repel the very dynamics the solver
    - Saddle
  - DEQs usually don’t collapse(trajectory goes wrong Equilibrium)
    - Initialization
    - training pressure
    - still need linear projection decode head, final Equilibrium acts as final RS.
- Implicit Differentiation(ID)
  - equilibrium: nn output converges; `assume converges ~ solvable Implicit Differentiation`
  - loss: `how much adjust Weight & Bias to make nn be solvable Implicit Differentiation`
- ID Root finding methods `z where g(z) ~ 0`
  - Newton
  - Broyden
  - Fixed-point iteration
  - Trust-region methods
- Spectral Normalization

Analogy: We has mathematical tool(Implicit Differentiation ~ solvable equations), so we adjust NN from not Implicit Differentiation to become Implicit Differentiation.

FAQ:

- Limitations
  - f must be differentiable almost everywhere
  - must be stable enough (typically spectral radius < 1)
- Inference stop logic:
  - `Tolerance Threshold > (z_new - z_old) / z_new` or `Steps > Max Limit`
- Why Implicit Differentiation?
  - because Implicit Differentiation establish relationship between variables, and solvable equations.
  - Implicit differentiation is used because we do not want unroll the cyclic graph.
  - Assume repeat nonlinear activation function over deep of NN.
  - Constant Memory Usage, no intermediate activation storage.
- Why not standard backprops? because we want Cyclic graph for reduce LLM variables(weights & bias).
- Why Cyclic graph? We ASSUME cycle will reduce LLM variables. ~ 10x smaller parameters, but ~2x slower inference

>> Ex: 2 layers nn often stuck on some error rate, no matter how much we increase width of nn.
>
> Problem with training nn that too deep, is too much noise drawn out signal in back propagation.
>> Residual Connection `It works by smoothing lost gradient, shorten signal distinct.`

📦 KV Cache Structure

For a model with:

- L  layers (transformer blocks)
- H  heads per layer
- S  sequence length (number of tokens)
- d_head  = head dimension

 Total size ∝ L × H × S × d_head × 2  # (×2 because K and V)

residual stream/latent space `The intermediate output between NN layers`

> Dynamic Activation Pruning and Optimization (DAPO): L1 that prune inactive / low-importance neurons or channels during training

## General Frameworks
> These are similar to numpy framework, but build-in support backprops, and some pre-built optimizer. They can both inference & train, but inference will be slower.

- PyTorch - Reference to code.md or nvidia.md
- Tensorflow - Reference to code.md
- MLX

### Compiler / kernel layer
> Compiler turns model ops into efficient device kernels, performs fusion/codegen.
>> Examples: Triton, XLA, TorchInductor, CUDA kernels, Metal kernels, MLX compiler, TensorRT compiler pieces

> Compiler generate menu, JIT runtime pick menu.

### Rate-distortion theory

quantization scheme allocation:
* more bits for each weight;
* more local scales;
* better scale precision;
* offsets/zero-points;
* codebooks;
* importance information;
* different treatment of outliers.

### Normalization

> This is variance control, a part of stability control.

> Bring activation back to central area. Imbalance activation will cause dead neurons.

>> Maybe activation builtin normalization?

- softmax `rescale to unit circle`
  - Online softmax is element wise ops
- Error Function (ERF)
  - Dynamic ERF (Derf)
- Dynamic Tanh (DyT) `rescale to square`
- Root Mean Square `rescale to sphere`

Normalization Dimensions:
  - Batch Norm
  - Layer Norm
  - Instance Norm
  - Group Norm

## Sparse Reward

 • Reward shaping → add intermediate signals that guide progress.
 • Curriculum learning → start with easy tasks, gradually scale difficulty.
 • Exploration strategies (entropy bonuses, intrinsic motivation, count-based bonuses, etc.).
 • Self-play (used in AlphaGo, AlphaZero, OpenAI Five).
 • Hierarchical RL → break down long horizon tasks into sub-policies.

## Stability

> Stability control ~ variance control. But on what dimension? (activation, layer, depth, gradient...)
> 
> Training always want highest LR, so stability is a resource! LLM is always at the edge of instability.
> > Variance is VERY critical for LLM stability.

> Crazy no visibility/prob stability so far. Just gradient exploded.
> > Keep calm and lower learning rate!

- Weight Initialization `weight variance need ~ 1`
  - Xavier
    - Layer Gain
- Input
  - Training size
  - batch size
  - seq length
  - Regularization
- Activation
  - Layer/Block
    - LayerNorm
    - Weight Decay
    - Activation Function `avoid dead neuron`
    - MOE routing
    - Attention
  - Depth/Residual
    - Residual Add / Residual Attention / Deepseek HCM
    - Shrink Residual Connect effect
  - Time/Token `same neuron activation across many tokens, because higher dimension, maybe reason for sleep`
    - LR or weight decay compensation?
- Gradient Control
  - Gradient clipping `avoid dramatic variance changes`
  - LR Schedule
  - Optimizer Precision `accumulation at higher precision, error margin cancel out`


### Advance Controls 

**Maximal Update Parameterization** decouple dimension d with weight magnitude,
by applies specific scaling factors to the initiation, forward pass, gradients & lr;

Width-Agnostic Hyperparameters: It enables the "proxy-to-large" transfer, where the optimal learning rate and initialization scale identified; then apply to larger LLM.

Limitation: Depth Sensitivity, mean smaller model parameter ONLY TRANSFERABLE to similar depth larger LLM.


## Mechanistic Interpretability
> higher-level concepts or computations reside in the middle of graphs
>> detokenization → abstract features → retokenization

**Get Start**

1. Understand EVERY components of Transformer: <https://poloclub.github.io/transformer-explainer/>  
2. Logit Lens: <https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>
3. Anthropic’s
Interpretability Research: <https://transformer-circuits.pub/>

    3.1 <https://transformer-circuits.pub/2025/attribution-graphs/biology.html>

Claim Level:
- 1. Behavioral	“The model resolves this pronoun.”	Held-out behavior and controls
- 2. Correlational	“Head 8.6 attends to the antecedent.”	Activation/attention statistics
- 3. Representational	“The residual stream encodes the antecedent.”	Decoding plus specificity controls
- 4. Causal	“This component contributes to the answer.”	Intervention with a justified baseline
- 5. Computational	“These components implement a copy operation.”	Path-level evidence and predicted effects
- 5. Algorithmic	“The model applies this procedure across inputs.”	Generalization, causal abstraction, and competing hypotheses

key spaces:
- Seq space: very large
- Token space: IMO most boring because smallest space
- Weight space: harder activation space
  - LLM weight
  - KV cache: hardest section
- Activation space: aligned Activation spaces is very useful, easier
  - Intermediate activation
    - Embedding space
      - Input Embedding | First layer Embedding
      - Per Layer Embedding (PLE)
    - Attention space
      - head-output patching 
        - Path patching: edge-level activation steering for causal verification; think as twist on small section see impact.
      - value patching
    - MLP intermediate space
  - Output space | logit
> Often by contrast, we find some vector basis can either use for steering, or interpretation. 

> What about add custom PLA for target segment? So have deterministic trigger!


Terms:
- Physics Informed Machine Learning
- Stable diffusion: add noise to image, let AI recover image;
  - KV Cache Incompatibility: old tokens can also attend to new token, which means the representations of all tokens must be recomputed.
  - Main differences to autoregression: random mask vs casual mask

- **Circuits** `sub network that perform X calculation`
- **Feature Manifold** `lives in a particular subspace of the residual stream (RS), orientation and shape are stable;`
  - rarely need more than 1–3 dimensions
  - can live inside many RS channels at once
- Causal Efficacy Token Traits(CETT) is used to measure a single neuron's specific contribution to the final output of the neural network.
- ACDC: Greedy threshold pruning
- MEMIT (Mass-Editing Memory in a Transformer): newer version of ROME (Rank-One Model Editing)

> If there is trade off between precision vs scope, then deeper layers most likely less utilization than early layers.

### Feature Manifold

terms:
- contrast dataset
  - base: reference distribution, critical first step. Never assume 0 as baseline values.
    - Zero: often bad
    - Dataset mean: retain some info with shrink magnitude
    - Resample: Substitute a state from another example
    - Noise: destroy info but unrealistic
    - Mean conditional: Remove target information
    - Learned replacement: artificial substitution
  - clean & corrupt prompts
  - positive, and negative prompts
- positional manifolds
- semantic/subspace manifolds
- category clusters
- Activation differential analysis

1. Collect RS activation contains Manifold
2. PCA/UMAP reduce/compress activation, hope variance drops very fast after the first few components

> Netron: Interactive model graph exploration.
<https://www.neuron.app/>

Techs:

- causal interventions
  - ablation (Ex: Attention head ablation)
  - replace
    - Patchscopes `Swap activations from a clean run into a corrupted run to test causality.`
    - Replace with randomness noise `check target feature impacted or not`
  - Feature Attribution Methods `interpret from Magnitude of gradients`
- interpretability methods
  - vocabulary projection
  - Probs - Individual neuron activation indicate x feature
  - find/confirm/project correlations in different scales
    - confirm/find: Create Tasks with known Answers & difficulty, measure LLM KPI differences; aka increase contrast find conclusion
- Uses Principal Component Analysis (PCA), UMAP, SVD, Ridge probing
- Linear Artificial Tomography (LAT): Contrasts activation states

Tools:
- TransformerLens;
- anthropics/jacobian-lens;
  - `jlens.fit()`: feed some prompts calculate layers offsets.
  - get steering vector without contrast
  - Interpret existing steering vectors
- EasySteer
- HF's transformers.pipelines
  - Token suppression & enforcement
  - `layers.register_forward_hook`
- https://nnsight.net/
- llama.cpp's Control vectors
- heretic

Intuitions:

- Facts are expects to resides in early layers of FFN
- FFN can think as 'nonlinear feature generator' to each token independently at RS, not between tokens. That's why we need attention, mix tokens first, then capture 'nonlinear feature generator'.
  - FFN shared across tokens because the meaning of a feature is universal, not token-specific.
  - FFN can view as soft lookup table. by Mor Geva 2021


### Linear representation
>
> Currently(2024) common agreement is AI uses linear representation to store concepts. (`vector analogies` man - women = king - queen)

- feature/latent `single neuron only fires when a concept exists: Ex: DJT, NY`
  - feature visualization `also call Activation Maximization: Determent a feature neuron, then generate a input to maximize the feature neuron's output. Look that input represent. https://openai.com/index/microscope/`
  - high low frequency detector `many AIs uses this to find how sharp, smooth to find boundary`
- circuit `prune/SAE`

> Feature Frequencies matters a LOT for SAE(Sparse Auto Encoder), infrequence features SAE may not learn.

> Feature can inhabit another feature.

> Don't have single factor mindset, almost always NN are multi-factors.

**Reasoning Tuned**
> Fine tuning with verifiable task

- Reinforcement Learning with Verifiable Reward(RLVR)

### Superposition
>
> One neuron → Multiple features; Math explanation: in higher dimensions, vectors are likely about about 90 degree(ALMOST perpendicular to another vector); Therefore as dimensions increase, the numbers of ideas can store increase exponentially.
> > Just think in 2D, relax perpendicular constrain will leave 2 small triangles space near Y axis. These 2 small triangles space in 3D will become 2 "walls", many vectors can lives in these 2 "walls". As dimensions increase, more space available for ALMOST perpendicular vectors.

> <https://www.alignmentforum.org/posts/iGuwZTHWb6DFY3sKB/fact-finding-attempting-to-reverse-engineer-factual-recall>

- Circuitry `neuron connections`
  - AIs shows some common Circuitry across different models seems be useful. `IMO, Circuitry = habit; Promote Engineer = Cue; fine-tunning = repeat to strengthen;`
  - Steering LLM `Forcefully fire llm features/neurons`
  - Superposition `One neuron → Multiple features; also explain why llm get confused when similar ideas present at once.`
- Feature Visualization
  - Attention Mechanism Analysis – Understanding how attention layers in transformers allocate focus.
    - Activation Engineering – Analyzing and modifying neuron activations in neural networks.
    - Token-level Interpretability – Studying how individual tokens influence model outputs.
    - Representation Learning Analysis – Exploring the embeddings and internal representations learned by AI models.
    - Gradient-based Interpretability – Using gradients to understand decision-making processes.
- Model Debugging
  - causals intervention is great tool to exam AI features
- AI Alignment
- AI Safety
- Direct Logit Attribution (DLA): calculate how much MLP & V contribute to logit, while ignoring all subsequent layers
- Indirect Object Identification (IOI): name infer

### SAE
>
> The goal is reduce input dimensional space to reduce noise.
> The lose function of Sparse Modeling has extra Regularization to encourage sparsity in the network

x = D * α

- x `input signal`
- Dictionary (D) `n(input size) by k matrix; Think as collection of basic feature sets;`
- n `flatten input(x) size; also dictionary's width`
- k `dictionary's columns, usually bigger n`
- α `multi hot encoding vector;`
- l0 `norm is counting the non-zero in α`
- atom `a column from dictionary; think as a basic feature set;`

> input = collection of atoms from Dictionary

> The goal is find a dictionary where each data will repr by a few atoms from dictionary.

Relaxation (Basic Pursuit)
Go Greedy (Matching Pursuit)

Predefined dictionary: steerable, wavelet, curvelet, contourlets, bandlets.

Sparse Identification of NoneLinear Dynamics(SINDy) converts time-series data to sparse model

sparse optimization algorithm

- Least Absolute Shrinkage and Selection Operator(Lasso)
- Orthogonal Matching Pursuit (OMP)
- Basis Pursuit (BP)
- Matching Pursuit (MP)
- Elastic Net
- Hard Thresholding

> Sparse Auto Encoders(SAE) can find a lot (maybe most) of features, but for sure some LLM understand features are not found in SAE.

**Activation density**
> Most transformer neuron fires under 0.5%; early layers fires more than later layers. But human cortex Activation density ~ 1-5%.

### Crosscoder

> Unlike SAW "What changed?"; Crosscoder for "Which features are shared, gained or lost?"

### Mor Geva
> Top token/seq trigger Key, Keys capture specific patterns in input sequences.
>
> Values hold distributions over the output vocabulary

FFN is soft lookup table.

### Capacity

Types:

- parameter capacity
- activation capacity
- functional capacity

Commonly measure by variance versions of ablation test.

Measures:

- Precision sensitive
- Participation Ratio (PR measure activation space)
- Stable Rank of Activation
- Dead neuron ratio
- Routing Entropy
- compression curve
- Noise Robustness Test (noise sensitive ~ high utilization %)


## DL Theory

weight matrix ~ transformation;
- spectral norm ~ single scalar number represent max stretch

- activation function ~ compress some info, while preserve other info.

Known layer weight constrains:

- Weight Distributions Gaussian; (NOT normal distributions)
  - Heavy-Tailed Weight Spectra; (Many weights end up contributing very little)
- mean ~ 0
  - Weight Updates Have Mean Near Zero
- variance ~ 1/n
  - Stable Activation Variance Across Depth
- magnitudes ~ $|W_{ij}| \propto \frac{1}{\sqrt{d}}$
  - largest individual weight can never exceed the spectral norm
  - Row/Column Norms Tend Toward Similar Scale

- singular values ~ 1 $\sigma_i(W) \approx 1$
- Effective Rank Is Usually Much Lower Than Matrix Size
- Symmetry Must Be Broken
- Scale Symmetries Exist; if W1 -> 2W1; then shrink W2 -> 0.5W2; can undo;

Training:
- In training both signal % & noise % reach constance ratio; gradient = signal + noise;
- Different Attention Heads Specialize
- Features Become More Orthogonal `aka remember differences`


### LLM weights functions
- inference weights
  - deterministic (Ex: embedding, LM head, RoPE)
  - compute (Ex: Attention V, MLP)
    - Matrix Ops ~ divide & conquer & regroup(robustness & superposition)
  - routing (Ex: DSA, MOE, maybe even attention score)
    - benefit: decouple gradients, partition representational space, reduce interference
  - stability control (Ex: normal layer)
- training weights
  - loss function
  - optimizer state
    - direction
    - momentum
  - activation/activation checkpoints
  - custom settings (Ex: LR, decay)



## Tools
- https://hydra.cc/ : Meta's open-source Python framework setup YAML + argparse + experiment orchestration.
- Heretic
- Optuna: hyperparameter search

model's forward pass:
- nnsight: python lib provide access to model's forward pass
- TransformerLens
- jacobian-lens : weight matrix's derivative; The idea is avg many activations, the target token's direction should stand out, while other directions should cancel each other.
  - JLens fitting: ~ prefill on calibration dataset, calculate vector mapping for ALL tokens
  - JLens application: ~ decode, use fitting result to map activation to token
- PyTorch hooks