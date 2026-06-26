# Lab Scaling Primer

A Jupyter notebook covering the theory and practice of scaling automated lab lines — scheduling, queueing, and factory physics.  

Originally generated via conversation with Claude Opus 4.7, the notebook was reviewed and verified functional.  A subsequent round with Gemini Pro 3.1 refined some key points and added section H. The principles are referenced, but I am not an expert in OR, so they are not validated!  This is rather a means to learn about these concepts.

## Contents

`lab_scaling_primers.ipynb` — self-contained notebook with primers on:

- **A** — Problem Structure (Intra-cell scheduling & Inter-cell orchestration)
- **B** — Scheduling Models (Job/flow-shop, RCPSP, Cyclic scheduling & Cycle time)
- **C** — Max-Plus Algebra (Tropical semiring, linearity, eigenvalues)
- **D** — Bottleneck Bounds (Deterministic ceiling & SALBP)
- **E** — Queueing & Coupling (Variability, Kingman's formula, Blocking/starving, Gershwin's method)
- **F** — Factory Physics (Little's Law, Penny-Fab, Critical WIP & Synthesis)
- **G** — Simulation (Discrete-event simulation)
- **H** — Imperfect Production (Yield and Rework, Single-Piece Flow vs. Batching, Setup Times, Kanban vs. CONWIP)

## Requirements

Python 3.10+ with `numpy`, `matplotlib`, `networkx`, and `simpy`. Using [uv](https://github.com/astral-sh/uv):

```bash
uv venv
uv pip install numpy matplotlib networkx simpy ipykernel
```

## License

MIT — see [LICENSE](LICENSE).

## Contact

Matthew J. Walker - myzack@gmail.com
