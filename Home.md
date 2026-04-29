# Welcome to the Compressor wiki!



Math help section:

Common notation:

* $Rn$ - space dimension
* $Bn$ - number of elements
* $R_b$ - spherical bound radius, units: $[meters]$
* $T_e$ or $t$ - eventual time for current sizing speed, units: $[second]$
* $D_m$ or $\delta$ - machine precision, unit float accuracy: value about $\pm10^{-15}$

Elements sizing:

* $G_c$ or $\alpha=const$ - relative changes speed, units: $[1/second]$
* $R_c=const$ - initial radius at current changes speed, units: $[meters]$
* $R_t=R(t)=R_c (1+\alpha\cdot  t)$ - current element radius, units: $[meters]$
* $G_t=G(\alpha ,t)=\alpha/(1+\alpha\cdot t)$ - differential change speed, units: $[1/second]$
* $V_c=R_t\cdot G_t=R_c\cdot G_c=const$ - element surface speed, units: $[meters/second]$.

$R(t+dt)=R(t)(1+G_t\cdot dt)$ - sizing differential form 

_conduction_:

$R(t+dt)=R_c (1+\alpha\cdot  t)+R_c\cdot \alpha\cdot  dt=R_c (1+\alpha\cdot  t)\left(1+\tfrac{\alpha}{(1+\alpha\cdot t)}dt\right)=R(t)(1+G_t\cdot dt)$

Time change prediction: 

Algebraic solution for inner and outer interaction is descriribed in two roots of square equation. Choosing proper root for solution can be prooved by continious time property $|dt`(\alpha,v)|<\inf$ with positive time change $0 \le dt$. Coincidense with non sizing condition and reversing speed direction selects one proper root. Two differences in sized elements compared to static: interacting even with zero center speed, disappearing.

Solution can be expressed in explicit two parametric normalized form in relative units, for calculus and anaclitic consideration.

$a\ dt^2+2b\ dt+c=0, \quad A\left(\frac{dt}{B}\right)^2+2\left(\frac{dt}{B}\right)+1=0$, 

$dt =\frac{-b\pm\sqrt{b^2-ac}}{a}=\frac{B}{A}(-1\pm\sqrt{1-A})=\frac{b}{a}(-1\pm\sqrt{1-A}), \quad B=\frac{c}{b}, \quad A=\frac{a c}{b b}=B\frac{a}{b}$

 

Function $void\quad TimeCalcBE(void)$ or $EloutT[i,j]$

Kinematic equation for sizing element:

$$(\vec{r}+\vec{v}dt)^2=(Rb-R_t(1+G_t\ dt))^2$$

$$rr+2rv*dt+vv*dt^2=(Rb-R_t)^2-2(R_t\ G_t)\ (Rb-R_t)dt+(Rt*G_t)^2 dt^2$$

$A\left(\frac{dt}{B}\right)^2+2\left(\frac{dt}{B}\right)+1=0$, explicit two parametric normalized form in relative units for calculus and anaclitic consideration.

$dt =\frac{-b\pm\sqrt{b^2-ac}}{a}=\frac{B}{A}(-1\pm\sqrt{1-A}), \quad B=\frac{c}{b}, \quad A=\frac{a c}{b b}=B\frac{a}{b}$



Energy $kT$, with even initial PDF, $v\in[0:V]$:

$\sum_{k=1}^{Rn}\sum_{i=1}^{Bn}\tfrac{m_i v_i^2}{2}=Rn\ Bn \tfrac{k T}{2}, \quad \tfrac{1}{V}\int_{0}^{V} v^2 d v=\tfrac{1}{3}V^2$

$\tfrac{1}{3} Rn\ Bn\ m\ V^2=Bn\ Rn\ kT,\quad V=\sqrt{\tfrac{3\ kT}{m}}$                   