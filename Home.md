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

Function $void\quad TimeCalcBE(void)$ or $EloutT[i,j]$

Lets write kinematic equation for non sizing element $\alpha=0$:

$|\vec{r} + \vec{v}dt| = (Rb-Rc)$ 

resulting vector direction in left part is unknown, so in order to obtain scalars, square equality:

$rr+2 rv*dt+vv*dt^2=(R_b-R_c)^2$

$vv*dt^2+2rv*dt+(rr-RS)=0,\quad RS=(R_b-R_c)^2$

$dt=\frac{-rv+\sqrt{rv^2-(rr-RS)vv}}{vv},\quad rr<RS$

Energy $kT$, with even initial PDF, $v\in[0:V]$:

$\sum_{k=1}^{Rn}\sum_{i=1}^{Bn}\tfrac{m_i v_i^2}{2}=Rn\ Bn \tfrac{k T}{2}, \quad \tfrac{1}{V}\int_{0}^{V} v^2 d v=\tfrac{1}{3}V^2$

$\tfrac{1}{3} Rn\ Bn\ m\ V^2=Bn\ Rn\ kT,\quad V=\sqrt{\tfrac{3\ kT}{m}}$                   