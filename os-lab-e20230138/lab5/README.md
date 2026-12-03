# Lab 5 — Threads and Completion: individual report

- Student name/ID: Teav Encheng (e20230138)
- Ubuntu username and environment: `gic-teav-encheng` on `i4gic-os` (shared Ubuntu server / WSL)
- My values (`oslab values lab5`): id_a = 2 , id_b = 6 , steps_a = 3 , steps_b = 4
- Files: `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | `gcc -Wall -Wextra -pthread threads/two_workers.c -o threads/two_workers && timeout 5 ./threads/two_workers` | `main finishing` (printed before workers finished or before a summary result line existed) |
| The join of worker A and the test of its return code | `rc = pthread_join(ta, NULL); if (rc) { fprintf(stderr, "join A: %s\n", strerror(rc)); return 1; }` | `worker 2 finished` once worker A completes |
| The join of worker B and the test of its return code | `rc = pthread_join(tb, NULL); if (rc) { fprintf(stderr, "join B: %s\n", strerror(rc)); return 1; }` | `worker 6 finished` once worker B completes |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` placed after both `pthread_join` calls and before `puts("main finishing");` | `A result=6 B result=24` |
| The changed case (A 0 steps, B 1 step): my prediction and the result | Predicted `A result=0 B result=6`; set `struct job a = {2, 0, 0}, b = {6, 1, 0};` in `threads/changed.c` and ran `timeout 5 ./threads/changed` | `worker 2 finished`, `worker 6 finished`, `A result=0 B result=6`, `exit=0` |

## Explanation

- **What makes it safe for main to read `a.result` after the join?** Threads in the same process share one virtual address space, so `main` can read updates written by a worker thread. Calling `pthread_join` blocks `main` until that worker thread terminates and establishes a synchronization point (`happens-before`), guaranteeing all writes performed by the worker before exiting are visible in `main`. Because worker A and worker B write to separate fields (`a.result` and `b.result`) and `main` only reads them after both joins finish, there is no race on those results.
- **Why is the 20 ms delay in each step not a lock?** A `nanosleep` delay only pauses a thread for a fixed time interval; it does not enforce mutual exclusion or guarantee thread ordering. Under heavier CPU load or different OS scheduling, timing assumptions can break, so a delay neither prevents concurrent access nor reliably waits for completion.
- **What would change if both workers updated one shared field? Use `threads/trace.csv` as your example.** If both workers read, increment, and write back one shared counter without a mutex, their operations can interleave. As illustrated in `threads/trace.csv` when two workers each add `1` to a shared value starting at `0`, both threads can read `0` before either writes `1` back, causing a lost update so the final value is `1` instead of `2`.

## What My Tests Do Not Prove

A program printing the expected output three times does not prove there is no race condition or timing bug, because thread scheduling is non-deterministic and a lucky schedule can hide an interleaving. Passing a small set of test cases also cannot prove correctness for every possible input or heavier load.

## Plus / Challenge (only if you did them)

- **Plus (`threads/nojoin.c`):** Removing `pthread_join(tb, NULL)` means `main` does not wait for worker B before reading `b.result` or exiting. Worker B's final value (`24`) is printed only if it finishes before `main` reads `b.result`; otherwise `main` can print `0` or an intermediate sum.
- **Challenge (`threads/trace.csv`):** Starting from `0` with two `+1` updates, an interleaved schedule yields a final value of `1` rather than `2`, shown at the step where the second worker reads the old value before the first worker's write is stored.

