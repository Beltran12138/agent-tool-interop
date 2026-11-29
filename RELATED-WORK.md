# Related Work & Positioning

This project did not invent the observation that agent tool interfaces vary by vendor — it
gives that observation a **concrete taxonomy and a drivability criterion** for the specific
case of coding-agent CLIs. This note places the work on the map of existing agent-
interoperability and harness-engineering literature, and states honestly what it does and
does **not** add.

The one-line position: **tool-exposure schema is the layer that decides whether a
third-party backend can drive an agent's tools — and it is a *precondition* that the
surrounding literature either standardizes away (MCP/A2A) or assumes given (NLAH),
rather than studies as an empirical property of shipped agent CLIs.**

## 1. The interoperability landscape

Agent interoperability is usually discussed along two axes. This work isolates a third.

| Axis | What it standardizes | Representative framing |
|---|---|---|
| Agent ↔ external tools/resources | How an LLM discovers and calls capabilities outside itself | **MCP** — Model Context Protocol |
| Agent ↔ agent | How two independently-built agents talk and delegate | **A2A** — Agent2Agent, `Agent Card` as capability identity |
| Client/editor ↔ agent | How an editor opens a session, streams updates, and **approves** an agent's tool calls | **ACP** — Agent Client Protocol |
| **Backend ↔ the agent's own tools** *(this work)* | **Whether a given inference backend can emit a `tool_call` the agent actually executes** | Family A / Family B taxonomy + drivability criterion |

**MCP** (*Agentic Design Patterns*, Ch. 10) draws exactly the distinction this project
depends on. It contrasts **tool function calling** — *"Proprietary and vendor-specific. The
format and implementation differ across LLM providers"* — against MCP as *"an open,
standardized protocol, promoting interoperability between different LLMs and tools."*
Our Family A vs Family B split is the coding-agent-CLI-level consequence of precisely
that "proprietary and vendor-specific" reality: Family A ships a standard function-tool
schema any backend can emit against; Family B wraps its tools in a private RPC/Protobuf
transport, so only its own backend can drive them. MCP is the *prescription*
(standardize the interface); this work is the *diagnosis* (measure which shipped CLIs are
already drivable, and by what).

**A2A** (*Agentic Design Patterns*, Ch. 15) standardizes agent-to-agent interaction via an
`Agent Card` (a JSON capability/identity descriptor) and treats a remote agent as an
*"opaque"* HTTP endpoint whose internals the client need not understand. That opacity is
the same property that makes a Family B agent undrivable from a standard backend — but
A2A operates one level up (agent ↔ agent), whereas this work operates at backend ↔
one agent's tool loop. The two are complementary, not overlapping.

> Source: *Agentic Design Patterns* (Antonio Gulli, Google), Ch. 10 (MCP) and Ch. 15
> (Inter-Agent Communication / A2A). Cited as a consensus framing anchor, not a claim
> of novelty by that text. MCP's published specification is date-versioned; the current
> revision at the time of writing is `2026-07-28`.

## 2. ACP — the nearest neighbour, and why it is a different axis

**ACP** (Agent Client Protocol, `zed-industries/agent-client-protocol`, Apache-2.0)
"standardizes communication between code editors/IDEs and coding agents," over JSON-RPC 2.0.
It has been adopted well beyond its origin: JetBrains IDEs, Neovim (`avante.nvim`) and Zed all
drive agents through it, and the agents reachable this way include ones this taxonomy
classifies as **Family B**.

That makes ACP the strongest test the Family A/B distinction has faced. **The distinction
survives — but the reason is specific, and stating it precisely matters more than the
conclusion.**

ACP standardizes the **client** boundary: session lifecycle, streamed updates, and tool-call
**approval**. It does not standardize the **backend** boundary. Taking Cursor CLI's ACP mode
as a worked example (`agent acp`, newline-delimited JSON-RPC over stdio):

- The client's `initialize` advertises `clientCapabilities` covering `fs`
  (`readTextFile` / `writeTextFile`) and `terminal` — **filesystem and terminal, not
  inference**. There is no field through which a client supplies a model or an inference
  endpoint.
- `authenticate` takes `methodId: "cursor_login"`. Credentials are the vendor's own
  (`CURSOR_API_KEY` / `CURSOR_AUTH_TOKEN`), against the vendor's own endpoint.
- The client meets tool calls only at the *approval* boundary — `session/request_permission`,
  answered `allow-once` / `allow-always` / `reject-once`. The client **observes and gates**
  tool calls; it never **emits** one.
- Tellingly, the `cursor/task` extension carries an optional `model` field, sent as a
  fire-and-forget notification. Model identity is **reported** to the client, not **selected**
  by it.

Zed's own documentation states the division plainly: an External Agent "owns its own runtime,
auth, model selection, tools, and native configuration," and model/provider configuration is
"usually owned by the External Agent."

So, under ACP: **any editor can drive the agent; still only the vendor's backend can drive the
agent's tools.** ACP relocates the opacity rather than removing it, and the boundary it leaves
closed is precisely the one this project measures.

Two amendments this project owes ACP:

1. **The "proprietary and opaque" framing must be narrowed.** A Family B agent's session and
   permission surface is now open, documented and JSON-RPC. `analysis/01` should be read as
   scoped to the *backend* boundary alone; it is no longer a claim about the agent as a whole.
2. **A new data point, pointing the other way.** An open protocol does not end vendor-private
   surface: Cursor layers five `cursor/*` extension methods on top of ACP, two of them
   *blocking* (`cursor/ask_question`, `cursor/create_plan`) — "if your client does not answer
   permission requests, tool execution can block." A client that ignores them stalls the
   agent. Vendor-specific behaviour reappears **as extensions above the standard** — the same
   shape as Family B's RPC wrapping, one layer up. Standardization moves the interop question;
   it does not retire it.

> ⚠️ **Naming collision.** Three unrelated protocols ship as "ACP": the Agent **Client**
> Protocol (this section), IBM/BeeAI's Agent **Communication** Protocol (folded into A2A under
> the Linux Foundation and wound down), and the Agentic **Commerce** Protocol (OpenAI/Stripe).
> This document always means the first.
>
> Sources: `agentclientprotocol.com` (scope), `zed.dev/docs/ai/external-agents` (ownership
> split), `cursor.com/docs/cli/acp` (the ACP-mode details quoted above), and the protocol
> repository's own metadata. All read first-hand.

## 3. Empirical corroboration from the model side (Qwen3-Coder-Next)

This project argues drivability is a property of the agent's tool-exposure schema. A frontier
model report arrives at the same fragmentation from the opposite end — the model's — and is
worth citing precisely because it was not written to support this thesis.

The **Qwen3-Coder-Next Technical Report** (arXiv:2603.00729) names the phenomenon directly:

> "Many existing models are trained with a single tool chat template, which often leads to
> overfitting to specific output structures and reduced robustness when deployed under unseen
> tool-calling formats."

and attributes it to shipped scaffolds — Cline, Qoder, OpenCode, Claude Code and KiloCode are
named as "adopting customized prompt templates together with distinct function-calling and MCP
interaction formats." Its appendix enumerates **21 distinct tool chat templates** used in
training, and it reports scaffold-to-scaffold generalization as a headline result.

Two things follow, and they cut in opposite directions:

- **Against this project's novelty:** the *existence* of tool-schema fragmentation is
  established by a party with far more data than this repository has. Analysis 01's
  contribution is the **drivability criterion** built on top of it, not the observation itself.
- **In this project's favour, and this is the open slot:** Qwen's *published* evaluation code
  (`qwencoder-eval/tool_calling_eval`) wraps **τ-bench and BFCL-v3** and invokes them with a
  single `--agent-strategy tool-calling` against an OpenAI-compatible endpoint. That measures
  *whether a model can call functions*. It does **not** hold a task fixed and vary the
  tool-call schema. The 21 templates appear as a training-side inventory, not as a released
  portability benchmark.

**Schema portability — same task, same backend, differing only in how tools are exposed —
therefore remains unmeasured in public.** That is the natural v1 of `SPEC.md` §6's deferred
conformance suite.

> Confidence note: the quotations are read first-hand from the paper's full text; the
> evaluation-code claim is read first-hand from the repository tree and the runner scripts.
> "Unmeasured in public" is a negative result from a bounded search — absence of evidence, and
> stated as such.

## 4. Natural-Language Agent Harnesses (NLAH) — the portability precondition

**NLAH** (Pan et al., Tsinghua SIGS, arXiv:2603.25723) asks whether the *high-level control
logic of a harness* — contracts, roles, stage structure, adapters, state semantics, failure
taxonomy — can be externalized as a portable, executable natural-language object and run
under a shared runtime (the Intelligent Harness Runtime, IHR).

This is a **different question** from ours, and the relationship is best stated precisely
rather than as "nearest neighbor":

- NLAH's framework diagram places the **backend / tool interface / agent calls** as a
  *given substrate* of the runtime — a layer the portable harness is executed *on top of*.
- **This work is a magnifying glass on exactly that assumed-given layer.** Portable harness
  text is necessary but not sufficient: if the target runtime's agent is Family B, a
  third-party backend cannot emit a `tool_call` its loop recognizes, and the portable
  harness has nothing to stand on. Tool-exposure drivability is therefore a **precondition**
  of the NLAH portability story, not a competitor to it.

Notably, NLAH's own *Limitations* section concedes this blind spot:

> "some harness mechanisms cannot be recovered faithfully from text, especially when
> they rely on hidden service-side state, **proprietary schedulers**, or training-induced
> behaviors not observable from released artifacts."

A Family B RPC-wrapped tool loop *is* such a proprietary scheduler. This project studies
the boundary NLAH explicitly brackets out.

> Source: NLAH, arXiv:2603.25723 — §2.3 (harness components), Fig. 2 (framework
> overview), and §Limitations.

## 5. Model–harness fit at the outcome level (Finding the Right Fit)

**Finding the Right Fit** (Li et al., NTU, arXiv:2610.00917) evaluates 66 model–harness
configurations: OpenHands, DeepSeek Harness, PI and openJiuwen, each with five models, plus Codex–GPT
and Claude Code–Claude, on TUA-Bench, ALE-CLI and Terminal-Bench 4. It releases all 6,204 scored
trajectories. Its conclusion is that the model, the harness and the task should be evaluated
together.

It reaches this project's headline from the other side, and it does so at a scale this repository
cannot match:

| | Finding the Right Fit | this project |
|---|---|---|
| unit compared | a whole harness: tools, prompts, context policy, retries, timeouts, turn limits | one exposure-form variable, everything else held fixed |
| design | observational cross of configurations; one run per task | within-subject manipulation; pre-registered dependent variable |
| level | task outcome | protocol: was a valid call emitted, and in which state did it fail |
| strength | breadth: 5 models, 3 benchmarks, real harnesses | attribution: which component caused the difference |

The paper is explicit about the boundary: *"the observed differences do not isolate the causal
effect of any single component, and run-to-run variance is not measured"* (§Limitations). That
sentence is where this project's work starts.

A secondary analysis of its released trajectories ([`docs/OPEN-CODING-02-right-fit.md`](docs/OPEN-CODING-02-right-fit.md))
finds three things that bear on this project:

- **The strongest model × harness interaction in the dataset is a tool-schema interaction.**
  Kimi K3 under OpenHands has 48 argument rejections per 1,000 calls. The other 19 model–harness
  pairs have 0.5–4.1. Almost all of them are conditionally-required arguments omitted from a
  single multiplexed `file_editor` tool. The arguments arrive as valid JSON, and the same
  first-party provider serves the other harnesses. This is exposure form × backend, observed in
  the wild, and it is the next slice to isolate.
  *Correction, 2026-10-04:* the isolation was run (Slice 0.5), and the decomposition alone does
  not reproduce it. K3 omitted 0 of 24 `create` arguments under a multiplexed tool. It is a
  harness interaction whose component is unidentified. Candidates and the next design are in
  [`bench/FINDINGS-SLICE0.5.md`](bench/FINDINGS-SLICE0.5.md).
  *Second correction, 2026-10-04:* replaying the exact Right Fit conversations on first-party K3
  does not reproduce it either (0/13, [`bench/FINDINGS-SLICE0.8.md`](bench/FINDINGS-SLICE0.8.md)).
  It is a behaviour of one serving path at one point in time, not of the harness.
- **Most "best harness" rankings are inside task-sampling noise.** In 13 of 15 benchmark × model
  cells the winner cannot be separated from the runner-up. The headline rank reversal (Claude
  under OpenHands against PI) is real.
- **Transport failures are scored as harness failures,** including failures from providers the
  study configuration excludes. Against PI on Terminal-Bench 4, this accounts for two thirds of
  Kimi's openJiuwen lead.

> Source: arXiv:2610.00917v1, read first-hand (abstract, §5.1, §Limitations); dataset and code
> read first-hand at the commits named in the open-coding document.

## 5b. The output contract at benchmark scale (Claw-SWE-Bench)

**Claw-SWE-Bench** (Zheng et al., TokenRhythm / Infinigence AI and others, arXiv:2606.12344)
puts general-purpose "claw" harnesses (OpenClaw, Hermes Agent, nanobot, ZeroClaw, GenericAgent,
DeepSeek Harness and a Meta-Harness variant) on 350 SWE-bench-style issues in eight languages,
behind one shared adapter. Its adapter diagnostic is the closest published measurement to this
project's premise that the interface layer gates what a capable model is observed to do:

- With the same GLM 5.1 backbone, a **bare** adapter (the model writes a unified diff in its final
  reply) resolves **19.3%**, with **69.1%** of patches failing to apply. A **full** adapter (the
  model edits files through tools, the runner exports the patch from Git state) resolves
  **71.2%**, with apply failures below 1.5% (v2, Table 1, means over three runs).
- With the model held fixed, the seven harnesses spread by up to **24.3 points** (Qwen 3.6-flash).
  On the strongest model in the grid, DeepSeek-V4.1-Flash, the spread is 10.2 points, and 5.6
  points without GenericAgent.

How it relates to this project:

- **Different boundary.** Its adapter fixes the *output* contract between agent and scorer. This
  project measures the *tool-exposure* contract between agent and backend. The two results have
  the same shape, though: in both, an interface mismatch alone can make a working model look
  incapable.
- **Not a component isolation.** v1 says the bare-vs-full comparison *"should not be
  interpreted as a single-component ablation"* (Experimental Setup, "Adapter diagnostic"; the
  sentence is not in v2, but the design is unchanged). Like Finding the Right Fit (§5), it
  compares bundles, and this project's within-subject slices complement it.
- **Single-run rankings move.** v1 (2026-06-10) reported single runs, with OpenClaw first on GLM
  5.1 (73.4%). v2 (2026-09-28) reports three-run means, and Hermes Agent is first on all three
  models (GLM 5.1: Hermes 73.1%, OpenClaw 71.2%). This matches the §5 finding that most
  "best harness" rankings sit inside sampling noise.

> Source: arXiv:2606.12344 v1 and v2, read first-hand (v1 Experimental Setup; v2 §4.3, §5, §6.1–6.4, Tables 1–2,
> Limitations).

## 6. Harness-as-program and harness synthesis (adjacent, orthogonal)

A line of work treats prompts/harnesses as programmable or synthesizable objects:
prompts-as-programs and promptware engineering (Liang et al. 2025; Chen et al. 2026),
declarative LM pipelines (DSPy, Khattab et al. 2024), and automatic harness synthesis
(**AutoHarness**, Lou et al. 2026, which *generates* code harnesses as an optimization
target). This project is orthogonal to all of them: it neither programs the call pipeline nor
synthesizes a harness. It **classifies an existing property** of shipped agent CLIs — the
schema by which they expose tools — and derives a drivability criterion from it. A synthesized
or programmed harness still inherits its target CLI's Family A/B status.

## 7. What this work does *not* claim

- **Not** that Family B agents are "broken" — they work with their own backend; they are
  simply not drivable by an arbitrary standard backend without a protocol bridge.
- **Not** that Family B agents are closed *in general*. Since ACP, several expose an open,
  documented session and permission surface. The closure this project measures is at the
  backend boundary only (§2).
- **Not** a competitor to ACP, and not a claim that ACP failed at something. ACP standardizes
  a different boundary and standardizes it well; the backend boundary is simply outside its
  scope.
- **Not** the discovery of tool-schema fragmentation, which is independently documented from
  the model-training side with more data (§3). The contribution is the drivability criterion
  and the matrix, not the observation.
- **Not** a novel protocol. MCP/A2A already prescribe standardized interfaces; this work
  measures the *current* landscape of shipped CLIs, most of which predate or ignore those
  standards for their internal tool loop.
- **Not** a superset or subset of NLAH. It is the precondition layer NLAH assumes given.
- **Not** a harness ranking, and not a competitor to Finding the Right Fit (§5) or
  Claw-SWE-Bench (§5b). Those works compare whole configurations, and this one isolates
  components inside them.
- **Not** evidence for in-band contamination. The Slice 0.3/0.4 claim that payload data leaks
  into the control channel was retracted on 2026-09-25. Nothing in §5 or its secondary analysis
  bears on it.
- **Not** a completed wire protocol or conformance suite — see [`SPEC.md`](SPEC.md) §6–7.

---

*Sources are cited inline. NLAH, Qwen3-Coder-Next and Finding the Right Fit claims are drawn
from the arXiv papers read first-hand; ACP claims from the protocol, editor and vendor documentation read
first-hand; Agentic Design Patterns framing is quoted from Ch. 10 / Ch. 15. All other
statements are this project's own analysis (see
[`analysis/01-function-vs-rpc-wrapping.md`](analysis/01-function-vs-rpc-wrapping.md)).*
