The goal is **write M2 code → obtain mathematically meaningful Lean objects → prove claims about the results or the program itself**, with progressively more of that connection automated.

PR statuses below were checked on **17 November 2026**. These are overlapping stages, not a claim that each is complete. This roadmap's “Step 1” means the object bridge; the “Stage 1/2” labels in older PRs describe their own intent/proof tooling stages.

## Starting point: Step 1 — connect M2 objects to Lean

[PR #67](https://github.com/Macaulean/Macaulean/pull/67) (**open**) implements explicit exchange of QQ and prime-field polynomial/ideal objects, with Lean-checked membership, ideal-equality, and Gröbner certificates. It uses immutable snapshots inside Lean's M2 worksheet, not live synchronization with a separate M2 process. Foundations: [#48](https://github.com/Macaulean/Macaulean/pull/48) (persistent definitions) and [#61](https://github.com/Macaulean/Macaulean/pull/61) (QQ polynomials), both **merged**; predecessor [#36](https://github.com/Macaulean/Macaulean/pull/36) is **closed**, superseded by #61.

## 1. Connect more mathematical objects

Extend the bridge to extension fields, quotient rings, modules, maps, complexes, and so on. Each needs a precise Lean interpretation and checked import/export. This expands Step 1 across M2.

Related: [#67](https://github.com/Macaulean/Macaulean/pull/67) (**open**) establishes the initial domain; these broader types remain future work.

## 2. Connect operations to their mathematical meaning

Knowing that `I` represents an ideal differs from knowing that `intersect(I,J)` computes its intersection. Add theorems connecting each supported operation to its intended mathematics, through correctness proofs or checked certificates.

Related: [#41](https://github.com/Macaulean/Macaulean/pull/41) (coefficientwise arithmetic), [#47](https://github.com/Macaulean/Macaulean/pull/47) (GCD), and [#55](https://github.com/Macaulean/Macaulean/pull/55)/[#59](https://github.com/Macaulean/Macaulean/pull/59) (reduction representation/irreducibility) are **merged**; [#67](https://github.com/Macaulean/Macaulean/pull/67) (**open**) adds ideal and Gröbner certificates.

## 3. Compose guarantees across DSL programs

Combine proofs about operations through assignments, calls, conditionals, and loops. The target is a theorem such as “this function returns generators of the intersection of its input ideals.” Extend formal semantics and proof rules for supported language features.

Related: [#49](https://github.com/Macaulean/Macaulean/pull/49) (contracts/function handles) and [#58](https://github.com/Macaulean/Macaulean/pull/58) (local assignment/early return) are **merged**; [#64](https://github.com/Macaulean/Macaulean/pull/64) (overloaded arithmetic) and [#65](https://github.com/Macaulean/Macaulean/pull/65) (collections) are **open**. [#42](https://github.com/Macaulean/Macaulean/pull/42) is a separate **open draft** exploring language design and translation preservation, with explicit proof gaps.

## 4. Make proving things part of the normal workflow

Attach assumptions and desired conclusions to DSL functions, with automation handling routine obligations. Users should write familiar M2 code and prove properties without manually unpacking every intermediate representation.

Related: [#38](https://github.com/Macaulean/Macaulean/pull/38) (mathematical intent/contracts), [#39](https://github.com/Macaulean/Macaulean/pull/39) (isolated proof-job pilot), and [#49](https://github.com/Macaulean/Macaulean/pull/49) (verification tactics) are **merged**. Broader automation remains future work.

## 5. Connect the workflow to external M2 execution

Support “open M2, define an ideal, then reason about it in Lean” by joining the worksheet bridge to external-session transport, tracking identities and changes. External computations can supply certificates for Lean to check.

Related: [#20](https://github.com/Macaulean/Macaulean/pull/20) (polynomial MRDI transport) and [#27](https://github.com/Macaulean/Macaulean/pull/27) (M2 package) are **merged**; [#28](https://github.com/Macaulean/Macaulean/pull/28) (M2-side MRDI updates) is an **open draft**. [#56](https://github.com/Macaulean/Macaulean/pull/56) (**merged**) adds expression serialization, but does not itself provide external M2 support for that format.

## 6. Expand library coverage incrementally

Apply the framework to more algorithms and packages, adding interpretations, specifications, and correctness proofs or certificate checkers. Track execution support separately from proof coverage.

Related: [#62](https://github.com/Macaulean/Macaulean/pull/62) (Buchberger execution) and [#57](https://github.com/Macaulean/Macaulean/pull/57) (language/coverage reference) are **merged**; predecessor [#37](https://github.com/Macaulean/Macaulean/pull/37) is **closed**, superseded by #62. Execution alone does not certify correctness.

**We do not need to formalize all of M2 first.** For a particular theorem, we need precise meanings for the objects and operations it depends on. A complicated computation can remain outside the trusted foundation if it supplies evidence that Lean checks.
