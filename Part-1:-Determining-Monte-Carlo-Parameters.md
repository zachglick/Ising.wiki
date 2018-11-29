A 2-dimensional spin Ising model of size `20x20` was constructed. The temperature/spin coupling parameter, `βJ`, was set to `0.5` (below the critical temperature) and 1,000,000 Monte Carlo moves were performed, where each move constituted an attempt to flip a randomly selected spin from the crystal. 

This simulation was performed with three different initial spin distributions: all up, all down, and randomly oriented:

![](https://github.com/zachglick/Ising/blob/master/graphics/up1.gif?style=centerme) 
![](https://github.com/zachglick/Ising/blob/master/graphics/random1.gif) 
![](https://github.com/zachglick/Ising/blob/master/graphics/down1.gif)

Repeating this test multiple times showed that the behaviour of the up and down distributions was predictable (they remained near their initial magnetization). However, the random initial distribution converged to either a mostly-up or mostly-down distribution with apparent equal probability.

This agrees with Onsager's prediction. Spontaneous magnetization should be observed below the critical temperature.


  Next, the same test was performed on a 60x60 Ising model. 

![](https://github.com/zachglick/Ising/blob/master/graphics/up2.gif?) 
![](https://github.com/zachglick/Ising/blob/master/graphics/random2.gif) 
![](https://github.com/zachglick/Ising/blob/master/graphics/down2.gif)

Note that the random-spin distribution doesn't converge to either mostly-up or mostly-down. This result can be explained by the length of the Monte Carlo simulation. Although the same number of steps (10<sup>6</sup>) was taken, each individual spin experienced fewer moves on average. A fair comparison requires keeping the ratio of MC steps to spins consistent. Therefore, it's convenient to define a cycle as N<sup>2</sup> and run the larger Ising model for the name number of cycles:

![](https://github.com/zachglick/Ising/blob/master/graphics/up3.gif?) 
![](https://github.com/zachglick/Ising/blob/master/graphics/random3.gif) 
![](https://github.com/zachglick/Ising/blob/master/graphics/down3.gif)
  
This test shows shows behaviour nearly identical to the `20x20` model. However, each simulation requires 9 times the memory and time, so the rest of this project will use the smaller model with the assumption that it represents behaviour in the thermodynamic limit.