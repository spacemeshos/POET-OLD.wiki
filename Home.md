# Core Poet Base Protocol Design Notes

## Overview
We follow the definitions and the reference source code of simple proofs of sequential work. Please read the paper and analyze the python source code. The base protocol implements the construction defined in the paper.

## Constants
- t:int = 21. A statistical security parameter
- w:int = 256. A statistical security parameter

## Input
- n:int - time parameter
- x:binary {0,1}^w = rndBelow(2^w - 1) - verifier provided input statement

## Definitions
- N : The time parameter which we assume is of the form 2^n-1 for an integer n
- M : Memory available to the prover, of the form (t + n*t + 1 + 2^{m+1})*w, 0 <= m <= n
- H : (0, 1)^{<= w(n+1)} -> (0, 1)^w as a random oracle implemented as sha256 for now
- φ : (phi) value of Root label l_epsilon computed by PoSW^Hx(N)
- φP : (phi_P) Result of PoSW^Hx(N) stored by prover
- γ : (gamma) (0,1}^{t*w}. A random challenge sampled by verifier and sent to prover for interactive proofs. Created by concatenation of {gamma_1, ..., gamma_t} where gamma_i = rnd_in_range of (0,1)^w
- τ := openH(x,N,φP,γ) proof computed by prover based on verifier provided challenge γ. A list of tuples defined by: (l_{gamma_i}, dict{alternate_siblings: l_{the alternate siblings})
- verifyH(x,N,φ,γ,τ) ∈ {accept,reject} - function computed by verifier based on prover provided proof τ.
- Prover: The service providing proofs for verifiers
- Verifier: A client using the prover by providing the input statement x, and verifying the prover provided proofs (by issuing random challenges or by verifying a non-interactive verifier provided proof for {PoSW^Hx(N), x}

## Test Scenarios
1. Verifier random challenges verification
2. Prover creates a Fiat-Shamir methodology based non-interactive proof for x, and proof is verified by the verifier.



