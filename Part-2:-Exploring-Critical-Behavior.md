
From the previous section. it's evident that the Ising model reaches equilibrium early in the simulation. The expected values of ⟨E⟩, ⟨E<sup>2</sup>⟩, ⟨M⟩, and ⟨M<sup>2</sup>⟩ were calculated after a conservative equilibration period of 1500 cycles: These expectation values are used in the determination of σ<sub>E</sub> and σ<sub>M</sub>:

Magnetization and energy vary with the temperature of the system. The following plots show these average values ± σ as a function of temperature. The analytic Onsager magnetization is also plotted for reference:

![](https://github.com/zachglick/Ising/blob/master/graphics/temp_mag.png)
![](https://github.com/zachglick/Ising/blob/master/graphics/temp_energy.png)

Note the discontinuity at the critical temperature. These results confirm the prediction in lecture that fluctuation of the average magnetization diverges with temperature. It's also interesting that the numerical Monte Carlo results become less reliable near the critical temperature. This is likely related to the discontinuity of the derivative.

Lastly, heat capacity can be computed from the fluctuations in energy using the relationship:

<p align="center"> 
σ<sub>E</sub><sup>2</sup> = k<sub>B</sub>T<sup>2</sup>C<sub>v</sub>
</p>
This quantity can also be determined numerically by the method of finite differences: 
<p align="center"> 
C<sub>v</sub> = -k<sub>B</sub>β<sup>2</sup> ΔE/Δβ
</p>








  
