---
layout: project
title: Pratt Truss Pedestrian Bridge
description: Structural analysis and member selection for a 12 m pedestrian bridge.
technologies:
  - Statics
  - Structural Analysis
  - Truss Design
featured: true
image: /assets/images/geometry.png
imagealt: Dimensioned drawing of the Pratt truss pedestrian bridge
---

<style>
img[src*="geometry.png"] {
  width: 100% !important;
  height: auto !important;
  max-height: none !important;
  aspect-ratio: auto !important;
  object-fit: contain !important;
}

.truss-writeup { line-height: 1.75; min-width: 0; }
.truss-writeup h2 { margin-top: 2.5rem; padding-top: 1rem; border-top: 1px solid #ddd; }
.truss-writeup h3 { margin-top: 1.75rem; }
.truss-writeup figure { margin: 1.5rem auto; text-align: center; }
.truss-writeup figure img { display: block; width: auto; max-width: 100%; height: auto; max-height: none; object-fit: contain; margin: auto; border-radius: 0; }
.truss-writeup .truss-large { max-width: 850px; }
.truss-joint { display: grid; grid-template-columns: minmax(100px, 22%) minmax(0, 1fr); gap: 1.5rem; align-items: start; }
.truss-writeup .truss-joint-diagram { margin: 1rem 0; }
.truss-joint-work { min-width: 0; }
.truss-equation, .truss-table { max-width: 100%; overflow-x: auto; margin: 1.3rem 0; padding-bottom: .4rem; }
.truss-equation mjx-container[display="true"] { text-align: left !important; margin: .5em 0 !important; }
.truss-table table { width: 100%; border-collapse: collapse; font-size: .93em; }
.truss-table th, .truss-table td { padding: .65rem .8rem; border-bottom: 1px solid #ddd; text-align: left; white-space: nowrap; }
.truss-table th { font-weight: 600; }
@media (max-width: 650px) { .truss-joint { grid-template-columns: minmax(0,1fr); gap: .25rem; } .truss-writeup .truss-joint-diagram { max-width: 240px; margin: 1rem auto; } }
</style>
<div class="truss-writeup" markdown="0">
<h2>Project Overview</h2>

<p>The objective of this project is to design a lightweight pedestrian bridge that&#x27;s 12m long capable of supporting a uniformly distributed pedestrian load of 30kN. The design must maintain a factor of safety of at least 2 and make sure that the vertical deflection is less than 25mm. My goal was to select geometry and a member cross-section such that the mass is minimized while satisfying these requirements.</p>

<h2>Geometry Choice</h2>

<p>I selected a symmetric pratt truss with a height of 3m and 6 panels each 2m long (12m total length). The bridge consists of 2 identical longitudinal trusses spaced 2m apart. This arrangement provides rigidity and allows calculation of member forces via the method of joints. The 3m height uses the maximum allowed height to reduce the amount of force needed to counter bending.</p>

<h2>Assumptions+Loading</h2>

<p>I modeled each side as a planar truss constructed from straight members connected by ideal pin joints. The supports consist of a pin at A and a roller at G. This allows the force to be distributed equally across the two longitudinal trusses; this way, each truss carries 15 kN of force. For the final calculations, I included the self-weight of every member in the truss by applying half of each member&#x27;s weight to the end joints.</p>

<h2>Member Force Analysis</h2>

<p>First, I calculated the support reactions and member forces using the pedestrian loading. I made the assumption that all members act in tension and corrected it after converting any negative results to compression. Since the truss is completely symmetric about JD, I found the forces for the left half of the truss then applied it to the corresponding members on the right side. Accordingly, I found that JD was zero force member (ZFM).</p>

<h2>Geometry and support reactions</h2>

<figure class="truss-large"><img src="{{ "/assets/images/geometry.png" | relative_url }}" alt="Dimensioned Pratt truss geometry" loading="lazy"></figure>

<figure class="truss-large"><img src="{{ "/assets/images/distributed_load.png" | relative_url }}" alt="Distributed pedestrian loading and support reactions" loading="lazy"></figure>

<p>For one side truss, the distributed pedestrian load is \(1.25\ \mathrm{kN/m}\).</p>

<div class="truss-equation">\[W_{\mathrm{tot}}=wL=(1.25)(12)=\boxed{15\ \mathrm{kN}}\]</div>

<p>The resultant acts \(6\ \mathrm{m}\) from the left support.</p>

<div class="truss-equation">\[\begin{aligned}\sum M_A=0:&amp;\qquad G_y(12)-15(6)=0
&amp;\Rightarrow\quad \boxed{G_y=7.50\ \mathrm{kN}\text{ upward}}\\
\sum F_y=0:&amp;\qquad A_y+7.50-15=0
&amp;\Rightarrow\quad \boxed{A_y=7.50\ \mathrm{kN}\text{ upward}}\end{aligned}\]</div>

<div class="truss-equation">\[\boxed{A_x=0}\]</div>

<h2>Member-force analysis: pedestrian loading</h2>

<figure class="truss-large"><img src="{{ "/assets/images/resultant.png" | relative_url }}" alt="Equivalent resultant and support reactions" loading="lazy"></figure>

<p>Equivalent resultant for whole-truss equilibrium only.</p>

<p>The truss is symmetric about JD. Corresponding members have equal force magnitudes and the same classification as tension or compression.</p>

<h3>Geometry</h3>

<p>Each panel has a horizontal distance of \(2\ \mathrm{m}\) and a vertical distance of \(3\ \mathrm{m}\). With \(\theta\) measured from horizontal:</p>

<div class="truss-equation">\[L_d=\sqrt{2^2+3^2}=\sqrt{13}\ \mathrm{m},\qquad
\sin\theta=\frac{3}{\sqrt{13}},\qquad
\cos\theta=\frac{2}{\sqrt{13}}.\]</div>

<h3>Loads transferred to the bottom joints</h3>

<p>The pedestrian load on each side truss is \(15\ \mathrm{kN}\):</p>

<div class="truss-equation">\[w=\frac{15}{12}=1.25\ \mathrm{kN/m}.\]</div>

<p>Assuming the deck transfers the load to the bottom joints:</p>

<div class="truss-equation">\[P_A=P_G=(1.25)(1)=\boxed{1.25\ \mathrm{kN}}\text{ downward}\]</div>

<div class="truss-equation">\[P_B=P_C=P_D=P_E=P_F=(1.25)(2)=\boxed{2.50\ \mathrm{kN}}\text{ downward}\]</div>

<p>Since \(A_y=G_y=7.50\ \mathrm{kN}\), the net external vertical force at each end joint is</p>

<div class="truss-equation">\[7.50-1.25=\boxed{6.25\ \mathrm{kN}\text{ upward}}.\]</div>

<h2>Joint calculations</h2>

<p>Member forces are assumed to act in tension. Negative results indicate compression.</p>

<h3>Joint A</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_A.png" | relative_url }}" alt="Free-body diagram: joint A" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;7.50-1.25+\frac{3}{\sqrt{13}}F_{AH}=0\\
&amp;F_{AH}=-6.25\frac{\sqrt{13}}{3}\\
&amp;\boxed{F_{AH}=-7.5116\ \mathrm{kN}\quad(\mathrm C)}\end{aligned}\]</div>

<div class="truss-equation">\[\begin{aligned}\sum F_x=0:\quad&amp;F_{AB}+\frac{2}{\sqrt{13}}F_{AH}=0\\
&amp;F_{AB}=-\frac{2}{\sqrt{13}}\left(-6.25\frac{\sqrt{13}}{3}\right)\\
&amp;\boxed{F_{AB}=4.1667\ \mathrm{kN}\quad(\mathrm T)}\end{aligned}\]</div></div></div>

<h3>Joint B</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_B.png" | relative_url }}" alt="Free-body diagram: joint B" loading="lazy"></figure><div class="truss-joint-work"><p>Interior joints receive \(w(2)=(1.25)(2)=2.50\ \mathrm{kN}\) downward.</p>

<div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;F_{BH}-2.50=0\\
&amp;\boxed{F_{BH}=2.5000\ \mathrm{kN}\quad(\mathrm T)}\\
\sum F_x=0:\quad&amp;F_{BC}-F_{AB}=0\\
&amp;\boxed{F_{BC}=4.1667\ \mathrm{kN}\quad(\mathrm T)}\end{aligned}\]</div></div></div>

<h3>Joint H</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_H.png" | relative_url }}" alt="Free-body diagram: joint H" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;-\frac{3}{\sqrt{13}}F_{AH}-F_{BH}-\frac{3}{\sqrt{13}}F_{HC}=0\\
&amp;6.25-2.50-\frac{3}{\sqrt{13}}F_{HC}=0\\
&amp;\boxed{F_{HC}=4.5069\ \mathrm{kN}\quad(\mathrm T)}\\
\sum F_x=0:\quad&amp;-\frac{2}{\sqrt{13}}F_{AH}+\frac{2}{\sqrt{13}}F_{HC}+F_{HI}=0\\
&amp;4.1667+2.50+F_{HI}=0\\
&amp;\boxed{F_{HI}=-6.6667\ \mathrm{kN}\quad(\mathrm C)}\end{aligned}\]</div></div></div>

<h2>Joint calculations (continued)</h2>

<h3>Joint C</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_C.png" | relative_url }}" alt="Free-body diagram: joint C" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;\frac{3}{\sqrt{13}}F_{HC}+F_{CI}-2.50=0\\
&amp;3.75+F_{CI}-2.50=0\\
&amp;\boxed{F_{CI}=-1.2500\ \mathrm{kN}\quad(\mathrm C)}\\
\sum F_x=0:\quad&amp;-F_{BC}+F_{CD}-\frac{2}{\sqrt{13}}F_{HC}=0\\
&amp;-4.1667+F_{CD}-2.50=0\\
&amp;\boxed{F_{CD}=6.6667\ \mathrm{kN}\quad(\mathrm T)}\end{aligned}\]</div></div></div>

<p>The joint C sketch shows member-force directions; its \(2.50\ \mathrm{kN}\) downward external load is included in the equations.</p>

<h3>Joint I</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_I.png" | relative_url }}" alt="Free-body diagram: joint I" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;-F_{CI}-\frac{3}{\sqrt{13}}F_{ID}=0\\
&amp;1.25-\frac{3}{\sqrt{13}}F_{ID}=0\\
&amp;\boxed{F_{ID}=1.5023\ \mathrm{kN}\quad(\mathrm T)}\\
\sum F_x=0:\quad&amp;-F_{HI}+F_{IJ}+\frac{2}{\sqrt{13}}F_{ID}=0\\
&amp;6.6667+F_{IJ}+0.8333=0\\
&amp;\boxed{F_{IJ}=-7.5000\ \mathrm{kN}\quad(\mathrm C)}\end{aligned}\]</div></div></div>

<h3>Joint J</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_J.png" | relative_url }}" alt="Free-body diagram: joint J" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;-F_{JD}=0
&amp;\Rightarrow\quad \boxed{F_{JD}=0}\\
\sum F_x=0:\quad&amp;-F_{IJ}+F_{JK}=0
&amp;\Rightarrow\quad \boxed{F_{JK}=-7.5000\ \mathrm{kN}\quad(\mathrm C)}\end{aligned}\]</div></div></div>

<h2>Member-force summary</h2>

<p>By symmetry about JD, corresponding right-side members have the same forces as the calculated left-side members.</p>

<div class="truss-table"><table><thead><tr><th scope="col">Members</th><th scope="col">Force magnitude (kN)</th><th scope="col">Tension / compression</th></tr></thead><tbody><tr><td>AB, FG</td><td>4.1667</td><td>Tension</td></tr><tr><td>BC, EF</td><td>4.1667</td><td>Tension</td></tr><tr><td>CD, DE</td><td>6.6667</td><td>Tension</td></tr><tr><td>HI, KL</td><td>6.6667</td><td>Compression</td></tr><tr><td>IJ, JK</td><td>7.5000</td><td>Compression</td></tr><tr><td>CI, EK</td><td>1.2500</td><td>Compression</td></tr><tr><td>BH, FL</td><td>2.5000</td><td>Tension</td></tr><tr><td>DJ</td><td>0</td><td>Zero force</td></tr><tr><td>AH, LG</td><td>7.5116</td><td>Compression</td></tr><tr><td>HC, EL</td><td>4.5069</td><td>Tension</td></tr><tr><td>ID, DK</td><td>1.5023</td><td>Tension</td></tr></tbody></table></div>

<h2>Material and cross-section selection</h2>

<p>I selected steel with an assumed yield strength of 345 MPa, an elastic modulus of 200000 MPa, and a density of 7850 kg/m<sup>3</sup>. The selected members are hollow square tubes with outside dimensions of 50 \(\times\) 50 mm and a wall thickness of 3 mm. The hollow section places material away from the centroid, providing bending stiffness with less mass than a solid section of the same outside dimensions.</p>

<p>Use hollow \(50\times50\times3\ \mathrm{mm}\) square steel tubing.</p>

<div class="truss-equation">\[\sigma_y=345\ \mathrm{MPa},\qquad E=200000\ \mathrm{MPa},\qquad
\rho=7850\ \mathrm{kg/m^3}\]</div>

<div class="truss-equation">\[b=h=50\ \mathrm{mm},\qquad t=3\ \mathrm{mm},\qquad
b_i=h_i=50-2(3)=44\ \mathrm{mm}\]</div>

<div class="truss-equation">\[\begin{aligned}A&amp;=bh-b_ih_i=50(50)-44(44)\\
&amp;=\boxed{564\ \mathrm{mm^2}=0.000564\ \mathrm{m^2}}\\
I_x=I_y&amp;=\frac{50(50)^3}{12}-\frac{44(44)^3}{12}\\
&amp;=\boxed{208492\ \mathrm{mm^4}}\end{aligned}\]</div>

<p>The hollow square section has stiffness about both axes and uses less material than a solid square with the same outside dimensions.</p>

<h2>Mass and member self-weight</h2>

<div class="truss-equation">\[\begin{aligned}L_{\mathrm{total}}
&amp;=6(2)+4(2)+5(3)+6\sqrt{2^2+3^2}\\
&amp;=\boxed{56.6333\ \mathrm{m}}\\
\frac{m}{L}&amp;=\rho A=7850(0.000564)=\boxed{4.4274\ \mathrm{kg/m}}\\
m_{\mathrm{side}}&amp;=(4.4274)(56.6333)=\boxed{250.74\ \mathrm{kg}}\\
m_{\mathrm{tot}}&amp;=2m_{\mathrm{side}}=\boxed{501.48\ \mathrm{kg}}\\
W_{\mathrm{side}}&amp;=m_{\mathrm{side}}g=(250.7383)(9.81)\\
&amp;=2459.74\ \mathrm{N}=\boxed{2.45974\ \mathrm{kN}}\\
w_{\mathrm{member}}&amp;=\frac{(4.4274)(9.81)}{1000}
=\boxed{0.043433\ \mathrm{kN/m}}\\
W_{\mathrm{member}}&amp;=w_{\mathrm{member}}L\end{aligned}\]</div>

<p>Half of each member&#x27;s self-weight is applied to each of its end joints.</p>

<div class="truss-table"><table><thead><tr><th scope="col">Joint(s)</th><th scope="col">Self-weight (kN)</th><th scope="col">Pedestrian load (kN)</th><th scope="col">Total load (kN)</th></tr></thead><tbody><tr><td>A, G</td><td>0.121732</td><td>1.25</td><td>1.371732</td></tr><tr><td>B, F</td><td>0.152015</td><td>2.50</td><td>2.652015</td></tr><tr><td>C, E</td><td>0.230314</td><td>2.50</td><td>2.730314</td></tr><tr><td>D</td><td>0.308614</td><td>2.50</td><td>2.808614</td></tr><tr><td>H, L</td><td>0.265181</td><td>0</td><td>0.265181</td></tr><tr><td>I, K</td><td>0.230314</td><td>0</td><td>0.230314</td></tr><tr><td>J</td><td>0.152015</td><td>0</td><td>0.152015</td></tr></tbody></table></div>

<p>All table entries are downward loads per joint.</p>

<h2>Updated member calculations</h2>

<p>The same method of joints was used, with member self-weight added to the joint loads. Joint H is shown as an example.</p>

<div class="truss-equation">\[A_y=G_y=\frac{15+2.459743}{2}
=\boxed{8.729871\ \mathrm{kN}},\qquad \boxed{A_x=0}\]</div>

<h3>Joint H</h3><div class="truss-joint"><figure class="truss-joint-diagram"><img src="{{ "/assets/images/joint_H_selfweight.png" | relative_url }}" alt="Free-body diagram: joint H with self-weight" loading="lazy"></figure><div class="truss-joint-work"><div class="truss-equation">\[F_{AH}=-8.8434\ \mathrm{kN},\qquad F_{BH}=2.6520\ \mathrm{kN}\]</div>

<div class="truss-equation">\[\begin{aligned}\sum F_y=0:\quad&amp;-\frac{3}{\sqrt{13}}F_{AH}-F_{BH}
-\frac{3}{\sqrt{13}}F_{HC}-0.265181=0\\
&amp;\boxed{F_{HC}=5.3373\ \mathrm{kN}\quad(\mathrm T)}\\
\sum F_x=0:\quad&amp;-\frac{2}{\sqrt{13}}F_{AH}
+\frac{2}{\sqrt{13}}F_{HC}+F_{HI}=0\\
&amp;\boxed{F_{HI}=-7.8661\ \mathrm{kN}\quad(\mathrm C)}\end{aligned}\]</div></div></div>

<div class="truss-table"><table><thead><tr><th scope="col">Members</th><th scope="col">Force magnitude (kN)</th><th scope="col">Tension / compression</th></tr></thead><tbody><tr><td>AB, FG</td><td>4.9054</td><td>Tension</td></tr><tr><td>BC, EF</td><td>4.9054</td><td>Tension</td></tr><tr><td>CD, DE</td><td>7.8661</td><td>Tension</td></tr><tr><td>HI, KL</td><td>7.8661</td><td>Compression</td></tr><tr><td>IJ, JK</td><td>8.8529</td><td>Compression</td></tr><tr><td>BH, FL</td><td>2.6520</td><td>Tension</td></tr><tr><td>CI, EK</td><td>1.7106</td><td>Compression</td></tr><tr><td>DJ</td><td>0.1520</td><td>Compression</td></tr><tr><td>AH, LG</td><td>8.8434</td><td>Compression</td></tr><tr><td>HC, EL</td><td>5.3373</td><td>Tension</td></tr><tr><td>ID, DK</td><td>1.7791</td><td>Tension</td></tr></tbody></table></div>

<h2>Stress and yielding check</h2>

<p>Using the updated member forces, the largest axial force magnitude is 8.8529 kN in members IJ and JK. This produces a maximum axial stress magnitude of 15.70 MPa. Comparing this stress with the assumed steel yield strength gives a yielding factor of safety of 21.98, which exceeds the required minimum of 2.</p>

<div class="truss-equation">\[\sigma=\frac{F}{A},\qquad
|F_{\max}|=8.8529\ \mathrm{kN}=8852.9\ \mathrm{N}\]</div>

<div class="truss-equation">\[|\sigma_{\max}|=\frac{8852.9}{564}=\boxed{15.70\ \mathrm{MPa}}\]</div>

<div class="truss-equation">\[\eta=\frac{\sigma_y}{|\sigma_{\max}|}
=\frac{345}{15.6967}=\boxed{21.98&gt;2}\]</div>

<h2>Buckling check</h2>

<div class="truss-equation">\[P_{\mathrm{cr}}=\frac{\pi^2EI}{L^2},\qquad
\eta_b=\frac{P_{\mathrm{cr}}}{|F|}\]</div>

<p>Check AH and LG first because they are the longest compression members.</p>

<div class="truss-equation">\[L=\sqrt{13}\ \mathrm{m}=3605.55\ \mathrm{mm}\]</div>

<div class="truss-equation">\[P_{\mathrm{cr}}
=\frac{\pi^2(200000)(208492)}{3605.55^2}
=31657.4\ \mathrm{N}
=\boxed{31.6574\ \mathrm{kN}}\]</div>

<div class="truss-equation">\[\eta_b=\frac{31.6574}{8.8434}=\boxed{3.58}\]</div>

<p>The same procedure was applied to the other compression members.</p>

<div class="truss-table"><table><thead><tr><th scope="col">Members</th><th scope="col">\(L\) (m)</th><th scope="col">\(P_{\mathrm{cr}}\) (kN)</th><th scope="col">\(|F|\) (kN)</th><th scope="col">\(\eta_b\)</th></tr></thead><tbody><tr><td>AH, LG</td><td>3.60555</td><td>31.6574</td><td>8.8434</td><td>3.58</td></tr><tr><td>HI, KL</td><td>2</td><td>102.8866</td><td>7.8661</td><td>13.08</td></tr><tr><td>IJ, JK</td><td>2</td><td>102.8866</td><td>8.8529</td><td>11.62</td></tr><tr><td>CI, EK</td><td>3</td><td>45.7274</td><td>1.7106</td><td>26.73</td></tr><tr><td>DJ</td><td>3</td><td>45.7274</td><td>0.1520</td><td>300.81</td></tr></tbody></table></div>

<div class="truss-equation">\[\boxed{\eta_{b,\min}=3.58&gt;2}\]</div>

<h2>Unit-load deflection</h2>

<p>I used the unit-load method to calculate the vertical displacement at joint D. The actual member forces include pedestrian loading and member self-weight. I applied a virtual downward unit load at D and summed the member contributions using their forces, lengths, cross-sectional area, and elastic modulus. The calculated downward displacement at D is 1.460 mm, which is below the allowable vertical deflection of 25 mm.</p>

<div class="truss-equation">\[\delta_D=\sum_i\frac{F_i\widehat F_iL_i}{EA}\]</div>

<p>\(F_i\) is the signed member force from pedestrian loading and self-weight. \(\widehat F_i\) is the member force due to a \(1\ \mathrm{kN}\) downward load at D, divided by that \(1\ \mathrm{kN}\) load.</p>

<div class="truss-table"><table><thead><tr><th scope="col">Members</th><th scope="col">\(F_i\) (kN)</th><th scope="col">\(\widehat F_i\)</th><th scope="col">\(L_i\) (m)</th><th scope="col">Group \(F_i\widehat F_iL_i\) (kN\(\cdot\)m)</th></tr></thead><tbody><tr><td>AB, FG</td><td>4.9054</td><td>\(1/3\)</td><td>2</td><td>6.5406</td></tr><tr><td>BC, EF</td><td>4.9054</td><td>\(1/3\)</td><td>2</td><td>6.5406</td></tr><tr><td>CD, DE</td><td>7.8661</td><td>\(2/3\)</td><td>2</td><td>20.9761</td></tr><tr><td>HI, KL</td><td>\(-7.8661\)</td><td>\(-2/3\)</td><td>2</td><td>20.9761</td></tr><tr><td>IJ, JK</td><td>\(-8.8529\)</td><td>\(-1\)</td><td>2</td><td>35.4117</td></tr><tr><td>BH, FL</td><td>2.6520</td><td>0</td><td>3</td><td>0</td></tr><tr><td>CI, EK</td><td>\(-1.7106\)</td><td>\(-1/2\)</td><td>3</td><td>5.1319</td></tr><tr><td>DJ</td><td>\(-0.1520\)</td><td>0</td><td>3</td><td>0</td></tr><tr><td>AH, LG</td><td>\(-8.8434\)</td><td>\(-0.600925\)</td><td>3.60555</td><td>38.3213</td></tr><tr><td>HC, EL</td><td>5.3373</td><td>0.600925</td><td>3.60555</td><td>23.1285</td></tr><tr><td>ID, DK</td><td>1.7791</td><td>0.600925</td><td>3.60555</td><td>7.7095</td></tr><tr><td>Total</td><td></td><td></td><td></td><td>164.7364</td></tr></tbody></table></div>

<p>The last column includes both members in each pair.</p>

<div class="truss-equation">\[\begin{aligned}E&amp;=200000\ \mathrm{MPa}=200000000\ \mathrm{kN/m^2}\\
A&amp;=0.000564\ \mathrm{m^2}\\
EA&amp;=(200000000)(0.000564)=112800\ \mathrm{kN}\\
\delta_D&amp;=\frac{164.7364}{112800}=0.00146043\ \mathrm{m}\\
&amp;=\boxed{1.460\ \mathrm{mm}\text{ downward}}\end{aligned}\]</div>

<div class="truss-equation">\[\delta_{\max}=1.464\ \mathrm{mm}\text{ downward},\qquad
\boxed{1.464\ \mathrm{mm}&lt;25\ \mathrm{mm}}\]</div>

<h2>Iteration comparison</h2>

<p>The combined mass of the two side trusses using 50 \(\times\) 50 \(\times\) 3 mm tubing is 501.48 kg. To investigate a lighter design, I also looked at using 40 \(\times\) 40 \(\times\) 3 mm tubing. This reduced the calculated truss-member mass to 394.78 kg, but the minimum buckling factor of safety decreased to 1.81 which is less than the required factor of safety of 2.</p>

<p>To reduce weight, consider hollow \(40\times40\times3\ \mathrm{mm}\) square steel tubing.</p>

<div class="truss-equation">\[\begin{aligned}A&amp;=40^2-34^2=\boxed{444\ \mathrm{mm^2}}\\
I&amp;=\frac{40^4-34^4}{12}=\boxed{101972\ \mathrm{mm^4}}\\
m&amp;=2\rho AL=\boxed{394.78\ \mathrm{kg}}\\
|F_{AH}|=|F_{LG}|&amp;=\boxed{8.5600\ \mathrm{kN}}\\
P_{\mathrm{cr}}&amp;=\boxed{15.4834\ \mathrm{kN}}\\
\eta_b&amp;=\frac{15.4834}{8.5600}=\boxed{1.81&lt;2}\end{aligned}\]</div>

<p>The smaller section fails the buckling requirement.</p>

<h2>Final recommendation</h2>

<p>I selected two symmetric Pratt side trusses constructed from 50 \(\times\) 50 \(\times\) 3 mm hollow square steel tubing. The design has a calculated truss-member mass of 501.48 kg, a yielding factor of safety of 21.98, and a minimum buckling factor of safety of 3.58. The calculated vertical deflection at D is 1.460 mm.</p>

<p>The selected section passes the strength and buckling checks presented here and is the lighter acceptable option of the two sections evaluated. These results apply to the idealized pin-jointed truss model and the loads included in the calculations.</p>
</div>
<script>
window.MathJax = {
  tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']], processEscapes: true },
  chtml: { displayAlign: 'left' }
};
</script>
<script id="truss-mathjax" defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>
