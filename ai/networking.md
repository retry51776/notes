# Networking

> Networking is quite expensive, mostly matter during training.

> Hopefully inference within node, cross nodes communication will way slower.

- Vera ETL256 reference rack architecture
  - NVLink Cartridge + NV Switch + Backplane ~ Hardware for NVLink Fabric

## Network Foundation
Collective Operations:
- Synchronization
- Data movement
  - Broadcast
  - Scatter: each rank gets subset of data
  - Gather: collect all ranks into single rank
  - All-gather: every rank broadcast & gather;
- Reduction
  - Reduce
  - Reduce-scatter: every rank get op(sub_set)
  - All-reduce: reduce-scatter + all-gather
- Ordered collective: cumulative transforms
  - Scan (Prefix Sum)
  - Exclusive Scan

Communication Patterns:
- Ring
- Halo: Neighbor exchange
- Tree
- Butterfly
- Torus

## Rack

Terms:
- Rack Units (RU) 1.72inch; 42RU / 48RU per Rack;
  - H200 DGX 8 RU
- default Superpod Reference Architecture

Rack Components:
- Network Trays (TOR)
- General Compute Trays
- HPU Trays
- NVLink switch
- Power Shelves
  - B200 ~ 1kw; so at lease 50+ kW rack

## Frontend Networking

- HPU trays connect to storage server

## Backend Networking

**Interconnect Protocols**:
- Accelerator Scale-Up
  - NVLink
  - UALink
- Coherent Memory Interconnect
  - CXL
  - CCIX
  - GDRCopy
  - RDMA (NV & AMD)
  - CUDA Inter-Process Communication (IPC)
  - Reliable Connected Mellanox ConnectX-5 (RC mlx5) 
- Scale-Out Networking
  - InfiniBand
  - RoCE
  - Ultra Ethernet
- General I/O
  - PCIe
  - USB / Thunderbolt
- Storage Interconnect
  - SATA
  - SAS
  - NVMe
    - PCIe
    - Fabrics
  - Fibre Channel

Physical Connections:
- Optical Small Form-factor Pluggable (OSFP): both NVLink & IB switches uses.
- Quad Small Form-factor Pluggable (QSFP)

Host Device Communications:
- Host Native: 
- Host Control: issued on host side, bypass host copy
- Device Native: 
- Host Fallback: 

> We don't want traffic go through typical k8s ingress or service routing, we route traffic through pod's sidecar.

- Network Topology
  - Direction Connections
    - Top of Rack (ToR) switch `optical switch`
  - **Two tier 8-rail optimized fat tree** `most common CLOS 3, different GPUs in same node points to different switches, smooth peak traffic`
    - leaf switch often need optical switch
    - Big cluster up to CLOS 7: at most 7 hops
  - Dragonfly
  - multi-dimensional Torus 
  - Ring P2P
- Network stacks
  - none-blocking network
  - network isolation
    - Partition Keys / VLAN
    - Unified Fabric Manager (UFM)
  - oversubscription ~ more upload links to spine(TOR) than spine's capacity

UCtrace: tool to visualize communication as graph.

RoCE:
- Maximum Transmission Unit (MTU): init benchmark & set
- Priority Flow Control (PFC): red light stop traffic overflow switch buffer
- Quantized Congestion Notification (QCN): yellow light slow down traffic

RDMA:
- DMA controller is key
- by pass socket, NIC driver, transport layer, OS buffer
- connection established out of band
- Protection Domains
  - Queue Pair (QP)
    - Sender Queue
    - Receiver Queue
    - Shared Receive Queue
  - Completion Queue (CQ)
    - polling mode: lower latency at cost CPU
    - Interrupt-based mode
  - Memory Region (MR)
    - RDMA NIC (RNIC)
      - Local-key & offset & length
      - Remote-key & offset & length

### IB
> IB covers first 4 ISO layers: Physical, Data Link, Network, Transport.
>
> IB bypass CPU/OS/Socket, rely in DMA & RC network, credit-based flow control. Use Subnet Manager configures fabric, replace distributed learning and routing protocols, only discard packets at last resort.

- Fabric components
  - Host Channel Adapter (HCA): **Connect-X NIC**
    - Virtual Lane: often each protocols has its own VL, isolated in buffering and flow control.
      - VL0: default VL
      - VL1–VL14: normal traffic
      - Virtual Lane 15: for subnet manager's 
  - IB Switch: Quantum's SwitchX or Connect-X; same subnet; Can think as a node with many NICs.
    - Port Number
    - Manage vs Unmanage switch
  - IB Router: between difference IBA subnet, often unnecessary.
  - Gateway: BlueField DPU
- Fabric architecture
  - **Subnet Manger**: elected control plane by node's priority
    - `/etc/opensm/opensm.conf`
    - `/var/log/opensm.log`
    - Routing Engine
    - IB trap: IB switch status change event
  - Light sweep: every 30s scan subnet changes
  - Heavy sweep: triggered by Light sweep
  - Fault Isolation
- Fabric Discover Stages
  - Topology discovery
    - Info Gathering: speed, port
    - LID Assignment
    - Path Establishment
    - Port Configuration
    - Switch Configuration
    - Subnet Activation
  - Forwarding Table
  - Fabric Software Defined Network (SDN): YAML policy
  - Fabric Activation

- Terms:
  - Verbs: low-level instruction interface for network/RDMA operations.
  - CUDA VMM (Virtual Memory Management)
  - NVLink pointers: UVA + peer access
  - NVLink domain: group of GPUs within single fabric
  - OpenFabrics Enterprise Distribution (OFED): IB driver software
  - Unified Fabric Manager (UFM): centralized subnet manager's log, license software on some node.
- Scope:
  - Intra
    - NVLink Bridge
    - NVSwitch Board
  - Server to Server
    - NVLink Domain rack-scale
  - Rack to Rack
    - InfiniBand switch

ISO layers:
- Upper Level Protocols
  - IB Protocols
    - General Parallel File System (GPFS)
    - OpenMPI
    - RDMA operations
    - IB Reliable Connection(IBRC): relies on a CPU proxy thread
    - IB GPUDirect Async(IBGDA): faster by bypass CPU
    - DeepEP protocol: DeepEP Dispatch hacked version of NVSHMEM, reduce synchronization base off some assumptions.
  - Legacy Protocols: TCP/IP
- Layer 4: Transport Layer; Segmenting Assembly & Reassembly
  - Queue Pair: all sessions will have
  - IB Data Packet: simple for speed
    - Local Routing Header (LRH)
    - Global Routing Header (GRH): between subnets
    - BTH
    - Ext HDRs
    - Payload: max 4 KiB packet's payload
    - ICRC
    - VCRC
- Layer 3: Network Layer; **rarely use**, since most IB is single subnet
  - Global Identifier: GID = Subnet prefix + GUID
    - GUID: node's mac address
    - Subnet prefix
- Layer 2: Link Layer
  - LID base switching
    - Destination LID (DLID)
    - Source LID
    - Linear Forwarding Table (LFT)
    - QoS info: Credit Flow Control, receiver give credit to sender.
- Layer 1: Physical Layer
  - Bit Error Rate (BER): 10e-15
  - [S,D,Q,F,E,H,N,X,G]DR: x Date Rate 
  - QSFP connector


> Hyperconverged Infrastructure alternative NVLink

OCS:
> Google assume spine switch connections are stable at min time scale. Palomar uses mirror switch.

```bash
# prerequisite OFED installed

# Turn node into subnet manager
sudo systemctl enable opensm

ibstat

# Active Subnet Manager Info
sminfo

# SA query: show all nodes
saquery -s
```

### NVLink
> Hardware, need NCCL/NVSHMEM softwares to operate. UALink is open protocol alternative.
>
> No NIC, all to all.

- NVLink Bridge: 2 GPUs bridge hardware, for PCIe cards
  - PCIe H100 has NVLink bridge connectors(3 slot section for single connection)
- NVSwitch Board: 8 GPUs hardware; Interconnect NVLink Hybrid Riser Board;
- NVLink Domain rack-scale: 72 GPUs

- NVLink 1 @ P100 ~160 GB/s per GPU
  - `cudaDeviceEnablePeerAccess()`
  - communicate through NCCL
- NVLink 3
  - add NVSwitch support
- NVLink 4 @ H100 ~900 GB/s per GPU
  - Multicast PTX instructions `multimem`
- NVLink 5 @ B200 1.8 TB/s per GPU
  - `multimem.cp.async.bulk`
  - `multimem.cp.reduce.async.bulk`
  - `multimem.st.async`
  - new datatypes / vector forms

> **Multicast** one virtual GPU address that represents multiple physical memory locations.

- NICs ~ 物流通道到HBM
- BlueField DPUs ～ NVLink 通道门卫/海关，可以共用
- NVLink Switch ~ 物流中心
- NVLink-C2C ~ 协议(Chip-to-Chip)

Baseboard Management

### Communication Library
> Developer control IO through Communication Libraries. NCCL is most popular, second is NVSHMEM.

```md
Distributed System
├── Global (All Nodes)
│   ├── WORLD_SIZE        → Total number of processes
│   └── RANK              → Global process ID
│
├── Node (Machine)
│   ├── GROUP_RANK        → Node ID (typical torchrun)
│   └── LOCAL_WORLD_SIZE  → Number of processes on this node
│
└── Process (Within Node)
    ├── LOCAL_RANK        → Process ID within node
    └── CUDA Device       → Assigned GPU (often LOCAL_RANK)
```

#### UCX
> Unified Communication X(UCX) primarily a host-side (CPU) communication framework/API.

#### MPI
> Message Passing Interface(MPI) is old CPU Library, its problem has too many abstraction/optimization.
> > No built-in **flow control**. Simple Pub/Sub message system.

#### NCCL
> NCCL (NVIDIA Collective Communications Library) - specialize protocol for GPU, open source, focus collective communication operations, less control than NVSHMEM. Think CUTLASS -> CUDA -> GPU, NCCL -> ISA Primitives -> NVLink
>
> AMD uses RCCL.

Transports:
- PCIe
- NVLink P2P
- NVLink SHARP/NVLS mechanisms

Kernel/ISA Primitives:
- `multimem.load`
- `multimem.st.async`
- `multimem.cp.async.bulk`

> NCCL 2.x device APIs now converge toward NVSHMEM.
>
> NCCL built-in flow control (auto batch optimization) network IO. NV devs recommend NOT to finetune it.

#### NVSHMEM
> **GPU kernel directly** put/get/update data in remote GPU memory without CPU involvement.
> > Built-in support memory partition.
>
> > One sided control! similar pub/sub
>
> NVSHMEM enable interleaving between compute & io transfer within kernel, while NCCL will support similar soon.

- Partitioned Global Address Space (PGAS)
- memory symmetry: assume/prerequisite every node same memory allocation.
- DeepEP Dispatch: customize version from NVSHMEM

### Optical
> Physical often not stable(FAB defect, or interference); common solution is add monitor module & compensate mechanism.

Wave Control:
- Micro Ring modulator: electric field is applied to ring, changes the ring's resonant frequency.

Optical Components:
- Digital Signal Processor (DSP): signal adjustment
- Optical-to-Electrical (OE): light shutter.
- External Laser Source (ELS): light source, most energy intense & breakable module.

Optical Industry Trend @ 2026:
- Pluggable Optics: (DSP + OE + ELS) 2026 standard.
- Linear Pluggable Optics (LPO): integrate DSP workload into switch chip
- Near-Packaged Optics (NPO): Move OE to near switch chip
- Co-Packaged Optics (CPO): integrate OE workload into switch chip
  - CPO Switch: Broadcom 3rd gen Davisson @ 102Tbps & 16 OE
  - CPO GPUs: at least 2028 Feynman
- Optical I/O: GPU integrate CPO switch chip

> A big chip with flex cable & optical cables for IO.

Optical Connections:
- LC / SC / FC

Problems:
- Link Flap 链路闪断
- MMean Time Between Failures (MTBF)

Compiler:
- Mercury
- TritonDistributed
- Syncopate

Products:
- quantum-X800 @ 4TB/s

## OBB

- SN2201 OBB switch 48 ports * 8
  - Baseboard Management Controller (BMC)
    - Remote Power Control
    - Hardware Monitoring


## Driver

- fabricmanager for NVLink
- Mellanox OpenFabrics Enterprise Distribution (MLNX_OFED)
- Nvidia HPC-X for NIC driver

- ipmi-exporter monitor fan speed
- Nvidia Datacenter Manager

## Configs
- /etc/nccl.conf

## Head Node

Also call Login Node / Submit Node; Always `hostname` to confirm current terminal node.

The environment is default consistent across the login and compute nodes.

- open-source hypervisor: qemu-kvm for fast recovery
- k8s
- SLURM `sbatch script ≈ job YAML`
  - `sinfo`
  - `srun --pty` because we don't want head node execute this, rather let partition nodes runs
  - `sbatch xxx.sh` where `xxx.sh` uses `#SBATCH --mem=2G` define job requirements
    - default NOT to exit on error
    - `$SLURM_ARRAY_TASK_ID`
  - `squeue` check current job queue
  - `seff <job_id>` check job resource usage
- Sun Grid Engine
- Portable Batch System
- `import ray` python distributed application runtime

- Environment Module system `apt install environment-modules`

### Email

```bash
# /usr/bin/mail only the front-end
# config @ ~/.mailrc

echo "hello local" | mail -s "test" $USER # send local email
mail -H # check local email


# backend postfix
# config @ /etc/postfix/main.cf

relayhost = [smtp.example.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_use_tls = yes
smtp_tls_security_level = encrypt
myorigin = example.com
smtp_generic_maps = hash:/etc/postfix/generic
```

## Qualcomm Topology

- **QTM-X800** — NVIDIA Quantum-X800 InfiniBand switch plus BlueField-3 DPUs and ConnectX-8 SuperNICs
- **QTM-2** — NVIDIA Quantum-2 InfiniBand switch plus BlueField-3 DPUs and ConnectX-7 NICs
- **SPTMX** — NVIDIA Spectrum-X Ethernet switch and SuperNICs plus BlueField-3 DPUs

## Transfer Engine

> Often framework will use some engine to give comprehensive support to different hardwares, different protocols, different modes.

https://kvcache-ai.github.io/Mooncake/design/transfer-engine/index.html

System V shared memory (shm) - Linux allow multi processes map the same physical memory pages.

## Uptime
> SLA don't guaranty uptime, just vendor promise. Just like house backup circuit needs different routing. We needs to mark critical LLM service vs none-critical service. Only backup capacity for critical LLM service.