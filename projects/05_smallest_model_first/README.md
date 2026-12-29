# Smallest Model First — Unified Circos Astrolabe & Exact Dec 2026 LP Router

- **Live Interactive Circos Astrolabe & In-Browser LP Solver (Complexity / Verifiability / SLA Sliders):**  
  https://mithridatemelik.github.io/books/smallest-model-first/
- **14-Second Silent Visual Summary Loop (`3.16 MB`):**  
  https://mithridatemelik.github.io/books/smallest-model-first/circos-hero-14s-2026.mp4
- **3-Minute Frame-Synced Human-Narrated Walkthrough (`35.6 MB`):**  
  https://mithridatemelik.github.io/books/smallest-model-first/circos-astrolabe-walkthrough-2026.mp4
- **1200×1200 Role-Based LP Savings Matrix Card:**  
  https://mithridatemelik.github.io/books/smallest-model-first/circos-hero-matrix-1200x1200.png
- **LinkedIn Discussion Thread:**  
  https://www.linkedin.com/feed/update/urn:li:activity:7543460918349983744/

## Reproducible Python & `scipy` Proofs
- `claude_code_lp_optimizer.py` — Exact `scipy.optimize.linprog` (HiGHS) router across Dec 2026 API tiers (`$3.94` @ `95.0%` SLA vs `$13.92` All-Fable, `−71.7%`; beats All-Sonnet `$4.56` @ `90.4%`). Matched to `$0.001` by the live client-side JS LP solver.
- `verify_2026_proof.py` — Independent verification of MAKER (`arXiv:2511.09030`), Apple ML (`arXiv:2506.06941`), ICLR 2026 self-conditioning (`arXiv:2509.09677`), and LEAD (`arXiv:2603.06870`).
- `small_first.py`, `check_against_study.py`, `vote_simulation.py` — Exact Gambler's Ruin ahead-by-`k` voting proofs.
