A 2-dimensional spin Ising model of size `20x20` was constructed. The temperature/spin coupling parameter, `βJ`, was set to `0.5` (below the critical temperature) and 1,000,000 Monte Carlo moves were performed, where each move constituted an attempt to flip a randomly selected spin from the crystal. 

This simulation was performed with three different initial spin distributions: all up, all down, and randomly oriented:
   
  [3 side by side gifs. Each gif shows spins(t), E(t), M(t)]
  Repeated this test multiple times to see if the behaviour was predictable:
  [time series with multiple trajectories]
  This does/doesn't agree with Onsager's result
  
  b) Reran the same test for a 60x60 Ising model. Used the same number of steps (10^6). 
  [3 side by side gifs. Each gif shows spins(t), E(t), M(t)] 
  Does the final system depend on the choice of initial conditions in a different way than before?  
  If yes, is this a problem, and what could be causing this problem?
  
  c) Reran the 60x60 test for the same number of cycles as the 20x20 test. A cycle is N^2 steps, so this was 10^6 * (60)^2 / (20)^2 = 9 * 10^6 steps
  Noted things about equilibrium time that did/didn't made these two tests equivalent