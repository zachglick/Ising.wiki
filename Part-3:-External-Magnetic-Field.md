The Monte Carlo simulation can also be performed in the presence of an external magnetic field, which adds an additional term to the Hamiltonian of the Ising model:
E_{field} = sum_{i = 1}^{N^2}Hs_{i} 

Consider the system studied in Part 1: a 20x20 crystal with BJ = 0.5 (below the critical temperature). In Part 2 it was determined that E=0 and M=0 for this system. Assuming that the magnetic field does not affect the energy of the system, the ratio between the magnitude of H and the change in <E> is known:
deltaE = -HM
Consider the strength of the magnetic field corresponding to a deltaE of +- 5%:
H = -+ E/M * 5% = -+ #
This field was applied to the system:
```
code
```
table of H, <E>, <M>
Conclusion that <M> does vary some

Note that the presence of an external field breaks the symmetry of the spins, biasing the system in favour of either up or down. See how the average magnetization and energy change with H depending on whether the state in the all-up or all-down state:
[graph]



Returning to the example from Part 1, a magnet of ~.9  

  b) You can estimate the relative strength of the field by how much the energy of the
system changes relative to the zero field case.For βJ=0.5, what is the average magnetization
without the field?  What is the average energy?  Assuming that the magnetization doesn’t
change (e.g.  zero susceptibility), calculate the applied field H (in units of J/μ) required to
change the energy by 5%.  Apply this external field, and calculate the resulting magnetiza-
tion and energy in the presence of the field.  Comment on your results
  c) The external field breaks the symmetry of the energy function w.r.t.  all spins up or
all spins down.  Thus, degeneracy is broken, and this is one unique energy minima.  However
there will still be a barrier for converting between states with all spins up and all spins down.
Run different simulations starting from all spins up and all spins down in the presence of
the  external  field.   What  is  the  average  energy  of  these  different  simulations?   Do  these
simulations differ from the case of no field?  Comment on your observations as you increase
the strength of the external field.

