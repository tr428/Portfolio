---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Thermodynamic comparison of R-134a and R-1234yf for a fixed cooling capacity.
technologies:
  - Thermodynamics
  - Refrigeration Cycles
  - Property Tables
featured: true
image: /assets/images/thermo-cycle.png
imagealt: Refrigeration cycle showing the compressor, condenser, expansion valve, and evaporator
---

<style>
.thermo-writeup { line-height: 1.75; min-width: 0; }
.thermo-writeup h2 { margin-top: 2.5rem; padding-top: 1rem; border-top: 1px solid #ddd; }
.thermo-writeup h3 { margin-top: 1.75rem; }
.thermo-equation, .thermo-table { max-width: 100%; overflow-x: auto; margin: 1.3rem 0; padding: .4rem 0 .8rem; }
.thermo-equation mjx-container[display="true"] { text-align: left !important; margin: .5em 0 !important; }
.thermo-table table { width: 100%; border-collapse: collapse; font-size: .93em; }
.thermo-table th, .thermo-table td { padding: .65rem .8rem; border-bottom: 1px solid #ddd; text-align: left; vertical-align: top; }
.thermo-table th { font-weight: 600; white-space: nowrap; }
.thermo-table td:not(:last-child) { white-space: nowrap; }
@media (max-width: 650px) { .thermo-table table { min-width: 620px; } .thermo-equation { font-size: .9em; } }
</style>
<div class="thermo-writeup" markdown="0">

<div class="thermo-equation">\[\dot Q_e=6.50\ \text{kW}
\qquad
T_e=5^\circ\text{C}
\qquad
T_c=50^\circ\text{C}
\qquad
\eta_c=0.75\]</div>

<p>Steady state, negligible pressure losses, and negligible changes in kinetic and potential energy. Saturated vapor enters the compressor, saturated liquid leaves the condenser, and \(h_4=h_3\).</p>

<p>R-1234yf properties are from the supplied spreadsheet. R-134a comparison values are from the assignment.</p>

<h2>A) Operating pressures</h2>

<p>From the R-1234yf saturation temperature table:</p>

<div class="thermo-equation">\[P_1=P_4=P_{\text{sat}}(5^\circ\text{C})
=\boxed{3.73075\ \text{bar abs}}\]</div>

<div class="thermo-equation">\[P_2=P_3=P_{\text{sat}}(50^\circ\text{C})
=\boxed{13.023\ \text{bar abs}}\]</div>

<p>Both temperatures are listed in the table, so no interpolation is needed.</p>

<div class="thermo-equation">\[r_p=\frac{P_2}{P_1}
=\frac{13.023}{3.73075}
=\boxed{3.491}\]</div>

<p>Compared to R-134a:</p>

<div class="thermo-equation">\[\%\Delta r_p
=\frac{3.49072-3.64}{3.64}(100)
=\boxed{-4.10\%}\]</div>

<h2>B) State properties</h2>

<h3>1) State 1: saturated vapor at \(5^\circ\)C</h3>

<div class="thermo-equation">\[h_1=h_g(5^\circ\text{C})
=\boxed{366.52\ \text{kJ/kg}}\]</div>

<div class="thermo-equation">\[s_1=s_g(5^\circ\text{C})
=\boxed{1.5987\ \text{kJ/(kg}\cdot\text{K)}}\]</div>

<div class="thermo-equation">\[v_1=v_g(5^\circ\text{C})
=\boxed{0.048235\ \text{m}^3/\text{kg}}\]</div>

<h3>2) State 3: saturated liquid at \(50^\circ\)C</h3>

<div class="thermo-equation">\[h_3=h_f(50^\circ\text{C})
=\boxed{269.85\ \text{kJ/kg}}\]</div>

<h3>3) State 4: expansion-valve outlet</h3>

<div class="thermo-equation">\[h_4=h_3=\boxed{269.85\ \text{kJ/kg}}\]</div>

<p>At \(5^\circ\)C:</p>

<div class="thermo-equation">\[h_f=206.51\ \text{kJ/kg},
\qquad
h_{fg}=160.01\ \text{kJ/kg}\]</div>

<div class="thermo-equation">\[h_4=h_f+x_4h_{fg}\]</div>

<div class="thermo-equation">\[x_4=\frac{h_4-h_f}{h_{fg}}
=\frac{269.85-206.51}{160.01}
=\boxed{0.39585}\]</div>

<p>Since \(0&lt;x_4&lt;1\), state 4 is a saturated mixture:</p>

<div class="thermo-equation">\[\boxed{T_4=5^\circ\text{C}}\]</div>

<h3>4) State \(2s\): isentropic compressor outlet</h3>

<div class="thermo-equation">\[s_{2s}=s_1=1.5987\ \text{kJ/(kg}\cdot\text{K)}\]</div>

<div class="thermo-equation">\[P_{2s}=P_2=13.023\ \text{bar abs}\]</div>

<p>At this pressure, \(T_{\text{sat}}=50^\circ\)C:</p>

<div class="thermo-equation">\[s_f=1.2312,\qquad
s_g=1.6092
\quad \text{kJ/(kg}\cdot\text{K)}\]</div>

<div class="thermo-equation">\[s_f&lt;s_{2s}&lt;s_g\]</div>

<p>Therefore, state \(2s\) is inside the saturation dome.</p>

<div class="thermo-equation">\[x_{2s}
=\frac{s_{2s}-s_f}{s_g-s_f}
=\frac{1.5987-1.2312}{1.6092-1.2312}
=\boxed{0.97222}\]</div>

<p>At \(50^\circ\)C:</p>

<div class="thermo-equation">\[h_f=269.85\ \text{kJ/kg},
\qquad
h_{fg}=122.13\ \text{kJ/kg}\]</div>

<div class="thermo-equation">\[h_{2s}=h_f+x_{2s}h_{fg}\]</div>

<div class="thermo-equation">\[h_{2s}=269.85+(0.972222)(122.13)
=\boxed{388.5875\ \text{kJ/kg}}\]</div>

<p>No superheated-table interpolation is needed because state \(2s\) is a saturated mixture.</p>

<h3>5) State 2: actual compressor outlet</h3>

<div class="thermo-equation">\[\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}\]</div>

<div class="thermo-equation">\[h_2=h_1+\frac{h_{2s}-h_1}{\eta_c}\]</div>

<div class="thermo-equation">\[h_2=366.52+\frac{388.5875-366.52}{0.75}
=\boxed{395.9433\ \text{kJ/kg}}\]</div>

<p>At \(P_2\), the saturated-vapor enthalpy is:</p>

<div class="thermo-equation">\[h_g=391.98\ \text{kJ/kg}\]</div>

<div class="thermo-equation">\[h_2&gt;h_g
\quad\Rightarrow\quad
\boxed{\text{State 2 is superheated vapor, }T_2&gt;50^\circ\text{C}}\]</div>

<h3>State table</h3>

<div class="thermo-table"><table><thead><tr><th scope="col">State</th><th scope="col">\(P\) (bar abs)</th><th scope="col">\(h\) (kJ/kg)</th><th scope="col">Temperature / phase</th></tr></thead><tbody><tr><td>1</td><td>3.73075</td><td>366.52</td><td>\(5^\circ\)C, saturated vapor</td></tr><tr><td>\(2s\)</td><td>13.023</td><td>388.5875</td><td>\(50^\circ\)C, saturated mixture, \(x_{2s}=0.97222\)</td></tr><tr><td>2</td><td>13.023</td><td>395.9433</td><td>Superheated vapor, \(T_2&gt;50^\circ\)C</td></tr><tr><td>3</td><td>13.023</td><td>269.85</td><td>\(50^\circ\)C, saturated liquid</td></tr><tr><td>4</td><td>3.73075</td><td>269.85</td><td>\(5^\circ\)C, saturated mixture, \(x_4=0.39585\)</td></tr></tbody></table></div>

<div class="thermo-equation">\[s_1=s_{2s}=1.5987\ \text{kJ/(kg}\cdot\text{K)},
\qquad
v_1=0.048235\ \text{m}^3/\text{kg}\]</div>

<h2>C) System performance</h2>

<h3>1) Refrigeration effect</h3>

<div class="thermo-equation">\[q_e=h_1-h_4
=366.52-269.85
=\boxed{96.67\ \text{kJ/kg}}\]</div>

<h3>2) Mass flow rate</h3>

<div class="thermo-equation">\[\dot Q_e=\dot m(h_1-h_4)\]</div>

<div class="thermo-equation">\[\dot m=\frac{\dot Q_e}{q_e}
=\frac{6.50}{96.67}
=\boxed{0.067239\ \text{kg/s}}\]</div>

<h3>3) Compressor power</h3>

<div class="thermo-equation">\[w_c=h_2-h_1
=395.9433-366.52
=29.4233\ \text{kJ/kg}\]</div>

<div class="thermo-equation">\[\dot W_c=\dot m(h_2-h_1)
=(0.067239)(29.4233)
=\boxed{1.9784\ \text{kW}}\]</div>

<h3>4) Cooling COP</h3>

<div class="thermo-equation">\[\text{COP}_R
=\frac{\dot Q_e}{\dot W_c}
=\frac{6.50}{1.9784}
=\boxed{3.2855}\]</div>

<h3>5) Condenser heat rejection</h3>

<div class="thermo-equation">\[\dot Q_c=\dot Q_e+\dot W_c
=6.50+1.9784
=\boxed{8.4784\ \text{kW}}\]</div>

<p>Check:</p>

<div class="thermo-equation">\[\dot m(h_2-h_3)
=(0.067239)(395.9433-269.85)
=8.4784\ \text{kW}\]</div>

<h3>6) Compressor inlet volumetric flow rate</h3>

<div class="thermo-equation">\[\dot V_1=\dot m v_1
=(0.067239)(0.048235)
=\boxed{0.00324328\ \text{m}^3/\text{s}}\]</div>

<div class="thermo-equation">\[\dot V_1=(0.00324328)(3600)
=\boxed{11.6758\ \text{m}^3/\text{h}}\]</div>

<h2>D) Comparison with R-134a</h2>

<div class="thermo-equation">\[\%\Delta Y
=\frac{Y_{\text{yf}}-Y_{\text{134a}}}{Y_{\text{134a}}}(100)\]</div>

<h3>1) Mass flow rate</h3>

<div class="thermo-equation">\[\%\Delta\dot m
=\frac{0.067239-0.05031}{0.05031}(100)
=\boxed{33.65\%\text{ increase}}\]</div>

<h3>2) Inlet volumetric flow rate</h3>

<div class="thermo-equation">\[\%\Delta\dot V_1
=\frac{11.6758-10.19}{10.19}(100)
=\boxed{14.58\%\text{ increase}}\]</div>

<h3>3) Compressor displacement</h3>

<div class="thermo-equation">\[\dot V_1=\eta_vV_dN\]</div>

<p>With the same \(\eta_v\) and \(N\):</p>

<div class="thermo-equation">\[\frac{V_{d,\text{yf}}}{V_{d,\text{134a}}}
=\frac{\dot V_{1,\text{yf}}}{\dot V_{1,\text{134a}}}
=\frac{11.6758}{10.19}
=\boxed{1.1458}\]</div>

<div class="thermo-equation">\[\boxed{\text{Required displacement increases by }14.58\%}\]</div>

<h3>4) Compressor power</h3>

<div class="thermo-equation">\[\Delta\dot W_c=1.9784-1.79
=\boxed{0.1884\ \text{kW}}\]</div>

<div class="thermo-equation">\[\%\Delta\dot W_c
=\frac{1.9784-1.79}{1.79}(100)
=\boxed{10.52\%\text{ increase}}\]</div>

<h3>5) Cooling COP</h3>

<div class="thermo-equation">\[\%\Delta\text{COP}_R
=\frac{3.2855-3.63}{3.63}(100)
=\boxed{-9.49\%}\]</div>

<h3>6) Condenser heat rejection</h3>

<div class="thermo-equation">\[\Delta\dot Q_c=8.4784-8.29
=\boxed{0.1884\ \text{kW}}\]</div>

<div class="thermo-equation">\[\%\Delta\dot Q_c
=\frac{8.4784-8.29}{8.29}(100)
=\boxed{2.27\%\text{ increase}}\]</div>

<h3>7) Operating pressures</h3>

<p>Evaporator:</p>

<div class="thermo-equation">\[\Delta P_e=3.73075-3.626
=\boxed{0.10475\ \text{bar}}\]</div>

<div class="thermo-equation">\[\%\Delta P_e
=\frac{3.73075-3.626}{3.626}(100)
=\boxed{2.89\%\text{ increase}}\]</div>

<p>Condenser:</p>

<div class="thermo-equation">\[\Delta P_c=13.023-13.189
=\boxed{-0.166\ \text{bar}}\]</div>

<div class="thermo-equation">\[\%\Delta P_c
=\frac{13.023-13.189}{13.189}(100)
=\boxed{-1.26\%}\]</div>

<h3>Comparison table</h3>

<div class="thermo-table"><table><thead><tr><th scope="col">Quantity</th><th scope="col">R-134a</th><th scope="col">R-1234yf</th><th scope="col">Change</th></tr></thead><tbody><tr><td>Cooling capacity (kW)</td><td>6.50</td><td>6.50</td><td>0%</td></tr><tr><td>Evaporator pressure (bar abs)</td><td>3.626</td><td>3.73075</td><td>\(+2.89\%\)</td></tr><tr><td>Condenser pressure (bar abs)</td><td>13.189</td><td>13.023</td><td>\(-1.26\%\)</td></tr><tr><td>Pressure ratio</td><td>3.64</td><td>3.4907</td><td>\(-4.10\%\)</td></tr><tr><td>Refrigeration effect (kJ/kg)</td><td>129.20</td><td>96.67</td><td>\(-25.18\%\)</td></tr><tr><td>Mass flow rate (kg/s)</td><td>0.05031</td><td>0.067239</td><td>\(+33.65\%\)</td></tr><tr><td>Discharge enthalpy (kJ/kg)</td><td>286.22</td><td>395.9433</td><td>---</td></tr><tr><td>Compressor power (kW)</td><td>1.79</td><td>1.9784</td><td>\(+10.52\%\)</td></tr><tr><td>Cooling COP</td><td>3.63</td><td>3.2855</td><td>\(-9.49\%\)</td></tr><tr><td>Condenser heat rejection (kW)</td><td>8.29</td><td>8.4784</td><td>\(+2.27\%\)</td></tr><tr><td>Inlet volume flow (m\(^3\)/h)</td><td>10.19</td><td>11.6758</td><td>\(+14.58\%\)</td></tr><tr><td>Valve outlet quality</td><td>0.329</td><td>0.39585</td><td>---</td></tr></tbody></table></div>

<p>Percent changes use the supplied rounded R-134a baseline. Absolute discharge enthalpies are not compared by percentage because the refrigerant tables may use different reference states.</p>

<h3>8) Engineering discussion</h3>

<p>R-1234yf has a lower refrigeration effect, so more refrigerant must flow through the evaporator to maintain the same cooling capacity. The required mass flow increases by \(33.65\%\).</p>

<p>The inlet specific volume is lower, so the inlet volume flow only increases by \(14.58\%\). With the same compressor speed and volumetric efficiency, the compressor displacement must increase by \(14.58\%\).</p>

<p>Compressor power increases by \(10.52\%\), even though the pressure ratio decreases. Since cooling capacity stays constant, the COP decreases by \(9.49\%\). The condenser must also reject \(2.27\%\) more heat at the specified condensing temperature.</p>

<p>The expansion valve must accommodate a higher mass flow with different refrigerant properties and operating pressures. Its sizing and calibration therefore need to be checked. The required valve size cannot be determined from the mass-flow increase alone because density, pressure drop, and flashing behavior also affect flow.</p>

<p>These results show that keeping the cooling capacity and temperatures the same does not keep the compressor and valve requirements the same.</p>

</div>

<script>
window.MathJax = {
  tex: {
    inlineMath: [['\\(', '\\)']],
    displayMath: [['\\[', '\\]']],
    processEscapes: true
  },
  chtml: { displayAlign: 'left' }
};
</script>
<script id="thermo-mathjax" defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>
