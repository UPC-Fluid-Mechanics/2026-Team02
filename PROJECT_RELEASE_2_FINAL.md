# Design, CFD analysis and experimental test-bench proposal for an axial fan for tunnel ventilation - SODECA THT/IMP reference

## 1.- Dimensions

The project concerns a nominal 500 mm SODECA THT/IMP axial jet fan and follows the project methodology [1]. The available commercial CAD and catalogue drawing are for the THT/IMP-C-UNI-50-2/4T-6 variant [2]. They are used as geometrical and visual references [3]; the theoretical design retains the previously established operating data and is not a verified reproduction of a particular commercial variant.

### 1.1.- Commercial assembly dimensions

The catalogue drawing provides the following reference assembly dimensions:

![SODECA _THT;IMP-C-UNI-50-2;4T-6](images/Design/SODECA_THT;IMP-C-UNI-50-2;4T-6.png)

*Figure 1. Dimensional drawing of the commercial SODECA fan. Source: SODECA THT/IMP technical catalogue [2], p. 5.* 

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

*Table 1. Commercial fan assembly dimensions.*

### 1.2.- CAD rotor dimensions and design section

The following rotor dimensions were adopted from the group's CAD measurements [3] and used throughout Design:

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

*Table 2. Adopted rotor and outlet dimensions.*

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

The design is based on the previously recorded low-speed operating data attributed to SODECA QuickFan [4]. The data are retained as the common design reference; their exact commercial variant has not been independently confirmed.

| Parameter | Value |
|:--|--:|
| Rotational speed (rpm) | **1445** |
| Volumetric flow rate (m³/h) | **9770** |
| Outlet air velocity (m/s) | **13.09** |
| Thrust (N) | **40.55** |

*Table 3. Previously recorded data attributed to SODECA QuickFan.*

The reference airflow and preliminary pressure target are calculated as follows:

$$
Q=\frac{9770}{3600}=\boxed{2.713889\;\mathrm{m^3/s}},\qquad
N=1445\;\mathrm{rpm}.
$$

**Assumption 2:** D1/D2 use $\rho=1.20\;\mathrm{kg/m^3}$ and $\mu=1.81\times10^{-5}\;\mathrm{Pa\,s}$. D3/D4 retain the course value $\nu=1.50\times10^{-5}\;\mathrm{m^2/s}$ ($\mu=1.80\times10^{-5}\;\mathrm{Pa\,s}$).

$$
p_{d,jet}=\frac12\rho v_{jet}^2
=\frac12(1.20)(13.1)^2
=\boxed{102.966\;\mathrm{Pa}}.
$$

**Assumption 3:** The jet dynamic pressure is adopted as a provisional rotor total-pressure target, $\Delta p_{0,est}=102.966$ Pa, not a measured pressure rise.

For an ideal jet with negligible inlet momentum and ambient-pressure discharge, the momentum estimate is $F\approx\rho Qv_{jet}\approx42.6$ N, close to the recorded thrust of 40.55 N. This is not a direct measurement of rotor pressure rise; rotor, duct and outlet losses must be distinguished from jet kinetic energy.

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

**Assumption 4:** An illustrative overall jet-power efficiency of $\eta_{jet,overall}=0.50$ is adopted.

$$
P_{electrical,est}=\frac{P_{jet}}{\eta_{jet,overall}}
=\frac{279.44}{0.50}
=\boxed{558.88\;\mathrm{W}\approx0.56\;\mathrm{kW}}.
$$

The installed low-speed motor rating is 1.30 kW. The calculated 0.56 kW is an estimate, not measured electrical consumption.

Under Assumption 3, the provisional hydraulic power $Q\Delta p_{0,est}$ is also 279.44 W.

## 4.- Applications

The selected SODECA jet fan is intended for longitudinal tunnel ventilation. Its high-velocity jet transfers momentum to the surrounding air. THT/IMP variants are also used in car parks and, where certified, smoke-control applications.

Source: SODECA [2, 4]. 

## 5.- Examples of other axial jet fans for tunnel ventilation

Commercial jet fans are compared using reported dynamic pressure, not rotor total-pressure rise.

| Manufacturer and model | Rotational speed (rpm) | Estimated dynamic pressure (Pa) | Diameter | Airflow (m³/h) |
|:--|--:|--:|--:|--:|
| Soler & Palau — TJHT/2/4-500-C | 1440 | 94 | 500 mm | 8800 |
| Zitrón — JZp 4/H-1,5/0,37-2/4 RE F400 | 2845 | 220 | 400 mm | 8700 |
| Novovent — JET WINDER 4-560T-4 0.55 kW | 1500 | 78 | 490 mm | 10087 |

*Table 4. Commercial jet fan comparison.*

Manufacturer sources: Soler & Palau [5], Zitrón [6] and Novovent [7]. The listed values are the group’s previously recorded comparison data.

## 6.- Dimensionless parameters and position in the Cordier diagram

The D1 dimensionless parameters follow the course methodology [8] and Dixon and Hall [9] (Chapter 2), using $D=0.494$ m and $N=1445$ rpm.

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

**Assumption 5:** Steady, incompressible flow with uniform axial velocity, $c_{x1}=c_{x2}=c_x$.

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

*Table 5. Dimensionless parameters at 1445 rpm.*

### 6.6.- Position in the Cordier diagram

The calculated operating point is located on the Dixon and Hall Cordier diagram:

$$
\boxed{(D_s,\Omega_s)_{1445\,rpm}=(0.9127,\,8.842)}.
$$

<img width="1448" height="1086" alt="Gráfico de Cordier con punto destacado_edited" src="https://github.com/user-attachments/assets/0069a14b-c0cb-4f1f-90b6-b0e924f753ea" />

*Figure 3. Cordier diagram based on Dixon and Hall [9]. The **orange low-speed marker** indicates the 1445 rpm condition in the characteristic axial-flow region.*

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

*Table 6. Axial fan component geometry.*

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

*Table 7. Proposed materials and justification.*

Alloy grades, fatigue strength, balancing and service-temperature suitability remain to be verified; no fire-resistance certification is claimed.

## 9.- Mean-line analysis and preliminary blade design

D2 establishes the preliminary two-dimensional design at the arithmetic mean radius (Release 1). Section 10 updates these results.

**Assumption 6:** No inlet pre-swirl, $c_{\theta1}=0$.

**Assumption 7:** Losses are neglected in the preliminary Euler velocity triangles, not in the real fan efficiency.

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

*Table 8. Preliminary mean-radius velocity triangles.*

### 9.2.- Blade count, pitch and diffusion criterion

For six blades, the pitch at the arithmetic mean radius is:

$$
s=\frac{2\pi r_m}{Z}
=\frac{2\pi(0.156125)}{6}
=\boxed{0.163494\;\mathrm{m}=163.49\;\mathrm{mm}}.
$$

**Assumption 8:** The preliminary Lieblein diffusion factor limit is $DF_{max}=0.45$.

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

**Assumption 9:** The initial section drag coefficient is $C_D=0.02$.

**Design requirement:** $C_L\approx0.75$, below the preferred upper range of 0.8–0.9.

Using Dixon and Hall [9], Equation (3.26a):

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

*Table 9. Preliminary chord and cascade quantities.*

The selected chord satisfies the preliminary lift and diffusion criteria.

### 9.4.- Preliminary blade orientation and aerodynamic limitations

**Assumption 10:** A preliminary stagger of $\xi=53^\circ$ was adopted from the C3 example [10] for Release 1; the final spanwise stagger is calculated from the D3 velocity triangles and D4 airfoil incidence in Section 10.3. The inlet incidence is:

$$
\alpha_{chord}=\beta_1-\xi
=57.206^\circ-53^\circ
=\boxed{4.206^\circ}.
$$

D3 retains $DF=0.29$ and recalculates the spanwise chord and flow angles. D4 uses the mean relative flow angle rather than the inlet angle to determine the isolated-airfoil incidence.

## 10.- Radial analysis, mean-line corrections, blade and rotor design

The Release 2 design combines inverse/direct radial equilibrium (D3), airfoil analysis (D4), mean-line corrections and performance estimation at 1445 rpm [11]. The RMS radius is adopted for the reference mean-line calculation, consistently with the course method; it divides the annular area into two equal areas. The arithmetic mean radius in Section 9 is retained only to document the preliminary D2 iteration [12].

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

*Table 10. D3 radial equilibrium input parameters.*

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

*Table 11. Spanwise velocity triangles.*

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

*Table 12. Spanwise chord, solidity, lift target and Reynolds number.*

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

*Table 13. Direct radial equilibrium verification.*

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

NeuralFoil 0.3.3 (`large` model) [13] predicts the 2D section coefficients. For S06, the initial interpolation gives $\alpha=4.347519^\circ$, $C_L=0.828651$ and $C_D=0.024956$ .

$$
C_L(\alpha)-C_{L,0}=0,\qquad \xi=\beta_m-\alpha.
$$

After refining the solution of this equation, all sections match the lift target to the displayed precision in the table below.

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

*Table 14. Preliminary airfoil coefficients and stagger.*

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

*Table 15. Final spanwise airfoil coefficients and stagger.*

All ten sections converge (maximum residual $2.82\times10^{-10}$; maximum angle correction 0.173686°, S03). The final S06 incidence is 4.277118°, 0.0704° below the initial interpolation in Section 10.3.2.

The final circular-camber geometry also defines the metal angles. With the convention $\beta_1>\beta_2$, the camber angle is $\theta_c=4\arctan(2h_c)$, and the inlet and outlet metal angles are $\beta_{1m}=\xi+\theta_c/2$ and $\beta_{2m}=\xi-\theta_c/2$. For S06, $\theta_c=15.05^\circ$, $\xi=54.97^\circ$, $\beta_{1m}=62.50^\circ$ and $\beta_{2m}=47.45^\circ$. The geometric incidence $\beta_1-\beta_{1m}$ is $-1.81^\circ$ and the deviation $\beta_2-\beta_{2m}$ is $10.24^\circ$. These follow from the adopted camberline and D3 velocity triangles, not from an independent Howell or Carter deviation correlation. The isolated-airfoil attack angle used by NeuralFoil is defined separately relative to the chord.


![Section_6-Corrected_airflow](images/Design/Section_6-Corrected_airflow.jpeg)

*Figure 4. Corrected S06 airfoil geometry.*

![Lift_Curve_NACA65](images/Design/Lift_Curve_NACA65.jpeg)

*Figure 5. Lift curve of the analysed airfoil.*

![Drag_Curve_NACA65](images/Design/Drag_Curve_NACA65.jpeg)

*Figure 6. Drag curve of the analysed airfoil.*

![Aerodynamic_Efficiency](images/Design/Aerodynamic_Efficiency.jpeg)

*Figure 7. Aerodynamic efficiency of the analysed airfoil.*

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

*Table 16. Final section operating point verification.*

All ten sections retain a positive angular margin. The minimum angular margin is 4.307° (S03), while the minimum NeuralFoil model confidence is 0.9655.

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

*Table 17. Comparison of arithmetic and RMS reference radii.*

At the arithmetic mean radius, the chord changes from 57.5 to 38.0 mm, the mean flow angle from 55.086° to 58.607° and the stagger from 53° to 54.004°.

These interpolated results supersede the preliminary D2 geometry.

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

*Table 18. Spanwise pressure and loss estimates.*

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

*Table 19. Global theoretical performance estimates.*

The final losses decrease by 8.79%, and the pressure ratio increases by 0.456 percentage points. The net pressure is 3.774% above the provisional target; no acceptance tolerance has been established.

Indicative aerodynamic power (area-average approximation):

$$
P_{A,est}=Q\langle\Delta p_{0,net}\rangle_A\approx\boxed{289.98\ \mathrm{W}}.
$$

The exact pressure-work integral is $2\pi\int r c_x\Delta p_0\,dr$. The area-based ratio of 95.266% is not measured fan efficiency; leakage, 3D flow and mechanical/electrical losses are excluded.

### 10.6.- Reference parameters for CFD validation

The theoretical results obtained in the Design phase are used as reference values for the three CFD configurations: isolated 2D airfoil, 2D cascade and complete 3D axial fan.

The following table identifies the corresponding design parameters and reference sections for each simulation.

| CFD configuration | Design reference | Reference parameters and results |
|:--|:--|:--|
| 2D isolated airfoil (C2) | Sections 10.3.3 and 10.3.4 — S06 | Chord = 41 mm; Re = 76,227; angle of attack = 4.277°; CL = 0.817596; CD = 0.025210; CL/CD = 32.431 |
| 2D cascade (C3) | Sections 10.1, 10.3.3 and 10.5 — S06 | Chord = 41 mm; pitch = 174.068 mm; stagger angle = 54.974°; inlet flow angle = 60.686°; outlet flow angle = 57.685°; diffusion factor = 0.29; total-pressure loss = 5.368 Pa |
| Complete 3D axial fan (C4) | Sections 10.1, 10.3.1, 10.3.3 and 10.5 — S01 to S10 | Rotor diameter = 494 mm; hub diameter = 130.5 mm; 6 blades; rotational speed = 1445 rpm; reference airflow = 9770 m³/h; estimated net pressure rise = 106.852 Pa; area-based aerodynamic pressure ratio = 95.266% |

*Table 20. Reference parameters for CFD validation.*

CFD comparisons should use equivalent geometry and, as far as practicable, matched operating conditions and consistent pressure and velocity definitions.

The theoretical results constitute numerical reference values and must not be interpreted as experimental validation.

## 11.- Computational fluid dynamics (CFD)

The numerical study was developed progressively from a two-dimensional isolated airfoil to a periodic blade cascade and, finally, to the complete three-dimensional rotor. The objective was to compare the aerodynamic behaviour predicted by CFD with the theoretical results obtained in the Design phase while progressively incorporating the effects of blade interaction, radial geometry, tip clearance and three-dimensional flow.

The three CFD configurations are linked to the final Design parameters defined in Section 10.6:

- **C2 - isolated airfoil:** section S06 of the final blade design.
- **C3 - periodic cascade:** section S06 with the final pitch, stagger angle and inlet velocity triangle.
- **C4/C5 - complete rotor:** six-blade rotor at 1450 rpm (Design reference: 1445 rpm), including the complete radial blade geometry.

All simulations were performed in SimScale [14] following the C2–C5 course methodology [15], using incompressible air and the $k$–$\omega$ SST turbulence model. Wall functions were used for the solid surfaces. The adequacy of the near-wall mesh was assessed through the $y^+$ distribution and is discussed for each configuration.

### 11.1.- Isolated airfoil analysis and grid sensitivity (C2)

The isolated-airfoil simulation was performed using section S06 of the final rotor design. This section was selected because it is located at 55.6% of the blade span and provides an intermediate representation of the aerodynamic loading.

The reference parameters were:

| Parameter | Value |
|:--|--:|
| Chord | 41 mm |
| Reynolds number | 76,227 |
| Angle of attack | 4.277º |
| Reference C<sub>L</sub> from Design | 0.817596 |
| Reference C<sub>D</sub> from Design | 0.025210 |
| Reference (C<sub>L</sub>/C<sub>D</sub>) | 32.431 |

*Table 21. Isolated-airfoil reference parameters.*

The external domain boundaries were defined as Freestream, the airfoil surface as a no-slip wall with wall-function treatment, and the two extrusion faces as Symmetry boundaries.

Three successively refined meshes were generated while maintaining the same geometry, boundary conditions and local-refinement strategy. The final aerodynamic coefficients obtained from the integrated forces were:

| Mesh | Approx. cells | C<sub>L</sub> | C<sub>D</sub> | Mean y<sup>+</sup> |
| :-- | --: | --: | --: | --: |
| Coarse | ($0.91 \times 10^6$) | 0.79586 | 0.03454 | 45.59 |
| Medium | ($1.8 \times 10^6$) | 0.75993 | 0.03017 | 31.45 |
| Fine | ($3.4 \times 10^6$) | 0.71179 | 0.02664 | 22.32 |

*Table 22. Isolated-airfoil mesh sensitivity.*

The aerodynamic forces were stable over the final iterations of the three runs. However, the evolution of the coefficients shows that mesh refinement still has a significant influence on the solution. In particular, C<sub>L</sub> decreases by approximately 6.3% from the Medium to the Fine mesh, while C<sub>D</sub> decreases by approximately 11.7%.

A Grid Convergence Index analysis was carried out following the methodology of the C2 course notebook. The two-dimensional cell counts obtained from one of the symmetry planes were:

$$
N_{\text{coarse}}=59,741,\qquad
N_{\text{medium}}=118,325,\qquad
N_{\text{fine}}=222,658.
$$

The corresponding relative grid sizes were:

$$
h_{\text{coarse}}=1.4073,\qquad
h_{\text{medium}}=1,\qquad
h_{\text{fine}}=0.7290.
$$

For C<sub>L</sub>, the apparent order was approximately (p=1.22), with a Fine-grid GCI of approximately 17.9%. Nevertheless, the sequence did not follow a consistent asymptotic convergence trend, and therefore the extrapolated value cannot be considered a reliable grid-independent solution.

For C<sub>D</sub>, the apparent order was approximately (p=0.41) and the Fine-grid GCI exceeded 100%. This confirms that drag is particularly sensitive to the mesh and near-wall treatment in the present configuration.

The y<sup>+</sup> values also changed systematically with refinement. The Coarse and Medium meshes had mean values of 45.59 and 31.45 respectively, while the Fine mesh decreased to 22.32. Therefore, the three meshes do not remain in exactly the same wall-function regime. This limits the strict interpretation of the GCI as a pure spatial-discretisation uncertainty.

Consequently, the C2 study is interpreted as a mesh-sensitivity analysis rather than a demonstration of mesh independence. The calculated GCI values are retained because they quantify the observed sensitivity, but no extrapolated coefficient is adopted as a definitive CFD result.

### 11.2.- Periodic blade-cascade analysis (C3)

The second numerical configuration represents one blade passage at section S06 using periodic boundaries. Unlike the preliminary Release 1 model, the geometry and inlet conditions correspond to the final blade design.

The main parameters were:

| Parameter | Value |
|:--|--:|
| Chord | 41 mm |
| Blade pitch | 174.068 mm |
| Stagger angle | 54.974º |
| Inlet relative axial velocity $w_{x,1}$ | 14.123 m/s |
| Inlet relative tangential velocity $w_{y,1}$ | 25.153 m/s |
| Inlet relative-flow angle ($\beta_1$) | $60.686^\circ$ |
| Nominal incidence | $5.711^\circ$ |
| Design outlet angle ($\beta_2$) | $57.685^\circ$ |
| Design total-pressure loss | 5.368 Pa |

*Table 23. Periodic cascade reference parameters.*

The nominal case was defined using a velocity inlet with the relative velocity components listed above, a zero-gauge-pressure outlet, periodic lateral boundaries, a no-slip wall on the airfoil and Symmetry conditions on the extrusion faces. 

The cascade incidence differs from the isolated-airfoil angle of attack used in C2 because it is defined from the inlet relative-flow angle, whereas the C2 angle is referenced to the mean relative-flow direction used in the D4 airfoil analysis.

The final mesh contained 392,856 cells and included automatic boundary-layer cells around the blade. The mesh passed the SimScale topology check and the simulation was run for 1000 steady-state iterations using the $k-\omega$ SST model.

The integrated forces reached a stable value during the final iterations. Some turbulence residuals remained above the specified absolute tolerance, although the monitored aerodynamic quantities were effectively stationary.

The final $y^+$ statistics on the blade were:

$$
y^+_{\text{min}}=0.20,\qquad
\overline{y^+}=3.55,\qquad
y^+_{\text{max}}=26.4.
$$

These values lie mainly below the classical log-law range used for wall functions. The result is therefore retained with this limitation explicitly recognised rather than interpreted as an optimally resolved near-wall solution.

The main outlet results were:

$$
\Delta p_{0,\text{loss,CFD}} = p_{0,1}-p_{0,2} \approx 4.21\ \mathrm{Pa}, \qquad \beta_{2,\text{CFD}} \approx 57.81^\circ.
$$

The comparison with Design is:

| Quantity | Design | CFD | Difference |
| :--- | :---: | :---: | :---: |
| Outlet relative-flow angle ($\beta_2$) | $57.685^\circ$ | $57.81^\circ$ | $+0.12^\circ$ |
| Total-pressure loss ($\Delta p_{0,\text{loss}}$) | 5.368 Pa | 4.215 Pa | −21.5% |

*Table 24. Comparison of cascade Design and CFD results.*

The outlet flow angle agrees closely with the theoretical velocity triangle. The total-pressure loss shows a larger difference and is more sensitive to turbulence modelling, wall treatment and the method used to average the outlet quantities. SimScale Area average values were used; therefore, the result is not equivalent to a mass-flow-weighted average.

No additional incidence sweep was performed because the nominal operating point was sufficient for the objectives of Release 2 and the complete three-dimensional rotor simulation was prioritised.

### 11.3.- Complete three-dimensional rotor model (C4)

The final CFD stage represents the complete six-blade rotor. The rotor geometry was generated from the ten radial sections defined in Section 10 and verified as a single solid before preparing the fluid domain.

The principal rotor dimensions are:

$$
D_t=494\ \mathrm{mm},
\qquad
D_h=130.5\ \mathrm{mm},
\qquad
Z=6.
$$

The internal casing diameter used for the outlet duct is 514 mm. The resulting radial tip clearance between the rotor and the duct is approximately 10 mm.

The computational fluid domain consists of a large upstream plenum, a rounded contraction and the downstream cylindrical duct. The complete rotor volume was subtracted from this domain.

<img width="1000" alt="Three-dimensional CFD fluid domain used for the complete rotor simulation" src="images/CFD/Release2/C4_fluid_domain.png" />

*Figure 8. Fluid domain used for the complete three-dimensional rotor simulation.*

A cylindrical rotating region surrounding the rotor was defined using the Multiple Reference Frame (MRF) approach. The rotor axis corresponds to the global $x$ direction.

The CFD simulations were performed at a rotational-speed magnitude of:

$$
N=1450\ \mathrm{rpm},
$$

which corresponds to:

$$
|\omega|=\frac{2\pi N}{60}
=\boxed{151.84\ \mathrm{rad/s}}.
$$

The Design reference speed is 1445 rpm. Therefore, the CFD rotational speed differs from the theoretical reference by only:

$$
\frac{1450-1445}{1445}\times100=0.35
$$

Therefore, the difference in rotational speed is **0.35%**, which is considered negligible for the present comparison.

In SimScale, the MRF rotation was applied in the negative $x$ direction according to the adopted global-axis convention. This rotation direction produces the intended airflow from the upstream plenum towards the downstream duct, defined as the positive $x$ direction.

The final physical and numerical configuration was:

| Setting | Adopted configuration |
| :--- | :--- |
| Flow model | Steady, incompressible |
| Fluid | Air |
| Turbulence model | $k-\omega$ SST |
| Wall treatment | Wall function |
| Rotor modelling | MRF rotating zone |
| Rotational speed | 1450 rpm |
| Inlet | Total gauge pressure ($p_{0,1}=0\ \mathrm{Pa}$) |
| Outlet | Prescribed static gauge pressure |
| Solid surfaces | No-slip walls |
| Simulation length | 1000 iterations |

*Table 25. Complete rotor CFD configuration.*

The use of pressure boundary conditions makes the airflow an output of the simulation rather than an imposed input. At the free-delivery condition, the inlet total gauge pressure and the outlet static gauge pressure are both set to zero.

### 11.4.- Mesh, convergence and near-wall treatment

A Standard SimScale mesh with Fineness 4 was used for the complete rotor model. The final mesh contained:

$$
687.9k\ \mathrm{cells},
\qquad
184.3k\ \mathrm{nodes}.
$$

Automatic boundary-layer generation produced prism elements at the walls.

<img width="1000" alt="Fineness 4 mesh around the complete rotor" src="images/CFD/Release2/C4_mesh_rotor_F4.png" />

*Figure 9. Fineness 4 mesh used for the complete rotor simulation.*

The mesh was considered suitable for the present engineering-level CFD study. No formal grid-independence study was performed for the complete three-dimensional rotor, and the mesh resolution is therefore retained as a limitation of the model.

Convergence was evaluated using residuals together with the rotor torque and outlet-area monitors. The residual history for the free-delivery simulation is shown below.

<img width="1000" alt="Residual history of the free-delivery complete-rotor simulation" src="images/CFD/Release2/C4_p0_residuals.png" />

*Figure 10. Residual evolution for the p<sub>2</sub> = 0 Pa operating point.*

The residuals stabilised during the final part of the simulation, with final values approximately between $2\times10^{-4}$ and $1.2\times10^{-3}$. In addition, the monitored outlet axial velocity, outlet total pressure and rotor torque varied by less than 1% over the final iterations. The free-delivery solution was therefore considered sufficiently stable for the present engineering-level analysis.

Using the final 100 iterations of the free-delivery run:

$$
\overline{U}_{x,2}=6.472\ \mathrm{m/s}, \qquad
\overline{p}_{0,2}=34.75\ \mathrm{Pa}, \qquad
M_x=2.305\ \mathrm{N\cdot m}.
$$

The $y^+$ field was also inspected on the rotor surfaces.

<img width="1000" alt="Y-plus distribution on the rotor at the free-delivery point" src="images/CFD/Release2/C5_yplus_rotor_p0.png" />

*Figure 11. y<sup>+</sup> distribution on the complete rotor at free delivery.*

The distribution is heterogeneous. Most blade surfaces remain in the lower and intermediate part of the plotted range, with locally higher values near blade edges and the root region. No generalised region with $y^+>300$ was observed. However, parts of the blades fall below the preferred log-law range for a pure wall-function treatment.

The three-dimensional near-wall solution is therefore considered adequate for the present engineering comparison but **not a fully wall-resolved or mesh-independent CFD solution**.

### 11.5.- Flow-field post-processing at free delivery

The free-delivery simulation was used to inspect the main three-dimensional flow features.

The axial static-pressure field shows the pressure redistribution in the vicinity of the rotor and through the transition towards the downstream duct.

<img width="1000" alt="Static-pressure field on an axial plane at free delivery" src="images/CFD/Release2/C5_pressure_axial_p0.png" />

*Figure 12. Static-pressure distribution on an axial cutting plane at the free-delivery operating point.*

The velocity-magnitude field shows the acceleration associated with the contraction and the non-uniform flow immediately downstream of the rotor.

<img width="1000" alt="Velocity magnitude on an axial plane at free delivery" src="images/CFD/Release2/C5_velocityMagnitude_axial_p0.png" />

*Figure 13. Velocity magnitude on an axial cutting plane at the free-delivery operating point.*

The $y$-component of velocity was visualised in a transverse view of the rotor/downstream region. The positive and negative regions across the section indicate the presence of a tangential velocity component in the flow.

<img width="1000" alt="Tangential velocity component downstream of the rotor" src="images/CFD/Release2/C5_swirl_velocityY_p0.png" />

*Figure 14. Downstream y-velocity component showing residual swirl at the free-delivery operating point.*

This residual swirl represents kinetic energy that is not directly converted into static pressure in the present configuration.

### 11.6.- CFD performance curves (C5)

The fan characteristic was obtained by repeating the complete-rotor simulation with progressively increasing static outlet pressure while maintaining the same mesh, MRF speed and remaining boundary conditions.

The imposed outlet static pressures were:

$$
p_2=
0,\ 50,\ 100,\ 150,\ 200,\ 250\ \mathrm{Pa}.
$$

For each operating point, the mean rotor torque, outlet axial velocity and outlet total pressure were obtained from the final iterations.

The outlet area is:

$$
A_2 = 0.20750\ \mathrm{m^2}.
$$

The volume flow rate was calculated as:

$$
Q=\overline{U}_{x,2}A_2.
$$

Because the inlet total gauge pressure is zero:

$$
\Delta p_0 = \overline{p}_{0,2}.
$$

The mechanical power transferred at the rotor was evaluated from:

$$
P_m=|M_x|\omega,
\qquad
|\omega|=151.84\ \mathrm{rad/s}.
$$

Finally, the aerodynamic efficiency was estimated as:

$$
\eta=
\frac{Q\Delta p_0}{P_m}.
$$

The resulting operating points are:

| $p_2$ (Pa) | $Q$ (m³/s) | $Q$ (m³/h) | $\Delta p_0$ (Pa) | $M_x$ (N·m) | $P_m$ (W) | $\eta$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 1.343 | 4,835 | 34.75 | 2.305 | 350.0 | 13.3% |
| 50 | 0.872 | 3,139 | 71.14 | 2.733 | 415.0 | 14.9% |
| 100 | 0.426 | 1,535 | 116.18 | 3.349 | 508.5 | 9.7% |
| 150 | 0.091 | 329 | 154.88 | 3.846 | 584.0 | 2.4% |
| 200 | 0 | 0 | 200.00 | 3.977 | 603.9 | — |
| 250 | 0 | 0 | 250.00 | 4.365 | 662.8 | — |

*Table 26. CFD rotor performance at 1450 rpm.*

The total-pressure characteristic for the useful operating branch is shown below.

<img width="1000" alt="CFD total-pressure characteristic versus airflow" src="images/CFD/Release2/C5_dp0_vs_Q.png" />

*Figure 15. CFD total-pressure rise as a function of airflow.*

As the imposed system resistance increases, the volume flow rate decreases and the total pressure rise increases, which is the expected qualitative behaviour of an axial fan characteristic.

The corresponding mechanical power is:

<img width="1000" alt="CFD rotor mechanical power versus airflow" src="images/CFD/Release2/C5_Pm_vs_Q.png" />

*Figure 16. Rotor mechanical power as a function of airflow.*

The calculated aerodynamic efficiency is:

<img width="1000" alt="CFD aerodynamic efficiency versus airflow" src="images/CFD/Release2/C5_eta_vs_Q.png" />

*Figure 17. CFD aerodynamic efficiency as a function of airflow.*

Among the simulated points, the highest calculated efficiency occurs for the $p_2=50\ \mathrm{Pa}$ case:

$$
Q\approx0.872\ \mathrm{m^3/s},
\qquad
\Delta p_0\approx71.1\ \mathrm{Pa},
\qquad
\eta\approx14.9\%.
$$

This point is the highest-efficiency **discrete simulated operating point**, but it should not be interpreted as the exact fan BEP because only a limited number of pressure conditions were simulated.

At $p_2=150\ \mathrm{Pa}$ the flow rate has already decreased to approximately 0.091 m³/s and the solution approaches a very-low-flow regime. For $p_2=200$ and 250 Pa the outlet monitor returned zero mean axial velocity and a total pressure equal to the imposed static pressure. These cases are therefore not included in the useful efficiency curve and are interpreted as operation beyond the useful steady MRF branch, where blockage, recirculation or stall-related behaviour may dominate.

### 11.7.- Comparison with the theoretical design and CFD limitations

The theoretical Design phase predicts the following nominal operating point:

$$
Q_{\text{design}} \approx 2.714\ \mathrm{m^3/s} \quad (9,770\ \mathrm{m^3/h}),
\qquad
\Delta p_{0,\text{design}} \approx 106.85\ \mathrm{Pa}.
$$

The three-dimensional CFD curve does not reach this airflow. Consequently, this comparison must be interpreted as a comparison with the Design reference point rather than as a point-to-point validation under identical operating conditions.

At free delivery, the calculated flow rate is:

$$
Q_{\text{CFD},p_2=0} \approx 1.343\ \mathrm{m^3/s},
$$

which is approximately 50% lower than the Design reference airflow. The pressure and flow combinations predicted by the complete CFD model therefore differ substantially from the theoretical nominal point.

This difference must be interpreted considering that the two models have different levels of physical detail. The Design model is based mainly on radial equilibrium, velocity triangles and two-dimensional profile losses, whereas the complete CFD calculation includes the three-dimensional rotor geometry, tip clearance, hub and casing effects, secondary flows and downstream swirl.

At the same time, the CFD model itself has relevant numerical limitations:

* grid independence was not demonstrated for the complete three-dimensional rotor;
* $y^+$ is not uniformly within the preferred wall-function range;
* the MRF approach is steady and cannot reproduce inherently unsteady blade-passage or stall phenomena;
* the outlet performance quantities are obtained from area-averaged monitors;
* the low-flow operating points are increasingly difficult to represent with a steady pressure-driven model.

For these reasons, the CFD results are used as an engineering comparison and as an assessment of the expected aerodynamic trends, rather than as a fully validated prediction of the commercial fan performance.

The progressive C2–C5 study nevertheless provides three useful levels of verification: the isolated section identifies mesh and near-wall sensitivity, the periodic cascade reproduces the designed outlet flow angle with good agreement, and the complete rotor provides the three-dimensional flow field and numerical performance characteristic required for Release 2.

## 12.- Experimentation: relevant variables and measurement methodology (E1)

The objective of the experimental study is to characterize the aerodynamic performance of the axial fan through the determination of its pressure, power and efficiency curves as a function of airflow.

The proposed methodology follows the course experimental tasks [16, 17] and UNE-EN ISO 5801:2019 and its amendment [18, 19]. Specific jet fan thrust testing, covered by ISO 13350 [20], is outside the scope of this study.

The main reference parameters are obtained from the Design calculations (Sections 1–3 and 10.5).

| Parameter | Symbol | Reference value |
|:--|:--:|--:|
| Reference airflow | $Q_{ref}$ | 2.714 m³/s |
| Rotational speed | $n$ | 1,445 rpm |
| Rotor diameter | $D_t$ | 494 mm |
| Outlet diameter | $D_{out}$ | 514 mm |
| Air density | $\rho$ | 1.20 kg/m³ |
| Estimated net pressure rise | $\Delta p_{0,net}$ | 106.85 Pa |
| Nominal motor rating | $P_{nom}$ | 1.30 kW |

*Table 27. Reference operating and geometrical parameters.*

The reference airflow is used for preliminary test bench sizing. The CFD free-delivery airflow (1.343 m³/s at 1450 rpm) is substantially lower than the Design reference (2.714 m³/s at 1445 rpm). Both scenarios are therefore considered when selecting the nozzle sizes and measurement ranges, rather than treating them as matched operating points.

The available THT/IMP-C-UNI-50-2/4T-6 STEP model is used as a visual reference [2, 3], not as the geometry of the redesigned CFD rotor. The illustrated airflow direction is the proposed test orientation and must be checked on the actual fan.

![Fan airflow direction](images/Experimentation/SODECA_airflow.png)

*Figure 18. Fan cross-section and airflow direction.*

### Experimental variables

The following quantities are required to determine the fan performance curves.

| Quantity | Symbol | Unit | Determination |
|:--|:--:|:--:|:--|
| Nozzle differential pressure | $\Delta p_n$ | Pa | Measured |
| Upstream nozzle gauge pressure | $p_{up,g}$ | Pa | Measured |
| Chamber pressure relative to ambient | $p_c$ | Pa | Measured |
| Atmospheric pressure | $p_a$ | Pa | Measured |
| Air temperature (nozzle upstream, fan inlet, ambient) | $T_n$, $T_1$, $T_a$ | K | Measured |
| Relative humidity | $RH$ | % | Measured |
| Rotational speed | $n$ | rpm | Measured |
| Electrical input power | $P_{el}$ | W | Measured |
| Air density | $\rho$ | kg/m³ | Calculated |
| Volume flow rate | $Q$ | m³/s | Calculated |
| Fan dynamic pressure | $p_{fd}$ | Pa | Calculated |
| Fan pressure | $p_f$ | Pa | Calculated |
| Fan static pressure | $p_{fs}$ | Pa | Calculated |
| Aerodynamic power | $P_u$ | W | Calculated |
| Overall efficiency | $\eta_{el}$ | % | Calculated |

*Table 28. Measured and calculated quantities.*

For the proposed Category A arrangement (Section 14), the approximate low-Mach-number reduction of ISO 5801 [18, Sections 12.9 and 15] is:

$$
\rho_x=\frac{p_{x,abs}}{R_{wet}T_x},
\qquad R_{wet}=\frac{287}{1-0.378p_v/p_a}
$$

where $p_v$ is the ambient water-vapour partial pressure obtained from $RH$ and $T_a$. The inlet and nozzle densities use their respective local absolute pressures and temperatures.

With free discharge to ambient pressure, and neglecting the small chamber velocity and inlet losses for the preliminary estimate,

$$
p_{fd}\approx\frac12\rho_2\left(\frac{Q}{A_2}\right)^2,
\qquad p_f\approx p_{fd}-p_c,
\qquad p_{fs}=p_f-p_{fd}.
$$

Here $A_2$ is the fan outlet area. Final ISO data reduction must include the applicable Section 15 corrections from station P3 to the fan inlet and use the actual outlet density and area. Aerodynamic power and overall electrical efficiency are estimated as:

$$
P_u \approx Qp_f
$$

$$
\eta_{el}=\frac{P_u}{P_{el}}
$$

Electrical input power corresponds exclusively to the tested fan motor. Auxiliary equipment is excluded.

Since shaft torque is not measured, the overall electrical-input efficiency differs from the rotor aerodynamic efficiency calculated in CFD.

### 12.1.- Flow measurement

Considering the reference airflow of 2.714 m³/s and the relatively low pressure rise of the axial fan, multiple elliptical-entry nozzles are selected for airflow measurement.

Unlike ISA 1932 and long-radius nozzles, which are installed in ducts, multiple nozzles are suitable for chamber configurations and provide relatively low pressure losses and reduced sensitivity to inlet turbulence [16, 18].

#### 12.1.1.- Nozzle geometry

The nozzle geometry is based on Figure A.3(b) of UNE-EN ISO 5801:2019 [18], corresponding to elliptical-entry nozzles without throat pressure taps.

![ISO elliptical-entry nozzle](images/Experimentation/ISO5801_Nozzle.png)

*Figure 19. Elliptical-entry nozzle geometry, ISO 5801 [18, Fig. A.3(b), p. 95].*

The inlet profile is defined by a quarter ellipse with semi-axes $d$ and $0.667d$, followed by a cylindrical throat of length $L=0.6d$.

For a throat diameter of 340 mm, the nominal inlet diameter is 793.56 mm and the total length is 544 mm.

![Nozzle geometry and 3D model](images/Experimentation/Nozzle_340.png)

*Figure 20. Nozzle dimensions and SolidWorks model.*

The outlet edge must be square, sharp and free from burrs. Manufacturing tolerances and surface finish must comply with Annex A.4.2 and its amendment [18, 19].

#### 12.1.2.- Nozzle sizing

Two identical, diametrically opposed nozzles operating simultaneously are proposed. Interchangeable pairs allow different airflow ranges to be covered.

As a complementary sizing criterion, ANSI/AMCA 210-25 [21] specifies a minimum nozzle discharge velocity of 14 m/s at free delivery.

The maximum throat diameter for two identical nozzles is estimated as:

$$
d_{max}=\sqrt{\frac{4Q}{2\pi v_{min}}}
$$

Using the Design reference airflow as a preliminary sizing scenario:

$$
d_{max}=\sqrt{\frac{4(2.714)}{2\pi(14)}}
=0.3513\ \mathrm{m}
$$

Therefore, a throat diameter of 340 mm is selected.

The CFD free-delivery estimate of 1.343 m³/s leads to a maximum diameter of 247.1 mm. A second pair of 240 mm nozzles is therefore proposed.

An additional 120 mm pair is considered for very low airflow rates to maintain a measurable differential pressure.

#### 12.1.3.- Airflow calculation

The pressure difference across the nozzle plate is measured using upstream and downstream pressure taps.

According to UNE-EN ISO 5801:2019, Annex A.4 [18], for two identical chamber nozzles:

$$
q_m=\varepsilon C_d A_n
\sqrt{2\rho_{up}\Delta p_n}
$$

$$
A_n=2\frac{\pi d^2}{4}
\qquad
Q=\frac{q_m}{\rho_1}
$$

where $\varepsilon$ is the expansibility factor, $C_d$ is the discharge coefficient, $A_n$ is the total throat area and $\rho_1$ is the fan inlet air density.

For preliminary sizing, the discharge and expansibility coefficients are estimated using Equations A.3 and A.4 of ISO 5801 (the chamber velocity-of-approach correction is neglected). For final measurements, use the calibrated nozzle flow coefficient, including the applicable chamber correction.

For preliminary sizing, $\rho_{up}=\rho_1=1.20$ kg/m³, $\mu=1.81\times10^{-5}$ Pa·s, $p_{up}=101325$ Pa and $\kappa=1.4$ are assumed.

| Operating condition | Q (m³/s) | Nozzle configuration | Δpₙ (Pa) |
|:--|--:|:--:|--:|
| Design + 20% | 3.257 | 2 × Ø340 mm | 198.24 |
| Design reference | 2.714 | 2 × Ø340 mm | 137.86 |
| CFD free delivery | 1.343 | 2 × Ø240 mm | 136.58 |
| Highest simulated efficiency | 0.872 | 2 × Ø240 mm | 57.91 |
| CFD low airflow | 0.426 | 2 × Ø240 mm | 14.01 |
| CFD very low airflow | 0.091 | 2 × Ø120 mm | 10.46 |

*Table 29. Estimated nozzle differential pressures.*

The proposed configurations provide a preliminary differential pressure range of approximately 10–200 Pa.

The actual free-delivery condition must be verified experimentally. Nozzle calibration and installation verification are required according to UNE-EN ISO 5801:2019/A1:2025 [19].

### 12.2.- Differential pressure gauge selection

We need to measure the nozzle pressure drop and the chamber gauge pressure simultaneously, as well as a separate upstream nozzle gauge pressure (Section 12.4). The estimated nozzle pressure drop ranges from 10.46 Pa with the optional Ø120 mm pair to 198.24 Pa at 120% of the design flow (Section 12.1).

| Instrument | Range (Pa) | Low flow (10.46 Pa) | Design flow (137.86 Pa) |
|:--|--:|--:|--:|
| WIKA A2G-500 [22] | ±250 | ±1.25 Pa | ±1.25 Pa |
| KELLER PD-41X [23] | 0–3,000 | ±3.00 Pa | ±3.00 Pa |
| **TEC DG-1000 [24]** | **±2,500** | **±0.087 Pa** | **±0.596 Pa** |

*Table 30. Specified accuracy at low and design flow.*

We selected the **TEC DG-1000** for its two channels and better accuracy at low pressures. It displays readings in 0.1 Pa steps over the expected range. Its stated accuracy requires 20–25 °C, 5 s averages and calibration every four months [24].

![TEC DG-1000 digital micromanometer](images/Experimentation/DG_1000.png)

*Figure 21. TEC DG-1000 micromanometer [24, p. 3].*

### 12.3.- Air temperature measurement and recording

To calculate the air densities in Section 12.1, we need the air temperature upstream of the nozzles ($T_n$) and at the fan inlet ($T_1$).

We selected Type T air probes for their accuracy at room temperature. The Testo 735-2 can record both channels at the same time [25, 26].

| Instrument | Qty. | Specifications at 20–25 °C |
|:--|:--:|:--|
| Testo 0603 1793 air probe [25] | 2 | ±0.2 °C accuracy, 25 s response time ($t_{99}$) |
| Testo 735-2 thermometer [26] | 1 | ±(0.3 °C + 1 digit), 0.1 °C resolution |

*Table 31. Temperature measurement equipment.*

![Type T air probe and Testo 735-2 thermometer](images/Experimentation/Testo_0603_1793_735_2.png)

*Figure 22. Air probe and recording thermometer [25, 26].*

Once both readings are stable, we will log them every second and transfer the data to a computer via USB [26].

### 12.4.- Complementary instrumentation

A second TEC DG-1000 is proposed to measure the gauge pressure upstream of the nozzles, $p_{up,g}$, allowing the upstream absolute pressure to be calculated:

$$
p_{up,abs}=p_a+p_{up,g}
$$

| Instrument | Qty. | Measured variable | Range | Manufacturer's stated accuracy |
|:--|:--:|:--|:--|:--|
| TEC DG-1000 [24] | 1 additional | Upstream gauge pressure | ±2,500 Pa | ±(0.4% of reading + 0.045 Pa), under Section 12.2 conditions |
| Vaisala Indigo520 with barometric module [27] | 1 | Atmospheric pressure | 500–1,100 hPa | ±0.15 hPa |
| Vaisala HMP1 [28] | 1 | Ambient humidity and temperature | 0–100% RH; −40 to 60 °C | ±1.0% RH (0–90% RH); ±0.2 °C, both at 23 °C |
| Testo 465 [29] | 1 | Rotational speed | 1–99,999 rpm | ±(0.02% of reading + 1 digit) |
| HIOKI PW3337 [30] | 1 | Active electrical input power | Up to 1,000 V and 65 A | At 45–66 Hz: ±(0.10% of reading + 0.05% FS) below 50% FS; ±0.15% of reading from 50% FS |
| Testo 440 + 0635 1032 [39] | 1 | Local air velocity (commissioning only) | 0–30 m/s | ±(0.03 m/s + 4% reading) at 0–20 m/s; resolution 0.01 m/s |

*Table 32. Complementary measuring instruments.*

![Complementary instrumentation](images/Experimentation/Complementary_instrumentation.png)

*Figure 23. Complementary instrumentation [27, 28, 29, 30].*

Atmospheric conditions are recorded to calculate air density. The tachometer verifies the rotational speed at every operating point. Only the active electrical power supplied to the test fan is included in the efficiency calculation.

The Testo 440 hot-wire probe is reserved for the screen-uniformity verification [19, 38, 39], not routine data acquisition. Its telescopic reach is 850 mm. Provide opposing roof and floor access ports and check the effective insertion depth so that every required traverse point is accessible.

The selected electrical ranges, calibration and complete measurement uncertainty must be verified before testing, according to ISO 5801, Sections 12.3, 12.4, 12.7 and 12.8 [18].

### 12.5.- Data acquisition and recording

The experimental measurements are collected using Ethernet communication, USB data transfer and manual recording.

| Instrument | Recorded variables | Data acquisition | Recording interval |
|:--|:--|:--|:--:|
| TEC DG-1000 (2 units) [24] | $\Delta p_n$, $p_{up,g}$, $p_c$ | Ethernet / TECLOG4 [31] | 5 s averages |
| Testo 735-2 [26] | $T_n$, $T_1$ | Internal memory / USB | 1 s |
| Vaisala Indigo520 + HMP1 [27, 28] | $p_a$, $RH$, $T_a$ | Ethernet / Internal logging | 5 s |
| Testo 465 [29] | $n$ | Manual | At least 3 readings per run |
| HIOKI PW3337 [30, 32] | $P_{el}$ | Ethernet / GENNECT One | 1 s |

*Table 33. Data acquisition and recording methods.*

![Data acquisition system](images/Experimentation/data_acquisition_systems.png)

*Figure 24. Proposed data acquisition architecture.*

According to ISO 5801, Sections 7.3–7.5 [18], measurements are recorded after reaching stable operating conditions, with a minimum pressure observation period of 60 s per run.

Three separate runs per operating point are proposed to evaluate repeatability. Pressure readings are averaged over 5 s according to the accuracy conditions specified in Section 12.2.

The instrument and computer clocks are aligned before testing. Records are associated using timestamps, operating points, nozzle configurations and repetition numbers; voltage, current, frequency and power factor are retained with the electrical readings. Data are exported or converted to CSV files and processed using Python to calculate fan performance curves and measurement uncertainties.

## 13.- Identification and propagation of measurement uncertainties (E2)

The uncertainty analysis follows the GUM methodology [33], ISO 5168 [34] and UNE-EN ISO 5801:2019 with its amendment [18, 19].

Two separate sensitivity scenarios are considered: the Design reference airflow (2.714 m³/s, estimated pressure rise 106.85 Pa at 1445 rpm) and the highest-efficiency discrete CFD operating point (0.872 m³/s, simulated pressure rise 71.14 Pa at 1450 rpm; Table 26). Neither is a measured operating point, and the experimental BEP remains unknown.

### Measurement errors

| Quantity | Source | Accuracy or uncertainty contribution |
|:--|:--|:--|
| $\Delta p_n$, $p_c$, $p_{up,g}$ | TEC DG-1000 [24] | ±(0.4% reading + 0.045 Pa), resolution 0.1 Pa |
| $T_n$, $T_1$ | Testo air probes [25] | ±0.2 K |
| Temperature recording | Testo 735-2 [26] | ±0.4 K |
| $T_a$ | Vaisala HMP1 [28] | ±0.2 K; calibration ±0.1 K |
| $RH$ | Vaisala HMP1 [28] | ±1 percentage point; calibration ±1 percentage point |
| $p_a$ | Vaisala Indigo520 [27] | ±15 Pa; annual stability ±10 Pa |
| $n$ | Testo 465 [29] | ±(0.02% reading + 1 digit) |
| $P_{el}$ | HIOKI PW3337 [30] | ±(0.1% reading + 0.05% FS), plus power factor allowance of 0.1% FS |
| $C_d$ | ISO 5801, Annex A.4.5 [18] | 1.2% expanded coefficient uncertainty for $Re_d>1.2\times10^4$ (provisional; replace with calibration data) |
| $A_n$ | ISO 5801, Table 12 [19] | 0.2% expanded uncertainty target |
| $A_2$ | ISO 5801, Table 12 [19] | 0.5% expanded uncertainty target |

*Table 34. Measurement uncertainty sources.*

### Uncertainty propagation

Manufacturer error limits are converted into standard uncertainties assuming rectangular distributions:

$$
u(x)=\frac{a}{\sqrt{3}}
$$

Expanded calibration uncertainties are divided by their corresponding coverage factors.
The combined and expanded relative uncertainties are calculated as:

$$
u_c(y)=\sqrt{\sum_i
\left(\frac{\partial y}{\partial x_i}u(x_i)\right)^2}
$$

$$
U_r(y)=\frac{2u_c(y)}{|y|}\cdot100
$$

Shared input quantities are introduced only once in the measurement model, avoiding independent treatment of the same error in different derived quantities. Atmospheric conditions are common inputs, and the thermometer calibration offset is modelled as common to both air-temperature channels. Other elementary errors are assumed independent for this estimate; any additional correlations identified by calibration must be included in the final uncertainty budget [33].

Reference laboratory conditions of 23 °C, 101325 Pa and 50% relative humidity are assumed.

For each scenario, the corresponding gauge readings are reconstructed from the simplified Category A model and the nozzle equation:

$$
p_{fd}=\frac{\rho_2}{2}\left(\frac{Q}{A_2}\right)^2,
\qquad p_c\approx p_{fd}-p_f,
\qquad p_{up,g}\approx p_c+\Delta p_n
$$

$$
\Delta p_n=\frac{1}{2\rho_{up}}
\left(\frac{Q\rho_1}{\varepsilon C_d A_n}\right)^2
$$

With $A_2=\pi(0.514)^2/4$ and the air densities calculated at the assumed conditions, $p_{fd}$ is 101.43 Pa (Design) and 10.47 Pa (CFD). Iterating the nozzle equation with the 340 mm and 240 mm pairs, respectively, gives $(\Delta p_n,p_c,p_{up,g})=(136.06,-5.42,130.64)$ Pa and $(57.17,-60.67,-3.50)$ Pa. The nominal rotor pressure rises from Sections 10.5 and 11.6 are used as proxies for fan pressure, assuming isothermal discharge and neglecting the P5–P3 pressure change. In the actual test, all three pressures are measured independently.

Electrical power is evaluated using a provisional 6 kW full-scale range. The Design electrical-power estimate is 558.88 W. For the CFD sensitivity case, 415.0 W (simulated rotor mechanical power, Section 11.6) is used only as a numerical proxy; actual electrical input would also include motor losses and is not known. These are assumed operating scenarios, not measurements.

### Results

The initial calculation exceeds some ISO uncertainty targets. To improve the measurement design without changing the main instruments, the following tighter requirements are proposed:

- The Design fan-pressure sensitivity permits about 0.63% expanded coefficient uncertainty with the improved area target, before other effects. Calibrate the installed nozzle pairs over their operating ranges with traceable expanded coefficient uncertainty $U_r(C_d)\leq0.4\%$ ($k=2$). Include the actual chamber correction and avoid double counting area uncertainty if incorporated in the calibration.
- Measure the actual outlet area with expanded uncertainty $U_r(A_2)\leq0.2\%$ (equivalent to approximately 0.51 mm expanded diameter uncertainty for a circular 514 mm outlet).
- Select a lower electrical full-scale range. For example, 600 V and 2 A using the two-wattmeter method gives 2.4 kW FS [41]. This range is suitable only if the actual wiring, supply, current and power factor satisfy the manufacturer's measurement conditions; otherwise, select a safe range and recalculate.

| Quantity | Initial Design | Initial CFD | Improved Design target | Improved CFD target | ISO limit |
|:--|--:|--:|--:|--:|--:|
| Volume flow rate | 1.25% | 1.25% | 0.53% | 0.54% | 2.0% |
| Fan dynamic pressure | 2.68% | 2.69% | 1.11% | 1.13% | 4.0% |
| Fan pressure | **2.55%** | 0.62% | 1.05% | 0.50% | 1.4% |
| Fan static pressure | 1.77% | 0.56% | 1.77% | 0.56% | — |
| Aerodynamic power | **3.73%** | 1.70% | 1.55% | 0.84% | 2.5% |
| Electrical input power | 1.97% | **2.62%** | 0.86% | 1.12% | 2.0%* |
| Overall electrical efficiency | 4.22% | 3.12% | 1.77% | 1.40% | — |

*Table 35. Estimated expanded relative uncertainties.*

*The consumed-power limit is adopted as an electrical measurement target. The rotor efficiency limit cannot be applied directly to overall electrical efficiency.*

The benchmarks are from Table 12 (amended) and Table 13 of UNE-EN ISO 5801:2019 [18, 19]. With the improved targets, all quantities compared have estimated uncertainties below their respective limits in both scenarios. These results are conditional, not calibration certificates or experimental results.

For the individual parameters, the estimated expanded uncertainties at the assumed laboratory conditions are 0.021% for atmospheric pressure (limit 0.2%), 0.085% for ambient temperature (0.2%), 0.103% for rotational speed (0.5%) and 0.097% for ambient air density (0.4%). The estimated nozzle differential-pressure uncertainty due to the instrument alone is 0.49–1.11% across the proposed nonzero pressure range, before including fluctuations. These are design checks against the relevant limits in Tables 12 and 13 [19], not complete verification of every applicable parameter.

The critical Design fan-pressure target leaves approximately 0.98 Pa of expanded uncertainty for additional independent effects before reaching 1.4%. Check the complete budget, including measured repeatability, installation and pressure corrections, at each actual operating point. For gauge pressures near zero, report absolute uncertainties in Pa; a relative uncertainty alone is not meaningful. Full ISO conformity remains subject to commissioning and verified uncertainty results.

## 14.- Application of ISO 5801 and test bench design

### 14.1.- Installation category and reference facilities

A **Category A inlet-chamber configuration (free inlet and free outlet)** is selected according to UNE-EN ISO 5801:2019, Sections 6.2 and 9.4 [18].

The fan is mounted directly on the chamber wall, without additional inlet or outlet ducts. The large chamber cross-section reduces airflow velocity and facilitates inlet pressure measurement.

![Standard axial fan inlet chamber](images/Experimentation/ISO5801_Axial_Fan_Chamber.png)

*Figure 25. Axial fan inlet chamber [18, Fig. 9(a), p. 41].*

Two existing test facilities are considered:

- **EP BTB15,000 [35]:** industrial test bench based on AMCA 210, using measuring nozzles and covering a flow rate range of 150–15,000 m³/h.
- **Stellenbosch University [36]:** Category A axial fan test facility with an auxiliary fan, airflow regulation and flow-conditioning elements.

![Stellenbosch University test facility](images/Experimentation/Stellenbosch_test_bench.png)

*Figure 26. Category A experimental facility [36, Fig. 3].*

The proposed test bench combines these concepts with the multiple-nozzle measurement system described in ANSI/AMCA 210-25, Figure 15 [21], and the instrumentation selected in Section 12.

### 14.2.- Test bench design and dimensions

The proposed test bench is based on the A-02 configuration (Table 6 and Figure 27 of UNE-EN ISO 5801:2019 [18, 19]), with an inlet chamber, multiple measuring nozzles and free fan discharge.

#### 14.2.1.- Main dimensions

| Component | Selected dimensions |
|:--|:--|
| Inlet chamber (length × width × height) | 5,400 × 2,400 × 1,700 mm |
| Supply duct diameter | 800 mm |
| Straight duct length | 1,650 mm |
| Flow straightener length | 360 mm |
| Interchangeable nozzle pairs | Ø120, Ø240 and Ø340 mm |
| Nozzle centre-to-centre distance | 1,200 mm |
| Flow-conditioning screens | Two groups of three screens |

*Table 36. Main test bench dimensions.*

Each screen group is proposed with progressively decreasing free-area fractions of 60%, 50% and 40% in the flow direction [21, 40]. Screen spacing, open area and pressure loss must be verified on the installed assembly; the final uniformity check is specified in Section 15.

The chamber cross-sectional area and hydraulic diameter are:

$$
A_3=2.40\cdot1.70=4.08\ \mathrm{m^2}
$$

$$
D_{h3}=\frac{2(2.40)(1.70)}{2.40+1.70}=1.99\ \mathrm{m}
$$

The main geometrical requirements are evaluated using Sections 9.4.1 and 9.4.2 and Annex A.4 of ISO 5801 [18, 19].

| Parameter | ISO requirement | Proposed design |
|:--|:--:|:--:|
| Chamber aspect ratio | 0.667–1.5 | 1.412 |
| Chamber-to-inlet area ratio | ≥ 5 | 17.5 |
| Minimum chamber transverse dimension | ≥ 1,090 mm | 1,700 mm |
| Nozzle centre-to-centre distance | ≥ 1,020 mm | 1,200 mm |
| Nozzle centre-to-wall distance | ≥ 510 mm | 600 mm |
| Upstream screens to nozzle plate | ≥ 995 mm | 1,250 mm |
| Nozzle outlet to downstream screens | ≥ 680 mm | 886 mm |
| Final screen to pressure plane P3 | ≥ 398 mm | 550 mm |
| Pressure plane P3 to first downstream disturbance (mounting plane if unobstructed) | ≥ 597 mm | 900 mm (proposed) |

*Table 37. Geometrical verification according to ISO 5801.*

A provisional inlet opening of 545 mm is used for the geometrical checks. The final adapter and outlet area must match the actual fan dimensions. These checks cover the listed dimensions only; they do not establish full conformity.

![Dimensioned test bench](images/Experimentation/Test_bench_dimensions_REV_C.png)

*Figure 27. Proposed test bench dimensions.*

The tested fan is mounted through a sealed removable adapter and independent supports. Its outlet remains unobstructed. The adapter is a mounting interface, not an added inlet test duct. The available commercial STEP model is used as a visual reference.

#### 14.2.2.- Auxiliary fan and airflow regulation

The maximum preliminary airflow is defined by applying a 20% margin to the Design reference airflow:

$$
Q_{max}=1.2Q_{ref}=3.257\ \mathrm{m^3/s}
$$

At $Q_{max}$ and $\rho=1.20$ kg/m³, the supply duct velocity is 6.48 m/s and the chamber mean velocity is 0.80 m/s. The preliminary pressure requirement is estimated using the highest-flow nozzle pair and a fully open regulating damper:

$$
\begin{aligned}
\Delta p_{req}&\approx\Delta p_n+\Delta p_{screens}
+\Delta p_{duct}+\Delta p_{damper}\\
&\quad+\Delta p_{exp}+\Delta p_{other}+p_{fd}\\
&=198.24+4.34+0.74+4.79+25.19+25.19+147.80\\
&=406.3\ \mathrm{Pa}
\end{aligned}
$$

The nozzle differential pressure is taken conservatively as a loss. The local losses use $\Delta p=K\rho v^2/2$: screen $K=0.97,1.70,3.00$ per group at chamber velocity; open butterfly damper $K=0.19$ at duct velocity [40, fittings 6-7 and 6-1]. The straight duct loss uses $\Lambda(L/D)\rho v^2/2$, with $\Lambda=0.005+0.42Re_D^{-0.3}$ [18, Eq. 4]. A conservative $K=1$ based on supply duct velocity is used for the expansion and a further $K=1$ allowance for the straightener and adapters. The fan outlet velocity pressure is included, assuming zero total-pressure contribution from the test fan in this sizing case.

Applying a further 20% pressure reserve:

$$
\Delta p_{target}=1.20(406.3)=487.5\ \mathrm{Pa}
\quad\rightarrow\quad 500\ \mathrm{Pa}
$$

The **Systemair MUB 100 630EC Multibox** (item 230507) is selected for the proposed design. At $Q_{max}=3.257$ m³/s, the upper boundary of its catalogue performance envelope [37, p. 4] gives approximately 545 Pa of available static pressure at the catalogue air density. This exceeds the conservative 500 Pa design target by approximately 45 Pa.

| Parameter | Value |
|:--|:--:|
| Maximum airflow (catalogue) | 4.972 m³/s |
| Documented operating point | 3.00 m³/s at 300 Pa |
| Required sizing point | 3.257 m³/s at 500 Pa |
| Available static pressure at 3.257 m³/s (graphical estimate) | ≈ 545 Pa |
| Nominal electrical power | 3.17 kW |
| Speed control | 0–10 V |

*Table 38. Auxiliary fan characteristics and sizing verification.*

Different operating points are obtained by adjusting the auxiliary fan speed and the regulating damper while maintaining the tested fan at approximately 1,445 rpm. The catalogue comparison supports selection for the assumed sizing condition; it does not establish the system operating curve. Verify actual losses, the test fan's pressure contribution (which may become negative at high flow), and stable operation before commissioning. The 20% flow reserve is a sizing criterion, not a required operating point of the test fan. Since this sizing airflow exceeds the range simulated in Section 11.6, the actual pressure contribution of the tested fan at that airflow has not been established.

### 14.3.- Instrumentation location and connections

Three static pressure measurement stations are located inside the chamber. The longitudinal coordinate is measured from the upstream chamber wall.

| Station | Axial position | Measurement |
|:--|--:|:--|
| P7 | 2,162 mm | Upstream nozzle pressure |
| P5 | 2,248 mm | Downstream nozzle pressure |
| P3 | 4,500 mm | Fan inlet chamber pressure |
| T7 | 1,700 mm | Upstream nozzle temperature |
| T3 | 5,150 mm | Fan inlet air temperature |

*Table 39. Measurement station locations.*

Each pressure station incorporates four flush wall tappings located at the centre of the chamber walls (Section 12.8 of ISO 5801 [18]). Equal-length pneumatic tubes connect the tappings to a common manifold, for simultaneous pressure averaging.

The pressure tappings around the nozzle plate are nominally positioned 38 mm upstream and downstream of its respective faces, according to Figure A.2 [18]. The final coordinates must be measured from the actual plate faces; adjust the CAD coordinates if the plate has non-negligible thickness. Check individual tap readings before manifold averaging.

| Instrument | Connection | Measured variable |
|:--|:--|:--|
| DG-1000 nº 1 — Channel A | P7 (+), P5 (−) | $\Delta p_n$ |
| DG-1000 nº 1 — Channel B | P3 (+), atmosphere (−) | $p_c$ |
| DG-1000 nº 2 — Channel A | P7 (+), atmosphere (−) | $p_{up,g}$ |
| Testo 735-2 | Temperature probes at T7 and T3 | $T_n$, $T_1$ |
| Vaisala Indigo520 + HMP1 | Ambient air | $p_a$, $RH$, $T_a$ |
| Testo 465 | Optical measurement of the rotating shaft | $n$ |
| HIOKI PW3337 | Tested fan electrical supply | $P_{el}$ |

*Table 40. Instrument connections and measured variables.*

The pressure gauges are referenced to the chamber centre height. Temperature probes are positioned to obtain representative air temperatures according to Section 12.6 [18]. P5 and P3 are distinct stations, so the upstream gauge reading is measured rather than reconstructed from P3. Provide sealed traverse access ports in both screen-verification planes, 0.1 hydraulic diameters (approximately 199 mm) downstream of each group. The ports and commissioning probe are not represented in the conceptual CAD.

![Instrumented test bench](images/Experimentation/Test_bench_instrumentation_overview.png)

*Figure 28. Instrumented test bench.*

![Pressure and temperature connections](images/Experimentation/Test_bench_pressure_connections.png)

*Figure 29. Instrumentation and measurement connections.*

The instruments communicate with the computer through the data acquisition system described in Section 12.5.

The CAD model represents the proposed installation. Final mounting, instrument accessibility, airtightness, nozzle calibration and flow uniformity must be verified before testing, as described in Section 15.

## 15.- User's Guide

The following procedure is proposed to characterize the axial fan using the A-02 test bench, following UNE-EN ISO 5801:2019 and its amendment [18, 19].

### Test preparation

1. Verify the actual fan dimensions, airflow orientation, sealed mounting, safety protections, electrical connections and chamber airtightness.
2. Verify nozzle and instrument calibration, the uncertainty targets of Section 13, and pressure gauge zero readings. Perform the amended Section 9.3.3 blow-through verification [19] with the calibrated Testo 440 [39], at equally spaced points in a plane 0.1 hydraulic diameters downstream of each screen group. Determine the number of points according to ISO 5802 [38]. Use maximum auxiliary airflow: for the upstream group, open the complete most-distorting nozzle array and leave the inlet unrestricted; for the downstream group, open half of that array and leave the outlet unrestricted. Use temporary unobstructed inlet/outlet openings as large as the chamber cross-section permits for these commissioning configurations. Accept each group if the measured maximum velocity is below 2 m/s or at most 125% of the mean; consider measurement uncertainty when accepting borderline results.
3. Select the appropriate nozzle pair (Ø340, Ø240 or Ø120 mm) according to the expected airflow. Check the auxiliary fan operating envelope against actual system losses.
4. Record the initial atmospheric conditions and verify the electrical measurement range and instrument settings.

### Testing procedure

1. Operate the test fan close to its reference speed of 1,445 rpm.
2. Adjust the auxiliary fan speed and regulating damper to obtain the desired operating point.
3. Wait until stable operating conditions are reached.
4. Record all measured variables for at least 60 seconds, following Section 12.5.
5. Perform three runs at each operating point to evaluate repeatability.
6. Repeat the procedure across the normal operating range, including additional points near the maximum efficiency.
7. Safely stop the installation and export the recorded data to CSV files.

### Data processing

The experimental data will be processed using Python to calculate airflow, fan pressure, fan static pressure, electrical input power and overall efficiency.

The resulting performance curves will include measurement uncertainty bars according to Section 13.

Experimental results will be compared with the Design and CFD predictions at equivalent airflow, rotational speed, air density and performance definitions. The overall electrical efficiency will not be directly compared with the CFD rotor efficiency.

The geometrical checks (Table 37), auxiliary-fan sizing (Table 38) and conditional uncertainty targets (Table 35) support the proposed A-02 design. Full ISO 5801 conformity must be established by the actual mounting, calibration and leakage checks, screen-uniformity tests, stable operating conditions and final uncertainty calculations. No physical test results are claimed in this release.

## 16.- References

[1] UPC. P1 — Preparing the course. Advanced Fluid Dynamic Design.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[2] SODECA. Technical catalogue CT03 — THT/IMP-C-UNI-50-2/4T-6.
https://www.sodeca.com/files/catalogs/es/SODECA_CT03_SOLUCIONES_PARA_LA_EVACUACION_DE_HUMOS_ES.pdf

[3] Geometrical measurements of the group's SolidWorks CAD assembly.

[4] SODECA. THT/IMP technical catalogue and QuickFan selection tool.
https://www.sodeca.com/

[5] Soler & Palau. Commercial ventilation fans — manufacturer website.
https://www.solerpalau.com/es-es/

[6] Zitrón. Commercial tunnel ventilation fans — manufacturer website.
https://zitron.com/?lang=es

[7] Novovent. Commercial ventilation fans — FNP Group website.
https://fnpgroup.es/

[8] UPC. D1 — Fundamentals and dimensional analysis.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[9] Dixon, S. L. and Hall, C. A. *Fluid Mechanics and Thermodynamics of Turbomachinery*, Chapters 2, 3 and 5.

[10] UPC. C3 — Aerodynamics of 2D cascade.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[11] UPC. D3 — Radial equilibrium design; D4 — Blade and rotor design. Course notebooks.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[12] UPC. D2 — Mean-line analysis and 2D cascade.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[13] Sharpe, P. D. NeuralFoil (version 0.3.3) — Airfoil aerodynamic analysis software.
https://github.com/peterdsharpe/NeuralFoil

[14] SimScale. Computational fluid dynamics platform.
https://www.simscale.com/

[15] UPC. C2 — Isolated airfoil; C3 — Cascade; C4 — Rotor simulation; C5 — Performance curves. Course notebooks.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[16] UPC. E1 — Measurement of magnitudes and E2 — Uncertainty Management.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[17] UPC. E3 — UNE-EN ISO 5801:2019. Fans performance testing using standardized airways.
https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan

[18] UNE-EN ISO 5801:2019. *Fans — Performance testing using standardized airways* (ISO 5801:2017).
https://www.iso.org/standard/56517.html

[19] UNE-EN ISO 5801:2019/A1:2025. *Fans — Performance testing using standardized airways — Amendment 1* (ISO 5801:2017/Amd 1:2025).
https://www.iso.org/standard/88365.html

[20] ISO 13350:2015. *Fans — Performance testing of jet fans.*
https://www.iso.org/standard/62033.html

[21] ANSI/AMCA 210-25 / ASHRAE 51-25. *Laboratory Methods of Testing Fans for Certified Aerodynamic Performance Rating.*
https://www.amca.org/assets/resources/public/pdf/Publications/amca-210-25-downloadable.pdf

[22] WIKA. A2G-500 differential pressure sensor. Data sheet PE 88.05.
https://www.wika.com/en-en/a2g_500.WIKA

[23] Keller Pressure. PD-41X — Differential pressure transmitters.
https://keller-pressure.com/en/products/pressure-transmitters/differential-pressure-transmitters/series-pd-41x

[24] The Energy Conservatory. DG-1000 Pressure and Flow Gauge — Overview Booklet, pp. 3, 8–9.
https://www.energyconservatory.com/wp-content/uploads/2024/12/DG-1000-Overview-Booklet.pdf

[25] Testo. Type T air probe, 0603 1793.
https://www.testo.com/en-UK/robust-air-probe-tc-type-t/p/0603-1793

[26] Testo. Testo 735-2 multi-channel thermometer, 0563 7352. Technical data, pp. 2 and 5.
https://static.testo.com/image/upload/HQ/testo-735-data-sheet

[27] Vaisala. Indigo520 transmitter with barometric pressure measurement module — Product specifications.
https://www.vaisala.com/en/products/instruments-sensors-and-other-measurement-devices/indigo520-barometric-pressure-measurements

[28] Vaisala. HMP1 Wall-Mounted Humidity and Temperature Probe — Datasheet B211827EN-D, pp. 1–2.
https://docs.vaisala.com/api/khub/documents/_UwIOyVsfeBcSIDFmwGuQQ/content

[29] Testo. Testo 465 — Optical tachometer.
https://www.testo.com/es-ES/tacometro-testo-465/p/0563-0465

[30] HIOKI. PW3337 — Three-phase power meter.
https://www.hioki.com/euro-en/products/power-meters/3phase-ac-dc/id_5929

[31] The Energy Conservatory. TECLOG 4 — Data logging software.
https://www.energyconservatory.com/downloads/teclog/

[32] HIOKI. GENNECT One SF4000 — Data acquisition software, catalogue.
https://www.hioki.com/system/files/catalog/2026-04/SF4000E11-64B.pdf

[33] JCGM 100:2008. *Evaluation of measurement data — Guide to the expression of uncertainty in measurement (GUM).*
https://www.iso.org/sites/JCGM/GUM/JCGM100/C045315e-html/C045315e.html?csnumber=50461

[34] UNE-ISO 5168:2006. *Measurement of fluid flow — Procedures for the evaluation of uncertainties.*
https://www.iso.org/standard/32199.html

[35] EP Ehrler Prüftechnik Engineering. Blower Test Bench BTB15,000.
https://www.ep-e.com/en/products/blower-test-bench-btb15000/

[36] Steenkamp, G., Meyer, C. and Van der Spuy, J. (2022). *Reynolds Number Scaling of Axial Flow Fans*. FAN 2022, Senlis, France.
https://www.fan2025.org/archives/fan2022/papers/fp-pdf-92-VENTER.pdf

[37] Systemair. MUB 100 630EC Multibox, product card, item 230507 (2 June 2025).
https://docs.planning.org.uk/20250813/237/SZL6CAQEI9800/bfveolt5ehg90w6e.pdf
https://shop.systemair.com/en-GB/productPermalink?p=541025

[38] ISO 5802:2001. *Industrial fans — Performance testing in situ*, including Amendment 1:2015.
https://www.iso.org/standard/34619.html
https://www.iso.org/standard/66364.html

[39] Testo. Testo 440 hot-wire kit (0563 4400), probe 0635 1032 — Technical data.
https://www.testo.com/en-UK/products/ventilation/ducts/testo-440-hot-wire-kit/p/0563-4400
https://cn.static.testo.com/image/upload/HQ/testo-440-hotwirekit-datasheet-1981-0664.pdf

[40] ASHRAE. *Principles of Heating, Ventilating, and Air Conditioning*, 9th ed., supplemental fitting loss coefficients, fittings 6-1 and 6-7.
https://xp20.ashrae.org/SupplementalFiles/PHVAC9/Fitting_Loss_Coefficients.pdf

[41] HIOKI. PW3330/PW3337 power meter — Specifications and measurement ranges, p. 16.
https://shop.hioki.eu/media/d1/fa/70/1762421153/series_PW3330E7-5XE.pdf?ts=1762421153
