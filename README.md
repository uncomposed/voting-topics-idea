# Voting Topics: Forkable Civic Decision Guides

## Idea statement

Voting Topics is an idea for turning personal civic priorities into inspectable, reusable decision guides.

The premise is that producing a polished recommendation is becoming cheap, while understanding whose priorities it represents, what evidence supports it, how uncertainty was handled, and how another person can change it remains difficult. A trustworthy guide should therefore be a reproducible view over explicit inputs, not an answer that asks for trust by presentation alone.

The idea is not a particular application, interface, scoring formula, data format, or AI system. Those are renderings. A faithful rendering preserves the relationships and responsibilities described here while remaining free to choose its own implementation.

## The challenge

Civic decisions combine several things that are often collapsed together:

- what a person wants to see happen;
- how much each desired outcome matters to that person;
- which choices and decision rules actually exist;
- what available evidence says about each choice;
- where evidence is missing or disputed;
- how those inputs are translated into a usable decision; and
- who accepted responsibility for the final judgment.

Collapsing these layers produces common failure modes: slogans substitute for outcomes, missing evidence becomes an implicit neutral score, a recommendation becomes detached from its sources, a voting method is ignored, or a shared guide becomes a claim to group consensus.

AI can reduce research and rendering effort, but it also makes unsupported completeness and persuasive polish easier to manufacture. The design problem is therefore not simply generating a recommendation. It is preserving inspectability, human responsibility, and the ability to disagree productively.

## Goals

1. Let a person express concrete civic outcomes separately from candidates, parties, bills, and prescribed solutions.
2. Make those priorities reusable across more than one election or civic decision.
3. Keep the available choices and governing decision method owned and inspectable rather than assumed.
4. Connect choices to relevant priorities through reasons, evidence, provenance, and explicit uncertainty.
5. Derive an understandable draft from declared inputs in a repeatable way.
6. Preserve a human's responsibility to confirm or override the draft.
7. Let another person inspect, copy, change, regenerate, and reshare the complete reasoning chain without creating a canonical group position.
8. Permit AI assistance without making AI a hidden authority or a prerequisite.

## Conceptual model

### Actors

- **Guide author:** declares priorities, assembles or adopts a decision context, reviews evidence, and owns the final guide.
- **Peer:** inspects a guide and may create an independent descendant with different priorities, evidence, or judgments.
- **Source publisher:** supplies official rules or other evidence used in the guide.
- **Optional assistant:** proposes research or structured work but cannot silently turn a proposal into accepted evidence or a final decision.

These are roles, not permanent identities. A peer who reshares a changed guide becomes an author for another circle.

### Information layers

The model keeps five kinds of information distinct:

1. **Priority model** — concrete, directional outcomes and their importance to one author.
2. **Decision context** — the contests or questions, available choices, applicable decision methods, and authoritative sources.
3. **Evidence map** — the materially relevant relationships between priorities and choices, including reasons, sources, uncertainty, provenance, and review state.
4. **Derived guide** — a reproducible translation of accepted inputs into an explainable draft suitable for the actual decision method.
5. **Human judgment and lineage** — confirmations, explicit overrides, authorship, immutable publication state, and parent/descendant relationships.

These layers are related, but none is interchangeable with another. A priority is not evidence about a choice. Evidence is not a final judgment. A computed draft is not a command. A shared guide is not a shared mutable profile.

### Mechanism

```text
declare priorities
        +
adopt a decision context
        |
select material relationships
        |
assess choices with evidence or explicit uncertainty
        |
derive and inspect a draft
        |
confirm or explicitly override
        |
publish an immutable, forkable guide
        |
a peer inspects -> changes -> regenerates -> reshares
```

The important output is not only the selected choice. It is the preserved path from priorities and evidence to a human-owned decision.

## Invariants

A rendering is materially aligned with this idea when it preserves these constraints:

- Concrete desired outcomes remain distinct from solutions, teams, and available choices.
- Importance belongs to a person's priority, not to a display category.
- Unknown, missing, neutral, and evidenced conflict remain different states.
- A substantive claim about a choice is inspectable through its reason, evidence, provenance, and review state.
- Derived results are repeatable from the same accepted inputs.
- The actual decision method constrains the usable output.
- Automated or assistant-proposed work remains distinguishable from human acceptance.
- A human can inspect and take responsibility for the final judgment, including a departure from the derived draft.
- Shared artifacts are independently forkable; no mutable group profile is treated as canonical.
- Changing an input exposes its downstream consequences rather than silently preserving stale conclusions.

## Central tensions

The idea does not assume these problems are solved. A rendering should make its choices visible and testable.

- **Expressiveness versus effort:** richer priority and evidence models can become too burdensome to complete.
- **Coverage versus false certainty:** incomplete research must remain usable without being disguised as completeness.
- **Reusability versus context:** a priority can persist, but its relevance and evidence may change by place, time, contest, or choice set.
- **Determinism versus judgment:** repeatable derivation improves auditability but cannot remove legitimate human discretion.
- **Social trust versus groupthink:** peer authorship can make a guide useful without turning one person's reasoning into a collective mandate.
- **Assistance versus authority:** AI may reduce work while increasing the risk of fabricated evidence, homogenized framing, or unreviewed conclusions.
- **Portability versus privacy:** inspectable, shareable reasoning may reveal sensitive political preferences.
- **Current access versus historical identity:** a live rendering may change or disappear even when the idea state it rendered remains identifiable.

## Non-goals

This idea does not require a rendering to:

- determine political truth or endorse a candidate, party, policy, or ballot measure;
- infer a person's priorities from surveillance or demographic data;
- produce a canonical public election database;
- aggregate people into one group preference;
- eliminate disagreement or optimize persuasion;
- automate acceptance of evidence or final decisions;
- use a universal scoring formula, interface, storage architecture, or AI vendor; or
- expose source code, private research methods, build systems, or other implementation-specific work.

## Evaluation

The idea is succeeding when a person can explain not only *what* a guide recommends, but also:

- which personal priorities materially affected it;
- what evidence and uncertainty shaped it;
- how the actual decision method affected the output;
- where human judgment departed from derivation; and
- why a peer's fork changed after a declared input changed.

A rendering should be challenged with omission checks and counterexamples, not judged by polish alone. The accompanying acceptance document defines minimum falsification tests.

## Relationship to renderings

An implementation may render this idea as a mobile app, website, paper workbook, conversational workflow, open data format, facilitated group exercise, or another medium. Similar appearance is neither necessary nor sufficient for fidelity.

The public **Voting Topics web application** is intended to be registered as one rendering of an exact Git commit of this idea. The rendering link should identify both the exact idea state and the exact deployed web bytes observed at publication time. This can be done without making internal implementation decisions part of the idea. See [`renderings/web-app/README.md`](renderings/web-app/README.md) for that binding model.

## Repository role

This repository is the canonical high-level idea history for Voting Topics. Branches are editing conveniences; a published idea state or rendering target is always a full Git commit. Product implementations, including the Voting Topics web application, remain separate renderings rather than definitions of the idea.
