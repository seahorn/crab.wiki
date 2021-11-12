# Crab architecture #

![Crab Architecture](https://github.com/seahorn/crab/blob/master/Crab_arch.jpg?raw=true "Crab Architecture")

The input to Crab is a set of CFGs expressed in **CrabIR** (Crab Intermediate Representation). 
The syntax and concrete semantics of CrabIR are described in the paper "Abstract Interpretation of LLVM with a
Region-Based Memory Model" (VSTTE'21) [(PDF)](https://jorgenavas.github.io/papers/rbmm-VSTTE21.pdf). CrabIR supports function calls. Thus, Crab builds a callgraph from a set of CFGs.

The output of Crab consists of: invariants (per basic block), summaries (pairs of preconditions and postconditions per functions), and optionally, necessary preconditions (if backward analysis is enabled). In addition, CrabIR supports assertions (similar semantics to C asserts) so that Crab can check them.