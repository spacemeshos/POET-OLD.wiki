# Core Poet Algorithm Design Notes

## Constants
- t:int = 21. A statistical security parameter
- w:int = 256. A statistical security parameter

## Parameters
- N: The time parameter which we assume is of the form 2^n-1 for an integer n
- H: (0, 1)^{<= w(n+1)} -> (0, 1)^w as a random oracle
- M: Memory available to the prover, of the form (t + n*t + 1 + 2^{m+1})*w, 0 <= m <= n



