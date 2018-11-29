For convenience, all calculations in this part take place from the all-up starting state. Because of the symmetry of the spins, this doesn't affect the behaviour of the system after equilibration (outside of flipping the sign of the magnetization).

From the previous section. it's evident that the Ising model reaches equilibrium early in the simulation. The intensive expected values of ⟨e⟩, ⟨e<sup>2</sup>⟩, ⟨m⟩, and ⟨m<sup>2</sup>⟩ were calculated after a conservative equilibration period of 1500 cycles: These expectation values are used in the determination of σ<sub>e</sub> and σ<sub>m</sub>:

Both expected magnetization and energy vary with the temperature of the system. The following plots show these average values (± σ) as a function of temperature. The analytic Onsager magnetization is also plotted for reference:

![](https://github.com/zachglick/Ising/blob/master/graphics/temp_mag.png)

These results confirm the predicted relationship between the size of the fluctuation and the temperature. At low T (high βJ) the system is constrained around the all-up state. The average magnetization remains just below 1 with little variation.

Only at higher temperatures (lower βJ) are states with significant number of down spins sampled. By the critical temperature, the all-up and all-down spin states become equally likely, reducing the expected magnetization to 0. The size of the fluctuations continues to grow with temperature as the system can swing wildly between all state throughout the simulation.

Note the inaccuracy in sampling the magnetization near the critical temperature. This is a consequence of the discontinuity of the average magnetization function, as seen in Onsager's analytic expression. This inaccuracy could be accounted for by performing a much longer Monte Carlo simulation.

![](https://github.com/zachglick/Ising/blob/master/graphics/temp_energy.png)

At low T (high βJ), the expected energy of the system is at its lowest. This value steadily increases as temperature is increased (βJ is decreased). The relationship between temperature and energy can be explained by the temperature dependence of entropy. At higher temperatures, all states are more likely to be sampled, not just the few energetically favourable states with aligned spins. The fluctuation size can be explained with the same logic: the greater variety of states sampled at high temperatures corresponds to a greater variety of energies, increasing the size of the fluctuations.

Lastly, heat capacity can be computed from the fluctuations in energy using the relationship (in units of k<sub>B<sub>/J):
<p align="center"> 
σ<sub>E</sub><sup>2</sup> = k<sub>B</sub>T<sup>2</sup>C<sub>v</sub>
</p>
C<sub>v</sub> can also be determined numerically by the method of finite differences: 
<p align="center"> 
C<sub>v</sub> = -k<sub>B</sub>β<sup>2</sup> ΔE/Δβ
</p>

Both methods were used to determine C<sub>v</sub> at various temperatures:
![](https://github.com/zachglick/Ising/blob/master/graphics/temp_energy.png)

Note that the two methods are not completely equivalent. This may be due to the simple way in which the numerical derivative is taken. Only two small perturbations of βJ (± 0.01) are used to approximate the derivative. This could be improved by using a more sophisticated process of approximating the derivative and calculating additional perturbations.






  
