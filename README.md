# Pallet Stack Search

Warehouse stack layout planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8837/ in Chrome.

    python -m pallet_stack_search serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local exact 3D placement solver from occupancy and declared support through larger search, mixed cases, loading order and independently checked placement exports. Write the search and separate layout verifier.

**Score.** Count wrong optimal pickup counts and illegal reported layouts against exhaustive small pallet fixtures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Prove an exact small stack and check its placement. Match exact packed count and minimum height on 220 exhaustive small cases. The slab and four cubes fit at height two. | 87 | [#1](https://github.com/jortega0033/pallet-stack-search/issues/1) |
| 2 | Stronger packing bounds. Eighty bounded cases retain the exact reference optimum. | 85 | [#9](https://github.com/jortega0033/pallet-stack-search/issues/9) |
| 3 | Declared load paths. Sixty support graphs match independent limit checks. | 87 | [#10](https://github.com/jortega0033/pallet-stack-search/issues/10) |
| 4 | Mixed case constraints. Fifty fixture families reproduce their best valid layout. | 88 | [#11](https://github.com/jortega0033/pallet-stack-search/issues/11) |
| 5 | Loading and removal order. Sixty exact small layouts reproduce verified access order. | 89 | [#12](https://github.com/jortega0033/pallet-stack-search/issues/12) |
| 6 | Batch pallet allocation. Forty multi-pallet sets match exhaustive packing counts. | 90 | [#13](https://github.com/jortega0033/pallet-stack-search/issues/13) |

Phase 1 is estimated at 87 engineer hours. The full program is estimated at 526 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/pallet-stack-search/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
