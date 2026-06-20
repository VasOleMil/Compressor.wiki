# Welcome to the Compressor wiki!

**Asynchronous optimisation**, spatial events independency, with using linked lists for times storage, reduces calculation complexity from square to near linear on number of elements, with complete physicity. Number of stored non zero span times defined by cylinder of radius $2\ r_{element}$, and maximal move length about $2R_{bound}$. For rare volume densities $K=0.01$, together with $N$ times related to bound interaction, for thousand elements is about $N$, non linear part is about linear by value. While in close packed state, there is a way reduce number to $N$ using strong [correlated](#correlation-probes) mean free length or time. Therefore, to get next step, summary quantity of times in smart optimisation is about $N$. Calculation of new times after pair interaction is also about linear $N$ complexity, result processing - maintain all elastic scattering physics. Linked list is necessary for sparse manipulation: because of random minimal time position, removing from sequence do not change placing of other stored times. 

**Simple eventual optimisation**, [eventual](https://introcs.cs.princeton.edu/java/assignments/collisions.html), is time step prediction for $N(N-1)/2$ pairs of elements.  Due to calculation simplicity, it is good alternative method to verify asynchronous results, for example by using variation of sizing near inspected filling coefficient $K$. 

_both procedures fail on physicity of close clusters, triple or higher particle interaction is not supported correctly, procedures will process cluster consequently by pairs. Due to possible different sequence of pair processing, methods may as a result show different further multi-partical stepping._

## Implementation peculiarities:

**Cache-Driven Event Processing**: the core peculiarity of this asynchronous implementation lies in utilising sequentially traversed lists for event storage management, rather than the bisectional EDMD binary priority trees, or advanced direct Probability Density Function (PDF) predictors based on exponential mean free time. Since the target event list remains near-linear in size, and its traversal complexity is comparable to the next-event computation itself, a major performance advantage is achieved. While the list size could be further compressed using platform-specific aligned buffers and reduced pointer sizes, the current implementation relies on a highly portable, platform-independent index minimisation approach.

Consequently, the primary speed-up over classic implementations ([known](https://arxiv.org/pdf/1004.3501) since 1980 and earlier) is achieved through optimised CPU cache utilisation rather than theoretical asymptotic complexity. By ensuring sequential memory access, the design plays directly into the strengths of modern hardware prefetchers, avoiding the pointer-chasing and cache-miss bottlenecks inherent in tree structures. Given the ubiquitous nature of modern CPU cache architectures and profiling tools, this hardware-friendly design provides good portability, making the program suitable for scaled data generation, such as materials science reference databases.

## Modules abstract:

**Position verifier** - restoring final position before interaction, for initially calculated time change $dT$, not reduced by other interactions intermediate steps which accumulate summing error. Verifier thus is more accurate, since variable ranges in $dT$ calculation are mostly away from zero drift near position. Implementation for **smart** is straightforward, store time change $dT$ and element position $X$ in the time storage object, apply it right before interaction processing. Storing two parameters ($dT$, $X$) provides operational economy on multiplying.

**Looped impulse rings** / **zero dT watchdog** / **three‑body interaction catcher** - adjusted to $Bn (Bn + 1)/2$, the sum of pair events with bound interaction. Any looped impulse change will be revealed in this way. Threshold is required, since zero time in trusted range $dT=0,\ |dT|<\Delta$  can occur not only in local clusters but anywhere within the bound. Times storage capacity initiated by this parameter usage is intended for debugging and extreme stability checks. 

**Structural indicator**: $\tau \lambda$ correlation,  or [event correlation](https://uk.wikipedia.org/w/index.php?curid=4910798#Незалежність_величин) - indicates degree of system relaxation. Analogous to volume density $K$ indicator, but may sometimes reveal peculiarities of compression sharper. 
The $dT$ and $\lambda$ distribution follows an [exponential PDF](https://uk.wikipedia.org/w/index.php?curid=4910798), this similarity points that events are dependent, since $PDF[\tau]$ multiplying with Maxwell-Boltzmann speed $PDF[v]$ is not same exponential $PDF[\lambda]$.

**Homogenity indicator**: himogenety is often measured with entropy, so without explicit connection to one, it is hard or even complex to process data.

***

**Recursive averaging** for efficiency leverages the Exponential Moving Average (EMA) — a conceptual low‑pass filter adapted from electronics. Compared to standard array summation, recursive averaging introduces numerical inertia: the mean adjusts gradually, reducing sensitivity to noise at the cost of a slight lag behind instantaneous changes. Alternative averaging methods may be applied depending on the required statistical rigor. For computational efficiency, path mean square values are utilized:

$$\lambda_{new} = (\lambda*(N-1)+\text{current value})/N,\quad A_r=1/N$$

$$L_s​ = L_s​ + A_r ​\cdot (L_c ​− L_s​),\quad\lambda=\sqrt{L_s},\quad \Delta L_s/L_s=(1−A_r​)^{A_n}$$

A threshold of starting steps $A_n$ is required to stabilize the value ($\Delta\approx 0.0018,\ A_n=400,\ A_r=1/64$). For rare densities, the initial value estimation is derived from linear distances between element centers: $\lambda = Rb/Bn^{1/Rn}$. Reducing the time-span list can be selective or general: the first uses direct path values (requiring $Rn$ multiplications and accumulations per step), while the latter simplifies to multiplying the average time span $T_a$ by average relative $rms$ speed $\sqrt{V_a}$ or close $v_{rms}\approx\sqrt{Rn\cdot kT/{m_e}}$ [value](#initial-speed-values)​. Given this low complexity, running a separate, high-rigor FMA procedure for final path and time values independently after compression is computationally reasonable.

**Displacement invariant** and compressor property for static elements size: Mean Free Path $\lambda$ does not depend on temperature. A simple proof follows from the time  $\tau$ prediction [expression](#time-change-prediction):  multiplying $\tau$ by velocity  $\vec{v}$ gives a displacement invariant with respect to both $\tau$ and  $\vec{v}$. Thus, one can always switch to a frame where one element is at rest, and the invariance holds for the entire system. Dynamic sizing effect on mean free path, but since a surface speed in most cases is negligible, with a good accuracy property can be propagated.

## Parameters ranges:

**Sizing speed and timing relation** :

In sizing processes, the time increment $dT$ is high sensitive to floating‑point accuracy, and must be constrained to avoid triggering the zero‑time watchdog. Stability condition can be expressed as:

$$\alpha\cdot dT > 8\ \delta,\quad \delta=10^{-16}$$

For linear growing in time $R(t)=R_c (1+\alpha\ t),\quad R_c = const$, with speed value $\alpha=1.0*10^{-4}$ and increment  $dT\approx 10^{-10}$, Order‑of‑magnitude estimation shows that the effective sizing step is near float accuracy or typically machine precision $\alpha\cdot dT=10^{-4}*10^{-10}=10^{-14}$, which leads to cluster stalling before density is reached. 

* elastic scatterers: the program usually halts, and the watchdog counter $dT=0$ rises sharply.

* sizing scatterers: direct zero‑time monitoring is required. Either the run must be stopped, or a mixture with zero sizing change introduced.

_floating‑point sensitivity exceeding also forces a switch to mixture states. However, this introduces long‑term noise into the analysers. For example, uncoordinated wayout from clustering may fail to follow the expected mean free time. Such deviations are risky because they undermine the optimised time‑storage capacity, which relies on the mean free time as an input filter._ 

**Trusted Interval**:

Simulation operates with machine precise numbers, so equalities are represented by trusted intervals that provide decision about further processing procedures.

Sliding interval for bound-element or element-element interaction presence: $(rv\pm r\cdot V_c) = 0$ 

components: $r_k = \hat{r}_k (1 + \delta),\quad v_k = \hat{v}_k (1 + \delta),\quad r\cdot V_c= \hat{r}\cdot \hat{V_c} (1 + \delta)^2$, hat value assumed accurate.

scalar products: $r_k*v_k = \hat{r}_k\cdot \hat{v}_k + \hat{r}_k\cdot \delta + \hat{v}_k\cdot \delta + \delta\cdot \delta, \quad k\in [1:Rn]$ 

For vectors $\vec{r}$ and $\vec{v}$ sum of projections magnitudes are limited by their max n-cube diagonal: $\sum_{k}^{Rn}v_k \le v\sqrt{Rn}=\sqrt{Rn\cdot vv}$. Thus scalar products in condition provide upper estimation:

$+\Delta_s=\delta \left(r (Rn^{1/2}+(2+\delta) V_c)+\delta +Rn^{1/2}\ v)\right)\approx \delta\ Rn^{1/2}(r+v)$, sliding correction: $(rv\pm r\cdot V_c) \in [-\Delta_s : +\Delta_s]$ 

## Math help section:

### Common notation:

* $Rn$ - space dimension
* $Bn$ - number of elements
* $R_b$ - spherical bound radius, units: $[meters]$
* $kT$ - doubled element energy per dimension, units: $[joule]$
* $T_e$ or $t$ - eventual time for current sizing speed, units: $[second]$
* $K$ - filling coefficient or volume density, $\rho(element)=1, K=\rho(V_b)$, units: $[relative]$
* $D_m$ or $\delta$ - machine precision, unit float accuracy: value about $\pm10^{-15}$
* $V_a$ - average relative mean square speed 
* $\lambda=\sqrt{L_s}$ - mean free path and mean square path value
* $\tau$ or $T_a$ - span or relaxation time

**Elements sizing**:

* $G_c$ or $\alpha=const$ - relative changes speed, units: $[1/second]$
* $R_c=const$ - initial radius at current changes speed, units: $[meters]$
* $R_t=R(t)=R_c (1+\alpha\cdot  t)$ - current element radius, units: $[meters]$
* $G_t=G(\alpha ,t)=\alpha/(1+\alpha\cdot t)$ - differential change speed, units: $[1/second]$
* $V_c=R_t\cdot G_t=R_c\cdot G_c=const$ - element surface speed, units: $[meters/second]$.

_sizing differential form_:

$$R(t+dt)=R(t)(1+G_t\cdot dt)$$  

_conduction_:

$$R(t+dt)=R_c (1+\alpha\cdot  t)+R_c\cdot \alpha\cdot  dt=R_c (1+\alpha\cdot  t)\left(1+\tfrac{\alpha}{(1+\alpha\cdot t)}dt\right)=R(t)(1+G_t\cdot dt)$$

**Vector notation**:

* scalar products:

$$rr=(\vec{r} \cdot \vec{r}), \quad rv=(\vec{r} \cdot \vec{v}),\quad vv=(\vec{v} \cdot \vec{v})$$

* radial and normal vector: 

$$\vec{r}=\vec{r}_{ij}=\vec{r}_j-\vec{r}_i, \quad (\vec{n} \cdot \vec{r})=0, \quad (\vec{n} \cdot \vec{n}) = 1 $$

* speed vector, radial and normal portion:

$$\vec{v}_i=\vec{v}_{ir}+\vec{v}_{in},\quad \vec{v}_{ir}=\tfrac{(\vec{v}_i \cdot \vec{r})}{r}\tfrac{\vec{r}}{r}=\tfrac{(\vec{v}_i \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad \vec{v}_{in}=\vec{v}_i-\vec{v}_{ir}= (\vec{v}_i \cdot \vec{n})\cdot \vec{n}$$

* element`s surface sizing speed, collinear to radial vector:

$$\vec{V_c}=R_c\cdot G_c\tfrac{\vec{r}}{r}=\tfrac{Vc\cdot r}{(\vec{r} \cdot \vec{r})} \vec{r}$$

### Time change prediction: 

Algebraic solution for inner and outer interaction is described in two roots of square equation. Choosing proper root for solution can be proved by continuous time property $|dt`(\alpha,v)|<\inf$ with positive time change $0 \le dt$. Coincidence with non sizing condition and reversing speed direction selects one proper root. Two differences in sized elements compared to static: interacting even with zero center speed, disappearing.

Solution can be expressed in explicit two parametric normalised Viète form in relative units, - double parametric projection for testing orthogonal stability:

$a\ dt^2+2b\ dt+c=0, \quad A\left(\frac{dt}{B}\right)^2+2\left(\frac{dt}{B}\right)+1=0,\quad D=b^2-a c,\quad B=\frac{c}{b}, \quad A=\frac{a c}{b b}=B\frac{a}{b}$ 

$dt = \tfrac{-b \pm\sqrt{b^2 - a c}}{a} = \left(\tfrac{b}{a} | \tfrac{B}{A}\right)\left[ -1 \pm\mathrm{sgn}(b) \sqrt{1 - A} \right] = \left[ -\tfrac{b}{a} \pm \mathrm{sgn}(a) \sqrt{ \tfrac{c}{a}\left( \tfrac{1}{A} - 1 \right)} \right]$

The tree of identities, two forms presented by multiplier selector, represents a dual-parameter mapping of the quadratic Viète form into two alternative dimensionless invariants: the Center Form ($A$) and the Right Form ($1/A$). Forms serve as a foundational analytical roadmap for creating custom stable solvers:

* The Center Form ($A \to 0$): Resolves cancellation errors when $D \to 1$ (head-on bounds/collisions) via a standard Taylor series, optional linear advantage in square root calculation in the $\delta A$ range:

$$1-\sqrt{1-A} \approx \tfrac{A}{2}+\tfrac{A^2}{8}\quad \Rightarrow\quad \delta A = 2\sqrt{2 \cdot \delta}\approx 4.21*10^{-8}\quad\text{IEEE 754 double}$$

* The Right Form ($A \to 1$): Indicates non-linear numerical noise behaviour and the strategy for restoring lost mantissa bits after initial root evaluation. Utilising the complete analytical equation for every iteration is less optimal than applying a single cubic Halley [iteration ](https://github.com/VasOleMil/Sqrt/blob/master/README.md ) as the final refinement step. This correction step can be directly used for spatial position validation by substituting $dr=v\cdot dt$ back into the quadratic Vieta form:

$$x_n=x_p-\tfrac{2 (a\ x_p +b)\cdot R}{4 (b^2-a\ c)+3a\cdot R}=x_p-\tfrac{2 (a\ x_p +b)\cdot R}{4D+3a\cdot R},\quad x\to dt,\ dr$$ 

The residual difference $R$ can be efficiently calculated in C using macro FP_FAST_FMA, function fma(x, y, z), or the intermediate Horner form: $R=dt\cdot(a\cdot dt+2\cdot b)+c$.

The three ranges associated with near-zero values of $a$, $b$, and $c$ create a complex branching matrix of six distinct boundary conditions that deal with numerical uncertainty. Implementing a prediction function that explicitly processes all six cases—or even four, when transforming to a two-parametric presentation—remains highly challenging because numerical zeros inevitably reappear as edge cases. Complete branching requires an extensive amount of algorithmic alignment. Within this project, the time-prediction function is built upon consistency invariants, i.e. aliasing correction with parametric projection, allowed adaptation in uncertain range; which dynamically derive additional constraints from the convergence properties and self-consistency of the underlying physical process.

**Functions, e-e sizing**: $void\quad TimeCalcES(void),\quad Real\quad ElintT[i,j]$

_kinematic equation for sizing element_:

$$(\vec{r}_{ij}+\vec{v}_{ij}dt)^2=((R_{tj}+R_{ti})((1+G_t\ dt))^2$$

$$rr+2 rv\ dt+vv\  dt^2=(R_j+R_i)^2+2G_t\ (R_j+R_i)^2\ dt+(G_t (R_j+R_i))^2\ dt^2$$

$dt =\frac{-b-\sqrt{b^2-a\ c}}{a}$

$( a = (vv - VV) ),\quad( b = (rv - RV) ),\quad( c =( rr - RR) )\ge 0$

$VV=aa\ RS,\quad RV=ae\ RS,\quad RR=ee\ RS$

$aa={G_c}^2,\quad ae=G_c(1+G_c\ t),\quad ee=(1+G_c\ t)^2,\quad RS=(R_{cj}+R_{ci})^2$

linear approximation for $ES$ or $EE$ functions at near zero $A$:

$$|A|<\delta A,\quad dt = \begin{cases} 
      (-c)/(2.0 \cdot b)      & b<0 \\ 
      (b/a)(0.5\cdot A -2.0)  & b>0
  \end{cases}$$

_equation coefficient **a** is good source of approxamation for relative average squared speed._

**Functions, b-e sizing**: $void\quad TimeCalcBS(void),\quad Real\quad EloutT[i]$

_kinematic equation for sizing element_:

$$(\vec{r}+\vec{v}dt)^2=(R_b-R_t(1+G_t\ dt))^2$$

$$rr+2 rv\ dt+vv\  dt^2=(R_b-R_t)^2-2(R_t\ G_t)\ (R_b-R_t)dt+(R_t\ G_t)^2 dt^2$$

$dt =\frac{-b+\sqrt{b^2-a\ c}}{a}$

$( a = (vv - VV) ),\quad( b = (rv + RV) ),\quad( c =( rr - RR) )\le 0$

$VV=V_c\ V_c,\quad RV=RD\ V_c,\quad RR=RD\ RD,\quad RD=R_b-R_t$

linear approximation for $BS$ or $BE$ functions at near zero $A$:

$$|A|<\delta A,\quad dt = \begin{cases} 
      (-c)/(2.0 \cdot b)      & b>0 \\ 
      (b/a)(0.5\cdot A -2.0)  & b<0
  \end{cases}$$

_same **e-e** expressions but with opposite casing._

### Scattering functions:

**Elastic** scattering for a tasks when back scatter is not detectable by calculation. At the moment of collision distance defined by radii, that simplification provide quicker calculation, as well as squared value. 
Additionally, this step lessens energy drift, since positioning may be as near inner or outer, resulting systematic mistake of major one sign becomes less cumulative, therefore variation can be used with other zero drift $kT$ maintainers.


**Functions, e-e elastic**: $void\quad EmtsCollEE(void),\quad Null \quad ElintC[i,j]$ 

$$\vec{v}_{ijr}=\tfrac{(\vec{v}_{ij} \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad (\vec{v}_{ij} \cdot \vec{r})=\sum_{k=1}^{Rn}(v_{jk}-v_{ik})*r_k, \quad \vec{v}_{ir}=\tfrac{(\vec{v}_i \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad (\vec{v}_i \cdot \vec{r})=\sum_{k=1}^{Rn}v_{ik}*r_k$$

$$\vec{v}_{i} += M_p(2\ m_{jc}\ \vec{v}_{jr}- M_m \vec{v}_{ir})-\vec{v}_{ir}=2\ m_{jc}\ M_p(\vec{v}_{jr}-\vec{v}_{ir})=+m_{jc}\cdot 2\ M_p\vec{v}_{ijr}$$

$$\vec{v}_{j} += M_p(2\ m_{ic}\ \vec{v}_{ir}+ M_m \vec{v}_{jr})-\vec{v}_{jr}=2\ m_{ic}\ M_p(\vec{v}_{ir}-\vec{v}_{jr})=-m_{ic}\cdot 2\ M_p\vec{v}_{ijr}$$

$$r\cdot r=(\vec{r} \cdot \vec{r}),\ r=|\vec{r}_{j}-\vec{r}_{i}|=R_{jt}+R_{it},\quad M_p=1/(m_{jc}+m_{ic}),\ M_m=(m_{jc}-m_{ic})$$

**Functions, b-e elastic**: $void\quad EmtsCollBE(void),\quad Null \quad EoutC[i]$ 

Reflecion of radial component, using e-e result, heavy bound $m_i \to \inf$, $v_i=0$, $r_i=0$, with final $j\to i$ substitution: 

$$\vec{v}_{ir}=\tfrac{(\vec{v}_{i} \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad  (\vec{v}_i \cdot \vec{r})=\sum_{k=1}^{Rn}v_{ik}*r_k$$

$$\begin{cases} 
      \vec{v}_{i} += -2\ \vec{v}_{ir}        &(elastic\quad rejection) \\ 
      \vec{v}_{i} = \vec{r}/r |\vec{v}_{i} | &(central\quad rejection) 
  \end{cases}$$

$$rr=r\cdot r=(\vec{r} \cdot \vec{r}),\ r=r_{i}=|\vec{r}_{i}|=R_{b}-R_{it}$$

**Sizing** case for compression tasks, physicity is not developed for growing rigid bodies, simple cases like initially static elements requires refer mutual surface speed to elements center. With low back scatter probability and minimising speeds maintenance, makes processing conditional. Therefore only growth case rise system energy, that is good for simulation with local heating of compact clusters. Given procedures are mainly elastic, with maintenance of minimal distancing speed $V_c$ in back scatter interaction: 

**Functions, e-e sizing**: $void\quad EmtsCollES(void),\quad Null \quad ElintS[i,j]$

$$\vec{v}_{ijr}=\tfrac{(\vec{v}_{ij} \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad rv=(\vec{v}_{ij} \cdot \vec{r})=\sum_{k=1}^{Rn}(v_{jk}-v_{ik})*r_k, \quad \vec{V}_c =\tfrac{Vc\cdot r}{(\vec{r} \cdot \vec{r})} \vec{r},\quad \vec{V}_{ijc}=\vec{V}_{jc}+\vec{V}_{ic}$$

$$\begin{cases} 
      \vec{v}_{i} += m_{jc}\cdot M_p\cdot \vec{V} \\ 
      \vec{v}_{j} -= m_{ic}\cdot M_p\cdot \vec{V}
  \end{cases} \quad \vec{V}=\begin{cases} 
      2\ \vec{v}_{ijr}              & ,\ rv < + r\ V_{ijc}\quad ,\ G_c  <  0 \\ 
      2\ \vec{v}_{ijr}              & ,\ rv < - r\ V_{ijc}\quad ,\ G_c \ge 0 \\
      (\vec{v}_{ijr}-\vec{V}_{ijc}) & ,\ rv < + r\ V_{ijc}\quad ,\ G_c  >  0
  \end{cases}$$

$$r\cdot r=(\vec{r} \cdot \vec{r}),\ r=|\vec{r}_{j}-\vec{r}_{i}|=R_{jt}+R_{it},\quad M_p=1/(m_{jc}+m_{ic}),\quad V_c=(R_{c}\cdot G_c)$$

**Functions, b-e sizing**: $void\quad EmtsCollBS(void),\quad Null \quad EoutS[i]$ 

$$\vec{v}_{ir}=\tfrac{(\vec{v}_{i} \cdot \vec{r})}{(\vec{r} \cdot \vec{r})} \vec{r},\quad  rv=(\vec{v}_i \cdot \vec{r})=\sum_{k=1}^{Rn}v_{ik}*r_k, \quad \vec{V}_c =\tfrac{Vc\cdot r}{(\vec{r} \cdot \vec{r})} \vec{r}$$

$$\vec{v}_{i} -= \begin{cases} 
      2\ \vec{v}_{ir}           &\ ,\ rv > - r\cdot V_c\quad,\ G_c < 0  \ ,\  \gamma=1.00 \\      
      2\ \vec{v}_{ir}           &\ ,\ rv > + r\cdot V_c\quad,\ G_c \ge 0\ ,\  \gamma=1.01 \\
      (\vec{v}_{ir}+\vec{V}_c)  &\ ,\ rv > - r\cdot V_c\quad,\ G_c > 0  \ ,\  \gamma=1.01   
  \end{cases}$$

$$r\cdot r=(\vec{r} \cdot \vec{r}),\ r=|\vec{r}_{i}|=R_{b}-R_{it},\quad V_c=\gamma\ (R_{ic}\cdot G_c)$$

parameter $\gamma$ introduced to prevent possible sliding that stops time evolution.

### Initial speed values:

Energy $kT$, with even initial PDF, $v_k \in [0:V],\  k \in [1:Rn]$:

$\sum_{k=1}^{Rn}\sum_{i=1}^{Bn}\tfrac{m_i v_{i,k}^2}{2}=Rn\ Bn \tfrac{k T}{2}, \quad \tfrac{1}{V}\int_{0}^{V} v^2 d v=\tfrac{1}{3}V^2$

$\tfrac{1}{3} Rn\ Bn\ m\ V^2=Bn\ Rn\ kT,\quad V=\sqrt{\tfrac{3\ kT}{m}}$    

Maxwell–Boltzmann PDF: $p(v,\beta,n)=2 \beta^{n/2}v^{n-1}\exp(-\beta v^2)/\Gamma(n/2),\quad \beta=m/(2kT)$ do not provide initially agreed directions, $n$ - notates space dimension. For the case of statistical tasks it will also require some time to mixture, therefore simple even PDF $p(v,\beta,n)=1/V$ was used. Table for quick reference on values and its approximation for test if mixturing is enough. 
| Name| Approximation | Value, ($Rn\to n,\ Bn\to N$) |
| --- | --- | --- |
| $v_{rms}=\sqrt{<v^2>}$ | $\sqrt{\sum_{i=1}^N v_i^2/N}$ | $\sqrt{n/(2\beta)}$ | 
| $v_{mean}=\mu$ | $\sum_{i=1}^N  \|v_i\| / N $ | $\Gamma[(n+1)/2]/\left(\Gamma[n/2]\sqrt{\beta}\right)$ |
| $v_{mode}=v_{p-max}$ | $\sqrt{<v^2>(n-1)/n}$ | $\sqrt{(n-1)/(2\beta)}$ |

### Initial placement and size:

**Functions**: $Vc[kT,\ Tt],\ Vd[...],\ Vs[...],\ Vt[...]$

**Bound size**: for testing, radius is obtained from simplified expression of equal geometrical probability interact $X$ or move $Y$, with unit element radius $r=1(1 \pm R_d)$ and $R_d$ accuracy. 

$$Y=\tfrac{1}{2}=\left(1-\left(\tfrac{2}{R_b/r-1}\right)^{Rn} \right)^{\tfrac{Bn(Bn-1)}{2}}, \quad R_b =  r \left(1+2\left(1-Y^{\tfrac{2}{Bn(Bn-1)}}\right)^{-1/Rn}\right), \quad V(r,Rn)=\tfrac{\pi^{Rn/2}}{\Gamma(Rn/2+1)} r^{Rn}$$

_conduction_:

Interact probability with one preliminarily placed element inside bound is $X_{1,2}=((2r)/(R_b-r))^{Rn}$, so move is described as $Y_{1,2}=(1-X_{1,2})$. With about square $Bn(Bn-1)/2$ possible pair contacts, move probability is equal to result product. Simplification $X_{1,2} = X_{i,j} = X, \ (i,j \ne i) \in [1:Bn]$ conceals dependency on occupied volume with increasing of number of elements, but result shows good accuracy up to Y=20%, it is about percent of volume density $K$. For higher initial volume densities expression contains unoccupied volume decreasing correction.

For calculation stability at high $Bn$ values, a cubic approximation of the inner power expression may be used:

$$1 - Y^{\tfrac{2}{Bn(Bn-1)}} = 1 - \exp\left[-\log\left(\tfrac{1}{Y}\right) \tfrac{2}{Bn(Bn-1)}\right] \approx 2 \log\left(\tfrac{1}{Y}\right) \begin{cases} 
   \tfrac{Bn+1}{Bn^3},  & \text{"upper bound and approximation"} \\ 
   \tfrac{1}{Bn(Bn-1)}, & \text{"bottom estimation"}
\end{cases}$$

**Placing within spherical bound**:

* Simultaneous placing of all elements has same complexity as consequent in offered equal interact/move condition. For higher than percent volume densities, consequent procedure is more efficient, but there no analytical treatment for biased by size positions. Both procedures are less effective in higher dimensions, for casual space $Rn=3$ reachable with consequent placing $K$ is about 30%, and decreases with dimension value growth. 

* Even distribution in cube requires $V_{cube}/V_{ball}$ increasing complexity on number of generated positions. 

| $Rn \to n$ | | | | | | | | | | |
| :--- | :---: | :---: | :---: |  :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| $\tfrac{V_{cube}}{V_{ball}}=\left(\tfrac{4}{\pi}\right)^{n/2} \Gamma\left(n/2+1\right)$ | 1.00 | 1.27 | 1.91 | 3.24 | 6.08 | 12.38 | 27.09 | 63.07 | 155.22 | 401.54 |

* Dedicated approximate solution, "Inflated Cube" method, with a [projection property](https://uk.wikipedia.org/w/index.php?curid=4932525#Густина_розподілу_по_координаті): a uniform random distribution on the surface of a $S_n\ =\ Rn+2$, $A_n\ =\ Rn+1$  dimensional sphere without two arbitrarily selected coordinates is equivalent to a uniform random distribution in the volume of a $Rn \ge 2$ dimensional ball:

$$\tfrac{V_{dome}(Rn)}{V_{ball}(Rn)}=\tfrac{S_{cup}(Rn+2)}{S_{sphere}(Rn+2)}\ \Rightarrow\ PDF_{ball}[Rn]=PDF_{sphere}[Rn+2]$$

$$PDF_{sphere}\left(Rn,\tfrac{x}{Rb}\right)=\tfrac{\Gamma[Rn/2]}{\sqrt{\pi}\ \Gamma[(Rn-1)/2]} \left(1-\left(\tfrac{x}{Rb}\right)^2\right)^{(Rn-3)/2},\quad Rn_{sphere} \ge 4,\ x \in [-Rb:+Rb]$$

the lower bound $Rn_{sphere} \ge 4$ is determined by the algorithm's operational capabilities; the sphere-to-line projection remains valid for lower dimension $Rn=3$ and is widely known as the Archimedes' cap theorem.


```wolfram
(*=====Wolfram Language=====*)

RandomSphereIC[Rn_: 2, Rb_: 1.0] := Module[{i, j, r, s, S, X, Xi, Xj},
   X = Array[0.0 &, Rn]; s = N[1/Sqrt[2]]; S = 0.0; i = RandomInteger[{1, Rn}];
   For[r = 1, r <= Rn, r++,
    X[[r]] = If[r != i, RandomReal[{-1.0, 1.0}], RandomChoice[{-1, 1}]];
    S += X[[r]]^2];
   X *= Rb/Sqrt[S];          (*project point on random face to sphere*)
   For[r = 1, r <= Rn, r++,  (*use Pi/4 random pair coordinates rotation*)
    i = RandomInteger[{1, Rn}]; While[j = RandomInteger[{1, Rn}]; i == j];
    Xi = X[[i]];
    Xj = X[[j]];
    X[[i]] = s (Xj - Xi);
    X[[j]] = s (Xj + Xi)]; Return[X]];

RandomBall[Rn_: 2, Rb_: 1.0] := RandomSphereIC[Rn + 2, Rb][[1 ;; Rn]];
```

Other, more accurate, dedicated method to generate coordinates with direction, second may be used for the speeds:

_Improoved "Inflated Cube" is using separate projectioning and further multiple reflections from surface. Once projected to the surface, subsequent reflections will use mostly linear approximation described in time prediction [section](#time-change-prediction)._

```c
//--------------------------------------------------------------------
// optimised globals, arrays: double Xs[rn], double Vs[rn]
static  void // Bounce after Cube placing, slower than RandomSphereIC
RandomSphereBC(void) // compared to IC, provide distributed direction
{          
    n = rn + rand() % rn; // rn = Rn + 2; ra = 1.0 / sqrt((double)rn);   
    do  // coordinates & speeds, first within inscribed cube
    {   // non RTOS looping, tries counter rely on probability
        for (rr = rv = vv = 0.0, k = 0; k < rn; k++)
        {   // rd = 2.0 / RAND_MAX; 
            rk = Xs[k] = (rd * rand() - 1.0) * ra; // inscribed
            vk = Vs[k] = (rd * rand() - 1.0);      // not scaled
            rr += rk*rk; // init scalar products 
            rv += rk*vk; vv += vk*vk;
        }  
    }   while (vv <= 0.0);  // enable bouncing, |v| > 0.0  
    //  Bounce point by sphere surface, repeat n steps
    for (i = 0; i < n; i++) // ( a=v*v != 0.0 )
    {   // get time dt to reach rn-sphere of radius 1.0  
        // centered in origin, no point radius Rc = Rt = 0.0
        a = vv; b = rv; c = rr - 1.0;  j = 1;
        VV = a * c; RV = b * b;//wiki -> time
        RR = VV / RV; RV -= VV;//A=RR && D=RV 
        if  ( (c >= 0.0)      && (b >= 0.0)   )
        {             dt = -0.0;              }
        else if(fabs(RR) < dA && (b != 0.0)   )
        {   //  A = RR, linear approximation
            if (b > 0.0) dt = -0.5 * c / b;
            else// use and correct mantisse
            {   
                dt = b / a * (0.50 * RR - 2.0);
                vv = a * dt + b;
                VV = dt * (vv + b) + c;
                dt-= vv*VV / (2.0*RV+1.5*a*VV);
            }   j = 0;  // done 
        }   //  dA = 2.0 * sqrt(2.0 * 10^(-Fm))
        else if (j)  if (RV >= 0.0) // root tti
        {
            dt = (sqrt(RV) - b) / a;
            vv = a * dt + b;
            VV = dt * (vv + b) + c;
            dt-= vv * VV / (2.0*RV + 1.5*a*VV);
        }   else {    dt = -0.0;             };
        //  Move to sphere surface
        for (k = 0; k < rn; k++) Xs[k] += Vs[k] * dt;
        //  reject point by sphere surface, repeat n steps
        for (rv = 0.0, k = 0; k < rn; k++)
        {   //prepare for bounce, scalar product 
            rk = Xs[k]; 
            vk = Vs[k]; rv += rk * vk;
        }   RV = 2.0 * rv; rr = rv = vv = 0.0;
        for (k = 0; k < rn; k++) 
        {
            rk = Xs[k]; Vs[k] -= RV * rk; //bounce by sphere surface
            vk = Vs[k]; rr += rk*rk;
            rv+= rk*vk; vv += vk*vk;      //refresh scalar products
        }
    }      
}//Generate random point, and speed on rn-sphere of radius 1.0
//--------------------------------------------------------------------
```

**Rotation Normaliser**

Rotation suppression in $Rn$-dimensional space. Since in $L_2$ hyperspace rotation for orthogonal presentation can be composed as $Rn \cdot (Rn - 1) / 2$ independent planar rotations, the term "axis" is a residual concept from rigid body mechanics and the rejection method in proofs. The latter definitely points to a simpler planar rotation concept, which cannot be generalised to a vector since the resulting rotation properties are governed by a different parametrical volume. 

For the unit flat rotation of a coordinate pair $(i, j)$, it is possible to minimize the summary angular momentum relative to the system's center of mass $Xc$. Let $r_i$ and $r_j$ be the radius vector projections for an $e$-element relative to the center of mass:

$$r_i = X_e[i] - Xc[i]$$

$$r_j = X_e[j] - Xc[j]$$

The angular momentum (numerator) is given by $L = \sum_{e=1}^{B_n} M_e \cdot (r_i \cdot V_e[j] - r_j \cdot V_e[i])$, while the moment of inertia (denominator) is $M = \sum_{e=1}^{B_n} M_e \cdot (r_i^2 + r_j^2)$, resulting in an effective angular speed in the plane $\omega_{ij} = L/M$.

Compensation (rotation suppression) of a point with angular speed $\omega_{ij}$ has linear components $V_{rot, i} = -\omega_{ij} \cdot r_j$ and $V_{rot, j} = +\omega_{ij} \cdot r_i$ that are subtracted from the velocity of the element: 

$$V_e[i] \leftarrow V_e[i] - (-\omega_{ij} \cdot r_j) = V_e[i] + \omega_{ij} \cdot r_j$$

$$V_e[j] \leftarrow V_e[j] - (+\omega_{ij} \cdot r_i) = V_e[j] - \omega_{ij} \cdot r_i$$

Since the planes share mutual axes, a single pass may not remove the rotation completely; complete suppression with this approach can be reached via iteration. 

### Correlation probes:

Variance can be assessed in two complementary ways:

* Pearson correlation, also general coefficient (direct way): 

$$r_{xy} =\frac{N\sum x_iy_i-\sum x_i\sum y_i}{\sqrt{N\sum x_i^2-(\sum x_i)^2}~\sqrt{N\sum y_i^2-(\sum y_i)^2}}$$

* Binary averaging (compliant with recursive methods): 

| $xy$ | statement | expression | $P_{xy}-P_{noise}$, % | $r_{xy}$ |
| :--- | :---: | :---: | :---: | :---: |
| $\lambda v$ | longer faster | $(\lambda_i > \lambda_j \land v_i > v_j) \lor (\lambda_i < \lambda_j \land v_i < v_j)$ | 6 | 0.19 | 
| $\tau v$ | span faster | $(\tau_i < \tau_j \land v_i > v_j) \lor (\tau_i > \tau_j \land v_i < v_j)$ | 6 | 0.19 |
| $\tau \lambda$ | span longer | $(\tau_i > \tau_j \land \lambda_i > \lambda_j) \lor (\tau_i < \tau_j \land \lambda_i < \lambda_j)$ | 38 | 0.84 |

Values above $P_{noise} = 50$ % indicate correlations stronger than random variance. Simulation [parameters](#common-notation): $Rn = 3,\ R_c = 1,\ \rho(e) = 1,\ kT = 1,\ Bn = 100,\ K = 0.01$ ; data can be either [consequent or simultaneous](https://uk.wikipedia.org/w/index.php?curid=4910798#Незалежність_величин).

## Acknowledgements

Special thanks to [Microsoft Copilot](https://copilot.microsoft.com) group for editorial review and assistance in refining the readability of technical notes and module descriptions.

Gemini (Google AI) — for assistance with high-dimensional $L_2$ space physics, stabilization algorithms, and analytical solutions for decoupling linear momentum and angular velocity.



