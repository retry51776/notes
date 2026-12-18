# 

```md
hardware:
  name: H100-SXM
  device_count: 1

  compute:
    fp32_tflops: 67
    bf16_tflops: 989
    fp16_tflops: 989
    fp8_tflops: 1979

  memory:
    capacity_gb: 80
    bandwidth_gbps: 3350
    l2_cache_mb: 50

  architecture:
    sm_count: 132
    shared_memory_per_sm_kib: 228
    warp_size: 32

  interconnect:
    topology: nvlink
    bidirectional_bandwidth_gbps: 900

model:
  architecture: llama
  parameters: 8_000_000_000

  hidden_size: 4096
  num_hidden_layers: 32
  intermediate_size: 14336
  vocab_size: 128256

  attention:
    type: GQA
    num_attention_heads: 32
    num_key_value_heads: 8
    head_dim: 128

  ffn:
    type: SwiGLU

  precision:
    weight: bf16
    activation: bf16
    kv_cache: bf16

workload:
  batch_size: 1
  prompt_length: 4096
  output_length: 512

parallelism:
  tensor_parallel: 1
  pipeline_parallel: 1
  expert_parallel: 1
  data_parallel: 1
```