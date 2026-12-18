# Architecture
>
> Architecture inference design focus on 2 aspects: network structure(possible routes @ RAM cost) vs route control(which route @ compute cost).

**Inference First Architecture**: design like DS4.1

## Information Lifetime
> Different information has different persistent time period.

- Model Training Lifetime: Optimizer State
- Model Inference Lifetime: Model's Weights, LoRA
- User Lifetime: User's Preference; google's TITANS architecture
- Agent Lifetime: compressed memory, task status, tool status, todo list.
- Sequence Lifetime: KV cache
- Token Lifetime: input token, output logit
- Layer Lifetime: activation, query projection, attention score, Embedding/Engram-style memory
- Kernel Lifetime: which matrix, ops in SRAM

Spaces:
- Network Structural Space
- Activation Space: inputs ranges trigger neuron's Activation
- Gradient Space
- Functional Space: output ranges

> residual stream looping primarily improves computation efficiency and state accessibility. 

## Byte Latent Transformer

> The Byte Latent Transformer (BLT) replaces fixed-vocabulary tokenization with a hierarchical architecture that operates on dynamically segmented 'patches' of raw bytes. 

- Replaced determinist logic group chars into token, with NN layer that **Dynamically** group chars into patches base off context.
  - So `Hello ` + `World!`; space often part of first patch. Unlike most tokenizers.

Dynamic Patching via Entropy: Decoupling segmentation from fixed vocabularies by using prediction uncertainty as a dynamic boundary marker.

Hierarchical Latent Processing: Using a high-capacity Transformer only on compressed patch representations, while delegating raw byte handling to lightweight local modules.

Hashed N-gram Integration: Incorporating local context into byte-level embeddings via hashing to maintain efficiency without explicit, large-scale n-gram lookup tables.

## density vs route

- MLP is extrema network density (always-on routes)
- MOE
- Residual Attention
- Local Attention
- Global Attention is extrema route control

## Prefix-LM

You can have: `Prompt = bidirectional` but `Generated output = causal`

## MLP


- [Speculators: build custom drafter](https://github.com/vllm-project/speculators)
- [Track Progress](https://github.com/gradio-app/trackio)

Adv:

- memorization capacity
- extrema network density

Con:

- compute intensive
- Fixed function, can't dynamic adjust according length of input
- Expert routing can be impacted by precision differences, and cause major divergent.
  - KL0

### MOE
> Often same expert across tokens.

- classic token choice 
- expert choice: expert has its own top-K tokens
- Use classic feedback mechanism (balance top-k expert bias per batch), not gradient.

## UNet

Main compute. Similar to CNN.

## VAE

Variational Autoencoders just identity network forces to compress & recover input. VAEs also need to keep constraint on std(x) & mean(x) to ensure VAEs utilize latent space efficient.

> VAE common use cases are converts the model output from latent space to pixel space.

## CNN

Assumptions:

- Locality `make NN prefer texture over outline`
- Location Invariance
- Hierarchical Structure

## Transformer

> The KEY advance is cross attention can parallel reproduce causality.
> > Cross Attention mix out_of_reach_info into FFN's input.
> > Key & Value are persistent info storage, unlike RNN's hidden state can't store info without interference.
<https://poloclub.github.io/transformer-explainer/>

- x `input tokens`
- len(x) `input length`
- Q `Q = x * Wq, positional specific`
- K `K = x * Wk, position agnostic`
- V `V = x * Wv, position agnostic; each token possible meanings(need filter by contextual score)`
- H `Number of attention heads`
- d_head `often 128, len(x) * d_head`
- d_model = `d_head * H` is residual stream size.
- $ QK^T $ `d_model * len(x), contextual score`

The limitation MLP block is SAME force/changes applies to every token, no interactions between tokens, token’s value determents amount of force/changes.

Attention block is focused on interactions between tokens, each token has different interactions(look back tokens @ causal mask). So not same force/field applies to every tokens.

• Self-attention: Q, K, and V are all from the same sequence.
• Cross-attention: Q is from a different sequence than K and V, conditioning Q on external information.  (e.g., between the image being generated and the associated text prompt)

Attention is closer to a residual stream pointer machine than a mixer. Attention score controls how much premixed token info from value projection.

- bottleneck is interaction are collapsed into single scaler value(attention score). Reason is attention/mixing ~ n^2, increase attention score dimension are costly; multi-head attention also costly to scale.

- Also each token expands to kv cache(interactions for later tokens) cost RAM & compute.

ROPE:

Rely on:

- Relative Position matters more than Absolute Position
- factorization is grounded in the geometry of rotation able to preserves relative position
- Any N Dimension Rotation can Broken Down into N numbers 1D Rotations; at the cost of collision (ambiguity)

RoPE can be viewed as wrapping each embedding vector around a set of circular phases.
 • The token position moves the rotation forward linearly (one step per token).
 • The channel dimension controls the rotation speed exponentially (fast at low dims, slow at high dims).

- Rotation dimension options
  - 1D - can't rotate, only slide.
  - 2D - Euler’s formula $e^{i\theta} = \cos\theta + i\sin\theta$ is fast, efficient; but with 2 problems
    - only can apply to 2 points: Therefore we break d_model into 2 pair chunks;
    - increase dimensions of RS: We can let Q, K absorb increased dimensions;
    - easy & fast; only cos & sin & sum ops;
  - 3D+ - It's mathematical possible to rotate in 3D+(in fact advantage avoid subchannel), but we don't have those mathematical tools, and too compute intensive;

- theta - controls rotation decay at different layers of d_model
  - is unique for each pair of d_model
  - start from max(theta) = 1r ~ 57°; ends with min(theta) ~ 0; theta = 2pi ~ 6.28 = full rotation;
  - is linear scale with seq_position
  - is proportional to its pair position
  - determines amount rotation

```py
# Ex: d_model = 10; seq = 3; base = 10000;
# RS = [
#   [t1_c1, t1_c2, t1_c3 ... t1_c10], // first token w 10 d_model
#   [t2_c1, t2_c2, t2_c3 ... t2_c10],
#   [t3_c1, ................ t3_c10]
#];
#
#    = [
#   [t1_o1, t1_e1, t1_o2, t1_e2 ... t1_o5, t1_e5], // first token w 5 pairs sub_channel
#   [t2_o1, t2_e1, t2_o2, t2_e2 ... t2_o5, t2_e5], // even -> cos() - sin()
#   [t3_o1, t3_e1, t3_o2, t3_e2 ... t3_o5, t3_e5], // odd -> sin() + cos()
#]

# W_k is a column of different rotation angles freq, that will apply to different layers of d_model.
# k is the index for the pair of d_model (ranging from 0 to d/2 - 1).
# d is the total number of d_model (in the example, 10).
# 2k/d → 1, but never reach 1.
# theta_j from large(high rotation) to small; early d_model focus locally, deeper d_model focus globally
# W_k = 1/theta^(2k/d); 
# W_k = [r1, r2, ... r5]

# when theta = 10,000;
# W_k = [1, 0.158489319, 0.025118864, 0.003981072, 0.000630957] (radian unit)
#     = [57°, 9°, 1.4°, 0.23°, 0.036°] (degree unit)

# theta_j large -> rotate fast, but LLM can't distinguished already rotated full cycle.
# theta_j small -> rotate slow, but LLM can't distinguished small gap.
# Ensure coverage across many orders of magnitude. W_k = 1/theta^(2k/d); uses exponent instead linear.

# Rotated_RS = [
# [t1_c1 * 1r1, t1_c2 * 1r1, t1_c3 * 1r2, t1_c4 * 1r2, t1_c5 * 1r3, t1_c6 * 1r3, .... t1_c10 * 1r5],
# [t2_c1 * 2r1, t2_c2 * 2r1, t2_c3 * 2r2, t2_c4 * 2r2, t2_c5 * 2r3, t2_c6 * 2r3, .... t2_c10 * 2r5],
# [t3_c1 * 3r1, t3_c2 * 3r1, t3_c3 * 3r2, t3_c4 * 3r2, t3_c5 * 3r3, t3_c6 * 3r3, .... t3_c10 * 3r5],
#]

```

> t1_c1 & t1_c2 is not simply * 1r1; But for easy pattern recognition; Here are detail ops:
$\begin{cases} t'_{1,c1} = t_{1,c1} \cos(1 \cdot r1) - t_{1,c2} \sin(1 \cdot r1) \\ t'_{1,c2} = t_{1,c1} \sin(1 \cdot r1) + t_{1,c2} \cos(1 \cdot r1) \end{cases}$

$$\theta_{\text{min}} \approx \text{base}^{-1} = \frac{1}{10000} = 0.0001$$

Intuition steps:

- we converts embedding(d_model) into many **pair 2** sub_channel;
- Each sub_channel rotate proportional to its position(by theta);
  - j_theta = base^(-2j/D)
- Each token @ each channel will linear scale rotate by its unique theta

```py
x_rot_even =  x_even *cos - x_odd* sin;
x_rot_odd  =  x_even *sin + x_odd* cos;
```

Problems:

- High-frequency bands(later position j_theta has higher rotation -> higher freq) become useless after a few thousand tokens;
  - research shows ablating high frequency has less catastrophic impact

- Float precision failure: sin(10^9) and cos(10^9) cannot be computed accurately

- NTK stretches RoPE uniformly; YaRN stretches RoPE selectively(split into 2 distinct scale sections);

Ideas:

- multi-scale encoding hypothesis
- diversity in positional encoding scales within a single attention head
- Problem with Transformer is too high variance/freedom, too low bias/doesn't align with human bias.

YaRN allows RoPE to use non-integer (fractional) token positions

### deepseek

- Multi-Head Latent Attention (MLA)
  - Find common denominator matrix C for in KV matrix, so when store KV cache, store KV/C to save storage.
- Cross-Layer Attention (CLA)
- Due Pipeline - Decouple backprops into 2 components; Only run 2nd part when GPU is free
  - Calculate backprops for early layer
  - Calculate weight update
- mHC: multi-channel residual-stream
  - doubly stochastic matrix: constrain `H_l` mixer matrix for stability
  - Single-Pass mHC: Previous block’s determent next block's Mixer/router

X_(l+1) = H_l(X_l) + B_l(F_l(A_l(X_l)))

| Symbol | Shape | Meaning |
|---|---:|---|
| `X_l` | `4 × 7168` | The **4 residual streams entering layer `l`** |
| `H_l` | `4 × 4` | Mixer/router between the 4 residual streams |
| `A_l` | `1 × 4` | **Read weights**: combine 4 RS → 1 RS |
| `F_l` | `7168 → 7168` | Actual Transformer operation: Attention or FFN |
| `B_l` | `4 × 1` | **Write weights**: distribute 1 block output → 4 RS |

> Much like 2 different resolutions, rough scan first, then zoom in detail.
- DeepSeek Sparse Attention (DSA) `similar to MOE gating but on attention`
  - Lightning Indexer (reduce precision to find top-k token)
    - indexer projection weights (Learned coarse routing, sometime some token ALWAYS matter regardless its attention score, just like MOE gating linear weights)
      - Don't assume only large activation matters, consistent activation PATH matters too
      - combine tokens' dimensions into single indexer score
  - Top-k selector
- Compressed Sparse Attention 1 (CSA)
- CSA2
  - Encoder append a KV cache per 6 layers
  - Decoder READ ONLY on global KV cache
    - Full Mode: Build its own **Shared Candidate Pool**: subset Global KV cache, then CSA1 process
    - Reindex Mode: New Query Projection, but same Shared Candidate Pool
    - Reuse Mode: Reuse FULL Mode's top-512 tokens

other optimization packages:
- DeepEP
- DeepGEMM


Implicit Transformer / DEQ Transformer

- QK-Circuit ~ Attention score, determent how much meaning/value each pervious tokens contribute.
- OV-Circuit ~ Combine previous tokens meaning/value together to current token.

Why converge? because we infuse NN desire state to be equilibrium, equilibrium acts as converge force.

It's all about converge speed/transformation step. Chain of Thoughts allow LLM has more steps to converge(because nn deep is limited).

Either improve step converge speed, or allow dynamic steps.

### Qwen

QWEN 3.5 uses linear attention. K.V -> State Matrix, but State Matrix is CONSTANCE SIZE regardless seq length. Kind like goes back RNN, or Transformer without softmax.

Their idea is design architecture for inference(avoid KV cache size blow up). At cost of compute during training.

**Linear Attention** means attention compute, memory(kv cache) are constance. Typical transformer compute is N^2, memory also N^2.

- **n-gram embedding layer**: add extra embedding that cover near by tokens.
- **Gated Residual**: let RS hold more info
  - Gated Residual(GR): collapse main stream before block process
  - Gated Normalization(GN): generate 4 vectors of gates for block's output mixed residual stream

## Diffusion

> Diffusion train data by noise sample both variances(gaussian noise) & mean(drift direction toward 0/normal distribution).

> Modern video models hold the entire video in latent space and modify it on each denoising step. Each frame attends to each other frame and is updated on every forward pass.

Diffusion phrases:

- Conditioning phase (LLM embedding / encoding phase)
- Denoising loop (decode)
  - usually 4-100 steps per output token/s
  - compute bound (unlike decode only current token *kv cache, here is state* weight)

>> **Drift** is known deterministic force, **variance** is random force.

Forward SDE is mathematical model diffusion process, but surprisingly there is mathematical model REVERSE SDE.

> Reverse SDE break into 2 components: **variance** assume cancel by **variance**; **Drift** is -1/2 *beta(t)* x for DDPM;

> Score Function - For any given point in the data space, it tells you the direction in which the probability density of the distribution increases the fastest.
>> Once Score-Diffusion compute diffusion score, it ues reverse SDE formula to denoise input. Then iteratively repeat until diffusion score reach threshold.

> Diffusion Model generate all tokens, then mask tokens with low logit, regenerate again.

DDMP paper by Johnathan Ho @ 2020
(Evidence Lower Bound)ELBO

- scored diffusion - `llm learn score noised sample`

### Block Diffusion
> hybrid between autoregressive generation and diffusion-style generation

## MAMBA

rely associative ops only(op order doesn't matter)

Adv:

- fixed memory size
- fast compute: Log(n)*n;

But softmax is not associative

 Not dense attention.

## JEPA
Joint-Embedding Predictive Architecture (JEPA) is self-supervised training framework by Yann LeCun in 2022.

## Network morphism
> Network morphism: changes network structure while preserving computation.

- Net2Net / Net2WiderNet: Interesting distill tech.
- Activation matching
- circuit duplication followed by functional divergence


## Hub

Brain neuron's connection distribution is NOT normal distribution, rather power log curve(small numbers neuron acts as hub with large amount connections);

Designs:

- 1. token will attends near by tokens & few far away tokens & some random tokens
- 1. Residual Stream cross layers flow

Cluster coefficient - node's neighbor / node's neighbor directly connected %

FFN is lattice network. Local connection is good, but far away connection are bad.
Random connection network is good global connection, but bad local connection.

Small-word network is what we want.

## amortized inference

Instead of iterative descent, train a network to predict the minimizer directly.

## Deep Equilibrium Models

DEQ are memory efficiency & infinite depth, at cost of compute.

## Kimi

### Attention Residual

Such underrate paper. What a simple idea!! L4 = sum(l4 + l3% + l2% + l1%). Just uses normal attention score.

This increase nn density, reduce hops from deep network to shallow network.

> This still NOT adapted compute, still same compute per token.

- Locality as a Prior; Neural networks have a natural inductive bias toward locality.

## Google

https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-gemma-4

- Google’s TITANS and MIRAS / MORAS
  - Contextual Memory Module
    - Inject context into main LLM RS from another AI Contextual Memory Module
  - Customize parameters per user
    - Help Main LLM process/adapt injected context

https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/
> Embedding similar to Jev, allow dynamic opinions, mass similarity search.

### Per-Layer Embeddings (PLE)

Introduce in Gemma 4, acting as a "Semantic Reminder" inject input's info into stream.

I think PLE just superset of Attention Residual design. Since Lookup table lives VRAM, & operate by CPU, there is reduce HBM pressure.

There is gating variable controller determent inject amount.

### p-RoPE

Adjustable % tokens RoPE, later position RoPE often are noise.

### K=V

Global Attention Layers (The "K=V" Trick); Very interesting this works without crazy performance hit.

### Visual soft token budget

Each token budget for differ image resolutions with variable ratio.