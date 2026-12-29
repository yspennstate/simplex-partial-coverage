# Partial coverage of a simplex by one smaller translate

Zenodo: [doi:10.5281/zenodo.24767310](https://doi.org/10.5281/zenodo.24767310) (all versions).

Yitzchak Shmalo, December 2026.

Let Delta be a simplex with m vertices (m >= 3) and 0 <= t < 1. For n points in Delta let N_n(t) be the largest k such
that every n-point subset of Delta has k points in some translate of (1-t)Delta, and let P(t) = inf_n N_n(t)/n. The
paper determines P(t) for 0 <= t <= 1/(m-1), which answers for the pair (Delta, Delta) a question of Bezdek and
Henderschedt (arXiv:2407.03553, Section 5). P(t) = 1/m for 0 < t <= 1/m, and for k = 0, 1, 2, ...

    P(t) = ((m-2)k + m) / (m((m-1)k + m + 1))   when tau_{k-1} < t <= tau_k,
    tau_k = ((m-1)k + m) / ((m-1)^2 k + m^2 - m + 1),   tau_{-1} = 1/m.

At t = 1/(m-1) the value is (m-2)/(m(m-1)), and every finite set does strictly better. For the triangle the values
are 1/3, 1/4, 2/9, 5/24, 1/5, ..., tending to 1/6. The step at 1/(m+1) recovers the value of the covering functional
Gamma_{m+1} of a simplex found by Yu, Gao, He and Wu, whose description of the part of the simplex left over by the
corner translates the proof uses.

- `paper/main.tex`, [`paper/main.pdf`](paper/main.pdf) ([Zenodo version](https://doi.org/10.5281/zenodo.24767311)): the paper.
- `CREDITS.md`: the earlier results the paper uses.
- `SHA256SUMS`: checksums of the files above.

The proofs use no computation. The Math Brain repository
(https://github.com/yspennstate/math-brain-public) holds the shared memory in which the agents worked.
