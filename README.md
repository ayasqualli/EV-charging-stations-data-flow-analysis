# Graph-Based Privacy and Cybersecurity Analysis of EV Charging Data Flows

**M155 Graph Algorithms, Fall 2026 | Topic 2**  
**Team:** Aya SQUALLI HOUSSAINI and Taha TAHIRI ALAOUI

## Purpose
This self-contained C application models how sensitive EV charging data may reach third-party recipients through a directed, weighted graph. It compares a normal configuration with an intentionally compromised gateway. Algorithms: BFS reachability, DFS disclosure path and directed-cycle detection, Dijkstra minimum-cost routing, plus explicit path-policy verification.

This is a **synthetic educational model**, not a monitoring tool, a machine-learning implementation, or evidence of actual driver re-identification.

## Quick start

Requirements: GCC with C11 support, `make`, and Python 3 for automated tests.

```bash
make
./build/ev_privacy
make test
make sanitize
```

To compile directly:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -Werror src/*.c -o ev_privacy
./ev_privacy
```

`make sanitize` requires GCC runtime support for AddressSanitizer and UndefinedBehaviorSanitizer. `make clean` removes generated binaries.

## Repository layout

- `src/main.c`: console demonstration of normal and compromised data flows, cycles, Dijkstra, policy checks
- `src/graph.[ch]`: graph, edges, permissions, simulated gateway compromise
- `src/algorithms.h`, `src/bfs.c`, `src/dfs.c`, `src/dijkstra.c`: graph algorithms
- `src/privacy.[ch]`: data-mask/recipient permission validation
- `src/queue.[ch]`, `src/stack.[ch]`: supporting C data structures
- `tests/`: independently compiled tests and regression runner, exploring edge cases such as disconnected destinations, alternative routes, invalid vertices,  invalid data categories, and malformed privacy paths

## Graph interpretation

Eight vertices: 0 EV, 1 Charger, 2 Gateway, 3 Federated-learning server, 4 Operator, 5 Billing, 6 Analytics, 7 Observer. Edges have nonnegative **synthetic operational costs** plus a data-category bitmask and an authorization boolean. The matrix is directed; the reverse edge is not implied.

Sensitive data categories and flags: `DATA_LOCATION=1`, `DATA_TIME=2`, `DATA_PAYMENT=4`, `DATA_ID=8`, `DATA_USAGE=16`, `DATA_MODEL=32`.

In the normal network, Observer 7 can receive aggregated usage (`6 -> 7`) but cannot receive location/time. In the attack scenario, gateway 2 adds unauthorized edge `2 -> 7` carrying location and time. BFS separately checks each category. The co-availability flag assumes location and time belong to linkable sessions but does *not* prove identification.

The graph abstracts local transformations: MODEL transfers are produced by a local learner, payment information arises at/near Gateway, and Billing/Analytics produce usage summaries. The code does not itself compute or verify those transformations. A Dijkstra result minimizes total **communication cost** and is not guaranteed to represent a valid or authorized flow for a given data category; use `check_path_privacy` to assess a supplied path.

BFS and DFS accept **one supported category flag** at a time; the privacy path checker permits combinations when all requested bits are present on every edge. All arrays use the fixed `V=8` graph size.

## Expected illustration

- Normal location/time BFS from EV to Observer: unreachable; `Potential linkability: NO`
- Compromised gateway with `2 -> 7`: reachable; `Potential linkability: YES`
- DFS compromised disclosure path: `0 -> 1 -> 2 -> 7`
- Normal directed graph: acyclic; after adding `4 -> 2`: cycle exists
- Dijkstra EV to Billing: `0 -> 1 -> 2 -> 5` with cost 9
- Policy validation: legitimate location/identifier flows accepted, unsupported EV-to-Billing payment path rejected, compromised location disclosure rejected

## Test coverage

Run `make test` for six modules: graph metadata and validation, BFS category/reachability checks, DFS paths and directed cycles, Dijkstra baseline/alternative/unreachable/zero-cost routes, privacy access control and malformed inputs, and regressions for unknown masks, null paths, invalid targets, and `INT_MAX` boundary costs. `make sanitize` repeats them with memory and undefined-behavior checks.

## Complexity

Using an adjacency matrix, BFS, DFS traversal/cycle checks, and Dijkstra each run in **O(V²)** time for this implementation with **O(V)** auxiliary memory. The matrix uses **O(V²)** storage. Path authorization costs **O(L)** for path length L and **O(1)** additional memory.

## External sources and acknowledgments

- O. Babayomi and D.-S. Kim (2025), *Federated Anomaly Detection and Mitigation for EV Charging Forecasting Under Cyberattacks*. https://arxiv.org/abs/2511.17978
- H. Yuan et al. (2024), *A Graph-Based Model for Vehicle-Centric Data Sharing Ecosystem*. https://doi.org/10.1109/ITSC58415.2024.10919888
- T. H. Cormen et al. (2022), *Introduction to Algorithms*, 4th ed., MIT Press.
- Queue reference consulted: https://www.geeksforgeeks.org/c/queue-in-c/
- Stack reference consulted: https://www.geeksforgeeks.org/c/implement-stack-in-c/

Core graph algorithms and their integration are written in C for this project. The queue/stack source attribution above is provided to acknowledge the teaching examples consulted.
