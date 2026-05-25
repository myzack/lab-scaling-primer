# Lab Scaling Primer

A Jupyter notebook covering the theory and practice of scaling automated lab lines — scheduling, queueing, and factory physics.  Generated via conversation with Claude Opus 4.7.  Referenced, but not validated!

## Contents

`lab_scaling_primers.ipynb` — self-contained notebook with primers on:

- **A** — Introduction & motivation
- **B** — Bottleneck analysis and throughput bounds
- **C** — Max-plus algebra and cycle-time eigenvalues
- **D** — Assembly-line balancing (SALBP)
- **E** — Variability and Kingman's queueing formula
- **F** — Little's Law, critical WIP, and the Penny-Fab bounds

## Requirements

Python 3.10+ with `numpy`, `matplotlib`, `networkx`, and `simpy`. Using [uv](https://github.com/astral-sh/uv):

```bash
uv venv
uv pip install numpy matplotlib networkx simpy ipykernel
```

## License

MIT — see [LICENSE](LICENSE).

## Contact

myzack@gmail.com
