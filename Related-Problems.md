Some problems might be related in a way:

- They share the same opening description (ex: [OSK 2017](https://osn.toki.id/data/OSK2017.pdf) no. 15-17).
- They form a subproblem structure (ex: IPhO 2021: Q1).
- One problem depends on another problem (ex: [OSK 2019](https://osn.toki.id/data/OSK2019.pdf) no 17)).
  - This could have a general DAG structure, which means one problem could directly depend on multiple problems.
  - The dependee problem could be forced to appear in the problemset before the depender.

## Implementation Options:

- Subproblem Tree using adjacency list (current).
- Shared description as a model on its own (need to have tree structure too).
- Problem dependency as a field on its own.