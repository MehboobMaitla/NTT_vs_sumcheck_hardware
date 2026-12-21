# NTT vs SumCheck: Arithmetic, Data Movement and Runtime

A small Google Colab project on the two core kernels of zero-knowledge proof systems, the Number Theoretic Transform (NTT) and the SumCheck protocol. It is inspired by the work of Prof. Siddharth Garg and collaborators on zero-knowledge hardware, including "When Proofs Meet Hardware: Comparing NTT and SumCheck in Zero-Knowledge Systems" and "Locus: A framework for exploring and optimizing point addition hardware for zero-Knowledge Proofs".

## Overview

Both kernels dominate the cost of proof generation, but they stress hardware in different ways. This project implements both from scratch over the prime field 998244353 and compares them on arithmetic work, data movement and runtime for sizes from 2^10 to 2^20.

## Implementation

- Iterative radix-2 NTT with inverse, checked against a naive DFT and by a round trip.
- SumCheck prover and verifier for the sum of A(x) * B(x) over the Boolean hypercube, where A and B are multilinear tables. The verifier accepts an honest prover and rejects a corrupted message that keeps the round sums consistent.
- Counters for modular multiplications and words moved (reads plus writes).

## Experiments

1. Scaling of multiplication count and runtime with problem size.
2. Arithmetic intensity, measured as multiplications per word moved.
3. Memory access pattern, comparing the growing butterfly span of the NTT with the shrinking fold span of SumCheck.

## Results

The NTT needs about (n/2) log2 n multiplications, while the SumCheck prover needs about 6n, so the NTT does more work as n grows (1.7 times more at n = 2^20). In runtime the NTT is also slower, about 4 times at n = 2^20 in this numpy implementation. Arithmetic intensity is constant for both kernels: about 0.25 multiplications per word for the NTT and about 0.75 for SumCheck. The NTT touches the whole array at every stage with a stride that doubles, while SumCheck halves its table each round and always reads two contiguous halves. This points to a memory-bound NTT with irregular access, and a streaming SumCheck, which suggests different hardware designs for each.

## Files

- `ntt_vs_sumcheck_hardware.ipynb`: the full notebook (numpy and matplotlib only).

## Note

Runtimes come from a numpy implementation on CPU and are only indicative. The counts are exact for these implementations. This project does not model real accelerator hardware.
