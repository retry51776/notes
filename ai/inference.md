# Inference
> Mostly focus on Inference Engine & Framework.

## Analogy

LLM Interpretation:
> Deliver Agency(Inference Engineer) that orchestrate large scale traffic(Weight & KV cache) through transit network(GPUs).
> > Don't focus on geography interpretation, rather focus on **traffic management aspect**, goal is cargos' interactions.
> 
> > Postman only carry cargos within his section. Postman won't transit the whole network.
>
> Assume Pipeline Parallel deployment, where single GPU handle single LLM layer.
> > This network composite of Cities, and stopover between cities.
>
> Postman follow pickup route(prompt) to pickup & delivery cargos, until postman exhausted.
> > Pickup route(prompt) order MATTERS: Dallas → London → Paris → HongKong[10,945 miles] != Dallas → Paris → Hong Kong → London[16,910 miles]
>
> > When prefix pickup route is identical, cargos also identical.
>
> > All postman start from special token `<bos>`, and end at `<eos>`.
>
> Cargos are City's artifacts: impression, products, or history.
> > Ex: Texas ~ Big, Oil, Cowboys
> 
> New joinery's stopover needs past cargos.
> > Ex: Currently have "Cold" as past cargo, now postman more likely goes to London than Texas.
> 
> two_tokens_casual_paths = (num_token_in_between + num_blocks) / num_blocks * (routes_per_block ^ num_blocks)

- Data ~ Cargos & Postman that need transit
  - LLM Weights ~ Postman
  - Quantized format ~ Postman's body mass. Postman have variances body mass.

- Model File ~ All Postman & Hierarchy
  - Model Block ~ Stopover Group
    - Attention Head ~ Railcar Group, parallel cargo loading
      - Q ~ Postman's current looking for cargos
      - K ~ Cargo's Key or index
      - V ~ Cargo's Value
  - Model Depth ~ Number of Stopover

- All Tokens ~ Whole Route
  - Prompt Tokens(Input) ~ Pickup Route
    - Token ~ Train Station Code
      - `<bos>` ~ THE starting city
      - `<eos>` ~ THE final city when postman exhausted
  - KV cache ~ Route's Cargos
  - Decode ~ Deliver Route

Inference Operations:
> Prefill ~ sent MANY postman to ship & receive cargos to many cities at once
> > --chunk-size ~ how MANY postman sent to Station at once
> 
> > at each block(stopover), past token also sent its KV(cargo) to future tokens(trigger casual effect). 

> Decode ~ sent one postman & past cargoes to DISCOVERY MISSION to find new CITY, until postman exhausted.
> > can't parallel, because we don't know next city

- Inference Framework ~ Orchestrate Transit Network, include Stations Coordination, Cargo Warehouse Management, Transfer Hub Coordination(PDD), priority management.
  - Inference Engine ~ Manage single Station
    - Load Model ~ Postman wake up, does morning routine, then arrive to station.
    - Tokenizer ~ Translation between City Name and Train Station Code
    - Prefill ~ Postman collect all cargos from Pickup Route
    - Decode ~ Postman deliver route
      - Sampler ~ Postman pick next City
  - KV cache manager ~ cargos management: on/off load cargos from station; index cargos.
  - Prefix Aware router ~ route Postman to last station that hold their cargos.


GPU Programming:
> I need to use Postman analogy earlier because cargo can't move by itself. In reality LLM weight can't move by itself, LLM weight need GPU thread to manage.
> 
> For simplicity, assume 1 thread work on 1 element.

> Problem is each station(diff gen GPU) will have different **railcar capacity**, **terminal capacity**, station capacity, cargo buggy. Optimal traffic need different instructions(kernel), different traffic demand also need correspond instructions!!!

Developer & Instruction & Execution Unit:
- Developer ~ Deliver Agency orchestrate transit.
  - 1. Deliver Agency **divide** handlers into **handler division**.
  - 2. Station assign handler division(CTA) to Terminal(SM).
  - 3. Terminal launch ready handler teams ASAP
    - A team of 32 handlers execute SAME instruction at Terminal
      - get station's buggy(TMA) load cargos(tile: A, B, C) to Terminal waiting area(Share Memory)
      - send cargos to railcar (MMA tile fragment through Tensor Core)
      - store final cargo at Station's lobby(Global Memory)
- **GPU Kernel** ~ **Guide instruction**(station specific) for Cargo handlers.
  - Intermediate tensor ~ sometime adjust cargo container(Quantize/Dequantize) before next transit.
  - SASS Instruction ~ Actual railcar|bus required specific cargo's size.
- GPU thread ~ Cargo handler


> There's container store allow swap cargo container(quant & dequant), Cargo handler can bring their cargo, ride bus to container store to adjust cargo container size.
> > Newer GPU has **smaller & faster** railcar|bus support. The idea is move cargo faster in & out terminal.

Workload:
- LLM weight ~ Cargo (weight, KV, activation)
  - Quantization ~ Cargo container Size
    - FP16 ~ Big container, slow
    - MXFP4 ~ Small container, fast
  - Quant & Dequant ~ Container Store swap container
    - Quant: Often only done before exit station, or can done outside station.
    - Dequant: MOSTLY done within terminal.
  - Weight Matrix ~ cargos
    - A: input matrix_A(M by N)
    - B: input matrix_B(N by K)
    - C: output matrix_C(M by K)

    - Warp Tile: cargo collectively handled by a team of 32 cargo handlers (one warp)
      - Warp-tile size depends on the kernel design. A wrap can handle larger wrap-tile by execute multiple MMA instructions.
      - MMA fragment: single PTX instruction with fixed matrix sizes `mma.m16n8k16`

Workload Division Scopes:
- Grid ~ all cargo handlers
  - **CTA** ~ Cargo handler division;
    - Wrap(32 threads) ~ smallest handler team(32 handlers)
      - **Thread** ~ cargo handler
    - `gridDim` ~ number cargo handler departments(CTAs)
      - convention `gridDim.x` = ceil(N / TILE_N)
      - convention `gridDim.y` = ceil(M / TILE_M)
    - `blockDim` ~ number cargo handlers(threads) per handler department(CTA)
      - convention: `blockDim.x` handlers × work per handler ≈ Tile Fragment N

> single thread handle 1 element; Ex: quant & dequant, activation function.
> thread coarsening: thread handle multiple elements; Ex: Softmax, Reduction Ops, MMA
> > More instructions, more terminal & railcar capacity, but less handler department.

> ALL 32 threads within wrap execute SINGLE instruction on tile_A(dequant), then invoke mma.m16n8k16(tile_a, tile_b, result_c).
> > Confusion cause by kernel code written in thread level, but execute in wrap level(32 threads). Analogy is Guide Instruction written for individual handler, but a team 32 handlers shares same Guide Instruction to navigate. (because instruction just like cargo, costly to move around)

Sync scopes:
- Sync Execution: Did thread's instruction pointer hit/arrived? ~ handler current location.
  - Grid `grid.sync()` ~ wait all handlers finished transit
    - CTA Cluster `cluster.sync()` ~ wait handler division
      - **CTA `__syncthreads`** ~ wait handler division; happen the most.
        - wrap groups ~ rare; manual use `mbarrier`;
          - wrap `__syncwarp()`: for wrap divergence ~ wait for handlers that not board railcar within team;
- Sync IO: Did data arrived? ~ handler's cargo
  - **TMA `mbarrier.wait()`** ~ wait handlers' cargo arrived to terminal.
  - Thread `cp.async.wait_group()` ~ wait handlers' cargo arrived

GPU Hardwares:

> The key is more async processes to utilize most IOs & compute units, avoid redundant terminal traffic and waiting.
> > **Latency Hiding** ~ Train head detach railcar, let railcar onboard on side, and attach another onboarded railcar and take off.
>
> > **GPU CTA Scheduler** ~ Station **automatic** assign handler division to terminal.
> 
> > Wrap specialization ~ Reduce train|bus idle (caused Onboard time) by use both railcar(for some cargo) and bus(for other cargo) for same handler team, at cost of complex handler instructions.
> > Think about people boarding airplane, stuck in ale handle carryon. If carryon was handle like check-in bags, handler will onboard faster, more utilization of airplane.
> 
> Why not increase train capacity? Longer onboard time.
> > **Onboard time** often **longer** than **transit time**. In fact newer hardware goes opposite direction, smaller & faster railcar.
>
> > Just like **shipping container** changes shipping! block/page/batch transfer has huge effect on IO.

> Compiler ~ Someone familiar with stations, read your fuzzy directions, then convert fuzzy direction into detail station guide.
> > Inline PTX ~ Developer define detail direction.

- Node
  - CPU ~ Station Manager
    - Manage between HBM and storage ~ transfer cargo between station and warehouse
  - **GPU** ~ **Train Station**
    - **GPU CTA Scheduler** ~ station's **automatic** assign handler division to terminal. No Terminal changes, handlers must finish their work at assigned terminal.
    - **SM** ~ **Terminal** with 1024 handlers(thread) capacity.
      - Wrap Scheduler ~ Terminal Dispatcher dispatch Train/Bus ASAP.
        - Wrap mask ~ block some handlers aboard
        - Wrap ~ smallest transit(railcar|bus) unit, Travel Agency's smallest control unit.
          - 32 Threads SIMD ~ a team of 32 handlers of follows same instruction.
          - Instruction ~ Instruction shared by a team 32 handlers.
      - Tensor Core ~ Railcar, fast, but fixed.
        - FLOPS ~ Train Engine's HP
      - ALU ~ General Bus, flexible, but slower.
      - SFU ~ Handicap Bus, specific use case.
    - TMA ~ Station Buggy move cargos to Terminal.
  - **IO ~ Traffic**
    - Register ~ Cargo Handler's hand capacity
    - L1, L2 cache ~ Handler's nearby storage
    - Share Memory ~ Terminal's waiting area cargo capacity
    - HBM ~ Station Lobby cargo capacity
  - Storage
    - DDR ~ Station's parking lot. `near station, but temporary storage`
    - SSD ~ House to store handler & cargo. `far from station, but permanent`
  - Transfer Modes
    - Local: Within Terminal
    - Node: Within Station
    - P2P: Directly to Terminal
    - Remote: to warehouse
- Multi Nodes ~ Train Network
  - PD disaggregated ~ Transfer Hub Design
  - IB switch ~ highway between stations or directly between terminals across stations


## Inference Engine
> Inference Engine translate Model File to Engine's model structure, then map to Hardware's supported Compute Precision.
>
> Inference engine, based on its available kernels, backend, hardware, and sometimes user configuration, decides what floating-point format to dequantize into

### Inference Engine workflow
- 1. Load model file
  - `gguf` meta defined tensor layout
  - Analogy: get production line machine
- 2. Bind model tensors to engine’s model structure
  - 2.1 Read model architecture metadata
  - 2.2 Construct the engine’s model structure
  - 2.3 Engine model structure infer matrix ops from tensor name
  - 2.4 Optionally transpose, split, fuse, repack, or index matrix.
  - Notes:
    - Ex: Attention class has (Wq Wk Wv Wo; KVCache; xxx_kernel;) need memory mapping points to loaded RAM address
    - Analogy: unpack production line machine inside factory floor
- 3. Initialize backend engine (CPU, Metal, CUDA)
  - 3.1 setup weight cache, kernel buffers, workspace
  - 3.2 maps weights to accelerator
  - 3.3 manage thread pool, batch scheduler
  - Notes:
    - CUDA has hardware support dequantize + multiply + accumulate
    - Apple uses Metal Shading Language to dequantize block
    - Analogy: setup production line
- 4. Create runtime session
  - 4.1 allocate KV cache + decode scratch
  - 4.2 batch prefill
    - calculate prefill chunk starting point
    - check prompt hit KV cache
    - enqueue block kernel
      - overwrite Q scratch
      - overwrite K/V temporary representation
      - write persistent K/V cache
      - overwrite attention scratch
      - overwrite FFN scratch
      - swap hidden buffers
    - release tensor pointers
    - Notes:
      - no TP: `1 GPU barrier wait + 1 host readback`
      - with TP: `per layer barrier waits + 1 output-head wait + 1 host readback`
  - 4.3 batch decode loop
    - repeat blocks
      - enqueue kernel
      - save kv cache into store
    - enqueue output_head kernel
    - decode token & speculated ops
    - eos check & batch swap
  - Notes:
    - compute graph ~ model operations & tensor dependencies
    - Adv: distributed coordinator / TP registration
    - Analogy: feed raw material into production line
- 5. Cleanup engine & session

Weight Loading Strategy:
- Memory-mapped (file-backed)
- Tensor-backed
- Streaming
- Distributed/Sharded
- Precompiled to Engine Binary

Inference Engines:
- CoreML `Apple inference engine`
- llama.cpp
- vllm
- SGLang `uses @ xAI / chinese labs`
- TGI
- **TensorRT**
  - SDK open source, but core close source. Covert pytorch modal to Nvidia kernel.
  - builtin `fused kernels` or `micro kernels`
  - 2–4× higher TPS to vllm

> TensorRT/TensorRT-LLM & MLX/MLX-LM is same idea: decouple kernel vs LLM mapping.

> Tokenizer / preprocessing / postprocessing — tokenization, chat templates, multimodal image preprocessing, sampling/logits processing, detokenization.

> XXX Pipeline includes multiple kernels.

Settings:
- prefill-chunk size effect memory pressure vs speed
- Speculation Settings
- TP settings
  - **network protocols**: RDMA|TCP


### Inference Frameworks:
> There are many other tasks, get bundle w inference engine as single framework.

Common capabilities:
- engine integration
- TP / PP / EP
- multi-GPU/node coordination
- request scheduling/routing
  - refuse request when busy
- model pull/load
- API serving
- Disaggregation
- Software-Defined Networking (SDN)
- Attention–FFN Disaggregation (AFD)
- monitoring
- Semantic Router
    - Named Entity Recognition (GLiNER)
    - Redaction (presidio) & Recover
    - Guardrail

- **Dynamo** - 2+ nodes will 2X throughput tps
  - cli run
  - Planner
  - KV Cache-aware routing
  - **NVIDIA Inference Microservices** (NIM) - ~3GB `nvcr.io/nim/nvidia/llm-nim:latest`
    - Triton Inference Engine (Docker Image)
- **llm-d**: a Kubernetes-native high-performance distributed LLM inference framework; (ONLY CUDA/ROCm)
  - Gateway
  - Inference Scheduler (similar to nginx, at request level)
    - `xxx-instruct-epp-xxxx`
    - attempt to uses last Decode Engine to avoid move KV cache
    - prioritize kv cache match over workload
  - KV Cache Indexer
  - Inference-engine(vllm)
    - NIXL (NVIDIA communication library designed for fast KV-cache)
    - Prefill Engine (generate KV cache)
      - `threshold 100 token`
      - uses top spec GPUs
      - token-parallel(every seq's token at once) ops; (That's why prefill so efficient)
    - Decode Engine
      - can done in smaller GPUs with enough RAM
  - ModelService Controller (Pod Controller)
  - Prometheus (Monitor)
- Kserver: K8s, CNCF
- AIBrix

> K8s assume fungible compute is false in inference, yet k8s orchestration still useful.

> Distributed execution Examples: NCCL, RCCL, MPI, Ray, DeepSpeed inference, plus TP/PP implementations inside vLLM/TensorRT-LLM.


### Compute Precision
> Compute Precision are precisions have native hardware support. Hardware also can support NONE native **Block Storage Precision** at extra compute cost.

`Storage format -> Compute precision -> Accumulator precision -> Output precision`

Mac native compute precision includes: (FP16, BF16, INT8, INT4); yet llama.cpp engine w dequant support `IQ2_XXS`;

NVIDIA native support: FP8, FP6, FP4, MXFP8, and NVFP4.

**Native support vs Storage-only support**
> Note: ComfyUI fp8 on mac problem: ComfyUI backend is PyTorch; mac DON'T have native fp8 support.
> > It's simple add dequantize script, it's hard to support Mixed-precision of fp8:
>
> > llama.cpp supports a much narrower execution pattern; PyTorch must support a huge operation × dtype × backend matrix;

Mainstream@26 is same storage encoding for all components within block. Just less code/logic kernels. More flexible storage encoding can reduce storage, RAM, and IO, at the cost inference engine complexity.


### Weight Compression Algorithm
> Compression has lowest error when numbers normal/beta distribution, highest error when numbers are bipolar.

> IMO At most can have something 50% better than IQ2_XXS. Almost impossible below 1bit per weight. IQ2 prefill 10% slower than Q4K.

> Note: Smaller LLM are more sensitive to compression!

[GGML Algorithm](https://github.com/ggml-org/ggml/blob/e91ded11bdcd78c42f9c8d3978ff6686eb4c1226/src/ggml-quants.c#L479):
- Uniform Rounding (INT8, INT4)
  - W4A8 (4-bit Weights, 8-bit Activations)
- Block Floating Point
  - MXFP8
  - NVFP4 `B200 hardware support, similar to Q4_K storage, but faster`
- Block Quantization (Q4_0, Q4_1, Q4_K)
  - type-0 (Q4_0) `32 elements, assume symmetry: y=sx`
  - type-1 (Q4_1) `add bias: y=sx+b`
  - K-quants `256 block & 16 group elements, 2 scale levels + 1 offset level`
- Importance-aware Quantization (IQ2_XXS, IQ3_XXS, IQ3_S, IQ4_NL) `with more compute cost`
  - **codebook*: weight magnitude pattern
  - sign_pattern: weight sign_pattern
  - error scaling per block
  - IQ2_XXS dequantize: `weight[i] = global_scale × local_scale × codebook[grid_index][i] × sign_pattern[sign_index][i]`
- AWQ `focus important channel`
- GPTQ `focus minimizes result error`
- TurboQuant

**Activation-aware Weight Quantization** (AWQ)
> **Imatrix** is used to make the quantized expert weights preserve the directions that matter most for the actual MoE inputs, so the quantized model usually stays closer to the original model’s expert behavior on the kinds of prompts you calibrated on. Need create custom script for quantized the expert. or fallback `sum(row[c] * row[c])`.

**Unsloth Dynamic 2.0 Quantization**
> Need python code to output gguf formats are directly compatible with mainstream inference engines.

**Runtime Quantization**
> Beside weight, there are KV cache, activation, attention score... many temporary tensors that also takes up storage can be quantize.

> Different components of Transformer has different precision needs.
>> Q, K, V, FFN, early layers are less sensitive to precision; embedding, normalization, KV cache are sensitive to precision.

**PolarQuant**
> quant - Add random rotation. Convert cartisian to polar coordinates. For normalize input & preserves dot product.

Q' · K' (quantized)
   ↓
(+ QJL correction)
   ↓
attention scores

- rotate `convert Cartesian into Spherical, same precision`
- quantize `only apply to KV, not Q; compress into 8 buckets`

3-bit PolarQuant format (2-bit quantization + 1-bit sign) with a block size of 32.
So $2^3$ = 8 buckets.

**TurboQuant**

Deterministic Compress KV cache Algorithm, apply to any LLM, enhances vector search.

> Convert KV cache into TurboQuant space, convert new Query's token into TurboQuant when inference, compute in TurboQuant space, then dequantize output into fp16. Same rotation per Layer.

Cartesian coordinates: Standard; smooth, linear gradient;
Spherical coordinates: Circle; nonlinear, coupled gradient;


## Kernels
> Make sure use **exact CUDA toolchain/runtime matrix** with your kernel developer specified, DON'T assume update newer ~ better.

> Dispatch single **CUDA Graph** is faster than individual kernels(Eager execution).
> Inference engines often uses both pre-compiled & JIT compile kernels.
> > Matrix-size-dependent kernel selection happens at runtime dispatch, dispatch logic can exist within `.so` or inference engine code.

- JIT compile ~ Jinja templates & calculate kernel resource characteristics
- AOT compiled 
  - compile machinery: more advance routing & analysis logics to build kernels
    - nvcc
    - NVVM/LLVM
      - `*.so` CPU/Host artifacts contain DISPATCH LOGIC
      - `*.cubin` / `*.fatbin` GPU kernel artifacts
  - runtime machinery
    - Inference Engine's Backend Selection
    - Kernel Routing
    - Kernel Launch:
      - CUDA Driver
      - driver JIT compiler -> SASS
      - GPU


- [B, T, H, D]
  - B ~ Batch
  - T ~ Time Steps | Sequence Length
  - H ~ Attention Heads
  - D ~ Head Dimension

Linear Algebra Optimizations:
- SWAP_AB: Run smaller ops individually on inputs often faster then single ops on larger output.

Kernel Optimizations:
- Persistent Kernels
- Memory Coalescing: memory addresses accessed(matrix index) across lanes of a warp should be contiguous
- superkernel: reduce kernel swap by multi ops
- microbatch: split training batch into smaller batches
- flashcomm
- command-buffer schedules `how often CPU dispatch kernels`
- compiler cache: kernel re-use
- Placement Driver (PD) dispatcher
- multiple buffering: avoid reuse buffer's race condition, at cost ram.
- work-efficiency: if kernel does SAME amount work as sequential process.
- weight streaming

- Thread Block Clusters - multiple SMs works on same SRAM
- Stationary Data/Array - in-place execution data
- Very Long Instruction Word (VLIW) - Compiler optimization
- Threadgroup walk order - increase cache hit rate(because x,y index increase slowly)
- Decode Context Parallelism (Flash-Decoding) - like prefill chunk, but split token's KV cache attention head when decode; `--decode-context-parallel-size 4`

### Attention Kernel
> Attention Kernel is Important than other kernels. Many inference engine components interface with Attention:
- Batch Scheduler
- KV Manager: feed as input, append its output
- Attention Metadata Builder
  - **share prefix metadata**: no standard across kernels, inference engine needs adaptor per kernel
  - causal masks
- Attention Layer Runtime
  - Weight
  - Attention Backend Dispatcher
    - Attention kernel:
      - FlashAttention: default vllm
      - FlashInfer: uses BSR for PageTable, RadixTree, and SparseMask, more heavy load & complexity.
    - contraction kernel: Split-K attention, merging these partial outputs together
- Memory Manager
- Distributed Runtime

> Attention vs FFN: Attention starting cost is lower, but attention scaling is faster(per trajectory & token vs per model)!
Optimizations:
- Block-sparse matrix: storage/compression formats + specialized kernels
  - **Block Sparse Row**(BSR): `matrix.to_sparse_bsr()`
  - Column vector sparse(CVS): often useful load KV cache, because share prefix ~ load same columns.
  - NVIDIA’s 2:4 structured sparsity
- KV block reuses
  - Outside kernel recognize page/block sharing
  - When launch kernel, tell kernel share block meta
  - Kernel follow meta to run MMA
- FlexAttention: kernel-generation api for custom masks, sliding windows, or unique score modifications.

Attention Backends: ~5% diff
- FlashAttention
  - FA1:
    - A100 40GB
    - tile(Q, K, V)
    - online softmax
  - FA2: A100 100GB
    - swapping to: outer loop(K_tile, result final C), inner loop(Q_tile)
  - FA3: H100 SXM
    - uses TMA & WMMA
    - wrap specialization
  - FA4: B200 kernel
    - 5 wraps specialization:
      - TMA wrap
      - QKV wrap
      - softmax wrap
      - correction wrap(rescale encounter new max)
      - store wrap
    - Better Online Softmax
      - only rescale when new_max is above rescale_threshold
      - use ALU replace SFU on softmax's exponential
- FlashInfer
- DeepEP
  - uses wrap specialization to communicate across GPUs.
- ThunderKittens(TK)
  - uses B200 cooperative thread arrays
- CuDNN Attention (Pytorch default)
  - `nvidia-cudnn-frontend`: Open Source Software(OSS)
    - 2 Q tiles, 1 KV stream
  - `nvidia-cudnn-cu13`: NVIDIA closed source kernels

Softmax:
Softmax wrap maybe the highest clock time from attention kernel wraps.
  Exponential: relative differences in logits become ratios.
  Linear attention will bypass Softmax problems: numerically unstable, `exp` slow, sum reduction.
  Sigmoid attention will bypass sum reduction.

Softmax's numerator(exponent get large) is numerically unstable(number overflow).
Safe softmax: max subtraction before exponentiation, keep exponentiated values are close to or less than zero.
Online softmax: current_max Subtraction, rescale when encounter new_max.


## Distribution
> Divide(Disaggregation) and Conquer(Parallelism)!

### Disaggregation
- Encoder-Prompt-Decode (EPD)
- Prefill Decode Disaggregation (PDD)
  - Prefill REQUIRES ALL KV cache ready, also current compute batch.
  - Decoder can start or load KV later
  - Often 2x token throughput
- MoE Expert Disaggregation
- Attention–FFN Disaggregation (AFD)
  - LSU for FFN; GPU for attention;
- Draft / Verify Disaggregation

### Parallelism Strategies

![image](https://huggingface.co/transformers/v4.9.0/_images/parallelism-deepspeed-3d.png)
- Data Parallelism (DP): Replicate the whole model on each GPU; split data **batches**.
  - **Data Parallel Attention** (DPA): gives each request a “home GPU” for Attention/KV. Trading extra replicated attention-weight memory for independent attention execution and local KV caches.
  - Fully Sharded Data Parallel v2 (FSDP2)
- Pipeline Parallelism (PP): Split the model across **layers**; each GPU processes a different stage.
- Sequence Parallelism (SP): Partition long input **sequences** across GPUs. (useful for long context)
  - Ring Attention(Ring All Reduce): split Attention into chunks, share KV to neighbor.
- Tensor Parallelism (TP): Split **individual tensor(dim)** operations across devices (often less efficient).
  - Nvidia build optimize LLM image with tp1(single GPU), tp4(split attention head in 4 GPUs)
- Expert Parallelism (EP)
  - Elastic EP: hot expert & expert redundance

- all-reduce operation - very expensive operation; Ex: sync local gradient for global gradients.

> For decode less independent workload to hide latency!

## Advance Inference Optimization
> Common: quantization, speculation, caching, parallelism, and disaggregation

### Prompt Compression
> Avoid KV cache from the start.
> > Pro is universal, Con is no granular.

- LLMLingua
- Build-in architecture; Ex: LazyLLm 

### Speculative Decoding

Speeds up decode by predicting multiple tokens(8–16 token drafts) with **smaller** module, verify draft tokens in batch with prefill **expensive**.
  Validate by checking prefill draft token's logit within top-k(default top 1) logit.
  Also explain why most LLM objective is fully shift, otherwise this won't work.

Usually 5 tokens out of 8 draft tokens will be right; Only make sense on idol compute hardware, with batch size > 8;

Draft Token Sampler:
- greedy decoding
- **Fuzzy Speculative Decoding**: accept draft tokens that is NOT top token
- Probabilistic Acceptance: re_norm[drop_neg(target_logit - draft_logit)]

Draft Scheduler: When to skip draft

https://huggingface.co/collections/RedHatAI/speculator-models

#### SpecForge
train draft module.

`draft_cost + verify_cost + replay_cost < saved_target_decode_cost`

- Speculative Compute Cost
  - draft_cost - often cheapest part
  - verify_cost - prefill on draft tokens, often expensive
  - replay_cost - update KV cache, often part of verify process
- Speculative RAM Cost
  - `mtp.gguf`
- Efficiency Variable
  - token acceptance rate
  - high batch size reduce spare compute power
  - temperature


#### EAGLE
> similar to MTP, but also take mid activation & early activation as input. To get more context for most accuracy.

#### DFlash
Diffusion solve the next (16)N-token chunk jointly.

#### DSpark

- draft token includes prev draft token
- stop when draft token logit fuzzy
- DSPARK_SCHEDULER `extra skip logic`
  - many no_draft cycles
  - low average accepted drafts
  - no accepted long drafts
  - low confidence early on
  - poor measured break-even if optional timing gates are enabled
  - tail of generation has too few tokens left

```c
hidden_states = main_model_selected_layers(...);
draft_state = initialize_with_noise_or_token_context(...);

for (uint32_t i = 0; i < w->n_stages; i++) {
    draft_state = dspark_stage_forward(
        &w->stage[i],
        draft_state,
        hidden_states,
        w->block_size,
        w->markov_rank
    );
}

draft_tokens = decode_stage_output(draft_state);

// M4 dspark: verify_cost 1259 ms; replay 944 ms; draft_cost was 816 ms.
```



## KV cache

> KV cache workflow: identify it, copy it, serialize it, restore it
>> request-level and token-level prefix cache hits

> Commonly dequantized KV cache requires custom attention kernels.

> Q & K channels with same block consistently have large outlier across many tokens;
> > Newer K keep original, older K quantized once enough K reach.
> V are more uniform.

> KV cache is even HARDER to compress than weight, at least weight static, KV cache is unique per trajectory.
KV approaches:

- KV cache compression
  - build-in compression; Ex: Deepseek MLA
  - Quantization & Precision Reduction; Ex: TurboQuant
  - KV cache dropping; Ex: KVzip, SnackKV, KVcompact `sequence-length compression`
  - KV block similarity substitution/consolidation
- **non-prefix caching** Ex: CacheBlend
  - selective recompute % KV cache layer by layer
- **prefix caching** Ex: RadixAttention

KV cache researches:
- KV compression
- KV Blending
  - Simulate cross attention on subset KV & layers for causality, assume changes continues on token axis.
- Partial reuse
- Semantic reuse
- Cross-model reuse
- Trainable KV
- KV retrieval
- Attention steering
- https://github.com/NVIDIA/kvpress

> KV cache has continues tendency in token axis(same channel & layer).
> > KV cache of same channel & layer across tokens is NOT sensitivity to token changes.
> 
> Shallow layer sensitivity.
> > Noise in shallow layer propagate noise father.

- **Preemption**: temporarily stopping one request so its GPU resources—especially KV-cache memory—can be used by another request.

### KV cache Context Shifting 
> Useful when agent compress context window, shift context to <bos>, default disable.

`llama.cpp --context-shift` 

llama.cpp manage KV cache in contiguous ranges, with context checkpoints;

### LMCache
> LMCache needs compute to warn up cache chunks, allow reusing of KV caches of multiple text chunks in one LLM input.
https://github.com/LMCache/LMCache 

- has its own demon
- block ids over ZMQ
- block
  - block_size ~ group of 256 tokens
  - parent_hash
  - hash
- KV cache pool in global DRAM, multiple inference engines can access
- multi-tier storage
  - local GPU (>30s offload)
  - local CPU
  - Remote CPU
  - local SSD
  - Remote storage

### Mooncake
Kimi's LMCache, large scale distributed network.

JSONL traces will define workload's size, but not same content.


## Overfit Inference Engines
> The nose knows!

## CSP Engines
Cloud Service Provider (CSP) Engine

## Llama.cpp
- Thread Allocation
- Mlock: memory residency avoid OS evict
- TP control
- uses [GGML](https://github.com/ggml-org/ggml/) as main backend
  - `ggml_backend_sched_t` tensor/backend assignment

## vLLM
> Single Node w single or many GPU(s).
> > Everyone hates vLLM, yet they fork it!

- Prefix Aware Router
  - Message Queue
  - Replica selection
  - https://github.com/vllm-project/semantic-router
- [vLLM Scheduler](#scheduler) `batch / execution plan && coordinates the GPU worker(s)`
  - `scheduler_cls`
  - prefill/decode balancing
  - token budget
    - chunk size
    - kv cache
    - spec tokens
  - chunk size/splitting
  - request priority & preemption
  - Worker per GPU
  - Block Manager
- [ModelRunner](#inference-engine-workflow)
  - [Attention backend](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/attention/attention.py)
  - Sample/Decode/Draft
- [KVCacheManager](#kv-cache)
  - KV Connector
    - NIXL
      - NVLink
      - PCIe
      - InfiniBand / UCX
- DP Coordinator
  - RPC

- Flags:
  - `--gpu-memory-utilization`
  - `--tensor-parallel-size`
  - `--attention-backend` & `--moe-backend`
  - `--block-size` KV block size default 16; `--kv-cache-dtype`
  - `--tp --ep` DPA = DP & EP
  - structured output: (xgrammar)
- SpeculativeConfig
  - RejectionSampleMethod
- [KernelConfig](https://github.com/vllm-project/vllm/blob/e5f3d08d722870a5301560fad0cfa65b7e333900/vllm/config/kernel.py#L220):
  - Level 1: Backend routing
    - SparseIndexerTopkBackend
    - MoEBackend
    - LinearBackend
  - Level 2: Kernel routing inside backend
    - M often `Chunked prefill size` or `batch size`
    - M: 1–256

Pin:
- vLLM 0.x.y
- PyTorch 2.x
- CUDA 12.x
- driver xxx

https://recipes.vllm.ai/
https://carbonforge.ai/en/models

> vllm compile `xx.so`, then `vllm serve xyzModel` will auto load compile so file.
> > `xx.so` is toolbox of kernels and native ops.

FlashInfer is kernel libraries, fork vLLM often for overwrite FlashInfer usage.

Fork Vllm:
- Add kernel dispatch granularity
- Custom hardware support(add backend kernel)

### Scheduler
> Scheduler step/batch is like train job: train capacity ~ batch token budget; 

- mixed prefill-decode batching

Workload:
- Constant Distribution
- Uniform Distribution
- Zipf Distribution: "skewed" distribution

## Dynamo
> Multi Nodes, at least multiple DGX or NVL72.

- Dynamo Operator
  - optional: https://github.com/ai-dynamo/grove
- Discovery
- Frontend
  - Prefix Aware Router
  - PrefillRouter
- KV Block Manager (KVBM)


## NV Helper Tools

- NVIDIA Triton Model Analyzer `Deployment Autotuning`
- [NVIDIA GenAI-Perf](https://github.com/ai-dynamo/aiperf) `End-to-end Benchmark tools`
- NVIDIA Model Optimizer `Model Optimization: quantization, distill, Neural Architecture Search`

## Monitor
- KV hit %
- TPS
- Batch Slot %
- Queue Wait Time
- Goodput % `exclude timeout tokens`

## Semantic Router
- Envoy — Gateway
  - proxy
- Router - Inspect request and decide model/path/policy
  - Signals
  - Decision Engine
    - decisions
      - priority
      - rules
      - plugins: `action`
      - modelRefs: `target LLM`
    - Plugin Chain
- dashboard
  - SIM container: `Simulator`
  - config.yaml