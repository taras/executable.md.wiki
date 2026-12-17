This is a journal of experiments each with it's status.

## Boundary-aware Markdown highlighting in the REPL

**Status** — Prototype verified; adoption under evaluation.

The experimental draft editor uses the existing Rust Markdown boundary tracker to decide where XMD highlighting applies. The TypeScript highlighter still recognizes tags and incomplete attributes. The experiment started at `464b18685`. [Experiment branch](https://github.com/taras/executable.md/tree/experiment/markdown-boundary-highlighting) · [Measured revision](https://github.com/taras/executable.md/commit/90c0fbe64fa9a2c12867888830cc0583bb6d95dc)

Mounted terminal tests observed identical tags rendered as XMD outside a passive fence and as literal text inside it. An unfinished attribute retained its styling. Shortening the opening fence from three tildes to two recolored the downstream tag.

### Edit latency

At 200 columns by 52 rows on Deno 2.9.7, each workload used a 1,000-line draft, 10 warmups and 40 timed edits per revision. Timing began at input dispatch and ended when a completed frame showed the edited text.

| Edit | Base median / p95 | Prototype median / p95 |
| --- | --- | --- |
| Local attribute | 10.686 / 11.777 ms | 10.452 / 11.500 ms |
| Fence opener | 10.938 / 12.091 ms | 11.025 / 12.220 ms |

The mounted tests demonstrate a correctness gain. The latency differences were small in this sequential, shared-host run. A separate assertion verified downstream color, so the timing of the first correctly recolored frame remains open.

### Before adoption

The prototype rescans the full draft on every frame and imports an internal Core helper. Reuse classification when text is unchanged, settle the Core interface, and repeat the measurement on larger drafts with alternating revision order and emulator-write timestamps for the correctly styled frame.

## Mounted REPL typing with Bombshell tty

**Status** — The tty 0.13.0 upgrade and both Freedom prototypes remain experimental. Independent review rejected the bounded measurement cache after reproducing incorrect geometry on both tty versions.

We measured the time from dispatching a character to seeing it in the composer at 200×52 on macOS arm64 with Deno 2.9.7. The small history had two rounds and the wrapping history had 52. Each run used ten warmup edits followed by thirty measured edits. Running both revision orders let us check whether a speedup survived reversing the order. [Typing benchmark method](https://github.com/taras/executable.md/blob/a3fcd7cce51d917d9e80d79e53cd848eb7974b1c/examples/repl-bench/README.md#compare-mounted-typing-latency)

| Experiment | Comparison | Result per edit |
| --- | --- | --- |
| Upgrade tty from 0.9.0 to 0.13.0 | `a3fcd7cce` → `05ba0f28b` | Median typing latency rose 0.58–0.69 ms across both workloads and run orders. CLI calls increased 3.0–3.6% across the four count workloads. |
| Replay unchanged Freedom subtrees | `05ba0f28b` → `eb7293fb7` | Bytes sent to WASM for drawing fell 76–78%. Output, caret and geometry matched full emission. Typing latency showed no consistent improvement. |
| Reuse Transcript directives before construction | `eb7293fb7` → `2e7904702` | Checking the subtree’s inputs saved 10 element builds per small-history edit and 49 per wrapping edit. Median latency rose 0.08–0.20 ms. This tested a recursive input comparison. Mutation-driven invalidation remains untested. |
| Cache repeated measurement answers | `408a16eee` on 0.9.0 and `896605a79` on 0.13.0, each against its own baseline | Average tty renders fell from 11 to 3.53 for small history and 3.80 for wrapping history. Median latency improved in every pairing, but later geometry could be wrong. |

### Where the time went

A normal edit used two persistent tty engines and made ten measurement renders followed by one drawing render. Eight measurement requests repeated the preceding edit’s inputs: three layout skeletons, the transcript selector and four header fits. On 0.13.0, profiling attributed about 4.1–4.7 ms per edit to frame preparation and 0.66–0.77 ms to drawing. The replay experiment reduced transfer on the drawing pass while leaving all ten measurement passes in place. [Upstream replay semantics](https://github.com/bombshell-dev/tty/pull/171)

### Why the faster cache failed review

The bounded cache saved 0.96–1.85 ms in median latency on 0.9.0 and 1.19–2.06 ms on 0.13.0. More than 130,000 comparisons against an engine that executed every measurement agreed in the ordinary test corpus. Two short sequences exposed the missing condition: executing a measurement can change the result of a future render.

- **Transition, both versions.** Measure A, measure B, request A again, then measure A with a width transition. Serving the third request from cache leaves B as the engine’s preceding frame. The transition returned width 30 where fresh execution returned 0. Clearing the cache at the transition was already too late.
- **Replay, 0.13.0.** A replay referring to the preceding frame returned cached width 10 where fresh execution returned 20.

Any future fitting optimization needs to preserve the sequence of engine states observable by transitions and replay. Use these sequences alongside fresh-render comparisons, resize and capacity recovery when evaluating another design. The saved count baselines were retained.

The upgrade also has a separate compatibility issue. After resizing a 400×100 engine down, the existing large-frame test renders on 0.9.0 and exceeds 0.13.0’s fixed 2,064,384-byte transfer capacity. That failure occurs before layout and is independent of measurement caching.

## Extending an XMD agent loop with a local model

**Status** — Design exploration. The first experiment is proposed.

Can a fresh session apply a project's UI review rule and verify the evidence on the issue and PR? The [design exploration](https://github.com/taras/executable.md/wiki/Extending-an-XMD-agent-loop-with-a-local-model) traces one feature through a Markdown-owned loop, project bindings and nested handlers.
