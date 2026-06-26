## H1 · Yield and Rework (Scrap Rate)

**Idea.** Automotive parts rarely fail in the middle of a line, but chemical syntheses and biological assays fail frequently. Ignoring yield overestimates line throughput because it ignores the upstream capacity wasted on dead samples.

**Math.** Introduce **Effective Processing Time**. If a station has a yield $y$ (e.g., $0.90$ for a 90% success rate), the effective processing time $\tau_e$ inflates. To get 1 good sample out, you must process $1/y$ samples. The new utilization becomes $\rho = \frac{\lambda \tau}{y}$. This explicitly shows how poor yields in late-stage instruments (like C5) aggressively push early-stage instruments (like C1) into the $\rho/(1-\rho)$ utilization wall.

## H2 · Single-Piece Flow vs. Batching

**Idea.** Single-piece flow means a robot moves one vial at a time. Batching means waiting to fill a 96-well plate or a 10-slot furnace before starting the machine.

**Math.** Can a batch be modeled as a single piece? Yes, *if and only if* the batch stays together perfectly from C1 to C6. In that case, you just redefine "1 unit" as "1 plate." However, if a 96-well plate is broken down into single vials at C4, or if samples arrive one-by-one but are processed in batches at C3, you cannot model it as a single piece.
This introduces the **Wait-for-Batch** time penalty. The cycle time equation becomes $CT = W_q + \tau + W_{\text{batch}}$. This illustrates a core tradeoff: increasing batch size raises the bottleneck throughput limit, but severely inflates cycle time at low volumes because the first sample sits idle waiting for the 96th sample to arrive.

## H3 · Setup Times

**Idea.** In a job shop running multiple workflows (WF-A, WF-B), changing an instrument's configuration (cleaning a fluidic line, swapping a sensor head) takes time.

**Math.** To amortize this setup time ($S$), labs run experiments in batches of size $B$. The utilization formula must be altered to include this fixed penalty:
$$ \rho = \lambda \tau + \frac{\lambda S}{B} $$
This formula mathematically proves why labs are tempted to run massive batches (to drive $\rho$ down), which in turn feeds back into the batch-waiting penalty described in H2.

## H4 · Kanban vs. CONWIP

**Idea.** **Kanban** is a decentralized pull system where production is authorized by cards. A cell only pulls work from upstream if its downstream buffer has space. It controls WIP *locally* (every buffer between every pair of machines has a strict cap). It is highly optimized but rigid, and very hard to tune in a lab running mixed, variable workflows like WF-A and WF-B.

**CONWIP**, in contrast, controls WIP *globally* (a strict cap on the total number of active experiments in the whole lab). Once an experiment is released into the lab, it flows as fast as possible. This is much easier to implement computationally in an orchestrated lab scheduler, which is why CONWIP is generally preferred for automated scientific discovery.

**References.**
- Sugimori, Y., Kusunoki, K., Cho, F., & Uchikawa, S. (1977). Toyota production system and Kanban system: Materialization of just-in-time and respect-for-human system. *International Journal of Production Research*, 15(6), 553–564. DOI: 10.1080/00207547708943149
