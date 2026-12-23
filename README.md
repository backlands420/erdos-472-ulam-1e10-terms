# Erdős #472 (Ulam's greedy prime sequence): exact computation of the first 10^10 terms from (3, 5)

**Status of #472:** open. This repository is a finite, exact computation. It does not settle whether the sequence is infinite.

## The sequence

q_1 = 3, q_2 = 5, and q_{n+1} is the least prime of the form q_n + q_i − 1 with 1 ≤ i ≤ n
(OEIS A389713; Erdős–Graham 1980, p. 94). Write s(n) for the index i used, so q_{n+1} = q_n + q_{s(n)} − 1.
The candidates are tested in the order i = 1, 2, …; the first prime is appended.
In the whole range computed here s(n) ≤ 664 ≪ n, so the conventions i < n and i ≤ n give the same sequence.

## Result

The sequence does not terminate before 10^10 terms. Checkpoints (S_N = max_{n<N} s(n); "max gap" = max_{n<N} (q_{n+1} − q_n) = q_{S_N} − 1, with the first transition n where it occurs; "decisions" = total number of candidate primality tests, accepted ones included):

| N | q_N | S_N | max gap (first at n) | decisions | FNV-1a-64 of q_3..q_N |
|---|---|---|---|---|---|
| 10^6 | 35,009,411 | 179 | 1428 (922,564) | 9,929,165 | 9f8e22c5fc102b4d |
| 10^7 | 437,662,243 | 325 | 3270 (7,956,666) | 117,195,907 | 71dea7fdbd353373 |
| 10^8 | 5,312,713,697 | 404 | 4098 (63,662,653) | 1,352,749,873 | 5c569548d8dbdf6b |
| 10^9 | 63,015,107,567 | 537 | 5856 (938,160,854) | 15,345,777,114 | a4a686771e13f14f |
| **10^10** | **734,300,670,473** | **664** | **7560 (7,665,391,217)** | **171,782,092,919** | c91e982c9b725f31 |

SHA-256 of (q_1, …, q_{10^7}) as little-endian uint32 = `796b4a09e289287fccf6b0ad9b9766ac89e27d419253a0dae3901e8305924214`.

## Relation to earlier work

* Erdős Problem a Day, working report on #472 (July 2026): exact to N = 10^7 (q_N = 437,662,243, S_N = 325, max gap 3270, 117,195,907 decisions). Our 10^7 row and the SHA-256 above reproduce it.
* T. Montero Cañete, github.com/mocca95/erdos-472-prime-sequences (23 Dec 2026): exact to N = 10^9 with two programs (q_N = 63,015,107,567, max index 537, first gap 5856 at index 938,160,854). Our 10^9 row agrees.
* **New here:** the rows for N = 10^10 (a factor 10 beyond the largest published exact range), computed and re-computed by two independent programs.

Based on searches of 23 Dec 2026 (Erdős Problem a Day reports and submissions, MathMining, GitHub, OEIS); not a complete literature search.

## Method

`src/ulam.c`: deterministic segmented Eratosthenes sieve (odd-only byte windows of 2^25 integers, sieved ahead by worker threads, sieving primes up to √(QMAX)). Every rejected candidate is smaller than the accepted q_{n+1}, so a sieve through q_N covers every primality decision. The program aborts if an index would exceed its table, if no candidate is prime (termination) or if a candidate exceeds QMAX.

`checks/ulamchk.c`: written separately. Bit-packed odd-only bitset windows of 2^30 integers with 2^20 overlap, sieved inline, single thread; additionally re-tests every 65,536-th primality decision with deterministic Miller–Rabin (first 12 prime bases, valid far beyond 10^13). It prints the same checkpoint lines plus the number of Miller–Rabin checks.

Both programs produced identical checkpoint lines (results/).

## Second session

Another Claude session, with its own short program, recomputed the sequence from (3, 5) to N = 10^5 and got the same q_N, S_N, maximal step (630, first at n = 10,179) and number of decisions (813,646) as the 10^5 row of `results/`; it also checked that the two result files agree line by line.

## Reproduce

```
gcc -O3 -march=native -o ulam src/ulam.c -lm -lpthread
./ulam 10000000000 900000000000 3        # ~19 min on 4 cores
gcc -O3 -march=native -o ulamchk checks/ulamchk.c -lm
./ulamchk 10000000000 900000000000       # single thread, a few hours
```

## Files

* `src/ulam.c`, `checks/ulamchk.c`
* `results/ulam_1e10.txt` (main run), `results/ulamchk_1e10.txt` (independent run)

License: MIT.
