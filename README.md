## NeoMundi Labs

**Measure and verify AI behavior in production.**

NeoMundi builds runtime measurement for LLM and agent systems. The question we work on is narrow and practical: when a number comes back from a model call, a gateway or an evaluator, can you tell where it came from, and would it survive someone checking it?

### Start here

**→ [github.com/neomundi-io](https://github.com/neomundi-io)** — the organisation. Everything below lives there.

### Integrate with the stack you already run

**[neomundi-integrations](https://github.com/neomundi-io/neomundi-integrations)** — one measurement API, seven hosts, one package each. Each integration keeps what its host already does well and adds measurement around the model call. The [catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) states, per integration, what it does and what it does not.

| Host | Package | Version |
|---|---|---|
| [LiteLLM](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/litellm) | `pip install litellm-neomundi` | 0.1.0 |
| [LangChain](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/langchain) | `pip install langchain-neomundi` | 0.2.0 |
| [MLflow](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/mlflow) | `pip install mlflow-neomundi` | 0.1.0 |
| [Langfuse](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/langfuse) | `pip install langfuse-neomundi` | 0.1.0 |
| [OpenTelemetry](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/otel) | `pip install otel-neomundi` | 0.1.0 |
| [OpenAI Agents SDK](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/openai-agents) | `pip install openai-agents-neomundi` | 0.1.0 |
| [Microsoft Agent Framework](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/agent-framework) | `pip install agent-framework-neomundi` | 0.1.0 |

Every integration carries an evidence level that is **calculated from what the repository actually contains**, not declared. All seven are currently `E2`, which the library defines as offline tests plus real execution against production. `E3`, independent reproduction, is a separate claim and none of them makes it.

### What we contribute upstream

We measure a behaviour, we say where the number came from, and we say what the measurement does not establish. When that produces something a project can use, we take it to that project's own thread, in that project's own style, and we say which organisation we work for.

Three rules we hold ourselves to, and which you can check against anything we post:

- a figure that cannot be verified is marked unverified, never assumed,
- a limit travels next to the capability it limits, in the same paragraph,
- if the point has already been made in the thread, we do not make it again.

We also publish the checks themselves when they are small enough to run. A reader who can reproduce a finding in thirty seconds does not have to trust us, and that is the preferred outcome.

### See it run

Twelve demonstrations are published on the site, each in English, French and Spanish. The one closest to this work:

**[neomundi.io/demo-12](https://neomundi.io/demo-12)** — *LiteLLM × NeoMundi: can you verify your AI telemetry data?* It walks through token-count provenance on a gateway, links the sources it draws on, and carries its own section on what it does not establish.

Eleven others cover measuring an agent in action, proving what an agent did, verifying an execution against its receipt, detecting an error in a receipt, and what evidence can actually establish. They live at `neomundi.io/demo-2` through `neomundi.io/demo-12`.

### Read the specifications

- [neomundi-metric-contract](https://github.com/neomundi-io/neomundi-metric-contract) — what each measured signal means, and how to read it consistently over time. Start here
- [neomundi-python-sdk](https://github.com/neomundi-io/neomundi-python-sdk) — the official Python SDK, over REST or the SSE generation proxy
- [neomundi-station-public](https://github.com/neomundi-io/neomundi-station-public) — reproduce and compare how a model behaved under controlled conditions
- [neomundi-evidence-gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) — turn observations into independently checkable evidence
- [neomundi-measurement-mcp](https://github.com/neomundi-io/neomundi-measurement-mcp) — measure executions from an agent or assistant over MCP

### Where to go next

| If you want to | Go to |
|---|---|
| see a measurement before installing anything | [neomundi.io/demo-12](https://neomundi.io/demo-12) |
| add measurement to a stack you already run | [neomundi-integrations](https://github.com/neomundi-io/neomundi-integrations) |
| understand what a signal means | [neomundi-metric-contract](https://github.com/neomundi-io/neomundi-metric-contract) |
| install the client directly | `pip install neomundi` |
| check an observation without an account | [neomundi-evidence-gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) |
| everything else | [github.com/neomundi-io](https://github.com/neomundi-io) |

[neomundi.io](https://neomundi.io)
