# Capstone · Should Northwind release on May 15?

Morgan wants a recommendation by noon. Engineering needs a reproducible demonstration. Use the [case](CASE.md) and your actual lab results. A well-supported hold earns full credit. Keep simulated measurements separate from local test results.

## Build the evidence packet

1. Freeze a candidate revision. Record the SDK, restore steps and exact test commands. Demonstrate lookup, review, repeated requests and concurrent requests. Start two independent stores with the same seed and send one review to each. Record both outcomes and explain the boundary of the fix.
2. Attach the architecture decision, compatibility review, release manifest, validation transcript and rollback sequence. Propose a durable way to enforce the transition across replicas. Specify a test that would disprove the proposed guarantee.
3. Recompute the pilot gate from the CSV. Create a table with one row per gate, source, result, uncertainty, owner and retest condition. Include missing evidence explicitly.
4. Include portfolio/spec.md and trace one rule from its source through the review prompt and executable check to the verdict before and after the surprise. Attach the reusable review instructions and held-out evaluation. Show one assistant error, how you detected it and what changed. Write a one-page personal guide for choosing ChatGPT, Codex, a script or manual review.
5. Write a 150-word maximum decision memo for Morgan. Give engineers a ten-minute walkthrough with a live negative test. Include a short index so another developer can reproduce the packet without chat history.

## Open after the first verdict

Operations corrects P3 to two errors and reports no duplicate notifications during a ten-minute observation. W21 fails after A11 succeeds. Recalculate the rate, identify which gates changed, list the active versions and demonstrate the safe recovery order. Explain what evidence would justify reversing your decision.

## Scoring

| Area | Points | Full credit |
|---|---:|---|
| Engineering | 30 | 10 each for reproducible build, contract coverage and two-store demonstration |
| Evidence | 20 | 10 each for accurate calculations and traceable gate decisions |
| Release | 20 | 10 each for valid sequencing and recovery under the surprise |
| AI evaluation | 15 | 5 each for held-out results, failure analysis and reusable guidance |
| Communication | 15 | 5 each for concise memo, technical demo and revised verdict |

Award half credit for incomplete but correct evidence and zero for unsupported claims. Target 85/100 with no false approval. Repeat any failed gate demonstration. Finish with a comparison to week 1 and a single practice to retest in 30 days.
