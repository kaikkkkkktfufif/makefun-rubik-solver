# makefun-rubik-solver

A Rubik's Cube solver in Node (no dependencies), built for make.fun's
"Build the best Rubik's Cube solver, 29 November 2026" bounty.

`main.ts` reads each instance's `cube.txt` under `/input/<id>/` and writes a
solution move string to `/output/<id>/solution.txt`. It uses Kociemba's
two-phase method with pruning tables generated at startup, then keeps
improving each solution within a fixed node budget.
