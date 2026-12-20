# Theoretical design of an axial fan for tunnel ventilation (SODECA THT/IMP-C-UNI-50-2/4T-6)

## 1.- Dimensions

The SODECA THT/IMP-C-UNI-50-2/4T-6 is a unidirectional axial jet fan with a nominal diameter of 500 mm. The design uses the measured CAD dimensions.

### 1.1.- Commercial assembly dimensions

The manufacturer specifies the following assembly dimensions:

![Preliminary airflow measurement arrangement](images/Experimentation/SODECA_fan.png)

*Figure 1. Dimensional drawing of the commercial SODECA fan. Source: SODECA, THT/IMP technical catalogue, page 5.* 

| Dimension | Value (mm) |
|:--|--:|
| A | 546 |
| B | 549 |
| C | 742 |
| E — Overall length | 1445 |
| L — Casing length | 1200 |
| X | 560 |
| X1 | 255 |
| Z | 778 |
| Z1 | 808 |

### 1.2.- CAD rotor dimensions and design section

The rotor dimensions are obtained from the group's CAD assembly:

| Parameter | Symbol | Value |
|:--|:--:|--:|
| Rotor outer diameter | $D_t$ | 494 mm |
| Hub outer diameter at the rotor | $D_h$ | 130.5 mm |
| Diameter stated for outlet section | $D_{out}$ | 514 mm |
| Number of rotor blades | $Z$ | 6 |
| Rotor tip radius | $r_t=D_t/2$ | 247.00 mm |
| Hub radius | $r_h=D_h/2$ | 65.25 mm |
| Blade radial span | $h=r_t-r_h$ | 181.75 mm |
| Arithmetic mean radius | $r_m=(r_t+r_h)/2$ | 156.125 mm |
| Root-mean-square radius | $r_{m,RMS}=\sqrt{(r_t^2+r_h^2)/2}$ | 180.65 mm |

**Assumption 1:** Concentric rotor and hub; blade blockage is neglected in the annular area calculation.

$$
A=\frac{\pi}{4}(D_t^2-D_h^2)
=\frac{\pi}{4}(0.494^2-0.1305^2)
=\boxed{0.178290\;\mathrm{m^2}}.
$$

The geometric outlet area is:

$$
A_{out,geom}=\frac{\pi}{4}(0.514)^2
=\boxed{0.20750\;\mathrm{m^2}}.
$$

## 2.- Performance and operating requirements

The design is based on the low-speed operating point of the commercial SODECA fan.

| Parameter | Value |
|:--|--:|
| Rotational speed (rpm) | **1445** |
| Volumetric flow rate (m³/h) | **9770** |
| Outlet air velocity (m/s) | **13.09** |
| Thrust (N) | **40.55** |

*Table 1. Previously recorded data attributed to SODECA QuickFan.*

The reference airflow and preliminary pressure target are calculated as follows:

$$
Q=\frac{9770}{3600}=\boxed{2.713889\;\mathrm{m^3/s}},\qquad
N=1445\;\mathrm{rpm}.
$$

**Assumption 3:** D1/D2 use $\rho=1.20\;\mathrm{kg/m^3}$ and $\mu=1.81\times10^{-5}\;\mathrm{Pa\,s}$. D3/D4 retain the course value $\nu=1.50\times10^{-5}\;\mathrm{m^2/s}$ ($\mu=1.80\times10^{-5}\;\mathrm{Pa\,s}$).

$$
p_{d,jet}=\frac12\rho v_{jet}^2
=\frac12(1.20)(13.1)^2
=\boxed{102.966\;\mathrm{Pa}}.
$$

**Assumption 4:** The jet dynamic pressure is adopted as a provisional rotor total-pressure target, $\Delta p_{0,est}=102.966$ Pa, not a measured pressure rise.

Outlet velocity consistency check:

$$
\frac{Q}{A_{out,geom}}
=\frac{2.713889}{0.20750}
=13.079\;\mathrm{m/s}\approx13.1\;\mathrm{m/s}.
$$

<img width="329" height="297" alt="Generic fan characteristic curves" src="https://github.com/user-attachments/assets/dff147b8-1ce6-42f5-a30b-d37b3cbed890" />

*Figure 2. Generic fan characteristic curves; these are not measured curves of the selected SODECA fan.*

## 3.- Preliminary power estimate

Jet power and electrical input are estimated at the reference operating point.

$$
P_{jet}=Q\,p_{d,jet}
=2.713889(102.966)
=\boxed{279.44\;\mathrm{W}}.
$$

**Assumption 5:** An illustrative overall jet-power efficiency of $\eta_{jet,overall}=0.50$ is adopted.

$$
P_{electrical,est}=\frac{P_{jet}}{\eta_{jet,overall}}
=\frac{279.44}{0.50}
=\boxed{558.88\;\mathrm{W}\approx0.56\;\mathrm{kW}}.
$$

The installed low-speed motor rating is 1.30 kW. The calculated 0.56 kW is an estimate, not measured electrical consumption.

Under Assumption 4, the provisional hydraulic power $Q\Delta p_{0,est}$ is also 279.44 W.

## 4.- Applications

The selected SODECA jet fan is intended for longitudinal tunnel ventilation. Its high-velocity jet transfers momentum to the surrounding air. THT/IMP variants are also used in car parks and, where certified, smoke-control applications.

Reference: [SODECA official website](https://www.sodeca.com). 

## 5.- Examples of other axial jet fans for tunnel ventilation

Commercial jet fans are compared using reported dynamic pressure, not rotor total-pressure rise.

| Manufacturer and model | Rotational speed (rpm) | Estimated dynamic pressure (Pa) | Diameter | Airflow (m³/h) |
|:--|--:|--:|--:|--:|
| Soler & Palau — TJHT/2/4-500-C | 1440 | 94 | 500 mm | 8800 |
| Zitrón — JZp 4/H-1,5/0,37-2/4 RE F400 | 2845 | 220 | 400 mm | 8700 |
| Novovent — JET WINDER 4-560T-4 0.55 kW | 1500 | 78 | 490 mm | 10087 |

References: 

Novovent: https://fnpgroup.es/

Zitrón: https://zitron.com/?lang=es

Soler & Palau: https://www.solerpalau.com/es-es/

## 6.- Dimensionless parameters and position in the Cordier diagram

The D1 dimensionless parameters follow Dixon and Hall (Chapter 2), using $D=0.494$ m and $N=1445$ rpm.

$$
\omega=\frac{2\pi N}{60}
=\frac{2\pi(1445)}{60}
=\boxed{151.320\;\mathrm{rad/s}}.
$$

The annular mean axial velocity is:

$$
c_x=\frac{Q}{A}
=\frac{2.713889}{0.178290}
=\boxed{15.222\;\mathrm{m/s}}.
$$

**Assumption 6:** Steady, incompressible flow with uniform axial velocity, $c_{x1}=c_{x2}=c_x$.

### 6.1.- Flow coefficient

$$
\phi=\frac{Q}{\omega D^3}
=\frac{2.713889}{151.320(0.494)^3}
=\boxed{0.14877}.
$$

### 6.2.- Pressure coefficient

$$
\psi=\frac{\Delta p_{0,est}}{\rho\omega^2D^2}
=\frac{102.966}{1.20(151.320)^2(0.494)^2}
=\boxed{0.01536}.
$$

### 6.3.- Hydraulic power coefficient

$$
\hat P=\frac{Q\Delta p_{0,est}}{\rho\omega^3D^5}
=\phi\psi
=\boxed{0.002284}.
$$

### 6.4.- Reynolds number

The rotor diameter and annular axial velocity define the reference Reynolds number:

$$
Re_D=\frac{\rho c_xD}{\mu}
=\frac{1.20(15.222)(0.494)}{1.81\times10^{-5}}
=\boxed{4.99\times10^5}.
$$

### 6.5.- Specific speed and specific diameter

$$
\Omega_s=\frac{\omega\sqrt Q}{(\Delta p_{0,est}/\rho)^{3/4}}
=\boxed{8.842},
$$

$$
D_s=\frac{D(\Delta p_{0,est}/\rho)^{1/4}}{\sqrt Q}
=\boxed{0.9127}.
$$

| Dimensionless parameter | Symbol | Calculated value at 1445 rpm |
|:--|:--:|--:|
| Flow coefficient | $\phi$ | 0.14877 |
| Pressure coefficient | $\psi$ | 0.01536 |
| Hydraulic power coefficient | $\hat P$ | 0.002284 |
| Diameter-based Reynolds number | $Re_D$ | $4.99\times10^5$ |
| Specific speed | $\Omega_s$ | 8.842 |
| Specific diameter | $D_s$ | 0.9127 |

### 6.6.- Position in the Cordier diagram

The calculated operating point is located on the Dixon and Hall Cordier diagram:

$$
\boxed{(D_s,\Omega_s)_{1445\,rpm}=(0.9127,\,8.842)}.
$$

<img width="1448" height="1086" alt="Gráfico de Cordier con punto destacado_edited" src="https://github.com/user-attachments/assets/0069a14b-c0cb-4f1f-90b6-b0e924f753ea" />

*Figure 3. Cordier diagram based on Dixon and Hall. The **orange low-speed marker** indicates the 1445 rpm condition in the characteristic axial-flow region.*

## 7.- Geometry of the axial fan components

The commercial assembly defines the dimensional envelope. The theoretical blade geometry is calculated in Sections 9 and 10.

| Component | Description / function | Geometry or design specification |
|:--|:--|:--|
| Rotor blades | Six blades impart angular momentum to the airflow | $Z=6$; $D_t=494$ mm; ten radial sections with chords and stagger angles defined in Section 10 |
| Hub | Connects blade roots to rotating assembly | $D_h=130.5$ mm |
| Shaft / rotor coupling | Transmits torque | Attached to the hub by elastic coupling |
| Casing / duct | Contains flow and supports assembly | Existing commercial dimensions in Section 1 |
| Motor | Drives the rotor | Low-speed operation at 1445 rpm |
| Motor mounting supports | Secure motor inside the structure | Compact supports inside the duct, intended to limit airflow obstruction |
| Outlet | Delivers jet to surrounding air | Stated diameter 514 mm |
| Protective grille, deflector and silencers | Safety/noise/jet management where applicable | Commercial protective and flow/noise-management features, where applicable; final positions to be confirmed in CAD |

## 8.- Materials and characteristics. Justification

Materials are proposed according to mechanical function, mass, corrosion resistance and manufacturability:

| Component | Proposed material | Manufacturing and functional justification |
|:--|:--|:--|
| Rotor blades | Aluminium alloy | Low density reduces rotational inertia and centrifugal loading. Casting is a possible route for complex blade geometry; minimum thickness and the manufacturing route must be verified. |
| Hub | Aluminium alloy | Reduces rotating mass; the blade-root attachment and shaft interface require mechanical verification. |
| Shaft / coupling | Steel | Suitable for transmitting motor torque and resisting torsional and fatigue loads. |
| Casing | Galvanized S235JR steel   | Economical material suitable for sheet-metal forming, welding and structural support. |
| Motor supports | Galvanized S235JR steel | Suitable for welded or bolted supports connecting the motor assembly to the casing. |
| Protective elements (if present) | Galvanized S235JR steel | Provides a manufacturable protective barrier against contact and foreign objects. |
| Motor casing | Aluminium | Proposed for low mass and heat dissipation; the actual motor specification governs the final selection. |

Alloy grades, fatigue strength, balancing and service-temperature suitability remain to be verified; no fire-resistance certification is claimed.

## 9.- Mean-line analysis and preliminary blade design

D2 establishes the preliminary two-dimensional design at the arithmetic mean radius (Release 1). Section 10 updates these results.

**Assumption 7:** No inlet pre-swirl, $c_{\theta1}=0$.

**Assumption 8:** Losses are neglected in the preliminary Euler velocity triangles, not in the real fan efficiency.

### 9.1.- Velocity triangles at the mean radius

$$
U_m=\omega r_m=151.320(0.156125)
=\boxed{23.625\;\mathrm{m/s}}.
$$

$$
c_{x1}=c_{x2}=c_x=15.222\;\mathrm{m/s},\qquad c_{\theta1}=0.
$$

Euler's equation gives:

$$
\Delta p_{0,est}=\rho U_m(c_{\theta2}-c_{\theta1}),
$$

$$
c_{\theta2}=\frac{102.966}{1.20(23.625)}
=\boxed{3.632\;\mathrm{m/s}}.
$$

The relative velocities are:

$$
w_1=\sqrt{c_x^2+U_m^2}
=\boxed{28.104\;\mathrm{m/s}},
$$

$$
w_2=\sqrt{c_x^2+(U_m-c_{\theta2})^2}
=\boxed{25.128\;\mathrm{m/s}}.
$$

Relative flow angles are measured from the axial direction towards the direction opposing blade motion:

$$
\beta_1=\arctan\left(\frac{U_m}{c_x}\right)
=\boxed{57.206^\circ},
$$

$$
\beta_2=\arctan\left(\frac{U_m-c_{\theta2}}{c_x}\right)
=\boxed{52.716^\circ}.
$$

$$
\beta_m=\arctan\left(\frac{\tan\beta_1+\tan\beta_2}{2}\right)
=\boxed{55.086^\circ}.
$$

| Velocity-triangle quantity | Inlet (1) | Outlet (2) |
|:--|--:|--:|
| Axial absolute velocity $c_x$ (m/s) | 15.222 | 15.222 |
| Absolute tangential velocity $c_\theta$ (m/s) | 0 | 3.632 |
| Relative velocity magnitude $w$ (m/s) | 28.104 | 25.128 |
| Relative flow angle $\beta$ (deg) | 57.206 | 52.716 |

### 9.2.- Blade count, pitch and diffusion criterion

For six blades, the pitch at the arithmetic mean radius is:

$$
s=\frac{2\pi r_m}{Z}
=\frac{2\pi(0.156125)}{6}
=\boxed{0.163494\;\mathrm{m}=163.49\;\mathrm{mm}}.
$$

**Assumption 9:** The preliminary Lieblein diffusion factor limit is $DF_{max}=0.45$.

$$
DF=1-\frac{w_2}{w_1}
+\frac{c_{\theta2}-c_{\theta1}}{2w_1}\frac{s}{l}.
$$

The minimum chord is obtained by imposing the diffusion limit:

$$
\left(\frac{s}{l}\right)_{max}
=\frac{2w_1}{c_{\theta2}-c_{\theta1}}
\left(DF_{max}-1+\frac{w_2}{w_1}\right)
=\boxed{5.325}.
$$

$$
l_{min,DF}=\frac{s}{(s/l)_{max}}
=\frac{163.49}{5.325}
=\boxed{30.70\;\mathrm{mm}}.
$$

### 9.3.- Chord selection for the target lift coefficient

**Assumption 10:** The initial section drag coefficient is $C_D=0.02$.

**Design requirement:** $C_L\approx0.75$, below the preferred upper range of 0.8–0.9.

Using Dixon and Hall, Equation (3.26a):

$$
C_L=2\frac{s}{l}\cos\beta_m
(\tan\beta_1-\tan\beta_2)
-C_D\tan\beta_m.
$$

For the initial 47 mm chord:

$$
\left(\frac{s}{l}\right)_{47mm}
=\frac{163.494}{47}=3.479,
\qquad \boxed{C_{L,47mm}=0.921}.
$$

For the target $C_L=0.75$:

$$
l=\frac{2s\cos\beta_m(\tan\beta_1-\tan\beta_2)}
{C_{L,target}+C_D\tan\beta_m}
=\boxed{57.35\;\mathrm{mm}}.
$$

A preliminary chord of 57.5 mm is selected:

$$
\frac{s}{l}=\frac{163.494}{57.5}=\boxed{2.843},
\qquad
\sigma=\frac{l}{s}=\boxed{0.352}.
$$

$$
\boxed{C_L=0.748},\qquad
\boxed{DF=0.290}.
$$

The chord-based inlet Reynolds number is:

$$
Re_l=\frac{\rho w_1l}{\mu}
=\frac{1.20(28.104)(0.0575)}{1.81\times10^{-5}}
=\boxed{1.07\times10^5}.
$$

| Quantity | Proposed 57.5 mm chord |
|:--|--:|
| Blade count $Z$ | 6 |
| Pitch $s$ (mm) | 163.49 |
| Chord $l$ (mm) | **57.50** |
| Pitch-to-chord $s/l$ | **2.843** |
| Solidity $l/s$ | **0.352** |
| Required $C_L$ | **0.748** |
| Diffusion factor $DF$ | **0.290** |

The selected chord satisfies the preliminary lift and diffusion criteria.

### 9.4.- Preliminary blade orientation and aerodynamic limitations

**Assumption 11:** A preliminary stagger of $\xi=53^\circ$ is adopted from the C3 example. The inlet incidence is:

$$
\alpha_{chord}=\beta_1-\xi
=57.206^\circ-53^\circ
=\boxed{4.206^\circ}.
$$

D3 retains $DF=0.29$ and recalculates the spanwise chord and flow angles. D4 uses the mean relative flow angle rather than the inlet angle to determine the isolated-airfoil incidence.

## 10.- Radial analysis, mean-line corrections, blade and rotor design.

The Release 2 design combines inverse/direct radial equilibrium (D3), airfoil analysis (D4), mean-line corrections and performance estimation at 1445 rpm.

### 10.1.- Radial equilibrium design (D3 — inverse problem)

The inverse radial solution follows `D3_RadialEquilibriumDesign.ipynb`, assuming zero inlet pre-swirl and $c_{x1}(r)=c_{x2}(r)$.

| Input parameter | Symbol | Adopted value |
|:--|:--:|--:|
| Rotor tip radius | $r_t$ | 0.247 m |
| Hub radius | $r_h$ | 0.06525 m |
| Hub-to-tip ratio | $r_h/r_t$ | 0.26417 |
| RMS reference radius | $r_{m,RMS}$ | 0.18064684 m |
| Angular velocity | $\omega$ | 151.320 rad/s |
| Imposed flow rate | $Q$ | 2.713889 m³/s |
| Provisional pressure target | $\Delta p_{0,target}$ | 102.966 Pa |
| Air density | $\rho$ | 1.20 kg/m³ |
| Kinematic viscosity | $\nu$ | $1.50\times10^{-5}$ m²/s |
| Number of blades | $Z$ | 6 |
| Target diffusion factor | $DF$ | 0.29 |
| Initial drag coefficient | $C_{D,0}$ | 0.02 |
| Radial integration points | $m$ | 601 |
| Output sections | $n$ | 10 |

A mixed-vortex law is adopted with a prescribed tip-to-hub swirl difference $\delta c_\theta=1$ m/s:

$$
c_\theta(r)=A_v(r-r_{m,RMS})+\frac{B_v}{r},
$$

$$
B_v=\frac{\Delta p_{0,target}}{\rho\omega},\qquad
A_v=\frac{\delta c_\theta}{r_t-r_h}+\frac{B_v}{r_t r_h}.
$$

The coefficients are $A_v=40.6855$ s⁻¹ and $B_v=0.5670$ m²/s.

Radial equilibrium and continuity give:

$$
c_x(r)=\sqrt{k+f(r)},\qquad
f(r)=2\int_{r_h}^{r}\left(\omega-\frac{c_\theta}{r'}\right)\frac{d(r'c_\theta)}{dr'}\,dr'.
$$

The integration constant is refined using `brentq` and the imposed airflow:

$$
Q=2\pi\int_{r_h}^{r_t}r c_x(r)\,dr.
$$

The initial estimate $k=148.2762$ m²/s² gives $Q\approx2.750$ m³/s. The refined value $k=142.215541$ m²/s² reproduces 9,770 m³/h.

Local relative flow angles:

$$
\beta_1=\arctan\left(\frac{\omega r}{c_x}\right),\quad
\beta_2=\arctan\left(\frac{\omega r-c_\theta}{c_x}\right),\quad
\tan\beta_m=\frac{\tan\beta_1+\tan\beta_2}{2}.
$$

Solidity and chord for the selected diffusion factor:

$$
\sigma=\frac{\cos\beta_1(\tan\beta_1-\tan\beta_2)}{2DF-2(1-\cos\beta_1/\cos\beta_2)},\qquad
l=\sigma\frac{2\pi r}{Z}.
$$

Required lift and section Reynolds number:

$$
C_{L,0}=\frac{2}{\sigma}\cos\beta_m(\tan\beta_1-\tan\beta_2)-C_{D,0}\tan\beta_m,
$$

$$
W_m=\frac{c_x}{\cos\beta_m},\qquad Re_l=\frac{W_m l}{\nu}.
$$

**Results:** ten equally spaced radial stations.

| Station | Radius (mm) | $c_x$ (m/s) | $c_\theta$ (m/s) | $W_m$ (m/s) | $\beta_1$ (°) | $\beta_2$ (°) | $\beta_m$ (°) |
| :-- | --: | --: | --: | --: | --: | --: | --: |
| S01 | 65.250 | 11.925 | 3.995 | 14.291 | 39.623 | 26.240 | 33.442 |
| S02 | 85.444 | 11.709 | 2.763 | 16.446 | 47.836 | 40.966 | 44.603 |
| S03 | 105.639 | 11.803 | 2.316 | 18.951 | 53.560 | 49.191 | 51.480 |
| S04 | 125.833 | 12.260 | 2.276 | 21.699 | 57.223 | 53.821 | 55.596 |
| S05 | 146.028 | 13.054 | 2.475 | 24.607 | 59.427 | 56.366 | 57.962 |
| S06 | 166.222 | 14.123 | 2.824 | 27.624 | 60.686 | 57.685 | 59.251 |
| S07 | 186.417 | 15.406 | 3.277 | 30.714 | 61.358 | 58.287 | 59.893 |
| S08 | 206.611 | 16.849 | 3.801 | 33.855 | 61.679 | 58.471 | 60.153 |
| S09 | 226.806 | 18.409 | 4.378 | 37.031 | 61.791 | 58.415 | 60.190 |
| S10 | 247.000 | 20.057 | 4.995 | 40.234 | 61.781 | 58.226 | 60.099 |

| Station | Chord (mm) | Solidity | $C_{L,0}$ | $Re_l$ |
| :-- | --: | --: | --: | --: |
| S01 | 59 | 0.867422 | 0.631369 | 56471 |
| S02 | 40 | 0.442526 | 0.739601 | 43412 |
| S03 | 32 | 0.293039 | 0.808951 | 40957 |
| S04 | 32 | 0.242642 | 0.835437 | 46252 |
| S05 | 35 | 0.231456 | 0.837010 | 58064 |
| S06 | 41 | 0.237793 | 0.826353 | 76227 |
| S07 | 49 | 0.252526 | 0.810410 | 100940 |
| S08 | 59 | 0.271332 | 0.792694 | 132498 |
| S09 | 69 | 0.291985 | 0.774913 | 171207 |
| S10 | 81 | 0.313275 | 0.757859 | 217347 |

The chord varies between 32 and 81 mm, $C_{L,0}$ between 0.6314 and 0.8370, and $Re_l$ between 40,957 and 217,347.

### 10.2.- Direct radial equilibrium analysis (D3 — verification)

The direct solution (`D3_RadialEquilibriumAnalysis.ipynb`) uses the inverse outlet angles $\beta_2(r)$, interpolated by cubic spline over 600 points:

$$
\frac{dc_x}{dr}+f_1(r)c_x=f_2(r),
$$

$$
f_1(r)=\frac{\tan\beta_2}{r(1+\tan^2\beta_2)}\frac{d(r\tan\beta_2)}{dr},\qquad
f_2(r)=\frac{2\omega\tan\beta_2}{1+\tan^2\beta_2}.
$$

The ideal pressure is obtained from Euler's equation. The numerical comparison is:

| Verification quantity | Result |
|:--|--:|
| Iterations to convergence | 55 |
| Final relative convergence error (%) | $8.66\times10^{-5}$ |
| Calculated flow rate (m³/h) | 9,770.0054 |
| Relative flow-rate error (%) | $5.57\times10^{-5}$ |
| Inverse problem ideal pressure (Pa) | 112.161675 |
| Direct problem ideal pressure (Pa) | 112.173913 |
| Absolute difference (Pa) | 0.012238 |
| Relative difference (%) | 0.0109 |

Maximum velocity differences are 0.000637 m/s ($c_x$) and 0.000440 m/s ($c_\theta$). The inverse and direct ideal-pressure predictions differ by 0.0109%, confirming numerical consistency, not physical validation.

### 10.3.- Blade and rotor design (D4)

#### 10.3.1.- Airfoil geometry and correction of the generation code

The ten D3 stations define circular-camber airfoils with a constant relative thickness $t/c=0.10$, using the D4 geometry functions.

For normalized chord position $x\in[0,1]$:

$$
h_c=\frac{C_{L,0}}{8\pi},\qquad R=\frac{0.25+h_c^2}{2h_c},\qquad y_c=\sqrt{R^2-(x-0.5)^2}+h_c-R.
$$

The derivative in `utils.py` is corrected to apply the thickness in the proper normal direction:

$$
\frac{dy_c}{dx}=-\frac{x-0.5}{\sqrt{R^2-(x-0.5)^2}}.
$$

The ten exported profiles contain 201 normalized points each (2,010 in total) and are reproduced to numerical precision with the corrected code.

S06 is selected for the isolated-airfoil CFD reference (55.56% of span). Its radius is 166.222 mm, chord 41 mm, $C_{L,0}=0.826353$, $Re_l=76227$ and maximum camber 3.29% (1.35 mm). 

#### 10.3.2.- Preliminary aerodynamic analysis with NeuralFoil

NeuralFoil 0.3.3 (`large` model) predicts the 2D section coefficients. For S06, the original interpolation gives $\alpha=4.347519^\circ$, $C_L=0.828651$ and $C_D=0.024956$ .


$$
C_L(\alpha)-C_{L,0}=0,\qquad \xi=\beta_m-\alpha.
$$

All sections match the lift target to the displayed precision.

| Station | $C_{L,0}$ | Preliminary $C_D$ | $C_L/C_D$ | Preliminary attack (°) | Preliminary stagger (°) |
| :-- | --: | --: | --: | --: | --: |
| S01 | 0.631369 | 0.030981 | 20.380 | 3.932678 | 29.509503 |
| S02 | 0.739601 | 0.042911 | 17.236 | 5.338471 | 39.264558 |
| S03 | 0.808951 | 0.046695 | 17.324 | 5.966424 | 45.513380 |
| S04 | 0.835437 | 0.041754 | 20.009 | 5.731945 | 49.863677 |
| S05 | 0.837010 | 0.033399 | 25.061 | 5.053324 | 52.908644 |
| S06 | 0.826353 | 0.025010 | 33.041 | 4.332871 | 54.918480 |
| S07 | 0.810410 | 0.018447 | 43.932 | 3.807518 | 56.085864 |
| S08 | 0.792694 | 0.014165 | 55.963 | 3.528226 | 56.624659 |
| S09 | 0.774913 | 0.011535 | 67.177 | 3.404977 | 56.784607 |
| S10 | 0.757859 | 0.009843 | 76.994 | 3.325072 | 56.773832 |

#### 10.3.3.- Coupled lift and drag correction

The lift requirement is corrected using the local drag coefficient while keeping the D3 solidity and velocity triangles fixed:

$$
C_{L,new}=C_{L,0}-(C_{D,new}-0.02)\tan\beta_m.
$$

The first correction gives a maximum lift variation of −4.146% (S03) and −1.019% at S06. The profile geometry is retained.

The final incidence is calculated from the coupled lift–drag equation:

$$
F(\alpha)=C_L(\alpha)-C_{L,0}+[C_D(\alpha)-0.02]\tan\beta_m=0.
$$

The residual is solved within ±1° of the preliminary angle. The stagger is:

$$
\xi=\beta_m-\alpha_d.
$$

**Results:** the original camber is retained; the final lift coefficient describes the corrected operating point.

| Station | Radius (mm) | Chord (mm) | $C_{L,final}$ | $C_{D,final}$ | $C_L/C_D$ | $α_d$ (°) | $ξ$ (°) |
| :-- | --: | --: | --: | --: | --: | --: | --: |
| S01 | 65.250 | 59 | 0.624091 | 0.031021 | 20.118 | 3.888644 | 29.553537 |
| S02 | 85.444 | 40 | 0.716357 | 0.043568 | 16.442 | 5.205260 | 39.397769 |
| S03 | 105.639 | 32 | 0.773507 | 0.048214 | 16.043 | 5.792738 | 45.687066 |
| S04 | 125.833 | 32 | 0.801391 | 0.043315 | 18.501 | 5.567791 | 50.027831 |
| S05 | 146.028 | 35 | 0.814237 | 0.034251 | 23.772 | 4.929175 | 53.032793 |
| S06 | 166.222 | 41 | 0.817596 | 0.025210 | 32.431 | 4.277118 | 54.974233 |
| S07 | 186.417 | 49 | 0.813143 | 0.018415 | 44.155 | 3.828699 | 56.064683 |
| S08 | 206.611 | 59 | 0.802929 | 0.014127 | 56.836 | 3.622170 | 56.530715 |
| S09 | 226.806 | 69 | 0.789660 | 0.011550 | 68.366 | 3.548740 | 56.640844 |
| S10 | 247.000 | 81 | 0.775410 | 0.009908 | 78.264 | 3.497332 | 56.601571 |

All ten sections converge (maximum residual $2.82\times10^{-10}$; maximum angle correction 0.173686°, S03). The final S06 incidence is 4.277118°, 0.0685° below the earlier isolated-airfoil CFD setting.

#### 10.3.4.- Verification of the final operating points

The final operating points are screened using 201 angles from −5° to 15°. 

$$
\Delta\alpha=\alpha_{C_{L,max}}-\alpha_d,\qquad
\frac{dC_L}{d\alpha}\approx\frac{C_L(\alpha_d+0.1^\circ)-C_L(\alpha_d-0.1^\circ)}{0.2^\circ}.
$$

| Station | Final attack (°) | Angle at max. lift (°) | Angular margin (°) | $C_{L,max}$ | $dC_L/d\alpha$ (1/°) | Model confidence |
| :-- | --: | --: | --: | --: | --: | --: |
| S01 | 3.889 | 10.0 | 6.111 | 1.192265 | 0.165030 | 0.9726 |
| S02 | 5.205 | 10.0 | 4.795 | 1.219425 | 0.166879 | 0.9673 | 
| S03 | 5.793 | 10.1 | 4.307 | 1.248773 | 0.185172 | 0.9655 |
| S04 | 5.568 | 10.3 | 4.732 | 1.276353 | 0.193403 | 0.9671 | 
| S05 | 4.929 | 10.5 | 5.571 | 1.304485 | 0.179166 | 0.9690 | 
| S06 | 4.277 | 10.8 | 6.523 | 1.329797 | 0.157007 | 0.9705 | 
| S07 | 3.829 | 11.1 | 7.271 | 1.348536 | 0.128703 | 0.9740 | 
| S08 | 3.622 | 11.4 | 7.778 | 1.362770 | 0.108122 | 0.9792 | 
| S09 | 3.549 | 11.8 | 8.251 | 1.374868 | 0.101861 | 0.9825 | 
| S10 | 3.497 | 12.2 | 8.703 | 1.385495 | 0.101254 | 0.9834 | 

All ten sections pass. The minimum angular margin is 4.307° (S03); the minimum model confidence is 0.9655.

### 10.4.- Mean-line corrections (D2 updated with D3 and D4)

D3 and D4 results are linearly interpolated at the arithmetic mean and RMS radii to update the D2 reference values:

| Quantity | Arithmetic mean radius | RMS radius |
| :-- | --: | --: |
| Radius (mm) | 156.125000 | 180.646841 |
| Chord (mm) | 38.000000 | 46.714292 |
| Axial velocity (m/s) | 13.588580 | 15.039795 |
| Tangential velocity (m/s) | 2.649553 | 3.147391 |
| Solidity | 0.234624 | 0.248317 |
| Original $C_L$ | 0.831682 | 0.814966 |
| Final $C_L$ | 0.815916 | 0.814415 |
| Final $C_D$ | 0.029731 | 0.020357 |
| Reynolds number | 67145.500000 | 93879.162245 |
| Mean relative angle (°) | 58.606660 | 59.709945 |
| Final attack angle (°) | 4.603147 | 3.956819 |
| Final stagger angle (°) | 54.003513 | 55.753127 |

At the arithmetic mean radius, the chord changes from 57.5 to 38.0 mm, the mean flow angle from 55.086° to 58.607° and the stagger from 53° to 54.004°.

These interpolated results supersede the preliminary D2 geometry;

### 10.5.- Overall expected performance (D3 and D4)

The Euler pressure and profile losses follow the D3 model:

$$
\Delta p_{0,E}=\rho\omega r c_\theta,\qquad
\Delta p_{0,loss}=\frac{1}{2}\rho W_m^2\frac{\sigma C_D}{\cos\beta_m},
$$

$$
\Delta p_{0,net}=\Delta p_{0,E}-\Delta p_{0,loss}.
$$

The losses are updated at fixed D3 flow and solidity. The ideal pressure and baseline losses use cubic splines; the updated drag uses linear interpolation over 601 radial points.

$$
\Delta p_{0,loss,final}=\Delta p_{0,loss,old}\frac{C_{D,final}}{0.02}.
$$

Global results use the area-weighted average:

$$
\langle g\rangle_A=\frac{2}{r_t^2-r_h^2}\int_{r_h}^{r_t}rg(r)\,dr,
\qquad
\eta_A=\frac{\langle\Delta p_{0,net}\rangle_A}{\langle\Delta p_{0,E}\rangle_A}.
$$

**Local results:**

| Station | Ideal pressure (Pa) | Original loss (Pa) | Final loss (Pa) | Final net pressure (Pa) | Local pressure ratio (%) |
| :-- | --: | --: | --: | --: | --: |
| S01 | 47.338 | 2.548 | 3.952 | 43.386 | 91.652 |
| S02 | 42.869 | 2.017 | 4.394 | 38.475 | 89.750 |
| S03 | 44.427 | 2.028 | 4.889 | 39.538 | 88.996 |
| S04 | 52.009 | 2.426 | 5.255 | 46.754 | 89.896 |
| S05 | 65.618 | 3.170 | 5.429 | 60.188 | 91.726 |
| S06 | 85.252 | 4.259 | 5.368 | 79.884 | 93.703 |
| S07 | 110.912 | 5.699 | 5.247 | 105.665 | 95.269 |
| S08 | 142.598 | 7.498 | 5.296 | 137.302 | 96.286 |
| S09 | 180.310 | 9.665 | 5.582 | 174.728 | 96.904 |
| S10 | 224.047 | 12.207 | 6.047 | 218.000 | 97.301 |

The reduced losses in the outer span outweigh the increased inner-span losses in the area average.

| Global quantity at 1445 rpm | D3 baseline | D4 preliminary drag update | D4 coupled correction |
|:--|--:|--:|--:|
| Imposed flow rate (m³/h) | 9,770 | 9,770 | 9,770 |
| Provisional pressure target (Pa) | 102.966 | 102.966 | 102.966 |
| Ideal pressure (Pa) | 112.1617 | 112.1617 | 112.1617 |
| Profile losses (Pa) | 5.8216 | 5.2561 | 5.3098 |
| Net pressure (Pa) | 106.3401 | 106.9056 | 106.8519 |
| Area-based aerodynamic pressure ratio (%) | 94.8097 | 95.3138 | 95.2660 |
| Net pressure deviation from provisional target (%) | +3.2769 | +3.8261 | +3.7740 |

The final losses decrease by 8.79%, and the pressure ratio increases by 0.456 percentage points. The net pressure is 3.774% above the provisional target; no acceptance tolerance has been established.

Indicative aerodynamic power (area-average approximation):

$$
P_{A,est}=Q\langle\Delta p_{0,net}\rangle_A\approx\boxed{289.98\ \mathrm{W}}.
$$

The exact pressure-work integral is $2\pi\int r c_x\Delta p_0\,dr$. The area-based ratio of 95.266% is not measured fan efficiency; leakage, 3D flow and mechanical/electrical losses are excluded.

### 10.7.- Reference parameters for CFD validation

The theoretical results obtained in the Design phase are used as reference values for the three CFD configurations: isolated 2D airfoil, 2D cascade and complete 3D axial fan.

The following table identifies the corresponding design parameters and reference sections for each simulation.

| CFD configuration | Design reference | Reference parameters and results |
|:--|:--|:--|
| 2D isolated airfoil (C2) | Sections 10.3.3 and 10.3.4 — S06 | Chord = 41 mm; Re = 76,227; angle of attack = 4.277°; CL = 0.817596; CD = 0.025210; CL/CD = 32.431 |
| 2D cascade (C3) | Sections 10.1, 10.3.3 and 10.5 — S06 | Chord = 41 mm; pitch = 174.068 mm; stagger angle = 54.974°; inlet flow angle = 60.686°; outlet flow angle = 57.685°; diffusion factor = 0.29; total-pressure loss = 5.368 Pa |
| Complete 3D axial fan (C4) | Sections 10.3.3, 10.3.5 and 10.5 — S01 to S10 | Rotor diameter = 494 mm; hub diameter = 130.5 mm; 6 blades; rotational speed = 1445 rpm; reference airflow = 9770 m³/h; estimated net pressure rise = 106.852 Pa; area-based aerodynamic pressure ratio = 95.266% |

All CFD comparisons must be performed under equivalent geometrical and operating conditions, using consistent pressure and velocity definitions.

The theoretical results constitute numerical reference values and must not be interpreted as experimental validation.

## 11.- Computational fluid dynamics (CFD)

The CFD work presented in this release corresponds to a **preliminary two-dimensional cascade simulation** based on the methodology developed in the C3 course notebook. Its purpose at this stage is to define and test the CAD preparation, mesh strategy and boundary conditions required for the numerical analysis.

**Assumption 12 (preliminary CFD iteration):** The CFD model was generated before the rotor dimensions were updated using the measurements obtained from the group's CAD assembly. Consequently, the simulation corresponds to an earlier mean-line design iteration and must not be interpreted as a numerical validation of the current geometry defined in Section 9.

The main differences are summarised below:

| Parameter | Preliminary CFD case | Current design, Section 9 |
|:--|--:|--:|
| Mean radius $r_m$ (mm) | 187.50 | 156.125 |
| Blade pitch $s$ (mm) | 196.35 | 163.49 |
| Blade chord $l$ (mm) | 47.0 | 57.5 |
| Blade count $Z$ | 6 | 6 |
| Rotational speed $N$ (rpm) | 1445 | 1445 |

The CFD geometry and operating conditions will therefore be updated in Release 2 once the blade geometry and radial design have been established.

## 11.1 CAD description

The preliminary numerical model represents a single blade passage of the rotor at the mean radius. Periodic boundaries are used in the pitchwise direction so that only one blade section has to be simulated.

The airfoil used in this preliminary model is a **NACA 65(1)-212** profile. This profile is adopted as a numerical reference because it is the profile used in the C3 cascade exercise. It is **not assumed to be the actual SODECA blade profile or the final profile of the designed rotor**.

The geometry was obtained by modifying the original C3 airfoil model in SimScale. The original profile was first scaled to a chord of 60 mm and rotated to the $50^\circ$ stagger angle used in the classroom example. For the project simulation, an additional scale factor was applied:

$$
\frac{47}{60}=0.7833,
$$

resulting in a preliminary chord:

$$
l=\boxed{47\ \mathrm{mm}}.
$$

An additional rotation of $3^\circ$ was applied around the $z$ axis, resulting in a total preliminary stagger angle:

$$
\xi=50^\circ+3^\circ=\boxed{53^\circ}.
$$

For this iteration, the blade pitch was:

$$
s=\boxed{196.35\ \mathrm{mm}},
$$

and therefore:

$$
\frac{s}{l}=\frac{196.35}{47}
=\boxed{4.18}.
$$

The pitchwise limits of the computational domain were consequently placed at:

$$
y=\pm\frac{s}{2}
=\boxed{\pm0.098175\ \mathrm{m}}.
$$

The $x$ direction represents the axial direction of the fan and the $y$ direction represents the tangential direction of the cascade. The domain is treated as a quasi-two-dimensional blade passage following the approach of the C3 exercise.

The resulting CAD therefore represents a simplified mean-radius cascade and does not include the hub, casing, blade radial variation, tip clearance or the complete three-dimensional rotor.

<img width="1000" alt="Preliminary NACA 65(1)-212 airfoil geometry" src="images/CFD/CFD_geometry.png" />

*Figure 4. Preliminary NACA 65(1)-212 airfoil geometry used in the two-dimensional cascade model in SimScale.*

## 11.2 Mesh description

A **Hex-dominant parametric mesh** was used following the C3 numerical methodology.

The background computational domain was defined by the following limits:

| Coordinate | Minimum (m) | Maximum (m) |
|:--|--:|--:|
| $x$ | -0.300 | 0.900 |
| $y$ | -0.098175 | 0.098175 |
| $z$ | 0 | 0.060 |

The main background mesh discretisation was:

$$
\boxed{100\times10\times1}.
$$

Only one cell is used in the $z$ direction because the objective of this simulation is to approximate the flow through a two-dimensional cascade section.

A local refinement region was introduced around the airfoil and its near wake. The refinement box extends from:

$$
(-0.05,-0.098175,0)
$$

to:

$$
(0.15,0.098175,0.06)\;\mathrm{m}.
$$

A **refinement level of 2** was assigned to this region.

A boundary-layer mesh was also applied to the airfoil surface. The settings used were:

| Boundary-layer parameter | Value |
|:--|--:|
| Number of layers | 2 |
| Expansion ratio | 1.2 |
| Final layer thickness | 0.5 |
| Minimum thickness | 0.01 |

These settings follow the preliminary meshing strategy introduced in C3. The mesh is refined close to the blade and in the wake, where the largest velocity gradients are expected.

No formal grid-convergence or GCI analysis is performed in this preliminary Release 1 model. According to the project structure, the detailed mesh verification and GCI assessment will be addressed in Release 2.

<img width="1000" alt="Computational mesh with local refinement around the airfoil" src="images/CFD/mesh_refinement.png" />

*Figure 5. Computational mesh of the two-dimensional cascade domain, showing the local refinement region around the airfoil.*

## 11.3 Boundary conditions

Air was assigned as the working fluid and the flow was modelled as incompressible.

The inlet boundary condition corresponds to the velocity triangle used in the preliminary CFD iteration. The imposed relative velocity components were:

$$
\mathbf{w}_1=
(18.429,\ 28.373,\ 0)
\;\mathrm{m/s}.
$$

Therefore, the relative inlet flow angle was:

$$
\beta_1=
\tan^{-1}\left(
\frac{28.373}{18.429}
\right)
=\boxed{56.995^\circ}.
$$

Considering the preliminary stagger angle $\xi=53^\circ$, the corresponding chord-referenced incidence in this numerical case is:

$$
i_{CFD}=\beta_1-\xi
=56.995^\circ-53^\circ
=\boxed{3.995^\circ\approx4^\circ}.
$$

This incidence corresponds specifically to the **preliminary CFD case** and must not be interpreted as the definitive design incidence of the final blade profile.

The boundary conditions applied in SimScale were:

| Boundary | Type | Condition |
|:--|:--|:--|
| Minimum $x$ | Velocity inlet | $\mathbf{w}_1=(18.429,\ 28.373,\ 0)$ m/s |
| Maximum $x$ | Pressure outlet | Static pressure $p=0$ Pa |
| Minimum and maximum $y$ | Periodic | Repetition of the neighbouring blade passages |
| Airfoil surface | Wall | No-slip wall with turbulence wall function |
| Minimum and maximum $z$ | Symmetry | Quasi-two-dimensional approximation |

The periodic boundaries reproduce an infinite cascade with the specified blade pitch, while the symmetry conditions suppress the intended spanwise variation of the preliminary two-dimensional model.

A force-and-moment result control was applied to the same airfoil wall surface used in the wall boundary condition. This allows the aerodynamic forces acting on the blade section to be monitored during the calculation.

The configuration presented here documents the numerical methodology used in Release 1. Since the theoretical design was subsequently updated using the measured CAD rotor dimensions, the pitch, chord and inlet velocity components of this CFD case will be revised before using CFD results for the definitive rotor assessment.

## 12.- Experimentation: measurement of magnitudes and data acquisition (E1)

The objective of the experimental study is to characterize the aerodynamic performance of the axial fan and compare the results with Design and CFD under equivalent geometrical and operating conditions.

The reference parameters are obtained from Sections 1–3 and 10.5. The commercial SODECA STEP model is used as a geometric and visual reference.

| Parameter | Symbol | Reference value |
|:--|:--:|--:|
| Rotational speed | $n$ | 1,445 rpm |
| Reference airflow | $Q$ | 9,770 m³/h (2.714 m³/s) |
| Rotor diameter | $D_t$ | 494 mm |
| Hub diameter | $D_h$ | 130.5 mm |
| Outlet diameter | $D_{out}$ | 514 mm |
| Number of blades | $Z$ | 6 |
| Reference air density | $\rho$ | 1.20 kg/m³ |
| Outlet air velocity | $v_{jet}$ | 13.09 m/s |
| Reference thrust | $F$ | 40.55 N |
| Theoretical net pressure rise | $\Delta p_{0,net}$ | 106.85 Pa |
| Nominal motor rating | $P_{nom}$ | 1.30 kW |

*Table 14. Reference fan parameters.*

The following quantities are required for the proposed experimental characterization:

| Quantity | Measurement method | Purpose |
|:--|:--|:--|
| Airflow, $Q$ | Nozzle bank and differential-pressure sensor | Operating point |
| Static and total pressure, $p_{fs}$ and $p_f$ | Pressure measurements and calculations | Performance curves |
| Rotational speed, $n$ | Optical tachometer | Speed verification |
| Air temperature, $T$ | Thermocouple and data logger | Air density |
| Atmospheric pressure, $p_a$ | Barometer | Air density |
| Relative humidity, $RH$ | Hygrometer | Air density |
| Electrical input power, $P_{el}$ | Three-phase power analyser | Power consumption |

*Table 15. Experimental quantities and measurement methods.*

At low pressure rise, the air power and overall electrical-input efficiency can be estimated as:

$$
P_{air}\approx Qp_f
$$

$$
\eta_{el}=\frac{P_{air}}{P_{el}}
$$

Direct shaft torque measurement is not included because the motor is integrated into the fan assembly.

The theoretical pressure rise and nominal motor rating must not be interpreted as measured experimental values. Direct thrust measurement is not included in the proposed test bench.

The proposed test chamber is connected to the upstream end of the fan.

![SODECA airflow](images/Experimentation/SODECA_airflow.png)

*Figure 6. Fan cross-section and airflow direction.*


### 12.1.- Flow measurement

The airflow measurement system is selected considering the reference flow rate of 2.714 m³/s and the low pressure rise of the axial fan.

| Flow measurement device | Characteristics |
|:--|:--|
| ISA 1932 nozzle | Standard duct-mounted nozzle |
| Long-radius nozzle | Smooth contraction inside a duct |
| Bellmouth inlet | Rounded free-air inlet |
| Multiple elliptical-entry nozzles | Parallel nozzles installed in a chamber |

*Table 16. Flow measurement device comparison.*

Two identical elliptical-entry nozzles installed in parallel are selected because of their suitability for chamber configurations and relatively low pressure losses, according to ISO 5801, Annex A [17].

#### 12.1.1.- Nozzle sizing

As a complementary design criterion, ANSI/AMCA 210-25 [16] establishes a minimum nozzle discharge velocity of 14 m/s at free delivery.

Using the reference airflow as a preliminary estimate of free-delivery airflow, the maximum throat diameter is:

$$
d_{max}=\sqrt{\frac{4Q_{ref}}{N_n\pi v_{min}}}
=\sqrt{\frac{4(2.7139)}{2\pi(14)}}
=0.3513\ \mathrm{m}
$$

Therefore, two nozzles with a nominal throat diameter of 340 mm are selected.

$$
A_n=2\frac{\pi(0.340)^2}{4}
=0.18158\ \mathrm{m^2}
$$

$$
v_n=\frac{Q_{ref}}{A_n}
=\frac{2.7139}{0.18158}
=14.95\ \mathrm{m/s}
$$

The selected diameter satisfies the preliminary velocity criterion, which must be verified during commissioning.

#### 12.1.2.- Nozzle geometry

The nozzle profile follows Figure A.3(b) of UNE-EN ISO 5801:2019 [17], consisting of an axisymmetric elliptical inlet followed by a cylindrical throat without pressure taps.

| Parameter | Criterion | Value |
|:--|:--:|--:|
| Throat diameter | $d$ | 340 mm |
| Ellipse axial semi-axis | $d$ | 340 mm |
| Ellipse radial semi-axis | $0.667d$ | 226.78 mm |
| Nominal inlet diameter | $2.334d$ | 793.56 mm |
| Cylindrical throat length | $0.6d$ | 204 mm |
| Nominal total length | $1.6d$ | 544 mm |
| Throat length tolerance | $\pm0.005d$ | ±1.70 mm |
| Maximum surface waviness | $0.001d$ | 0.34 mm |
| Proposed material | — | Machined aluminium |

*Table 17. Nozzle geometry.*

![Elliptical-entry nozzle](images/Experimentation/nozzle_cross_section.png)

*Figure 7. Nozzle geometry based on ISO 5801, Figure A.3(b).*

The nozzle outlet must have a square, sharp edge without burrs. Manufacturing tolerances and surface roughness must satisfy Annex A.4.2 and its 2025 amendment [24].

#### 12.1.3.- Airflow and differential pressure

For multiple nozzles, the mass flow rate is calculated according to ISO 5801, Annex A.4.3:

$$
q_m=\varepsilon C_d A_n
\sqrt{2\rho_{up}\Delta p_n}
$$

The discharge coefficient for $L/d=0.6$ and a chamber configuration is:

$$
C_d=0.9986-\frac{7.006}{\sqrt{Re_d}}
+\frac{134.6}{Re_d}
$$

where:

$$
Re_d=0.95\varepsilon d
\frac{\sqrt{2\rho_{up}\Delta p_n}}{\mu}
$$

The expansibility factor $\varepsilon$ is calculated using Equation A.4 of ISO 5801.

The estimated pressure differences are obtained using $\rho_{up}=1.20$ kg/m³, $\mu=1.81\times10^{-5}$ Pa·s and an upstream absolute pressure of 101,325 Pa.

| Reference airflow (%) | Airflow (m³/s) | $C_d$ | $\Delta p_n$ (Pa) |
|--:|--:|--:|--:|
| 30 | 0.814 | 0.9776 | 12.62 |
| 50 | 1.357 | 0.9821 | 34.75 |
| 100 | 2.714 | 0.9867 | 137.86 |
| 120 | 3.257 | 0.9877 | 198.24 |

*Table 18. Estimated nozzle differential pressures.*

These airflow values are sizing scenarios, not measured operating points. The fan inlet volume flow rate will be obtained from the mass flow rate and the corresponding inlet air density.

Both nozzles must operate simultaneously and symmetrically. According to ISO 5801/A1:2025 [24], the nozzle bank must be calibrated and its installation verified before experimental testing.




## X.- References

[1] UPC. P1 — Preparing the course. Advanced Fluid Dynamic Design.

[2] UPC. D1 — Fundamentals and dimensional analysis.

[3] UPC. D2 — Mean-line analysis and 2D cascade.

[4] UPC. C3 — Aerodynamics of 2D cascade.

[5] Dixon, S. L. and Hall, C. A. *Fluid Mechanics and Thermodynamics of Turbomachinery*, Chapters 2, 3 and 5.

[6] SODECA. THT/IMP technical catalogue and QuickFan selection tool.
https://www.sodeca.com/

[7] Geometrical measurements of the group's SolidWorks CAD assembly.

[8] UPC. E3 — UNE-EN ISO 5801:2019. Fans performance testing using standardized airways.

[9] SODECA. Technical catalogue CT03 — THT/IMP-C-UNI-50-2/4T-6.
https://www.sodeca.com/files/catalogs/es/SODECA_CT03_SOLUCIONES_PARA_LA_EVACUACION_DE_HUMOS_ES.pdf

[10] WIKA. A2G-500 differential pressure sensor. Data sheet PE 88.05.
https://www.wika.com/en-en/a2g_500.WIKA

[11] UPC. E1 — Measurement of magnitudes and E2 — Uncertainty Management.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[12] Testo. Testo 622 — Thermohygrometer.
https://www.testo.com/en-UK/testo-622/p/0560-6220

[13] Testo. Testo 465 — Optical tachometer.
https://www.testo.com/es-ES/tacometro-testo-465/p/0563-0465

[14] HIOKI. PW3337 — Three-phase power meter.
https://www.hioki.com/euro-en/products/power-meters/3phase-ac-dc/id_5929

[15] ISO 13350:2015. *Fans — Performance testing of jet fans.*
https://www.iso.org/standard/62033.html

[16] ANSI/AMCA 210-25 / ASHRAE 51-25. *Laboratory Methods of Testing Fans for Certified Aerodynamic Performance Rating.*
https://www.amca.org/

[17] UNE-EN ISO 5801:2019. *Fans — Performance testing using standardized airways.*
https://www.iso.org/standard/56517.html

[18] Furness Controls. FCO560 — Technical data sheet.
https://www.furness.com/media/FCO560_English.pdf

[19] Keller Pressure. PD-41X — Differential pressure transmitters.
https://keller-pressure.com/en/products/pressure-transmitters/differential-pressure-transmitters/series-pd-41x

[20] TC Direct. Type T mineral-insulated thermocouple, reference 405-388.
https://www.tcdirect.es/

[21] TC Direct. Four-channel temperature data logger, reference 753-652.
https://www.tcdirect.es/

[22] HIOKI. GENNECT ONE SF4000 — Data acquisition software.
https://www.hioki.com/

[23] Vaisala. BAROCAP PTB330 digital barometer — Technical specifications.
https://docs.vaisala.com/r/M210855EN-G/en-US/GUID-0A761DB8-D737-455F-B497-15DDB047E696

[24] UNE-EN ISO 5801:2019/A1:2025.
https://www.iso.org/standard/88365.html

[25] EP Ehrler Prüftechnik Engineering. Blower Test Bench BTB15,000.
https://www.ep-e.com/en/products/blower-test-bench-btb15000/

[26] Steenkamp, G., Meyer, C. and Van der Spuy, J. (2022). *Reynolds Number Scaling of Axial Flow Fans*. FAN 2022, Senlis, France.
https://www.fan2025.org/archives/fan2022/papers/fp-pdf-92-VENTER.pdf

[27] UNE-ISO 5168:2006. *Measurement of fluid flow — Procedures for the evaluation of uncertainties.*
https://www.iso.org/standard/32199.html

[28] JCGM 100:2008. *Evaluation of measurement data — Guide to the expression of uncertainty in measurement (GUM).*
https://www.iso.org/sites/JCGM/GUM/JCGM100/C045315e-html/C045315e.html?csnumber=50461

[29] Python uncertainties package — Documentation.
https://pythonhosted.org/uncertainties/
