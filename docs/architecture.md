# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `pallet_stack_search/server.py` | PS-01 | Loopback entry point and static resource allowlist. |
| `pallet_stack_search/contracts.py` | PS-01 | Define pallet, cartons and rotations. |
| `pallet_stack_search/placement.py` | PS-02 | Build exact occupancy and support. |
| `pallet_stack_search/search.py` | PS-03 | Search for a proven packed layout. |
| `pallet_stack_search/oracle.py` | PS-04 | Compare with exhaustive small stacks. |
| `pallet_stack_search/browser.py` | PS-05 | Build layer and validation views. |
| `pallet_stack_search/verification.py` | PS-06 | Connect offline layout export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
