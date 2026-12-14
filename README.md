# Saylee Bharsakle

**I make LLM inference fast and correct**, in two places: the routing and serving layer on Kubernetes, and small models on local machines (Apple Silicon, llama.cpp Metal, MLX). I find what breaks or what is slow, measure it, and land the fix in the project that owns it.

**34 merged upstream** · vLLM AIBrix 12 · llm-d-router 11 · Flux 4 · kueue 3 · kgateway 2 · llm-d 1 · Volcano 1

[![Merged PRs](https://img.shields.io/badge/merged_upstream-34-2ea44f)](https://github.com/search?q=author%3Asaylee21+is%3Apr+is%3Amerged+-user%3Asaylee21&type=pullrequests) [![Open to work](https://img.shields.io/badge/open_to-inference_roles-257de0)](https://x.com/say_lee_x) [![X](https://img.shields.io/badge/X-@say__lee__x-191919?logo=x)](https://x.com/say_lee_x)

Writing about inference and serving internals at [@say_lee_x](https://x.com/say_lee_x).

---

## New: measured inference on a base M1

[**m1-inference-lab**](https://github.com/saylee21/m1-inference-lab): every number from a run on my 8-core-GPU M1, raw data included, limits stated.

<table>
<tr>
<td width="50%"><a href="https://github.com/saylee21/m1-inference-lab/tree/main/bonsai-vs-qwen3"><img src="assets/bonsai-speed-vs-accuracy.png" alt="Ternary Bonsai vs Qwen3: speed vs accuracy"></a></td>
<td width="50%"><a href="https://github.com/saylee21/m1-inference-lab/tree/main/attention-on-m1"><img src="assets/attention-kv-quant.png" alt="KV cache quantization by attention layout"></a></td>
</tr>
<tr>
<td><b>Ternary Bonsai 1.7B vs Qwen3 1.7B.</b> Bonsai decodes 1.4x faster than Qwen3 4-bit from a file 2.3x smaller, but loses 7.6 points on GSM8K (p = 0.025). lm-eval's strict grader ranked the three models backwards.</td>
<td><b>Five attention layouts.</b> A smaller KV cache only helps when the kernel is memory bound. MLA is slower than GQA at every context, and a q4_0 cache makes it 6x slower. I traced it to repeated dequantization in the Metal kernel.</td>
</tr>
</table>

Upstream from this work: [llama.cpp#33870](https://github.com/ggml-org/llama.cpp/issues/33870), M1-specific Metal matmul thresholds (Q8_0 +10% at the crossover).

---

## Open now

| Project | What | Status |
|---|---|---|
| vLLM AIBrix | [RFC #3866](https://github.com/vllm-project/aibrix/issues/3866): KV event sync cleanup stalls prefix-cache routing for 0.2 to 0.4 s at about 1M blocks | proposed, prototype ready |
| NVIDIA Dynamo | [#829](https://github.com/ai-dynamo/frontend-crates/issues/829): tool-call parsers take quadratic time while a parameter streams, 1.9 s down to 1.7 ms on 128 KB | proposed, fix ready |
| NVIDIA Dynamo | [#20765](https://github.com/ai-dynamo/dynamo/issues/20765): the frontend keeps routing on stale Kubernetes discovery while `/health` says 200 | proposed |
| NVIDIA Dynamo | [#20774](https://github.com/ai-dynamo/dynamo/pull/20774): clippy and three tests pass on macOS | PR open |
| llama.cpp | [#33870](https://github.com/ggml-org/llama.cpp/issues/33870): tune the few-row Metal MMA thresholds per GPU family | awaiting maintainers |

---

## Owned feature in vLLM AIBrix: stale discovery

A gateway replica that loses its connection to the Kubernetes API server keeps routing on its last pod list, including pods that no longer exist. Its health stays green, and at the default log level nothing is logged.

I reproduced it, traced why nothing notices (client-go retries the watch silently), and proposed a two-part design: first detect it and export it as metrics, then take a stale replica out of rotation without letting an API server outage drain every replica at once.

- Design: [aibrix#3552](https://github.com/vllm-project/aibrix/issues/3552), accepted by the maintainers and assigned to me.
- Part 1, detection and metrics: **merged** as [#3555](https://github.com/vllm-project/aibrix/pull/3555), with [#3602](https://github.com/vllm-project/aibrix/pull/3602) (watch progress age), [#3569](https://github.com/vllm-project/aibrix/pull/3569) (metadata-only list for the consistency check) and [#3607](https://github.com/vllm-project/aibrix/pull/3607) (envtest on Kubernetes 1.31 in CI). Unit tests, an envtest integration test that cuts one replica off, and an end-to-end run of the real gateway binary.
- Part 2, readiness that follows staleness, with a peer guard: built and tested on kind, waiting on the maintainers.

---

## Best work

### One routing decision was sending 5,006 Redis commands. Now it sends 17.

[aibrix#3467](https://github.com/vllm-project/aibrix/pull/3467). The in-flight saturation filter read every ready pod before the strategy had picked candidates. At 5,000 ready pods that is 5,006 Redis commands per decision, at exactly the load where Redis is hottest.

Reordering the pipeline makes all three stages read one snapshot, so the read stays O(K). Measured on real Redis 8.10.3 over 5,000 pods: 5,006 commands down to 17. [aibrix#3466](https://github.com/vllm-project/aibrix/pull/3466) pins that count as a test.

### Two models were sharing one prefix cache

[llm-d-router#3378](https://github.com/llm-d/llm-d-router/pull/3378). Two models whose name and cache salt concatenate to the same bytes got the same block hash seed, so their prefix caches collided. Fixed by length-prefixing each field.

### A conformance suite for OpenAI-compatible gateways

[openai-gateway-conformance](https://github.com/saylee21/openai-gateway-conformance). It tests the promises a client depends on, not just whether the JSON parses: a cut answer says `length`, usage adds up, request ids survive the hop, a stream has exactly one finish event, and a buffering proxy cannot fake a fast first token.

20 of 20 tests pass against a contract-correct mock, and 11 of 11 injected faults are caught. LiteLLM 1.108.0 passes 16 of 20. Every run is published as a report.

<details>
<summary><b>More correctness fixes</b></summary>

- [llm-d-router#3950](https://github.com/llm-d/llm-d-router/pull/3950): requests shed by the probabilistic admitter were recorded as failures instead of rejections, which quietly poisoned the outcome metric.
- [llm-d-router#3944](https://github.com/llm-d/llm-d-router/pull/3944): a flow aged from its first connection instead of its last, so long-lived clients were timed out early.
- [volcano#6205](https://github.com/volcano-sh/volcano/pull/6205): rolling back an eviction re-ran the allocate handlers and left a victim pod restored but inconsistent in the predicates node info.
- [kgateway#14987](https://github.com/kgateway-dev/kgateway/pull/14987): the chart baked `GOMAXPROCS` from the CPU limit at container start, so an in-place limit change left the process sized for the old machine.
- [fluxcd/pkg#1382](https://github.com/fluxcd/pkg/pull/1382), with [flux2#6124](https://github.com/fluxcd/flux2/pull/6124), [go-git-providers#331](https://github.com/fluxcd/go-git-providers/pull/331) and [image-automation-controller#1125](https://github.com/fluxcd/image-automation-controller/pull/1125): run `go fix` across every module as part of `make test`, so a stale rewrite fails the dirty check instead of accumulating. 125 Go files across 30 modules.

</details>

<details>
<summary><b>The problem I keep coming back to: a new replica that gets no traffic</b></summary>

You run two replicas behind a router. You scale to three. The new pod sits at zero requests.

It is not a bug in the scaler. The router sends each request to the replica that already holds that prompt's KV cache, and the new pod holds nothing. Measured on a two replica llm-d deployment: 18 of 18 requests went to the warm replica when the prompt shared a cached prefix, and 8 of 8 when no cache existed anywhere.

That is right for latency and wrong for capacity. Making it visible: publish-side metrics landed upstream as [#4180](https://github.com/llm-d/llm-d-router/pull/4180). I had written the same three metrics, found that PR four days older than mine, and closed mine instead of competing for it. Making it fixable: a design issue arguing that joining, draining, and leaving endpoints are states, not a boolean ([#4308](https://github.com/llm-d/llm-d-router/issues/4308)).

</details>

<details>
<summary><b>All 34 merged pull requests</b></summary>

**[llm-d-router](https://github.com/llm-d/llm-d-router) (11):** [#3378](https://github.com/llm-d/llm-d-router/pull/3378), [#3950](https://github.com/llm-d/llm-d-router/pull/3950), [#3944](https://github.com/llm-d/llm-d-router/pull/3944), [chart ConfigMap name scoped to the release](https://github.com/llm-d/llm-d-router/pull/4014), [token producer backend selected explicitly](https://github.com/llm-d/llm-d-router/pull/3688), [abandoned enqueue cancelled](https://github.com/llm-d/llm-d-router/pull/3674), [default EPP config asserted](https://github.com/llm-d/llm-d-router/pull/3673), [utilization filter covered under prefix affinity](https://github.com/llm-d/llm-d-router/pull/3672), [per request producer state released on early return](https://github.com/llm-d/llm-d-router/pull/3484), [SGLang model name read and rewritten](https://github.com/llm-d/llm-d-router/pull/3375), [explicit zero cache read kept in Anthropic usage](https://github.com/llm-d/llm-d-router/pull/3803)

**[vLLM AIBrix](https://github.com/vllm-project/aibrix) (12):** [stale discovery detected and exported as metrics](https://github.com/vllm-project/aibrix/pull/3555), [Pod watch progress age exported](https://github.com/vllm-project/aibrix/pull/3602), [metadata-only list for the model-list consistency check](https://github.com/vllm-project/aibrix/pull/3569), [envtest tests run on Kubernetes 1.31](https://github.com/vllm-project/aibrix/pull/3607), [#3467](https://github.com/vllm-project/aibrix/pull/3467), [#3466](https://github.com/vllm-project/aibrix/pull/3466), [TPOT histogram divided by its count](https://github.com/vllm-project/aibrix/pull/3332), [audio speech requests routed through the gateway](https://github.com/vllm-project/aibrix/pull/3024), [timezone dependent job expiry test de-flaked](https://github.com/vllm-project/aibrix/pull/3000), [non ASCII filenames in Files API downloads](https://github.com/vllm-project/aibrix/pull/2979), [read size limit enforced on bytes actually read](https://github.com/vllm-project/aibrix/pull/2977), [job restore after a metadata crash de-flaked](https://github.com/vllm-project/aibrix/pull/2959)

**[Flux](https://github.com/fluxcd) (4):** the `go fix` change in pkg, flux2, go-git-providers and image-automation-controller

**[kueue](https://github.com/kubernetes-sigs/kueue) (3):** [every unhealthy node dropped by the new TAS assignment](https://github.com/kubernetes-sigs/kueue/pull/18118), [Workload update log keys spelled out](https://github.com/kubernetes-sigs/kueue/pull/17782), [ProvisioningRequest retry loop documented](https://github.com/kubernetes-sigs/kueue/pull/17641)

**[kgateway](https://github.com/kgateway-dev/kgateway) (2):** [leader election durations configurable](https://github.com/kgateway-dev/kgateway/pull/14828), [#14987](https://github.com/kgateway-dev/kgateway/pull/14987)

**[llm-d](https://github.com/llm-d/llm-d) (1):** [model weights cached per node with a reusable component](https://github.com/llm-d/llm-d/pull/2869)

**[Volcano](https://github.com/volcano-sh/volcano) (1):** [#6205](https://github.com/volcano-sh/volcano/pull/6205)

</details>

---

## How I work

- **Reproduce before fixing.** A failing test or a minimal script first, so the fix has something to prove.
- **Measure, do not estimate.** The Redis number above is from thousands of decisions on real Redis, not from reading the code.
- **Send it upstream.** Every fix lives in the project that owns the bug, reviewed by that project's maintainers.
- **Write down what a result does not prove.** Numbers without limits get quoted as guarantees.

Also: [m1-inference-lab](https://github.com/saylee21/m1-inference-lab), measured local inference on a base M1 with raw data. [inference-infra-from-zero](https://github.com/saylee21/inference-infra-from-zero), public textbooks for learning inference infrastructure by building and measuring (CC BY 4.0).
