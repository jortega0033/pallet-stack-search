# Pallet Stack Search

Phase 1 of [the program](https://github.com/jortega0033/pallet-stack-search/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Fit a batch into a declared envelope | Find exact small layouts with supported placements | The slab and four cubes occupy eight cells |
| See why a box was rejected | Explain bounds, overlap and missing support | A one-cell gap under a two-cell base is blocked |
| Share the stack model | Reopen the run and its proof status | The export reproduces layer rows and the stored revision |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses a bounded integer grid with at most 10 cartons, an 8 by 8 footprint and eight height levels. The layout uses the declared full-base support and total mass rules. Carton IDs, sizes and mass are entered for each scenario.

### Core method

1. Generate allowed orthogonal orientations without duplicate shapes. Represent each candidate placement by its occupied cells and base cells. Reject a placement outside the pallet, on occupied cells or with any base cell unsupported except at floor level.
2. Enumerate layouts by increasing base height and canonical within-level placement order. Any valid supported layout can be built in that order. Branch on feasible placements and on omitting cartons. Use remaining count and free-cell volume bounds to prune only branches that cannot match the best count.
3. Compare by more cartons, then smaller used height, then stable layout keys. At full search exhaustion report the optimum. A node limit reports an incumbent and the count upper bound of open branches. A separate verifier reads rows and checks collisions and immediate support geometrically.

### Data contracts

- StackCase has pallet dimensions, mass cap, carton IDs, dimension triples and allowed rotations.
- Layout has occupied boxes with origin and orientation, packed count, height, proof status, and a per-box check result.

### Local workflow and failure boundaries

Load the slab and four cubes, solve the two-layer stack, and inspect and export the supported placements. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A 2 by 2 by 2 pallet and five cartons, one 2 by 2 by 1 slab and four unit cubes, fit exactly. The best count is five and the minimum height for that count is two.
2. A 2 by 1 carton at height one with one supporting base cell fails the full-base rule. The same carton succeeds with two supported cells.
3. An oversized carton has no placements and an empty case gives proven count zero.

Match exact packed count and minimum height on 220 exhaustive small cases. The slab and four cubes fit at height two.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/pallet-stack-search/issues/1) lists the finish line. Estimated effort is 87 engineer hours.

1. Match exact packed count and minimum height on 220 exhaustive small cases. The slab and four cubes fit at height two.
2. Independently verify every returned bound, box extent, overlap and support case. A one-cell overhang must fail.
3. In offline Chrome, choose the worked case, inspect layers and proof status, then reopen and export the same placement rows.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 PS-01 Define pallet, cartons and rotations | The current scaffold | 13 |
| 2 | #3 PS-02 Build exact occupancy and support | #2 PS-01 | 15 |
| 3 | #4 PS-03 Search for a proven packed layout | #3 PS-02 | 18 |
| 4 | #5 PS-04 Compare with exhaustive small stacks | #2 PS-01 | 15 |
| 5 | #6 PS-05 Build layer and validation views | #4 PS-03 | 13 |
| 6 | #7 PS-06 Connect offline layout export | #5 PS-04, #6 PS-05 | 13 |

Freeze the input format in PS-01. The engine follows PS-02 and PS-03. The reference work in PS-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
