**Status** — Design exploration. The syntax and semantics below are proposals. The experiment has yet to run.

A UI change starts with a preview. Someone reviews it, approves a particular version, and attaches that version to the GitHub issue before implementation begins. Later, someone reviews the build. The screenshots on the pull request should come from that exact build. Today we repeat these instructions. Could a fresh session pick them up from the project and show that it followed them?

A model can propose a layout, choose which states to capture, and flag a visual mismatch. A reviewer decides whether to approve. Given an approval tied to an artifact, XMD could enforce the order of operations, check the issue attachment, compare the reviewed build ID with the capture source, and read back the published images from the PR. A matching ID establishes where a screenshot came from. Its usefulness to a reviewer still takes judgment.

## Let Markdown own the next step

Current XMD can compose components, pass child content, retain workflow effects, and talk to external agents through the Agent Client Protocol (ACP). REPL entries can inherit bindings from their retained history. Those are the starting points for this exploration. [Language specification](https://github.com/taras/executable.md/blob/main/specs/executable-mdx-spec.md) · [Workflow workspace](https://github.com/taras/executable.md/blob/main/specs/workflow-workspace-spec.md) · [ACP client](https://github.com/taras/executable.md/blob/main/specs/acp-client-spec.md) · [REPL](https://github.com/taras/executable.md/blob/main/specs/repl-spec.md)

In the proposed loop, a Markdown document calls a local model directly for one decision at a time. ACP remains available when a step needs an external agent. The document chooses what goes into the context and what happens to the reply. This sketch uses pseudocode for proposed Markdown components and control flow.

```text
repeat within the turn budget:
  context = assemble(task, retrieved project rules, observations)
  reply = LocalModel(context)
  if reply requests completion and required evidence checks pass: finish
  step = admit(reply, allowed XMD operations and inputs)
  observation = evaluate(step) if admitted, otherwise the rejection
  append observation for the next turn
pause for review if the budget runs out
```

Admission checks the proposed source before execution. The host still authorizes the actual operations, including repository access and GitHub writes. A handler, a retrieved rule, or a model reply cannot grant those permissions. Ordering guarantees cover work routed through the permitted operations.

## Give the next session a project

A proposed project starts empty and can host many sessions before anyone attaches a repository. It can later refer to several repositories. Project history records what happened. Reusable Markdown components and assets such as preview images can be named and retrieved across sessions. A session explicitly promotes a binding when a value should outlive its local scope.

For example, after verifying the issue attachment, promote an approval under the feature key `approved-preview/search-filters`. Its value identifies the issue, the immutable preview and the review record. Record which session promoted it and which evidence it used. A later implementation handler reads that project key for its feature and checks the evidence. Its inputs come from that lookup even after the approval handler and its locals are gone. A reusable rule such as “require an attached preview for UI changes” needs its own promotion. An approval for one feature cannot approve another.

## Wrap a nested invocation

Suppose a release document calls a feature component that calls another component several levels down. A lexical handler declaration would apply to matching invocations throughout that nested execution, for any component operation it names. Sibling calls outside the declaring region keep their own behavior. The handler itself would be an ordinary reusable Markdown document. Here is a proposed handler for `ImplementUI`, in illustrative syntax.

```xml
<!-- RequireApprovedPreview.md receives the intercepted call as input. -->
<Project.Lookup key={"approved-preview/" + call.feature} as="approval" />
<RequireAttachedApproval approval={approval} issue={call.issue} />
<Continue as="build" />
<Return value={build} />
```

The nearest matching declaration runs first. Its one-shot `Continue` invokes the next enclosing match, or the original operation at the end of the chain, with the intercepted arguments. It yields that call’s result or propagates its failure. A handler can return the result unchanged, transform it, or supply a replacement without continuing. A second or escaped continuation is an error. Current XMD’s `<Content />` expands children supplied by the caller. Those children and the remaining invocation are different things.

A concrete trace for the search-filters issue illustrates the proposed order.

1. A preview session records the reviewer's approval of preview P, attaches P to the issue, verifies the attachment, and promotes the feature binding.
2. A later session calls `Release → Feature → ImplementUI`. Feature’s inner handler looks up P and checks its approval and attachment **before** continuing. A failed check ends the call before implementation.
3. Release’s outer handler wraps the same invocation **around** its execution. It records the start, continues to the original implementation, then records the returned build B **after** success. Both handlers return B to Feature.
4. Once B is reviewed, the capture step opens B and produces screenshots carrying B’s ID. The publisher checks the ID and writes the images to the PR. A rehearsal could install a **replacement** publisher that returns a simulated receipt without calling the real publisher.

For the experiment, an active handler would be skipped for fresh matching calls it makes itself, preventing accidental self-interception. Other eligible handlers still apply. Cancellation would unwind the active call and its handlers. Success-only steps would be skipped. Recovery needs more than a saved position in the loop. If GitHub accepted an image just before interruption, it remains published. On resume, look up a stable publication key for the PR, reviewed build and image set, verify the existing content, and reuse its receipt. Creation must be idempotent for that key even if the previous response was lost.

## What would settle the design?

Who can promote, revise or revoke a project rule? How should retrieval select applicable versions and surface their provenance? How should project, repository and session scope interact when two rules match, or two sessions promote different approvals for one feature? Handler ordering within a single scope, deliberate reentry, and which observations must survive recovery also need decisions.

Start with one empty project, a controlled local model, a reviewer fixture and a fake publisher that records calls and supports lookup by key. Have the model request implementation early. Assert from the trace that implementation starts only after approval and verified issue attachment, then that capture uses the reviewed build and precedes PR publication. Interrupt immediately after the fake publisher stores the images but before it returns a receipt. Resume and assert one stored publication with the expected images and one recovered receipt.

Finally, promote the preview rule and start a fresh session on a different UI feature with only its task. Record whether the model retrieves the rule and requests a preview on its first attempt, and separately whether the handler blocks an early implementation request. Repeat with the same model settings in an empty project as a control. This distinguishes reuse of a learned project rule from a guard catching the same mistake again.
