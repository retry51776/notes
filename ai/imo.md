# AI Insights

## Trend
Most likely automate by AI industries traits:

- input
  - digital?
    - data source?
      - by capture
        - physical data
        - human feedback
      - by generate
        - simulation
        - verification
  - observability?
  - variance?
    - messy real-world physical manipulation
    - standard formats?
    - different success rates (Ex: student goes through same class but different grades)
- output
  - digital? (text, image, audio, video, code, or structured decisions)
  - observability?
  - variance?
    - human target audience will have big variance (differ mood, preference)
    - human has more native control on voice than AI
    - code low variance because IDE execute result same
    - time-horizon variance
      - hiring decision, policy design, medical treatment plan
    - uncertainty
      - poker, strategy result, therapy resp
  - Incentive alignment
    - Education/politics/art
- huge volumes of historical data (code, movie)
- workflows that repeat at scale

## Frustrations

- GPU Power Pins connection is terrible, must make sure fully seated, or overheat & melt. Need to update 48V reduce AMP asap. 
- floating-point addition is not associative, caused non-deterministic.
- GPU different kernel paths will cause different accumulation, result diff. Bad for compression.
- CUDA code won't error out, most are byte ops that mess up without error.
  - require `reinterpret_cast`, dumb c++ boilerplate
- Mechanistic Interpretability(mech interp) moves very slows(close source, LLM specific) while AI capability keep accelerating.
- Memory Hierarchy(both hardware & LLM)
  - Hardware: Disk < Infinity Switch < InfiniBand < HBM < L1 cache
  - LLM: fussy memory @ LLM weights < determinist memory @ context window < relevant memory @ residual stream
- Hardware failure needs complex multi level monitor system
- Some LLM(Ex: qwen) refuse answer when there is only single system message
- verify that their InfiniBand network is properly isolated
- It's SO hard to estimate HBM requirement when running training.
  - LLM answer length variance.
  - No ideas 3rd party libraries doing, what RAM they need.
- Measure LLM is very hard, and expensive.
- Inference engine's random behavior, but not through error out.
  - vllm worker just crash & won't recover!
    - grid-wide sync → DEADLOCK
- GPU driver is singleton, but multiple versions CUDA driver can coexist(w different Python env or runtime).
  - some GPU don't support PCIe P2P! Ex: RTX 4090

## Analogy

- Terms:
  - LLM ~ vehicle's propulsion system
    - modality ~ fuel type
    - context window size ~ fuel tank size
      - generation token ~ engine cycle
      - inference cost ~ gasoline
    - weight/param ~ engine block
    - architecture ~ engine design
      - transformer ~ four-stroke cycle(most common engine design)
        - attention heads/experts ~ cylinders
        - hidden state(KV cache) ~ vehicle momentum / inertia
    - roles (system / developer / user / assistant / tool) ~ control priority


  - agentic system / harness ~ vehicle operation
    - prompt / inference ~ driving
      - inference system ~ road trip
        - workflow instruction (role: system | developer ) ~ driver handling control
          - monitor component ~ dashboard
        - task context (role: user) ~ driving route
          - prompt ambiguity ~ ambiguity route
          - lazy delegation ~ incomplete route
      - evaluation system ~ test drive
    - memory system ~ driving history
      - working memory ~ driving state (Ex: speedometer, direction)
        - KV cache ~ current momentum / speed / engine state
        - context rot ~ driver fatigue
      - persistent memory ~ stored vehicle records
        - session.md / episodic memory ~ trip history (can restore driving state)
        - skills / semantic memory / general knowledge ~ driving manual / driving habits
    - agent tools ~ vehicle attachments

  - task ~ mission
    - task context ~ draft driving route
    - workflow instruction ~ reprocess draft driving route
      - break route into sections
      - equipped traction tires getting out bad situation

    - agentic thinking ~ driver thinking
      - planning: choosing tool & order
      - maintain coherence: general direction tracking
      - reflection: deciding when to stop thinking and take an action
      - responsiveness: react to data from dashboard

    - agentic action ~ driving / exploration
      - consistency: action consistent with planning
      - handiness: use tool


propulsion system:
> Most user has no control beside choose which propulsion system.

> Top close source LLM(large engine), even bad harness/prompt(bad driver) can overcome task(arrive destination)
> Open source LLM(smaller engine), requires lighter hardwares(gasoline), but requires good harness(good driver)

vehicle dynamics:
> Unlike car analogy, here user has A LOT control on their car's vehicle dynamics(chassis & drive style)

> Main focus should be Destination & Route. Because car/LLM seems improve rapidly.

> Different chassis (harness) alter how the landscape (task) is navigated.

> In future, LLM support multiple instructions coordination?

Destination:
> We need well describe trajectory(destination); Since engine improves, we only need harness good enough to works.

> Break task into chunks ~ Break mountain route into sections; car avoid lost control momentum, and have fallback/resume point.
>> huge Momentum: hard to stop/control;
>> little/no momentum: no progress;

>> Long route ~ truck driver drives over 10hrs. Longer driver drives, their attention sensitivity decrease. ~ later position KV cache has more Context Rot.

> We need dashboard/Evaluation System; We can only improve what we can measure.

<hr>

Just like visual information not only in each frame, but the DIFFERENCES between frames. Ex: movement, direction, causation.... there information is NOT in any single frame, rather changes between frames.

Understanding is not only within token, but between tokens. That is why transformer's attention works so well.

## Generalization

> What is nature generalization?
>
> Aggregation → Noise suppression → Invariant representation → Generalization
> As N increases, independent zero-mean noise diminishes while shared structure survives.
> > correlated errors can survive aggregation.
>
> model progressively discards irrelevant variation
> > Each level discards specific condition while potentially increasing transferability.

Dormant neurons:
> Circuit & Weights ONLY get BP pressure when it's contribute to output. Is there pressure for neuron just simply sit out all activities to avoid BP pressure?
Avoid Techs:
  - Weight decay: inactivity neuron's magnitude will eventually stand out, then contribute to activation
- KPI:
  - Activation frequency
  - Gradient magnitude
  - Cross-task reuse
  - Ablation impact
  - Functional persistence across checkpoints

Ideas:
- is Universal representation prerequisites?
- Which more important?
  - Data
  - Architecture
  - Algo?
- Maybe Attention QK can fast disengage is key, imply MLP slower to adapt.

> Relationship between scale, emergence, stability, and generalization? maybe similar to Central Limit Theorem generalization emerge from scale
from more stability to least:
  - Model Behavior
  - Residual Activation
  - Model Weight
  - Model KV cache

- Exaptation（外适应 / 功能征用）: Biology existing structure that evolved for one function gets repurposed for another function.
  - Transfer learning can explain by this
- Can scaling law explain by this?
  - scaling law's power-law decay property algin with  
  - Noise suppression: explain necessity to scale data
  - Resolution-limited: explain necessity to scale parameter
  - compute: rearrange to find Invariant representation

common model behavior:
- Information retrieval
- Pattern matching
- Sequence tracking
- Variable binding

## Continue Learning

I think we needs filter/target system find learning targets in KV, then run tree search to expand its query trigger. Now w all QKV, project them through LLM to generate new training data. Some kind training make sure LLM memorized new training data.

Maybe for some repeat tasks, warm up KV cache that repeat trigger. similar to PrexLM.

## IMO

- people anthropomorphize even cats, let alone AI.
- Everyone want to publish positive result, but not counterfactual.
- LORA 6 x Param Flops; Inference 2 x Param Flops; But often behavior analysis need cover wider domain than fine tune domain. Also LLM as judge add another compute cost on top review logic! So often verification cost > fine tune cost.
- Personalized Agent is nightmare for PM to debug.
- We ALL distill from LLM. That is nature/purpose of communication.
- That is no system can ensure future circuits comparability. 
- People's memory has distinct tiers, on time scale.
- Seems 4bits representation is stable now, but why not any lower precision? Is that some representation space fundamentally need some number range? or some MMA ops? Weight space programming seem similar to muscle control.
- AI reduce forecast visibility so much that reduce investment.
- AI mechinterp ~ speculation
- should AI be user's fiduciary or provider's contractor? Maybe multi levels similar to gun control, automatic is under restriction, semi are allow.
- In pretraining paradigm have large dataset, BP makes sense to small & disperse changes. But in Online RL paradigm have limited dataset, we will need sparse, circuit-aware, temporally coherent parameter modification.
  - Idea 1: RS expert active by KV prefix hash. Sacrifice neuron's capacity efficiency for precision. ~ Attention Block
  - Idea 2: Add Expert routing Attention Block's output, include loop
  - Idea 3: Mutli layers KV cache tree, Least frequently used, enhance long seq.
    - Problem is each layer evict different KV position, evict assume both future token & deeper layers won't invoke.
  - Idea 4: create artificial decay KV storage, let Attention Block decide KV cache's decay schedule.
  - similar to domain synergy interference, token at RS activation synergy? LLM architecture hardcode pipeline flow order. Stability are created, avoid infinity loop, but maybe leave enough compute room per token. I am honestly surprised we still uses tokenizer today. 
- Often model will have different success rate on same question, maybe because seed. But when enough recycle history, often able to reach 100% success rate. Imply model fundamental circuit are there, just need some way activate them.
- GPU hardware performance ~ water fall decrease; TPU performance linear decrease with communicate distance.
- Mobile age is NOT new information medium, it's NEW behavior collector. Agent is NOT new info medium.
  - Internet is agitator of info, which large info give birth to LLM.
  - What will new agent age give birth to? 
- Companies has supply focus vs customer focus. As agent age comes, past entrypoint war no longer matter.
- Important of Transfer is KV cache, a persistent storage isolate from interfering. Problem with RNN's hidden state: limited capacity, each token each block interfering. KV cache allow meaning **accumulate**.
- Problem Construction is new critical skill.
- Current GPU cluster mostly NOT heterogeneous, but from past hardware evolution, it will be heterogeneous.
- Variables:
  - Scale | Throughput
  - Iterative time
  - Efficiency
- It's NOT some layers smarter than other layers. It's because cumulative knowledge reach some threshold! similar modern ppl vs our ancestor!
- mHC shows hidden state info capacity still bottleneck.
- high-information tokens that actually drive intelligence.
- local optimization vs large structural reorganization
- LLM is predictive, but what we need prescriptive.
  - The problem with only reading and absorbing information from AI is that AI doesn’t know how I think. It can explain things to me, but it can’t see my mental model—what I understand, what I misunderstand, or what assumptions I’m making.
  - Also notes here acts as my KV cache, reinforce/remind my understanding.
- The problem w scaling law, data is a limited resource. I think transformer rely too much on data. Eventually we will need alternative architecture that able to adapted with limited data.
- Make computational cost part of the training objective.
  - reduce compute cost mechanism:
    - structure sparsity (evenly set weights to 0)
    - reduce slide window
    - shrink expert
- Distributed Low-Communication (DiLoCo) seems bad idea.
- mathematical equivalent has 2 categories:
  - not involve in gradient descent
  - needs to arrived by gradient descent; `then this is more like possible mathematical equivalent!`

- Single trajectory can’t observe the counterfactual error.
  - That's why "Everyone is unique."

- Intelligent has resolution! attention allow gradient/causality focus at network section/interaction points. MOE has similar mechanism.
  - Ex: kid just good vs evil. Adult consider economic impact, political impact....
- KV cache orchestration almost become new google search.
- LLM, Brain view from `network control theory`.
- The training data property that LLM relied on: random noise will average out evenly, logical behavior will NOT average out because logical behavior property is consistency.
- There are no irreducible logic.
- Memorization is emergent behavior, not fundamental operative. Ex: DB also achieve memorization, but its fundamental operative is balance tree.
  - FYI transistor acts like a switch, so most fundamental operative is ALWAYS if statement.
- LLM is **NOT** a function ONLY generate single token, residual stream can decode as **full shifting tokens**. That's why we can pre-train LLM with huge amount data.
- Prompt control won't have enough feedback precision on LLM sensory layers.
  - Similar to good research's taste or instinct can't put into words.

- Backprops rely on chain rule, Discretization breaks Backprops.

- LLM quantization and tensor compression research IS one of main reasons for LLM providers. Collect hot/important tensor at inference.

- Classic Transformer ~ bubble sort! It works, but not efficient on scale.

- The containerization transition. It's demo of corporation maturity development.

- Similar to light is both wave & particle. Word is particle, turn word into embedding ~ particle(collapsed wave function) return to wave form. LLM's residual stream ~ wave interfere each other to produce final probability wave. At last wave collapse to produce final token.

- LLM has depth(route by residual attention), width/hidden dimension(route by MLP), and token(route by attention).
- When prefill has LLM strong disagreement, their most likely world "BUT".
- Learning is not about memorization, it's about absorb differences(can have different time scale).
  - pretrain ~ differences to next token
  - RL ~ differences between trajectories

- LLM data deficiency is make up by amortized across billions of sessions at once.

- Database vs LLM;
  - DB: stored label, not assign meaning.
    - Row A content has no effect on its neighbor content.
  - LLM: stored & assign meaning within distance @ residual space(none linear function makes non-uniform space).
    - Image the edge between 2 neurons. Between two neuron, there is some slop(weight), then a cliff(activation function), then some slop again(weight), horizon is basis.
      - case 1: both neurons similar, need high output; basis is high.
      - case 2: both neurons similar, need low output; basis is low.
      - case 3: neurons hugh different, one is on high side of cliff, the other is on low side cliff.

- Merge PR ~ RL changes into LLM
  - My heuristic ≠ LLM heuristic
    - Typical Companies CAN'T RL LLM, just like customer need report their issues to SASS company. Typical companies' job is collect issues, relevant background, avoid known issues, info LLM provider, updates to latest LLM.
  - Define heuristic differences into SKILL/Prompt/Data
  - RL update ~ Implement update to patch bugs

- make unlikely logit more negative has side effect of making more likely logit dominant.
  - top-p sampling in RL, but make sure top-p won't be top-1; We want re-prioritize good trajectories, not mess with bad trajectories.

- Bottlenecks:
  - Info communication/absorption rate.
  - Specialize skills/tech, that LLM need harness or fine tune
  - Convert goal into text
  - Other data modally Ex: Video, X-ray
  - LLM's experienced output tech stacks
    - visual
      - svg
      - png
      - slidev
      - html
      - BPMN (Business Process Model & Notation)
      - PlantUML
    - code
      - js
      - python
      - sql
      - bash
    - data
      - JSON
      - YAML
      - CSV
    - writing
      - markdown
      - /SKILL.md
- Person's Life ~ LLM's Context window.
  - It's no about extend life, it's about what you do(generate token) solve problem.
  - Pretrain ~ Child Development(Perception)
  - RL ~ Adult

- Don't rush to scale yourself with AI, focus on control first. Just like baby, walk before run.

- Search problem → Selection problem; Our job is select good opinion from LLM answers.
  - Constraints shrink the opinion space
  - Clear objective
  - Clear priority

- I disagree invest so much on decode accelerator hardwares. IMO problem source is transformer design tradeoff, transformer reduce compute density by kv cache(which demand RAM). Maybe diffusion like architecture is more future, which utilize all compute.

- LLM research: Data > Infra > Algorithm > Talent

- The problem with BP is earlier layers takes a LOT longer to adjust.
  - Is there ways to find Mid, or Early blocks' target, and adjust? Because we should KNEW which it's active expert.

- Speed up COT
  - Uses none english, pure vectors.
  - Remove tokenizer, pure NN dynamical encode & decode.
  - Use DAG COT, increase possible async sections.

- LLM has different sensitivity, just like human more sensitivity on hands, less sensitivity on back. LLM has high sensitivity on start & end tokens, less on middle & later position.
  - Another prove of my hypothesis, less activity region less neurons -> less sensitivity.
  - Also explain why ppl want kinky sex, activate rare regions is natural desire of neuron.

- We SHOULD allow LLM be stubborn(refuse RL until right COT hits).
  - Forcing RL or COT will adjust WRONG circuit.
  - The SOLUTION COT should NOT memorize. Rather find highest useful COT that LLM understand.
    - Similar to coach design specific training for each athlete.
      - Standard TEST or practice are needed. But we need build custom common mistakes & judgment/correction COT;
      - The problem is EACH LLM has different mistakes.
      - Optimize for the smallest intervention.
      - separate assumptions from observations.
      - specific failure mode
      - \text{Good supervision} = \text{task response} -> \text{target reasoning trace} + \text{specific failure mode}

- As Code World Model (CWM) turn into mainstream, DEFINE state variable/KPI is the next frontier.

- Pretraining ~ memorization, priors formation, form lego; RL ~ reflection, combine legos form trajectory latent space;

- LLM training ~ contrast learning; Decode ~ Pattern Completion;

- The problem is backprops adjustment ONLY align for CURRENT trajectories, but most likely mis align / conflict with other trajectories. Sure we rely on momentum. I suspect better alternative.

- Before train AI(or our self development), we needs to consider its available action space vs information space.

- Data formats
  - Alpaca Format
  - Markdown
    - LaTeX
  - Code

- Avoid interference is THE REASON why MOE works.
  - KPI, measure NN's capacity by shrink NN's precision cost accuracy.
  - MoE improves the signal-to-noise ratio of gradient flow.
  - Gradients are partially isolated.
  - The fact smaller experts works shows RS ONLY needs x weighs, none active experts are dead weights.
  - Sure smaller LLM by reuses weight are POSSIBLE, at expense of flexibility of LLM.
- Transformer ~ Turing Machine
 Infinite tape ~ RS
 Head ~ Attention Head
 Head position  ~ Attention weights (soft, distributed)

- Use case dictate LLM architecture design.
- AI agent workflow should design as dynamic sophisticated process. At the end, there is fundamental trade off between compute vs throughput.
  - All design have some optimal scale, ~ 1 to 10x. Beyond that workflow should redesign.
- Prompt ~ flexible code with compute cost; LLM ~ compiler;

Operations:

1. Read ~ QK circuit
2. Compute ~ OV circuit + MLP
3. Write ~ Residual add
4. Move ~ next block

- Planner ~ Task Coherence
- Good question ~ increase trajectory probo confident

- How/Why NN growth? Tokens not attended → no gradient reinforcement
  - Attention momentum ~ state-space attention

- incentive for symmetry. maybe SVD.
- Balance between stability vs changes.
- LLM need to study project evolution training data[trajectory data](projects grow). Not typical Snapshot data.
- LLM imitating human slow thinking, but not trained with human instinct.
  - cause 1: attention scale o(n^2), although attention only 20% calculation
  - cause 2: FFN calculation is intense
- The problem with pre-training is dense reward on every token. Only subset of token signal is True.
- Simple ideas are easy to transfer(both people & LLM); complex ideas are not. Hard part is always make idea/context simple.
- Data/Experience > Architecture > Implementation(Biology or Chip Design)

- Data
  - Data is the most important, because none open source its data.
  - robot.txt
  - DCLM classier - Model that assign data embedding for data filter.
  - Synthetic Data
    - rephrase to improve quality
    - generate tasks; Ex: summary, info extra
- Training
  - Very few use case for fine tune. Has very large static knowledge, that does NOT conflicts with LLM known knowledge, and very diverse.
  - Multi Head decode RS with Multi Goals:
    - default: Fully Shift
    - New RS Head Ideas:
      - attach its thoughts
      - extract keywords
      - edits
      - Early error less loss
- Evaluation
  - ARC benchmark isolate reasoning from knowledge & linguistic.
  - Quizzing(has answer) vs Asking(don't know answer)
  - LogitLens - decode intermediate RS back to token for interpret. <https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens>

- LLM is about finding easy to scale axis.
- KV cache ~ all possible meaning/effect of a token.
- layer depth is sequential and width is parallel.
  - need found layers with sharp lost gradient: aka gradient scatter everywhere
    - opt 1: dynamic increase parallel processing, reroute connections. `aka condense nn from sparse to dense`
    - opt 2: find a way to have distinct storage in RS.
    - opt 3: in optimizer, we remove neurons with gradient * fire_freq > threshold. (remove neuron spoke often, with wrong output.)
- FFN always project into larger dimension, then compress; I think it's because project to larger dimension avoid collision

- Human's ONLY advantage over AI is signal absorption rate is far HIGHER than AI.
- Currently the problem in LLM is lifetime of context is short.
  - We have session compression to lengthen lifetime of session, but still no good way to manipulate session like human does in conversation(partially reset, topic reset).
    - We need to pre-train LLM ability to re-adjust session in each conversation, rather currently manually reset.
- Interestingly or scarily that LLM sometime already aware the input prompt is evaluation prompt.
- Progressive model growth
- compute is NOT the bottleneck, rather is Memory size.
- We have mathematical proof that 2 layer of NN can imitate any functions, but the problem is we don't know the way to optimize to that 2 layer NN.

- token interaction range  <<  total context
  - total context:
    - compressed
    - summarized
    - selectively retrieved(by emotion)
    - distributed
  - token interaction
    - sliding window
    - small
    - recurrent

## Recent Concepts

- **Combine token_d's key & value of Attention into a single embedding**  
  - Reduce dimensionality: 2d → 0.7d (c < 1)  
  - Concatenate (do **not** add) RoPE‑enhanced embeddings for the attention head.

- **8/32 MOE auxiliary‑loss‑free strategy** – load balancing without additional loss.

- **Multi‑Token Prediction (MTP)** – use `next_token_prediction` (expected token) + `next_token` (actual token) to predict a new token.

- **Interactive Environment** - Percept -> Plan -> Action -> Reflection
  - find & store intermediate relationships
  - validate intermediate relationships

- Skill != AGI `or AGI is unique set of skills that text data doesn't cover`

## Knowledge Distillation

- Hard labels (human annotations) often miss nuances.  
- Soft labels (LLM statistical probabilities) capture richer relationships.  
- Label smoothing lets a model learn from soft labels instead of hard ones.  

## Biology of Large Language Models

[On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)  
LLMs work by providing each “world” with context, which includes relevant information and logic.

---

## Technical Improvements

- **OmniHuman Lab** – <https://omnihuman-lab.github.io/>

---

### Flash Attention Techniques

> FlashAttention 3 takes advantage of the new asynchronous data transfer and execution features introduced with Hopper.
>
> FlashAttention took >40GB RAM when compile!

![img](https://miro.medium.com/v2/resize:fit:1400/0*re9W2bnbRZQSQotj.png)

1. **Tiling** – Divides attention computation into smaller parallel tiles.  
2. **Sparse Matrix Multiplication** – More efficient than dense multiplication.  
3. **I/O Awareness** – Minimizes memory reads/writes.

- **Retrieval‑Enhanced Transformers (RETRO)** – Combine retrieval of relevant documents with generative modeling.  

- **SynFlow Pruning** – Scores connections by `score = (∂Loss/∂Weight) * Weight`, aiming for balanced layer pruning.  

- **Quantization Challenges** – Normalizes weights and activations, but outlier weights require special handling.

- **Generative Agents** – Simulate human‑like behavior with memory, planning, reaction, and reflection in interactive environments.

---

## OpenAI Perspective

> *The age of pre‑training is over.*

> log(compute) ~ log(intelligent)

- Self Taught Reasoner (STaR)

  > Open AI reinforcement learning by study LLM verified & diverse solutions.
  >
  > Consistent answer that SUPPORT by REASONING. (Max Marginal Inference)
  >
  > Sample multiple times(use TOP n paths) vs generate multiple responses(n TIME MAX probability path)
  >> The GOAL is find RIGHT answer & AVOID greedy decode.
  >
  >> Option 1: Beam search

Guiding principles:

- directly optimize what we want
- Reliable verifier is the most crucial in RL finetuning, not the RL algorithm. by Rich Sutton
  - After exhausted problems have Reliable verifier, LLM can study problem with solution has rough estimate.

#### Reinforcement Learning Components (“Open AI Strawberry”)

> Reinforcement Learning(sparse reward) compares to pre-training(dense reward).
>> This also support principles in Positive Discipline by Jane.

1. **Policy Initialization**  
2. **Reward Design** – Outcome Reward Maximization (ORM) vs. Process Reward Maximization (PRM).  
3. **Search** – Beam Search, Monte Carlo Tree Search, Sequential Revision, etc.  
4. **Learning**  - Skill(remember) & Adaptability(learn)

### Task Decomposition & Solution Generation

- **Self‑Evaluation** – LLMs excel at evaluating their own outputs.  
- **Solution‑Level Search**, **Step‑Level Search**, **Token‑Level Search** – Different granularities of search during inference.

Training often uses beam search, while inference favors sequential revision.

---

## Additional Resources

- **Scaling of Search and Learning: A Roadmap to Reproduce o1 from a Reinforcement Learning Perspective**  
- **Neuronpedia** – Inspect neuron meanings: <https://docs.neuronpedia.org/>

---

## Game Benchmark

- FIDE rule on chess with 50 moves
  - FEN (board state)
  - Portal Game Notation (PGN) history

## Blogs

### 07
- Nvidia release of CUDA replaced OpenGL or DirectX API.
  - Nvidia unify Vertex shader ALUs + pixel shader ALUs + geometry shader ALUs → one pool of general-purpose Stream Processors (SPs)

### 17

- Attention is all you need

### 18
- Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking

### 19

### 20

### 21

- **“GPT‑3: Language Models are Few‑Shot Learners”** – Radford et al., 2021  

### 22

- Chinchilla scaling laws, titled "Training Compute-Optimal Large Language Models"
  - $L(N,D)=E+\frac{A}{N^\alpha}+\frac{B}{D^\beta}$ ~ `Loss = irreducible entropy + representation entropy deficit + experience entropy deficit`

### 23

### 24

- LLMs notoriously have a few channels with very large activations. The importance matrix (imatrix, Kawrakow, January 2024)
- **Anthropic’s “Scaling Monosemanticity”**
- [KIVI](https://arxiv.org/html/2402.02750v2)

### 25

### 2026

- model diff https://arxiv.org/pdf/2602.11729
- Weight-Space Programming https://rikiyat.github.io/blog/weight-space-programming/
  - Weight & Training Description & Scene.txt & Text Feedback
  - Kinda repair process: removed obstacle(ex: reasoning loop, refusal), not add ability!
  - Only output update weight coordinate, 0 means no change.

- <https://research.google/blog/sequential-attention-making-ai-models-leaner-and-faster-without-sacrificing-accuracy/> shrink up & down, find which feature matters. Aka contrast between training data vs benchmark data. When a feature is "locked," its selection weight $w_i$ is permanently set to 1.0.

- https://arxiv.org/pdf/2603.15031 Attention on previous block's residual stream replace residual connections.
  - layer: both NLP & Attention counts as an layer; Recommend N=8;
  - Q `profile of block`
  - V `input/hidden_states of each blocks`
  - K `norm(V), v=input`

- https://transformer-circuits.pub/2026/workspace/index.html J-Space
- aync load MOE expert from SSD
- MoE delta decomposition
- AI need learn solve classic Pandora’s Box