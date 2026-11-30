# Noor Mkdad

I build inference kernels, schedulers, and the data systems around them.

[Email](mailto:noorhayatywadam@gmail.com) · [Portfolio](https://noormkdad.com) · [AI systems resume](https://risingpresage.github.io/risingpresage/resume-systems.pdf) · [Backend/data resume](https://risingpresage.github.io/risingpresage/resume-backend.pdf) · [Solutions resume](https://risingpresage.github.io/risingpresage/resume-solutions.pdf) · [LinkedIn](https://linkedin.com/in/noor-mkdad-6b0a77293) · [stanzaapi.com](https://stanzaapi.com) · [Engineering notes](https://github.com/StanzaAPI/engineering-notes)

**Open to** backend, systems, AI infrastructure, solutions engineering, and implementation / data-integration engineering roles. US remote or Orange County, CA.

## Upstream proof

Maintainers outside my own repos have reviewed and merged my code. **37 pull requests across 18 repositories; 8 merged.**

| Project | Change | Status |
| :-- | :-- | :-- |
| [llama.cpp #31022](https://github.com/ggml-org/llama.cpp/pull/31022) | Vulkan `mul_mat_vecq`: hoist K-quant dequantization, widen output-row blocking 4→8, drop a register-spilling unroll. +13.4% at 8 slots, 8/8 bit-identical. | Open |
| [stable-diffusion.cpp #2293](https://github.com/leejet/stable-diffusion.cpp/pull/2293) | Flux scheduler fix: divide the latent grid by the model's patch size. | Merged |
| [rerun #12943](https://github.com/rerun-io/rerun/pull/12943), [#12942](https://github.com/rerun-io/rerun/pull/12942) | OpenType `loca` table handling; full `anyhow` context in `re_mcap` / `re_ros_msg` errors. | Merged |
| [public-apis #7347](https://github.com/public-apis/public-apis/pull/7347), [#7348](https://github.com/public-apis/public-apis/pull/7348), [#7360](https://github.com/public-apis/public-apis/pull/7360) | Stanza UDI, DSCSA, and VAT APIs added to the directory. | Merged |

## AI inference and systems

| Project | What it is | Result |
| :-- | :-- | :-- |
| [scoria](https://github.com/risingpresage/scoria) | Rust inference engine for AMD GPUs with hand-written HIP kernels. No PyTorch, no C++ host. | 100.1 tok/s Qwen3-8B decode, 2,486 tok/s prefill on one 16 GB RX 9070 XT (83% of measured bandwidth). |
| [KV-serving scheduler](https://github.com/risingpresage/kv-serving-scheduler) | Go scheduler in front of llama.cpp with a hard KV budget: block allocation, admission control, recompute preemption. | 79/79 requests at 4 req/s; priority TTFT p99 74 ms under mixed load. |
| [Tiered KV cache](https://github.com/risingpresage/valkey-kv-l2) | Valkey L2 for an LLM KV cache with content-addressed blocks and LRU spill. | Fixed pool served 4/200 sequences; tiered served 200/200. Restore beats prefill above ~4k tokens. |
| [Local inference stack](https://github.com/risingpresage/local-inference-stack) | OpenAI-compatible gateway for one RX 9070 XT with cost-aware routing, MCP, Prometheus, and a Nix deploy. | $0.19–0.41 per million tokens; 286 tok/s at 4 slots in 9.9 GB VRAM. |
| [llama.cpp Vulkan kernel](https://github.com/risingpresage/llama-vulkan-matvec-rdna4) | K-quant dequantization hoisting and 8-row blocking in `mul_mat_vecq` for RDNA4. | 437 to 495 tok/s at 8 slots; eight concurrent greedy outputs bit-identical. |
| [Quantization quality harness](https://github.com/risingpresage/quant-quality-harness) | Measures what model compression costs in quality across five formats from one command. | Q4_K_M: −4.2% accuracy for 201 tok/s in 2.17 GiB. |

## Enterprise data and API integration

| Project | What it is | Result |
| :-- | :-- | :-- |
| [Stanza API](https://stanzaapi.com) | 12 production APIs for healthcare claims, payments, supply chain, and carbon, with SDKs in four languages and an MCP server. | 44 packages on npm, PyPI, NuGet, and crates.io; fail-closed keys and OpenAPI 3.1 contracts. |
| [X12 parser benchmark](https://github.com/StanzaAPI/benchmark-harness) | Public benchmark for the zero-regex X12 streaming parser behind Stanza API, against node-x12 and x12-parser. | 255,000 records in 14.2 s inside a 25 MB V8 old-space cap; 81x fewer objects for the consumer. |
| [stanza-lsm](https://github.com/StanzaAPI/stanza-lsm) | Zero-dependency Rust WAL/LSM storage for compliance idempotency and hash-chained audit logs. | 99.4k writes/s, 648 ns p50 point hits, 0 invariant failures across 2,000 DST seeds. |
| [Compliance test data](https://huggingface.co/StanzaAPI) | 14 CC0 datasets with correctly computed check digits, plus an adversarial set built from real parser defects. | IBAN MOD-97, LEI ISO 7064, ISO 6346, GTIN MOD-10; wired into parser regression tests. |
| [Platform infra](https://github.com/risingpresage/platform-infra) | OpenTofu and NixOS configuration for a multi-node Proxmox lab. | Provisioning and host config are committed; recovery documented per failure mode. |

## Stanza API

I built and operate [Stanza API](https://stanzaapi.com): 12 production APIs for healthcare claims (ANSI X12 837P/835/271), payments (IBAN, ISO 20022, Peppol), supply chain (GS1, EPCIS, UDI), and regulatory reporting. It ships generated typed clients in four languages, an MCP server, and a public benchmark that reports where it loses.

## Working with teams

I have been on both sides of an integration: I wrote the API, the SDK, the test data, the benchmark, and the docs, and I have debugged the customer payload when it broke. That is the same work a solutions or implementation engineer does, just from inside the product. If your team needs someone who can run a POC and then fix the parser it exposed, that is the job I have already been doing.

## Tools

Go, TypeScript, Python, Rust, C. Linux, NixOS, OpenTofu, Proxmox, Kubernetes, Cloudflare Workers. llama.cpp, Vulkan, HIP, ROCm, AMD RDNA4. ANSI X12, ISO 20022, Peppol, EPCIS, GS1.

## Other repositories

[Qwen MoE streaming](https://github.com/risingpresage/qwen-moe-stream) · [Speculative decoding](https://github.com/risingpresage/speculative-decoding-lab) · [Paged attention](https://github.com/risingpresage/paged-attention-lab) · [Browser automation MCP](https://github.com/risingpresage/cat-burglar) · [Agent context harness](https://github.com/risingpresage/pi-sieve)
