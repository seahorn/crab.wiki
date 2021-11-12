# Crab architecture #

![Crab Architecture](https://github.com/seahorn/crab/blob/master/Crab_arch.jpg?raw=true "Crab Architecture")

The designed of Crab is quite standard and similar to other abstract interpreters. 
Its design is modular, where new components can be easily plugged in. 
For instance, new abstract domains, fixpoint algorithms, and inter-procedural or backward analyses can be easily added. 
The only component that it is fixed is CrabIR, the intermediate representation used by Crab.

The input to Crab is a set of CFGs expressed in **CrabIR** (Crab Intermediate Representation). 
The syntax and concrete semantics of CrabIR are described in the paper "Abstract Interpretation of LLVM with a
Region-Based Memory Model" (VSTTE'21) [(PDF)](https://jorgenavas.github.io/papers/rbmm-VSTTE21.pdf). CrabIR supports function calls. The Crab inter-procedural analyses build a callgraph from the set of CFGs.

The output of Crab consists of: invariants (per basic block), summaries (pairs of preconditions and postconditions per functions), and optionally, necessary preconditions (if backward analysis is enabled). In addition, CrabIR supports assertions (similar semantics to C asserts) so that Crab can check them (Assertion Checker).