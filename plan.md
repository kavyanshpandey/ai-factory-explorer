
AI Factory Explorer — Product & Engineering Plan
1. Vision
Build an interactive, vendor-aware educational platform that makes AI infrastructure understandable from silicon to cluster. Users navigate a virtual factory, drill into components, compare technologies, and animate representative training and inference traffic. This is an educational simulator, not a live infrastructure controller or cycle-accurate network simulator.

2. Audience and learning outcomes
Beginner: distinguish CPU, GPU, DPU, NIC, memory and storage.
Software/AI engineer: understand model loading, training, inference, collectives and bottlenecks.
Network engineer: understand scale-up versus scale-out, RDMA, fabrics and congestion.
Architect: compare topology, bandwidth, oversubscription, failure domains and operational trade-offs.
3. Information architecture
Route	Purpose
/	Factory overview, learning paths, search and interactive map
/explore/factory	Rack → server → board → chip drill-down
/compute	CPU, GPU, DPU, TPU, NPU, ASIC, FPGA
/accelerators	GPU generations, product comparison and memory
/networking	Fabrics, adapters, protocols and switching
/topologies	Interactive topology gallery and comparisons
/storage	Local NVMe, shared file and object storage
/software	CUDA, NCCL, frameworks, schedulers and serving
/simulations	Guided training, inference and failure scenarios
/observability	Metrics, bottlenecks and troubleshooting
/glossary	Searchable terms and cross-linked definitions
Every concept page has: plain-English definition, purpose, architecture diagram, connected technologies, example workload, trade-offs, glossary links, sources and last-reviewed date. Provide beginner and advanced views. Use breadcrumbs and persistent deep links to selected nodes.

4. UI and interaction design
Desktop-first responsive three-panel layout: left navigation, center interactive graph, right contextual inspector. On mobile, use collapsible navigation and bottom-sheet inspector. Dark/light themes; consistent semantic colors plus labels and patterns for accessibility.

Graph interactions: zoom, pan, fit, expand/collapse, search, select, highlight neighbors, isolate path, toggle fabric layers, show link labels and reset. Inspector displays role, specifications, connected components, metrics, relevant lessons and source links. Use a mini-map and breadcrumbs for large graphs. Provide keyboard navigation, reduced-motion mode and a textual alternative to every simulation.

Simulation controls: play, pause, step, restart, speed, workload selector and event timeline. Animated edges show direction and traffic category; legends distinguish illustrative traffic from measured traffic. Avoid relying on color alone.

5. Curriculum and content inventory
Compute and memory
CPU orchestration; GPU parallel computation; Tensor Cores; DPU infrastructure offload; NIC versus SmartNIC versus DPU; TPU/NPU/ASIC/FPGA; host RAM, HBM, caches, VRAM capacity, memory bandwidth, PCIe and NUMA. Explain FLOPS, precision (FP32, BF16, FP16, FP8, FP4 where supported), throughput versus latency, and why peak specifications do not equal workload performance.

Accelerator catalog
Cover NVIDIA A100 (Ampere), H100/H200 (Hopper), B200/B300 (Blackwell family), and GB200/GB300 Grace Blackwell systems. Distinguish individual GPU products from superchips and rack-scale systems such as NVL72. Include AMD Instinct and Google TPU as comparative learning tracks. Explain form factors (PCIe/SXM), memory capacity and bandwidth, supported precision, power and interconnect. Store specs per exact SKU/configuration; do not mix dense/sparse performance, GPU/system figures or theoretical/measured values. Do not publish unverified numbers. The catalog is extensible, not a claim about the latest available hardware.

Networking
Scale-up: NVLink, NVSwitch, PCIe; communication within a tightly coupled GPU domain (which can span servers in rack-scale designs).
Scale-out: InfiniBand and Ethernet fabrics, NICs, HCAs, switches, transceivers, cables and link speeds.
ConnectX: NVIDIA network adapter family; examples ConnectX-6/7/8; capabilities depend on SKU. BlueField: DPU family, distinct from ConnectX adapters. Quantum: InfiniBand switch family; Spectrum: Ethernet switch family; Spectrum-X: AI Ethernet platform.
RDMA, RoCEv2, InfiniBand verbs, GPUDirect RDMA, GPUDirect Storage, TCP/IP, ECMP, adaptive routing, congestion control, ECN, PFC and telemetry. Explain that RDMA is a communication mechanism, not a synonym for InfiniBand; RoCE runs over Ethernet. Explain NCCL as a collective communication library, not a physical network.
Separate compute fabric, storage fabric, frontend/service network and out-of-band management network; some deployments converge networks.
Topologies
Topology	Teaching objective
Point-to-point	Direct connectivity and link capacity
Ring	Neighbor communication; logical ring collectives
Mesh / torus	Path diversity and hop counts
Leaf-spine / Clos	Equal-cost paths and scalable fabrics
Fat-tree	Hierarchical Clos-style designs and bandwidth provisioning
Dragonfly	Grouped high-radix designs and global links
Rail-optimized	GPU/NIC affinity and parallel network rails
NVSwitch domain	High-bandwidth scale-up connectivity
Distinguish physical topology, logical communication pattern and routing algorithm. Explain non-blocking designs, bisection bandwidth, oversubscription, redundancy, failure domains and cable count. Do not imply all AI factories use the same topology.

Storage, software and operations
NVMe, distributed file systems, object storage, checkpoints, data loading; CUDA, NCCL, PyTorch, Kubernetes, Slurm, GPU operators, vLLM, Triton; rack power, cooling, utilization, temperature, errors, network counters, latency and token throughput. Include DCGM exporter, Prometheus and Grafana as an optional practical observability lab.

6. Guided simulations
Single-node training: storage → host memory → GPU memory → forward pass → backward pass → optimizer update. Label optional direct-storage paths separately.
Multi-GPU training: GPU-to-GPU transfers through a scale-up fabric; visualize data-parallel gradient synchronization.
Multi-node training: GPU buffer → NIC via GPUDirect RDMA (when supported/configured) → leaf → spine → leaf → remote NIC → GPU buffer. Compare host-staged transfer and direct transfer.
Ring all-reduce: reduce-scatter then all-gather; highlight chunks and logical ranks. Explain that actual collective selection depends on runtime and topology.
Inference: request → gateway → scheduler → model worker → prefill → KV cache → autoregressive decode → streamed tokens. Show tensor-parallel communication where applicable; do not imply every request crosses all GPUs.
Network failure: disable a link and illustrate rerouting or reduced capacity; explicitly label cases without alternate paths.
Bottleneck lab: vary link speed, payload, compute time and oversubscription; show simplified transfer estimates.
MVP implements scenarios 1–3 and 5. Later add collective algorithms, failure and bottleneck labs. All animations are conceptual, not packet captures. For basic link calculations use ideal transfer time = payload bits / link bits per second; label protocol overhead, contention and latency as excluded unless explicitly modeled.

7. Recommended technical architecture
Assumption: small team, public educational web app, no login required for MVP.

Frontend: Next.js + TypeScript, Tailwind CSS, shadcn/ui, React Flow (@xyflow/react) for graph navigation, ELK.js for automatic graph layout, Zustand for local graph/simulation state.
Content: version-controlled MDX lessons and validated JSON/YAML component, link and scenario definitions. Use Zod validation. Static generation for searchable content and fast initial loads.
Simulation: deterministic TypeScript event engine, independent of React. Use requestAnimationFrame for rendering; move expensive layout/computation into a Web Worker if profiling warrants it.
Optional later backend: FastAPI, PostgreSQL, Redis only if saved labs, user accounts, telemetry ingestion or server-side workloads justify them. Avoid backend complexity in MVP.
Deployment: static-compatible hosting or Next.js hosting; CI with lint, typecheck, unit tests and Playwright. Use open-source dependency license review.
Next.js UI
Graph explorer
MDX lesson renderer
Simulation controls
Validated topology model
Deterministic event engine
Event timeline and metrics
Versioned content catalog
8. Data model
Keep component definitions separate from deployed instances, physical links and scenario events.

type ComponentKind = 'cpu' | 'gpu' | 'dpu' | 'nic' | 'switch' | 'storage' | 'memory' | 'server' | 'rack';
type Fabric = 'scale-up' | 'compute' | 'storage' | 'frontend' | 'management';
interface ComponentDefinition {
  id: string; kind: ComponentKind; name: string;
  vendor?: string; generation?: string; summary: string;
  specs: { name: string; value: string | number; unit?: string; sourceId: string }[];
  sourceIds: string[]; reviewedAt: string;
}
interface NodeInstance {
  id: string; componentId: string; label: string; parentId?: string;
}
interface PhysicalLink {
  id: string; source: string; target: string;
  fabric: Fabric; technology: string; bandwidthGbps?: number;
  duplex?: 'full' | 'half';
}
interface SimulationEvent {
  id: string; atMs: number; durationMs: number;
  pathLinkIds: string[]; label: string; payloadBytes?: number;
}
Add source records with URL, title, publication/review date and applicable SKU. Validate unique IDs, parent relationships, valid edge endpoints and contiguous scenario paths. Keep logical collectives separate from physical links. Version scenario schemas and provide stable URL slugs.

9. Repository structure
ai-factory-explorer/
  app/
    explore/  compute/  accelerators/  networking/
    topologies/  storage/  software/  simulations/  observability/  glossary/
  components/
    graph/  inspector/  simulation/  navigation/  comparison/
  content/
    lessons/  catalog/  topologies/  scenarios/  sources/
  lib/
    schema/  graph/  simulation/  search/  calculations/
  tests/
    unit/  e2e/  fixtures/
  public/
  docs/
  plan.md
10. Delivery roadmap
Indicative eight-week schedule for one experienced full-stack engineer; actual duration depends on content review and visual polish.

Week	Deliverable	Exit criteria
1	Design system, routes, schemas	Navigation and validated sample catalog
2	Graph explorer	Factory/rack/server drill-down and inspector
3	Compute and GPU lessons	Core units and sourced accelerator comparison
4	Networking and topologies	Fabric layers, leaf-spine, ring and rail examples
5	Simulation engine	Deterministic playback, pause, step, reset
6	Workload scenarios	Single-node, multi-GPU, multi-node and inference
7	Search, glossary, observability lesson	Cross-links, responsive and accessible views
8	QA, review, deployment	Tests pass, sources reviewed, public demo
Phase 2: configurable topology builder, collective algorithms, failure simulation, quizzes and shareable scenarios. Phase 3: optional accounts, live telemetry sandbox, AI tutor grounded in reviewed content and enterprise training features.

11. Acceptance criteria
A first-time visitor can follow a guided path from factory overview to GPU, NIC and switch without leaving the explorer.
At least three topology diagrams and four workload scenarios are available.
Every simulation supports pause, step, reset and textual explanation.
Every published hardware specification has a source and configuration context.
Graph selection is deep-linkable; invalid links and scenario paths fail validation.
Core flows work on desktop and mobile; keyboard access and reduced motion are supported.
Target smooth interaction on a reference graph of 100 nodes; benchmark on representative devices before setting a production SLA.
Unit tests cover event ordering, graph validation and bandwidth calculations; end-to-end tests cover navigation and playback.
12. Risks and mitigations
Hardware changes quickly: version and review catalog content. Visual oversimplification: label conceptual diagrams and provide advanced notes. Large graphs: collapse groups and progressively render. Vendor bias: include standards and alternative vendors. Licensing: create original diagrams and avoid unlicensed vendor imagery. Misleading metrics: separate theoretical calculations, synthetic data and measured telemetry. Scope creep: defer authentication, live monitoring and AI chat until core learning UX is validated.

13. Source strategy
Primary references to verify during implementation (not independently checked for this plan): NVIDIA product documentation and architecture whitepapers (https://docs.nvidia.com/), NCCL documentation (https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/), InfiniBand Trade Association (https://www.infinibandta.org/), IEEE 802 standards (https://www.ieee802.org/), AMD ROCm (https://rocm.docs.amd.com/), Google Cloud TPU documentation (https://cloud.google.com/tpu/docs), PyTorch distributed documentation (https://pytorch.org/docs/stable/distributed.html). Verify exact product specifications and link destinations before publication.

14. First implementation sprint
Create the Next.js project, define schemas, seed one illustrative two-leaf/two-spine fabric with four GPU servers, implement graph selection and inspector, add GPU/CPU/DPU/NIC glossary entries, then implement a guided GPU-to-GPU transfer across two servers. This vertical slice validates the core product before building the full catalog.

15. Success measures
Track optional privacy-conscious aggregate metrics: guided lesson completion, successful drill-downs, simulation completion, glossary search success and learner feedback. Validate whether learners can explain scale-up vs scale-out and trace a multi-node transfer after using the platform. Avoid collecting personal data unnecessarily.





