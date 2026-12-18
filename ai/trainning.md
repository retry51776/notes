# Training

Terms:
- nucleus: % logit sampler includes
- GPU step/wall time

Spec:
- Dec 4 26 Claude models train under 1e26 FLOPs, 70 million H100 GPU-hours, $50mil


## Workflow Checkpoints
> IO has most pressure when saving checkpoints(~ 5TB+).
> Saving also store data progress.
> There is formula calculate saving frequency.
> Cache checkpoint in CXL.

- Pretrain
  - Base Model Checkpoint
  - Intermediate Checkpoint
  - Domain-adaptive checkpoint
- Midtrain
  - STF checkpoint
  - Instruction-tuned checkpoint
  - Domain-specific SFT checkpoint
  - Alignment
    - Direct Preference Optimization(DPO) checkpoint
    - Identity Preference Optimization(IPO) checkpoint
    - KTO checkpoint: remember good vs bad
    - Odds Ratio Preference Optimization(ORPO) checkpoint
- Posttrain
  - Domain RL
    - Math RL
    - Coding RL
    - Agent RL
  - Distillation
  - Multi-Teacher On-Policy Distillation(MOPD) Checkpoint
- Model Combination
  - Model-merged checkpoint
    - Weight averaging
    - Model soup: strategic weight averaging
    - Spherical Linear Interpolation(SLERP): similar MEUON optimizer
    - Trim, Elect Sign, and Merge(TIES) / Drop And REscale(DARE)
  - Expert-combined / MoE checkpoint
- Deployment Variants

## Pretrain
training time scales:
- forward: 1x
- backward: 2x
  - attention backward 35%
- optimizer: 2x

Notes:
- Feeding Tokens into LLM ~ 2TB/s, very light weight IO.
- Balancing Batch size ~ roughly even seq, avoid long seq delay batch.
- Turn on python `--manual-gc`
- Benchmark Hardware BEFORE Training job, remove outlier.
- NCCL default 10min to raise error.
- Monitor Dashboard, highlight slower GPUs per sync.
- Silent Data Corruption: check hash of result.
- Larger LLM learn faster

Maintain workflow: (10% lose time)
- 1. Monitor & Alter
- 2. Identify failure
- 3. Swap Node
- 4. Re-establish connection
- 5. Reload checkpoints
- 6. Continue

### Gradient
- Ring All-Reduce
- Hierarchical All-Reduce
- Tree All-Reduce
- DiLoCo

> Activation is PREREQUISITE of gradient.
> > Maybe desired neuron/circuit, we temporary force its sibling neuron sync output, hope sibling duplicate target circuit. Or add auxiliary synchronization loss to copy neurons.
> BackProps assumes batch's activation average out evenly, so none target domains should hold.

### Long-Horizon Context Engineering
> Generalization retention: Conceptual repetition > Semantic repetition(Paraphrased repetition) > Lexical repetition (Identical text)

> There must be some transform limitation per FFN layer(matrix aspect ratio corresponding activation shifted), which explain necessity deep network. We bypass FFN limitation by amortized huge transform into many tokens & many layers.
> > Layer efficiency matters, but more importantly scale out over long sequences matter more.
>
> > What are import activation channels in RS accumulate?

Long-Horizon Context Engineering
- long-dependency score
- **Dependency distance**
- Entity lifespan
- Causal chain
- Contradiction density

context dependencies:
- local dependencies
- First-column concentration: aka attention sink
- Dead regions
- long-range dependencies


- Positional Learning Utility (PLU)
- reasoning structures: multi tokens create or activate NN circuit


Category:
- Reflection:	Wait, Hmm
- Contradiction:	But, However
- Exploration:	Alternatively, Maybe
- Deduction:	Therefore, Thus, Hence
- Continuation:	So, Then, Next
- Verification:	Check, Verify
- Decomposition:	First, Suppose, Let	Establish
- Correction:	Actually, Instead
- Convergence:	Finally, In conclusion

### Data Mixer
> Decides training data.

https://arxiv.org/html/2607.11052v1

- Level 1 — Model-independent analysis
- Level 2 — Representation-dependent analysis
- Level 3 — Training-dependent analysis
  - Data difficulty ≠ Data learnability
  - session-level analysis & state integrity


- Dataset Source
- Data Parsing & Normalization
- Dataset Filtering
  - Deduplication
  - quality scoring
  - toxicity / safety filtering
  - PII filtering
  - Language filtering
  - perplexity filtering
- Domain Classification
- train/test overlap detection
  - train/test overlap detection
- Mixture Policy
  - Context Growth Stages: 8k, 16k, 24k, 40k, 64k, 96k, 128k...
  - difficult targeting
  - Diversity balancing
  - data synergy
    - correlate domains:
      - Math & Code
      - Science & Code
      - Web & Q&A
    - interfering domains:
      - Math vs book
      - encyclopedia vs book
      - web vs book
      - legal vs code
      - legal vs math
- Sampler
  - upsampling/downsampling
  - sequence length distribution

terms:
- data synergy: data interactions
  - domain-to-benchmark synergy
  - domain-to-domain synergy
- token synergy?

> Bad dataset also necessary, for LLM aware what is Bad vs Good.

> Token most likely NOT the right unit for distribution, but domain level too coarse-grained, maybe network activation distribution.

> I am worry we does so much manual filter dataset, that could be similar to picky kid.
Dataset Distribution dimensions:
- Complexity
- Domain
- Concept:	Recursion, causality, symmetry
- Reasoning pattern
- Representation
- Language
- Activation Space

### Backprops Kernels
- atomic additions for gradient accumulation
- Semaphores
- Shortest Processing Time (SPT) scheduler

### Experts
- quantile balancing expert: reverse calculate expert bias from cutoff threshold to ensure next batch x number experts

### Quantized Training
> Problem with quantization may causes gaps within continues representation space, we need make sure Optimizer able jump across those gaps.

- Optimizer State quantized in HBM, dequant & accumulate @ training.
- Gradient accumulation.
- Stochastic Rounding: probability round replace deterministic round
- loe-bit MMA


- BF16 keep same FP32's range, critical for gradient.

- NVFP4
  - Randomized Hadamard Transform: similar turbo quant, random change 2 matrix, MMA canceled out
  - Randomized Rounding
  - Gradient accumulation.

bitsandbytes: pytorch addon for quantize formats


### Supervise Finetune Training(SFT)

> SFT can't scale, generate the whole distribution is too expensive. Also too hard to judge/score SFT solution.

Existed human generated data often without human's COT, but SFT is more stable than RL.

Most labs uses **seed prompts** generate **synthetic reasoning traces**. Often acts as warn up checkpoint before RL.

RL signal to noise ratio is higher than SFT. SFT dense but poorly credit-assigned signal. vs RL often has sparse, higher-variance supervision, more aligned with the objective!

SFT success does not imply every step was good.


### LORA

> Prerequisite: understand MMA M, N, K interactions.
>
> Lora ~ has matrix A(large M, small k) & B (large N, small k), create modification matrix C(M by N).
> > Since M & N must match Model's matrix, only k(rank default is 8) is hyper param.

> LORA enhance or suppress **EXISTED model behavior**, most popular & persistence & cheap change, but may lower unexpect other domains accuracy.

Ex Contrast Dataset:
- https://huggingface.co/datasets/mlabonne/harmful_behaviors
- https://huggingface.co/datasets/mlabonne/harmless_alpaca

> Behavioral steering granularity is critical to fine tune result.
> > AI's generalization is both feature & bug, capabilities shifted from manually define to granularity dataset.

> Steering can implement WITHOUT backprops, each layer has target direction, just simple linear algebra subtract fine lora!

> feature computation vs feature expression
> > Often only attention's V & MLP's down_projection are LORA targets, won't adjust Q,K. https://github.com/p-e-w/heretic/blob/cd315cbceb0232755a1e4402ac42a5ffb10398e1/src/heretic/model.py#L476

> Steering itself can view as RL, can has scorer rate each steering's result
steering steps:
- 1. discovering direction by Contrast dataset
- 2. Arbitrary-rank modification
  - suppressing direction
  - reinforcing direction
- 3. Behavioral evaluation
  - Target Behavioral Profiler
    - KL divergence
    - target keywords
    - LLM as judge
  - Preservation Other Behavioral
    - response length


Variances:
- MoE-LoRA

Terms:
- Parameter-Efficient Fine-Tuning (PEFT): implementation of LORA
- Rank saturation: too small caused missed, too big break others
- LORA limitations:
  - Context-dependent direction selection
  - Long-horizon behavioral policy modification
  - new computational mechanisms

> behavioral complexity != modification complexity;
granularity:
- Global behavior
- Behavioral category
- Domain
- Subdomain
- Semantic concept:	A specific belief, entity or event
- Context-dependent behavior:	Distinguishing academic discussion from harmful intent
- Reasoning stage: Controlling behavior during reasoning versus final answering
- Token-level

Common Steering Directions:
- Safety alignment
- Over-refusal
- Political censorship

- Political leaning
- Toxicity
- Moral judgment

- Sycophancy (agreement)
- Truthfulness

- Survival instinct
- Power-seeking
- Myopia (time horizon)
- Cooperation

Common mistakes:
- generation token budget set too low, LLM response did NOT get to refuse tokens
- rely regexes! should use LLM as judge.


### General Behavioral Profiling

> Profile LLM is expensive & slow, and domain specific, highly dependence on dataset.
> > Key is **selected defensive domain**, often only coding matter.

Prefill — behavioral predisposition
Decode — behavioral manifestation

Interoperability vs Comprehensiveness.
> Probe is interpretable, but reactive. Activation analysis cover many behaviors, but not very interpretable.
>
> > Maybe neuron/expert's can have outlier basis when activation controlled within small enough scope.

> discovery templates be separated from validation templates

- Trap like simulator for malicious agent; has simulator environment!
  - [Predefined behavioral probes](https://huggingface.co/datasets/zhmzm/AgentTrap)
- Dataset behavioral evaluation; without simulator environment!
  - Open end answer
  - Short answer
  - Forced-choice evaluation
  - Next-token logit analysis
- Prefill-only activation analysis; No decode phrase!
  - jacobian-lens: weight matrix's derivative
  - model diffing: Broad activation comparison
- Causal intervention


CheckList:
- Minimum Functionality Test ~ unit test on target behaviors
- Normalized recovery ~ undo steering

Tools:
- Foundation model evaluation:
  - lm_eval: python library benchmarking LLMs
    - loglikelihood
    - loglikelihood_rolling ~ perplexity
    - generate_until
  - lighteval: HF library benchmarking
- Behavioral evaluation:
  - lm-evaluation-harness
  - ragas: ability retrieval test
  - garak: agent trap
  - https://github.com/UKGovernmentBEIS/inspect_ai
- hyperparameter optimization (HPO):
  - Optuna: hyper param search
    - Study: workspace flow -> sampler -> trail -> pruner(continue or terminated) -> storage
      - `direction="maximize|minimize"`
      - `n_trials=100`
      - `study.db` : sqllite file, can view by Optuna Dashboard
      - Trial: One evaluation of hyper param
      - Search Space: hyper param space `trial.suggest_[int,float,categorical]`
    - Objective Function: user defined score function, when return multi values need match directions.
    - **Sampler**: search strategy
      - RandomSampler
      - GridSampler
      - QMCSampler: Quasi-Monte Carlo
      - GPSampler: Gaussian Process Bayesian Optimization
      - TPESampler: Tree-structured Parzen Estimator (TPE): strategy for Exploration & Exploitation
  - Hyperopt
  - ray.tune.search.optuna: ray distribution has built-in optuna
  - W&B Sweeps

## Reinforcement Learning
> The limitation of supervise learning is teacher HAS answer, and student will NEVER out smart teacher, teacher requires build large teaching exercise.

> The limitation of RL is reward sparsity, which it's why important to have small achievable goal.

> RL requires baseline policy already has SOME success rate. This only works on medium difficulty problems.

> Often SFT warn up, then small LORA check effectiveness, then continues RL.

> RL need diverse data, (mixed public RL dataset, average again with original weights, increase reward functions) avoid forgetting.

> Update gradient should consider = success - baseline

https://github.com/NVIDIA-NeMo/RL

Good LLM RL practices:

- LLM self aware its known & unknown
- LLM self aware its context window. (Context Anxiety)
- Learn HF preference
- LLM self aware compute & RAM usage
- introspective awareness: LLM should self aware injected thoughts(by path activation).

- Solve/Predict/Explain/Counter/Coherence/Confidence

RL Types:

- Preference RL
- RL from AI Feedback (cheap)
- Process-based RL
- Outcome RL with Verifiers (scalable)
- Self-Play / Debate / Multi-Agent RL (improve reasoning)
- Online RL with Real Usage
- R-Zero as a "Generative Adversarial Network (GAN) for Reasoning"

RL frameworks:
- areal
- Magistral
- streamrl
- asyncflow

Keys:
- high-throughput verification
- stable policy updates
- efficient sampling

Thinking should be categorical, not effector base.
Ex: argentic think - progress; Reasoning think - static-monologue thinking;

- off-policy problem - Policy drifted away from behavior policy.
- reward model
  - score's absolute scale doesn’t matter, relative differences matter
- policy
- environment
- LLM judge
  - partial credit
  - reward hacking detection
- goal instruction -> LLM generated artifacts -> grader(python logic includes `parser -> validator -> executor`) -> update LLM -> repeat.

- Sampler: inference engine to solve RL question. 70%-90% Time per batch.
- Let finished trajectories RL, move unfinished to next batch.
- Training Inference Mismatch (TIM): Trainer is policy get updates. Every x steps sync update into sampler.
  - staleness and drift

### Recursive Self Improvement
Optimization within a fixed search space vs RSI modifying the search space/search procedure itself.


### Agentic Thinking

Just like interview person, we not only need smart guy, but resilient, consistent, planning, agency.

DIFFER(Agentic vs Reasoning) Traits:

- Deciding when to stop thinking and take an action. (Ex: Musk test to fail)
- Choosing tool & order
- ignore failed path, revising plans
- maintain coherence
- action consistent with planning

Harness:
- Where to RUN?
  - execution sandboxes
  - orchestration framework
- Which can ACCESS?
  - tool servers
  - browsers
  - terminals
  - search engines
  - simulators
  - persistent memory system
- How much is budget?
  - api layers


**PPO components**:

> reinforcement learning human feedback with Proximal Policy Optimization(PPO), just promote subset response probability over undesired responses.

> Collect set of complete responses, each token calculate its advantage estimate(from reward_model) & baseline_value(from ref_model)

- police_model/SFT model/rollout - AI that takes input & generate output action.
- ref_model - Frozen SFT model, uses to calculate lose by compare new action vs old action
- reward_model - LLM with LORA(attach head) trained with ranking loss.
  - Learn from human how to rate LLM output
- value_function - How much value does solution sub step worth
- policy gradient
  - Kullback‑Leibler divergence (KL) - measure difference between 2 distributions `normalize by log(observation^(1/n))`;
    - KL = Cross Entropy - Entropy
  - advantage estimate = total_discount_reward - baseline_value
    - total discounted reward $G_t$ is from time step t; `aka future reward needs discount rate`
      - discount factory - how much future reward needs to discount
    - baseline value = ref_model

**GRPO**

> Group Relative Policy Optimization(GRPO) from deepseek
>> Replace ref_model to calculate baseline with generic baseline(per question, excludes answer);
>> Replace per step reward with final reward.

Doctor GRPO
**Baseline Anser's STD** is critical:
  if STD is 0, ex: 100% correct or wrong; Then GRPO has no movement.
  Also STD is scale variable for gradient.
  Rare token should allow to scale up more when true.

Long answer diluted negative punishment per token.
  Problem is concise short right answer can only be so short, but long answer don't limited.
  Also cap huge weight adjust dis-proportionally handy cap good short answer's feedback. This remind me short stock, lost can be infinity but gain has max value.
  Trajectory's gradient must divide by **batch constance**, not variable changes per trajectory.

Baseline model still source of abilities, RL just enhance or disable existed abilities.

**Direct Preference Optimization**


### Self Distillation

Combine LLM rollout({prompt}{solution}{runtime_result}), correct_solution, unsuccessful_feedback, prompt_again. Ask teacher LLM resolve question given previous failure. Use in-context learning with RL.

Then calculate KL loss between teacher's answer vs student's answer.

- **Latent consistency** is NOT enough for distillation. Network has some build-in circuit that also enforce causation.
  - Trajectory level `broadcasts that same scalar across tokens.`
  - Token level `raise or lower the probability of this chosen token, ignore other candidate tokens.`
  - Logit level - KL/JSD `reshape the full distribution to match the teacher’s beliefs`
  - ?? expert level ??
- causal circuit distillation

policy-side package:

- actor/trainer = the trainer who calculate loss & updates policy
  - reprompted richer context + the same old response.
  - teacher's reprompt NOT generate new response; rather run prefill generate old response logits, find out how much teacher DISLIKE old response when given right answer; The assumption/reason is right answer will generate strong deterrent force on wrong tokens.
    - This IS same phenomenon when senior developer HATES read his older code!! Those mistakes he noticed generate strong dislike.
- rollout/policy = the generation/sampling side used to collect
  trajectories
- ref = a frozen/reference policy used for KL-style regularization
  or SDPO paths
- model = shared model config for those components

algorithm handles the RL math and training-rule side, not the policy model itself. No need train critic module like PPO.

  In this repo, algorithm is the top-level config for things like:

  - reward shaping / KL-in-reward
  - advantage estimation method
  - discounting and GAE parameters
  - off-policy rollout correction
  - a few PPO-variant switches like PF-PPO

```py
# compute advantages
batch = critic.compute_values(batch)
batch = reference.compute_log_prob(batch)
batch = reward.compute_reward(batch)
batch = compute_advantages(batch)
```

- Flex-KD


### R-zero

> Assume logical truth is more self-consistent than random errors. But some tasks naturally has diverse answers, we exclude them by set Challenger uncertainty score preference.

- uncertainty score ~ answer's consistency.
- Challenger max reward when its generate question is 50% uncertainty score.
- Advantage(A) - GRPO's advantage score. `Relative Signal`

## Surgery

IMO this is future, similar to horticulture (grafting/嫁接) in farming make more productive.

- Grafting	嫁接
- Dwarfing rootstock	矮化砧木
- Pruning	修剪
- Topping	打顶
- Budding	芽接
- Air layering	高空压条
- Transplanting	移栽


Surgery or Transplant sub modules LLM.
Can be simple as swap export, or Fork KV cache like Mistral 4 Reopening context windows.
Or even Budding, if activation function for some threshold not stabilizing or bipolar, then expand or swap activation function has more capacity.