# Acceptance and falsification tests

These tests evaluate whether an artifact is a plausible rendering of the idea. They do not require any particular interface, algorithm, rating scale, storage model, or software stack.

## Core fidelity

- [ ] A priority can be represented independently of a candidate, party, bill, or prescribed solution.
- [ ] The same priority model can be reused in more than one decision context.
- [ ] The artifact distinguishes personal importance from evidence about an available choice.
- [ ] The available choices and applicable decision method are explicit and inspectable.
- [ ] Material relationships between priorities and choices can carry reasons, evidence, provenance, and uncertainty.
- [ ] Missing information is not silently converted into a neutral or conflicting assessment.
- [ ] The same accepted inputs reproduce the same derived result.
- [ ] The artifact distinguishes a derived draft from a human confirmation or override.
- [ ] A peer can inspect the reasoning chain and create an independent changed descendant.
- [ ] Automated or assistant-proposed work remains attributable and subject to human review.

## Explanation tests

- [ ] An author can identify the priorities that materially influenced a guide.
- [ ] A peer can trace a substantive choice assessment to its reason and evidence state.
- [ ] A peer can see when uncertainty or incomplete coverage limits a conclusion.
- [ ] A peer can explain how the governing decision method changed the usable output.
- [ ] If one declared input changes, the descendant exposes the resulting downstream difference or explicitly shows that there was none.

## Omission checks

For each rendering, reviewers should ask:

- Which actor is responsible for each accepted claim?
- Which information layer, if any, has been collapsed into another?
- Which available choice, material priority relationship, or uncertainty state is easy to omit?
- What becomes stale when a priority, choice set, decision rule, or source changes?
- Can a persuasive presentation hide low evidence coverage?
- Can a shared artifact be mistaken for consensus or mutate beneath a peer?
- Can automated work enter the accepted record without visible human review?
- Can sensitive preference data leave the author's control unexpectedly?

## Comparison alternatives

A reviewer should compare the rendering against at least these simpler alternatives:

1. a manually written voter guide;
2. a preference survey with no evidence mapping;
3. an AI-generated recommendation with citations but no durable personal model; and
4. a shared spreadsheet or group profile.

The rendering earns its additional complexity only if it improves inspectability, reuse, uncertainty handling, decision-method fidelity, or independent peer adaptation in a way the simpler alternative does not.

## Falsification cases

The rendering is not faithful if any of the following is intrinsic to its intended operation:

- It treats a political label as a sufficient substitute for concrete desired outcomes.
- It makes an unevidenced recommendation appear fully evidenced.
- It treats unknown as zero, neutral, or support.
- It changes derived results nondeterministically without declaring an additional input.
- It ignores the actual method through which the decision must be expressed.
- It presents an assistant's proposal as accepted human judgment without review.
- It prevents a peer from inspecting or independently changing the reasoning chain.
- It treats one author's guide as the canonical preference of a group.
- It requires disclosure of private implementation work even though the conceptual relationships can be rendered without it.

## Stopping rules

- If completing the evidence model routinely costs more than the decision warrants, simplify the interaction before removing uncertainty or provenance.
- If incomplete guides appear complete, stop release work until the missingness is made conspicuous.
- If users cannot explain why a changed input changed the result, stop adding recommendation features and repair the explanatory path.
- If AI-assisted work cannot be distinguished from accepted human work, disable that path until provenance and review are restored.
- If sharing creates a de facto mutable group profile, replace it with immutable publication and independent fork semantics.
- If historical renderings cannot be distinguished after the idea or product changes, stop reusing moving identifiers and bind new publications to exact states.

## Verification evidence

A fidelity reviewer may use:

- a walkthrough of a complete author-to-peer loop;
- exported or printed guide artifacts;
- a deterministic replay from declared inputs;
- a before/after peer fork showing a single changed input;
- provenance and uncertainty inspection;
- tests demonstrating stale-input invalidation; and
- an archived rendering manifest that identifies the exact reviewed build.

Passing these tests means the rendering materially represents this idea state. It does not mean the reviewer endorses the idea, agrees with a political conclusion, believes every cited claim, or considers the rendering complete or high quality.
