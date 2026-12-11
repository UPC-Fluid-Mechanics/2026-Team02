# Theoretical design of an axial fan for tunnel ventilation (SODECA THT/IMP-C-UNI-50-2/4T-6)

## 1.- Dimensions

The reference machine is a unidirectional axial jet fan used for tunnel and car park ventilation. The nominal commercial impeller diameter is 500 mm. Theoretical design calculations use the **dimensions measured in the group's CAD assembly**, rather than replacing those dimensions with the nominal catalogue designation.

### 1.1.- Commercial assembly dimensions

The manufacturer provides the following overall dimensions for the THT/IMP-C-50 model:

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

The following geometrical information was provided from CAD measurements:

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

**Assumption 1:** The rotor and hub are represented as concentric circular sections, and local flow blockage by blade thickness is neglected when calculating the preliminary annular passage area.

$$
A=\frac{\pi}{4}(D_t^2-D_h^2)
=\frac{\pi}{4}(0.494^2-0.1305^2)
=\boxed{0.178290\;\mathrm{m^2}}.
$$

The geometric circular area associated with the stated 514 mm outlet diameter is:

$$
A_{out,geom}=\frac{\pi}{4}(0.514)^2
=\boxed{0.20750\;\mathrm{m^2}}.
$$

## 2.- Performance and operating requirements

The commercial reference is the SODECA THT/IMP-C-UNI-50-2/4T-6, an axial jet fan that supplies momentum to the surrounding air to promote longitudinal ventilation.

The operating data recorded by the group for the low-speed setting are summarized below. The present theoretical design is restricted to this operating point:

| Parameter | Value |
|:--|--:|
| Rotational speed (rpm) | **1445** |
| Volumetric flow rate (m³/h) | **9770** |
| Outlet air velocity (m/s) | **13.09** |
| Thrust (N) | **40.55** |

*Table 1. Previously recorded data attributed to SODECA QuickFan.*

The reference flow rate is converted to SI units. The outlet velocity is subsequently used to establish a provisional pressure target, not a measured rotor pressure rise. 

$$
Q=\frac{9770}{3600}=\boxed{2.713889\;\mathrm{m^3/s}},\qquad
N=1445\;\mathrm{rpm}.
$$

**Assumption 3:** The preliminary D1/D2 calculations use $\rho=1.20\;\mathrm{kg/m^3}$ and $\mu=1.81\times10^{-5}\;\mathrm{Pa\,s}$. For D3 and D4, the kinematic viscosity specified in the course notebook is retained: $\nu=1.50\times10^{-5}\;\mathrm{m^2/s}$, equivalent to $\mu=1.80\times10^{-5}\;\mathrm{Pa\,s}$ at the adopted density. The resulting small difference in Reynolds number is documented in Section 10.

The dynamic pressure corresponding to the **nominal outlet jet velocity** is:

$$
p_{d,jet}=\frac12\rho v_{jet}^2
=\frac12(1.20)(13.1)^2
=\boxed{102.966\;\mathrm{Pa}}.
$$

**Assumption 4 (preliminary pressure model):** Only for the purpose of calculating an initial D1/D2 design point, **$\Delta p_{0,est}=p_{d,jet}=102.966\;\mathrm{Pa}$** is adopted as a provisional idealized rotor total-pressure rise. 

As a consistency check, the geometric circular outlet area gives:

$$
\frac{Q}{A_{out,geom}}
=\frac{2.713889}{0.20750}
=13.079\;\mathrm{m/s}\approx13.1\;\mathrm{m/s}.
$$

This agreement supports the **geometric area used to report nominal jet velocity**.

Figure 2 illustrates this general concept. It is included as a theoretical reference and does not represent the performance of the selected SODECA fan.

<img width="329" height="297" alt="Generic fan characteristic curves" src="https://github.com/user-attachments/assets/dff147b8-1ce6-42f5-a30b-d37b3cbed890" />

*Figure 2. Generic fan characteristic curves; these are not measured curves of the selected SODECA fan.*

## 3.- Preliminary power estimate

The estimated jet power is:

$$
P_{jet}=Q\,p_{d,jet}
=2.713889(102.966)
=\boxed{279.44\;\mathrm{W}}.
$$

**Assumption 5:** The preliminary global jet-power-to-electrical-input efficiency is $\eta_{jet,overall}=0.50$, solely for an illustrative estimate; this is **not** a measured efficiency or a value confirmed by the manufacturer.

$$
P_{electrical,est}=\frac{P_{jet}}{\eta_{jet,overall}}
=\frac{279.44}{0.50}
=\boxed{558.88\;\mathrm{W}\approx0.56\;\mathrm{kW}}.
$$

SODECA stated a low-speed installed motor rating of 1.30 kW. The estimated 0.56 kW must not be presented as a verified measured consumption.

Because provisional $\Delta p_{0,est}=p_{d,jet}$, the idealized hydraulic power $Q\Delta p_{0,est}$ is numerically also 279.44 W. This numerical equality is a consequence of **Assumption 4**, not an independently measured hydraulic performance result.

## 4.- Applications

According to the manufacturer, THT/IMP-type axial jet fans are intended to generate high-velocity jets for ventilation and, for appropriately certified variants, smoke-control applications in enclosed spaces such as car parks. This project uses the commercial SODECA fan as a reference for **tunnel longitudinal ventilation**, where the jet transfers momentum to the surrounding air and assists in pollutant dilution and air movement.

Reference: [SODECA official website](https://www.sodeca.com). 

## 5.- Examples of other axial jet fans for tunnel ventilation

These products were selected by the group as commercial comparisons based principally on reported dynamic pressure. Their stated pressure values must not automatically be treated as rotor total-pressure rise.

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

This section follows the definitions presented in the D1 notebook and in Dixon and Hall (Chapter 2). The reference length is the **measured rotor diameter $D=D_t=0.494$ m** and the operating point is **1445 rpm only**.

$$
\omega=\frac{2\pi N}{60}
=\frac{2\pi(1445)}{60}
=\boxed{151.320\;\mathrm{rad/s}}.
$$

The mean axial speed through the rotor annulus is:

$$
c_x=\frac{Q}{A}
=\frac{2.713889}{0.178290}
=\boxed{15.222\;\mathrm{m/s}}.
$$

**Assumption 6:** Steady, incompressible flow with uniform mean axial velocity across the rotor annulus; the mean axial speed is assumed unchanged between rotor inlet and outlet ($c_{x1}=c_{x2}=c_x$). This is a one-dimensional simplification, not a measured profile.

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

The Reynolds number here is defined using the rotor diameter and the annular mean axial speed:

$$
Re_D=\frac{\rho c_xD}{\mu}
=\frac{1.20(15.222)(0.494)}{1.81\times10^{-5}}
=\boxed{4.99\times10^5}.
$$

The Reynolds number based on the **blade chord and inlet relative speed** is calculated separately in Section 9.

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

Figure 3 is the **Dixon-and-Hall-style Cordier diagram**. The horizontal axis is the logarithmic specific diameter $D_s$ and the vertical axis is the logarithmic specific speed $\Omega_s$.

$$
\boxed{(D_s,\Omega_s)_{1445\,rpm}=(0.9127,\,8.842)}.
$$

<img width="1448" height="1086" alt="Gráfico de Cordier con punto destacado_edited" src="https://github.com/user-attachments/assets/0069a14b-c0cb-4f1f-90b6-b0e924f753ea" />

*Figure 3. Cordier diagram based on Dixon and Hall. The **orange low-speed marker** indicates the 1445 rpm condition in the characteristic axial-flow region.*

## 7.- Geometry of the axial fan components

The commercial reference and the proposed theoretical fan comprise the following principal components. The existing assembly provides the dimensional envelope. The blade chord, profile and stagger are determined by the design procedure in Sections 9 and 10; they are not measurements of the commercial blades.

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

The proposed materials are selected considering mass, mechanical function, corrosion protection and manufacturability. These are design proposals, not verified material certificates of the commercial fan.

| Component | Proposed material | Manufacturing and functional justification |
|:--|:--|:--|
| Rotor blades | Aluminium alloy | Low density reduces rotational inertia and centrifugal loading. Casting is a possible route for complex blade geometry; minimum thickness and the manufacturing route must be verified. |
| Hub | Aluminium alloy | Reduces rotating mass; the blade-root attachment and shaft interface require mechanical verification. |
| Shaft / coupling | Steel | Suitable for transmitting motor torque and resisting torsional and fatigue loads. |
| Casing | Galvanized S235JR steel   | Economical material suitable for sheet-metal forming, welding and structural support. |
| Motor supports | Galvanized S235JR steel | Suitable for welded or bolted supports connecting the motor assembly to the casing. |
| Protective elements (if present) | Galvanized S235JR steel | Provides a manufacturable protective barrier against contact and foreign objects. |
| Motor casing | Aluminium | Proposed for low mass and heat dissipation; the actual motor specification governs the final selection. |

The exact alloy grades, blade-root strength, fatigue resistance, rotor balancing and suitability of the proposed materials for the intended service temperature remain to be verified. No fire-resistance certification is claimed for the theoretical rotor.

## 9.- Mean-line analysis and preliminary blade design

The preliminary D2 model is steady and two-dimensional, using the arithmetic mean radius. This Release 1 calculation is retained as the baseline for comparison with the radial and airfoil design developed in Section 10 (Release 2). Its chord and stagger are not the final radial blade dimensions.

**Assumption 7:** The inlet has no pre-swirl: $c_{\theta1}=0$. This is a boundary-condition assumption; the absence of upstream guide vanes does not by itself prove that the real inflow has zero swirl.

**Assumption 8:** The Euler energy-transfer equation is applied to the provisional rotor pressure rise without losses in the velocity-triangle calculation. This **does not imply a real overall fan efficiency of 100%**.

### 9.1.- Velocity triangles at the mean radius

$$
U_m=\omega r_m=151.320(0.156125)
=\boxed{23.625\;\mathrm{m/s}}.
$$

$$
c_{x1}=c_{x2}=c_x=15.222\;\mathrm{m/s},\qquad c_{\theta1}=0.
$$

For the idealized rotor:

$$
\Delta p_{0,est}=\rho U_m(c_{\theta2}-c_{\theta1}),
$$

$$
c_{\theta2}=\frac{102.966}{1.20(23.625)}
=\boxed{3.632\;\mathrm{m/s}}.
$$

The inlet and outlet relative speeds are:

$$
w_1=\sqrt{c_x^2+U_m^2}
=\boxed{28.104\;\mathrm{m/s}},
$$

$$
w_2=\sqrt{c_x^2+(U_m-c_{\theta2})^2}
=\boxed{25.128\;\mathrm{m/s}}.
$$

Using positive relative-flow angles measured from the axial direction toward the direction opposing blade motion:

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

The number of blades is fixed at $Z=6$. At the arithmetic mean radius:

$$
s=\frac{2\pi r_m}{Z}
=\frac{2\pi(0.156125)}{6}
=\boxed{0.163494\;\mathrm{m}=163.49\;\mathrm{mm}}.
$$

**Assumption 9:** For preliminary dimensioning, the allowable Lieblein diffusion factor is taken as $DF_{max}=0.45$. The D2 example also discusses values around 0.5. The selected design is checked against this conservative 0.45 limit.

$$
DF=1-\frac{w_2}{w_1}
+\frac{c_{\theta2}-c_{\theta1}}{2w_1}\frac{s}{l}.
$$

Setting $DF=DF_{max}$ and solving for the maximum pitch-to-chord ratio gives:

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

This lower bound prevents excessive diffusion in the simplified mean-radius model; it is **not** the final chord selection.

### 9.3.- Chord selection for the target lift coefficient

**Assumption 10:** A preliminary two-dimensional section drag coefficient $C_D=0.02$ is adopted. Its validity for the actual airfoil at the operating Reynolds number remains to be established.

**Design requirement:**  $C_L\approx0.75$ to remain below its preferred approximate upper range of 0.8–0.9.

The mean-line cascade relation from Dixon and Hall, Equation (3.26a), is:

$$
C_L=2\frac{s}{l}\cos\beta_m
(\tan\beta_1-\tan\beta_2)
-C_D\tan\beta_m.
$$

The previously considered chord of $l=47$ mm would give:

$$
\left(\frac{s}{l}\right)_{47mm}
=\frac{163.494}{47}=3.479,
\qquad \boxed{C_{L,47mm}=0.921}.
$$

Solving the lift equation for $C_{L,target}=0.75$:

$$
l=\frac{2s\cos\beta_m(\tan\beta_1-\tan\beta_2)}
{C_{L,target}+C_D\tan\beta_m}
=\boxed{57.35\;\mathrm{mm}}.
$$

A rounded **preliminary design chord $l=57.5$ mm** is adopted. This is a proposed dimension for subsequent CAD work, **not** a measured chord or a CFD-validated result.

$$
\frac{s}{l}=\frac{163.494}{57.5}=\boxed{2.843},
\qquad
\sigma=\frac{l}{s}=\boxed{0.352}.
$$

$$
\boxed{C_L=0.748},\qquad
\boxed{DF=0.290}.
$$

The corresponding blade-section Reynolds number based on the inlet relative velocity is:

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

The rounded chord satisfies the selected mean-radius $C_L$ target and the diffusion-factor criterion within the adopted theoretical assumptions.

### 9.4.- Preliminary blade orientation and aerodynamic limitations

The calculated **flow angles** are $\beta_1=57.206^\circ$ and $\beta_2=52.716^\circ$. They are derived from the idealized velocity triangles and do **not** define a unique airfoil shape.

**Assumption 11:** A stagger of $\xi=53^\circ$ was considered for the preliminary design, in analogy with the C3 cascade classroom example. This value is superseded by the radial stagger distribution in Section 10 for the proposed rotor. The corresponding *chord-referenced* incoming angle is:

$$
\alpha_{chord}=\beta_1-\xi
=57.206^\circ-53^\circ
=\boxed{4.206^\circ}.
$$

The preliminary chord of 57.5 mm and the target diffusion factor of approximately 0.29 provide the starting point for the subsequent radial design. The value of $DF=0.29$ is retained in D3, but the chord, solidity and flow angles are allowed to vary along the span. The preliminary incidence above is based on the inlet relative flow angle; the isolated-airfoil angle of attack used in D4 is instead referenced to the mean relative flow angle.

## 10.- Radial analysis, mean-line corrections, blade and rotor design (Release 2)

The Release 2 theoretical design follows the D3 and D4 course notebooks. The inverse radial equilibrium problem establishes the required spanwise distribution of velocities, blade chords and aerodynamic loading. The direct problem checks the numerical consistency of the resulting velocity field. The individual blade sections are then generated and evaluated with NeuralFoil, and their operating points are corrected to account for the local drag coefficients. All results in this section correspond to the nominal low-speed design point of 1445 rpm.

### 10.1.- Radial equilibrium design (D3 — inverse problem)

The inverse problem uses the `D3_RadialEquilibriumDesign.ipynb` notebook in the course resources. Instead of assuming a uniform axial velocity over the entire blade span, the radial equilibrium equation is solved for a prescribed outlet swirl distribution. The inlet pre-swirl is taken as zero and the local axial component is assumed unchanged through the rotor in this simplified model.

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

A mixed-vortex distribution is selected to allow the swirl and energy transfer to vary radially. The choice is a design assumption rather than a measured swirl law or a demonstrated optimum among vortex distributions. Following the course implementation:

$$
c_\theta(r)=A_v(r-r_{m,RMS})+\frac{B_v}{r},
$$

$$
B_v=\frac{\Delta p_{0,target}}{\rho\omega},\qquad
A_v=\frac{\delta c_\theta}{r_t-r_h}+\frac{B_v}{r_t r_h}.
$$

The prescribed difference between the tip and hub tangential velocities is $\delta c_\theta=1$ m/s. The resulting coefficients are $A_v=40.6855$ s⁻¹ and $B_v=0.5670$ m²/s. The subscript $v$ distinguishes the vortex coefficient from the annular area $A$ in Section 1.

The radial equilibrium relation implemented in the notebook is:

$$
c_x(r)=\sqrt{k+f(r)},\qquad
f(r)=2\int_{r_h}^{r}\left(\omega-\frac{c_\theta}{r'}\right)\frac{d(r'c_\theta)}{dr'}\,dr'.
$$

The first approximation of the integration constant is $k=148.2762$ m²/s², obtained using the mean axial velocity at the RMS radius. This gives approximately 2.750 m³/s. The refined calculation uses `scipy.optimize.brentq` to solve the continuity equation:

$$
Q=2\pi\int_{r_h}^{r_t}r c_x(r)\,dr.
$$

The refined value is $k=142.215541$ m²/s², which reproduces the imposed flow rate of 9,770 m³/h.

At each section, the relative velocity triangles are obtained from:

$$
\beta_1=\arctan\left(\frac{\omega r}{c_x}\right),\quad
\beta_2=\arctan\left(\frac{\omega r-c_\theta}{c_x}\right),\quad
\tan\beta_m=\frac{\tan\beta_1+\tan\beta_2}{2}.
$$

The local solidity and chord are calculated from the selected diffusion factor, using the same cascade relation as in D2:

$$
\sigma=\frac{\cos\beta_1(\tan\beta_1-\tan\beta_2)}{2DF-2(1-\cos\beta_1/\cos\beta_2)},\qquad
l=\sigma\frac{2\pi r}{Z}.
$$

The required lift coefficient and local Reynolds number are then calculated:

$$
C_{L,0}=\frac{2}{\sigma}\cos\beta_m(\tan\beta_1-\tan\beta_2)-C_{D,0}\tan\beta_m,
$$

$$
W_m=\frac{c_x}{\cos\beta_m},\qquad Re_l=\frac{W_m l}{\nu}.
$$

The ten radial stations are equally spaced from hub to tip. The following tables contain the refined D3 results.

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

The chord decreases from 59 mm at the hub to a minimum of 32 mm at S03–S04 and then increases to 81 mm at the tip. This distribution follows from the chosen swirl law and diffusion criterion. The required lift coefficients range from 0.6314 to 0.8370, below the adopted upper screening value of 1. The local Reynolds numbers range from 40,957 to 217,347; the low Reynolds numbers near the inner span make drag prediction particularly important.

The notebook calculates solidity and Reynolds number before rounding the displayed chord to the nearest millimetre. Re-evaluating $Re_l$ with the exported rounded chords changes it by at most 1.29% (S03). The present D4 iteration retains the original D3 Reynolds numbers and solidity for consistency with the previous analysis. This approximation must be checked before the final CAD/CFD geometry is frozen. With the course viscosity, the diameter-based Reynolds number in Section 6 would be $5.013\times10^5$, rather than the preliminary $4.99\times10^5$.

### 10.2.- Direct radial equilibrium analysis (D3 — verification)

The `D3_RadialEquilibriumAnalysis.ipynb` notebook is used to solve the direct problem. The ten relative outlet flow angles $\beta_2(r)$ from the inverse calculation are imposed and interpolated by a cubic spline onto 600 integration points. The resulting axial velocity is obtained from the first-order equation:

$$
\frac{dc_x}{dr}+f_1(r)c_x=f_2(r),
$$

$$
f_1(r)=\frac{\tan\beta_2}{r(1+\tan^2\beta_2)}\frac{d(r\tan\beta_2)}{dr},\qquad
f_2(r)=\frac{2\omega\tan\beta_2}{1+\tan^2\beta_2}.
$$

The integration constant is adjusted iteratively to satisfy the imposed flow rate, using under-relaxation of 0.5 and a relative convergence tolerance of $10^{-6}$. The reconstructed tangential component is $c_\theta=\omega r-c_x\tan\beta_2$. The ideal pressure rise is calculated using Euler's equation.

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

The maximum absolute differences between the exported inverse and direct velocity distributions are 0.000637 m/s for $c_x$ and 0.000440 m/s for $c_\theta$. The two calculations therefore show close numerical agreement at the nominal operating point. The direct problem does not account for the same profile losses as the inverse problem; ideal pressure must be compared with ideal pressure. This verification is not independent physical validation because the two models share assumptions and the flow rate is imposed.

### 10.3.- Blade and rotor design (D4)

#### 10.3.1.- Airfoil geometry and correction of the generation code

The ten sections obtained in D3 are exported to `D3_blade_sections.csv` and used to generate the profiles according to the D4 notebook and its auxiliary `utils.py` functions. Instead of reducing the blade to the five sections used in the classroom example, all ten stations are retained to capture the non-monotonic chord distribution.

A constant relative thickness $t/c=0.10$ is adopted as a preliminary geometric choice. The profiles are generated with a circular camber line and the thickness polynomial provided in the course resources. Although the course code labels the profiles NACA65, its thickness coefficients correspond to the classical NACA four-digit polynomial. Thus the generated sections are described here as circular-cambered profiles following the course implementation, not as verified standard NACA 65-series coordinates.

For normalized chord position $x\in[0,1]$, the maximum normalized camber $h_c$ and the circular-arc radius $R$ are:

$$
h_c=\frac{C_{L,0}}{8\pi},\qquad R=\frac{0.25+h_c^2}{2h_c},\qquad y_c=\sqrt{R^2-(x-0.5)^2}+h_c-R.
$$

During verification of the coordinates, an incorrect sign was identified in the derivative of the camber line in the original course code. The analytical derivative is:

$$
\boxed{\frac{dy_c}{dx}=-\frac{x-0.5}{\sqrt{R^2-(x-0.5)^2}}.}
$$

The negative sign is required to obtain a positive slope before mid-chord and a negative slope after mid-chord. It was corrected in the group's copy of `utils.py` and in the profile generation notebook. The thickness is applied normal to the camber line using $\theta=\arctan(dy_c/dx)$:

$$
y_t=\frac{t/c}{0.2}(0.2969\sqrt{x}-0.1260x-0.3516x^2+0.2843x^3-0.1015x^4),
$$

$$
(x_u,y_u)=(x-y_t\sin\theta,\,y_c+y_t\cos\theta),
$$

$$
(x_l,y_l)=(x+y_t\sin\theta,\,y_c-y_t\cos\theta).
$$

Each surface is discretized with 101 chordwise points, and the common leading-edge point is stored once. The result is 201 normalized $(X,Y,Z)$ coordinates per section (with $Z=0$), or 2,010 points for the blade. Regeneration of the profiles from the corrected functions reproduces the exported coordinate files to numerical precision.

The S06 section was selected as the representative isolated airfoil because it lies at 55.56% of the blade span and was already used in the group's earlier isolated-airfoil CFD work. It has a radius of 166.222 mm, chord of 41 mm, original target $C_L=0.826353$, Reynolds number of 76,227 and maximum camber of 3.29% of chord (approximately 1.35 mm). The corrected S06 coordinates agree with the previously used geometry to within 0.000577 mm per coordinate after scaling to 41 mm. The small residual difference results from using the full D3 lift coefficient instead of the earlier rounded value of 0.826. The earlier isolated-airfoil geometry is therefore retained as a useful reference, but its boundary conditions are not automatically identical to those of the final operating point.

#### 10.3.2.- Preliminary aerodynamic analysis with NeuralFoil

NeuralFoil (version 0.3.3, `large` model) is used to predict the isolated two-dimensional airfoil coefficients at the Reynolds number of each section. The angle of attack is first obtained from the course function by interpolating the lift polar. For S06, the resulting angle is 4.347519°, giving a directly evaluated $C_L=0.828651$, $C_D=0.024956$ and a relative lift-target deviation of approximately 0.278%.

To improve numerical accuracy for the ten sections, the angle of attack is swept from −5° to 15° in 0.25° increments. A rising crossing of the target lift coefficient is identified and refined using `brentq`. This avoids relying on interpolation of a potentially non-monotonic lift polar. All ten sections reproduce their target lift to the displayed precision. Their preliminary drag coefficients range from 0.009843 (S10) to 0.046695 (S03), which demonstrates the limitations of the initial uniform $C_D=0.02$ assumption.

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

Drag contributes both to the estimated pressure losses and to the lift required by the cascade relation. Replacing the initial drag coefficient by the preliminary NeuralFoil value at fixed solidity and velocity triangles produces:

$$
C_{L,new}=C_{L,0}-(C_{D,new}-0.02)\tan\beta_m.
$$

The largest relative change from this first correction is −4.146% at S03, and the change at S06 is −1.019%. Rather than regenerate the airfoil coordinates, the group retains the existing geometry and adjusts the angle of attack. This is a fixed-geometry correction, not a complete redesign of the vortex distribution or blade chord.

As both lift and drag vary with angle of attack, the final angle $\alpha_d$ is obtained by solving the coupled residual equation:

$$
F(\alpha)=C_L(\alpha)-C_{L,0}+[C_D(\alpha)-0.02]\tan\beta_m=0.
$$

The numerical search uses `brentq` in a ±1° interval around the preceding angle. The final geometric stagger is defined with respect to the axial direction, using the positive-angle convention of D3:

$$
\xi=\beta_m-\alpha_d.
$$

The ten final operating points are shown below. The coordinates retain the camber derived from the original D3 lift target; $C_{L,final}$ is the operating coefficient after the coupled correction, not a new camber input.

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

All ten coupled calculations converge, with a maximum absolute residual of $2.82\times10^{-10}$. The largest correction to the preliminary angle of attack is 0.173686° (S03). The final S06 angle is 4.277118°, compared with 4.3456° in the previous isolated-airfoil setup; the difference is 0.0685°. A change in the flow angle or incidence in CFD must be documented rather than assumed to have no effect.

#### 10.3.4.- Verification of the final operating points

For each profile, a refined polar with 201 angles between −5° and 15° is evaluated. The maximum predicted lift coefficient in this interval is identified, and the local lift slope is calculated at the final angle using a central difference of ±0.1°. A section is accepted in this numerical screening if the local lift slope is positive, the final lift is below the predicted maximum, the angle margin is positive, the maximum does not occur at an interval boundary, the relative lift mismatch is below 0.001% and the absolute coupled residual is below $10^{-7}$. These are additional group verification criteria, not experimental acceptance limits.

| Station | Final attack (°) | Angle at max. lift (°) | Angular margin (°) | $C_{L,max}$ | $dC_L/dlpha$ (1/°) | Model confidence | Check |
| :-- | --: | --: | --: | --: | --: | --: | --: |
| S01 | 3.889 | 10.0 | 6.111 | 1.192265 | 0.165030 | 0.9726 | Pass |
| S02 | 5.205 | 10.0 | 4.795 | 1.219425 | 0.166879 | 0.9673 | Pass |
| S03 | 5.793 | 10.1 | 4.307 | 1.248773 | 0.185172 | 0.9655 | Pass |
| S04 | 5.568 | 10.3 | 4.732 | 1.276353 | 0.193403 | 0.9671 | Pass |
| S05 | 4.929 | 10.5 | 5.571 | 1.304485 | 0.179166 | 0.9690 | Pass |
| S06 | 4.277 | 10.8 | 6.523 | 1.329797 | 0.157007 | 0.9705 | Pass |
| S07 | 3.829 | 11.1 | 7.271 | 1.348536 | 0.128703 | 0.9740 | Pass |
| S08 | 3.622 | 11.4 | 7.778 | 1.362770 | 0.108122 | 0.9792 | Pass |
| S09 | 3.549 | 11.8 | 8.251 | 1.374868 | 0.101861 | 0.9825 | Pass |
| S10 | 3.497 | 12.2 | 8.703 | 1.385495 | 0.101254 | 0.9834 | Pass |

All ten sections pass the numerical screening. The minimum angular margin is 4.307° at S03 and the maximum is 8.703° at S10. The minimum NeuralFoil confidence indicator is 0.9655 (S03); this indicator is not a statistical guarantee of accuracy. The angular margin is relative to the predicted maximum lift in the sampled interval, not a measured stall margin of the rotating blade. Cascade interactions, surface roughness, tip leakage, hub/endwall effects and three-dimensional separation require further evaluation through CFD and testing.

#### 10.3.5.- Geometry for the proposed rotor and CAD preparation

The proposed rotor has six identical blades with an angular spacing of 60°. The radial span is 181.75 mm, and the blade is defined by the ten normalized profiles and the final chord and stagger distribution. The root and tip stagger angles are 29.553537° and 56.601571°, respectively, giving a net twist:

$$
\Delta\xi=\xi_{tip}-\xi_{hub}=\boxed{27.048034^\circ}.
$$

The proposed nominal profile thickness is 10% of chord, ranging from 3.2 mm at the shortest sections to 8.1 mm at the tip. The exported profile curves have a finite trailing-edge gap of approximately $0.0021l$ (0.0672–0.1701 mm across the sections). This is a consequence of the thickness polynomial and not an export error. The CAD contours must be closed consistently without unintentionally changing the profile thickness distribution.

The next geometrical operation is to scale each normalized profile to its chord, align it with a selected stacking reference, rotate it using the corresponding stagger and place it at the specified radial station. A loft through the sections will define the blade surface and solid; a circular pattern will then establish the six-blade rotor. The axial and tangential coordinate conventions, stacking reference, blade-root connection and radial clearance must be established during CAD preparation. The 514 mm outlet diameter cannot be assumed to be the casing diameter at the rotor plane; the actual tip clearance must be determined at that plane. The existing CAD dimensions in Section 1 describe the commercial reference, not a finished CAD model of the newly designed blades.

At the current stage the aerodynamic section definitions are available, but the complete three-dimensional theoretical rotor has not yet been constructed or mechanically verified. The materials proposed in Section 8 remain subject to structural and manufacturing checks.

### 10.4.- Mean-line corrections (D2 updated with D3 and D4)

The original mean-line analysis assumed a uniform axial velocity and provided a preliminary 57.5 mm chord at the arithmetic mean radius. The refined radial design does not retain those uniform-flow assumptions. For comparison with the original D2 analysis, the D3 and final D4 results are interpolated linearly at the arithmetic mean and RMS radii. The latter is the reference radius used to define the swirl law in D3.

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

At the arithmetic mean radius the interpolated chord decreases from 57.5 mm in the initial D2 design to 38.0 mm, while the mean relative angle increases from 55.086° to 58.607°. The resulting stagger is 54.004°, rather than the provisional 53° used in Section 9. These differences follow from the revised radial velocity distribution and the maintained diffusion-factor criterion. At the RMS radius, the drag coefficient of 0.020357 is close to the initial assumption of 0.02, despite the substantial variation along the span.

This correction is an interpolation of the final radial design, not an independent repetition of the initial uniform-flow D2 model. It supersedes the preliminary mean-line chord and orientation for subsequent rotor modelling, while preserving Section 9 as the record of the earlier design iteration.

### 10.5.- Overall expected performance (D3 and D4)

The ideal local total-pressure rise and the profile-loss model adopted in D3 are:

$$
\Delta p_{0,E}=\rho\omega r c_\theta,\qquad
\Delta p_{0,loss}=\frac{1}{2}\rho W_m^2\frac{\sigma C_D}{\cos\beta_m},
$$

$$
\Delta p_{0,net}=\Delta p_{0,E}-\Delta p_{0,loss}.
$$

The updated drag coefficients are applied at fixed D3 velocity triangles and solidity. The pressure loss at each station is scaled by the ratio $C_{D,final}/0.02$. For the global calculation, the original ideal pressure and original loss distributions are reconstructed with cubic splines over 601 radial points, and the new drag coefficients are interpolated linearly. The same area-weighted average as in the course notebook is used:

$$
\langle g\rangle_A=\frac{2}{r_t^2-r_h^2}\int_{r_h}^{r_t}rg(r)\,dr,
\qquad
\eta_A=\frac{\langle\Delta p_{0,net}\rangle_A}{\langle\Delta p_{0,E}\rangle_A}.
$$

The final local pressures and the corresponding pressure ratios are:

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

The updated losses are larger near the inner span and smaller near the outer span than in the initial D3 calculation. Because the outer sections represent a larger annular area, the overall area-weighted loss decreases despite the increased drag at several inner stations.

| Global quantity at 1445 rpm | D3 baseline | D4 preliminary drag update | D4 coupled correction |
|:--|--:|--:|--:|
| Imposed flow rate (m³/h) | 9,770 | 9,770 | 9,770 |
| Provisional pressure target (Pa) | 102.966 | 102.966 | 102.966 |
| Ideal pressure (Pa) | 112.1617 | 112.1617 | 112.1617 |
| Profile losses (Pa) | 5.8216 | 5.2561 | 5.3098 |
| Net pressure (Pa) | 106.3401 | 106.9056 | 106.8519 |
| Area-based aerodynamic pressure ratio (%) | 94.8097 | 95.3138 | 95.2660 |
| Net pressure deviation from provisional target (%) | +3.2769 | +3.8261 | +3.7740 |

The final model gives a reduction in the estimated area-weighted profile losses of 8.79% and an increase in the area-based pressure ratio of approximately 0.456 percentage points relative to the original D3 calculation. The net pressure estimate is 3.774% above the provisional pressure target. No explicit project acceptance tolerance for this pressure difference has been established; the result is retained as the current design estimate for CFD comparison.

For an indicative power scale only, multiplying the imposed volumetric flow by the area-averaged net pressure gives:

$$
P_{A,est}=Q\langle\Delta p_{0,net}\rangle_A\approx\boxed{289.98\ \mathrm{W}}.
$$

Since the axial velocity is non-uniform, this product is not the exact flow-weighted aerodynamic power. The corresponding physical pressure-work integral would use $2\pi\int r c_x\Delta p_0\,dr$. The area-based ratio of 95.266% is therefore a simplified aerodynamic pressure ratio, not a shaft-based, electrical or measured overall fan efficiency. It omits leakage, three-dimensional secondary flows, mechanical losses and motor losses. The provisional target of 102.966 Pa is based on jet dynamic pressure, not on a measured rotor total-pressure rise.

### 10.6.- Design status and traceability

The nominal aerodynamic design is numerically consolidated. The inverse/direct radial calculations agree closely, the corrected profile coordinates are reproducible, and all ten final NeuralFoil operating points satisfy the group's numerical screening criteria. The results can now be used to prepare the three-dimensional geometry and define the nominal CFD conditions.

The calculations were performed using the course D3/D4 notebooks and the group's corrected profile-generation functions in Python/Google Colab. The principal files are:

| File or dataset | Purpose |
|:--|:--|
| `D3_RadialEquilibriumDesign.csv` | Refined inverse radial solution |
| `D3_RadialEquilibriumAnalysis.csv` | Direct radial solution and consistency check |
| `D3_blade_sections.csv` | Input to the airfoil design |
| `NACA65_perfiles/` | Ten corrected normalized profile coordinate files |
| `utils.py` | Corrected geometry generation and course auxiliary functions |
| `D4_blade_design_initial.csv` | Preliminary isolated-airfoil operating points |
| `D4_CL_correction.csv` | First sensitivity calculation for the lift target |
| `D4_OUR_FAN_BLADE_DESIGN.csv` | Master table of the coupled aerodynamic design |
| `D4_validation_final.csv` | Final numerical screening of all ten sections |
| `D4_pressure_final.csv` | Updated local pressure and losses |
| `D4_mean_line_final.csv` | Interpolated mean-line corrections |
| `D4_global_results.csv` | Nominal global performance estimates |

These files are collected in `Resultados_D4_Blade_and_Rotor_Design.zip`, together with the other intermediate results. The modified D4 notebook should be retained separately to allow full reproduction of the calculations.

The remaining design tasks are the final chord-rounding consistency check, construction of the three-dimensional blade and rotor, definition of the hub and casing interfaces and tip clearance, and mechanical/manufacturing verification. Off-design performance and the high-speed condition at 2915 rpm have not been evaluated in this nominal D4 calculation. CFD and experimental data must use consistent geometry, operating conditions and pressure definitions; the commercial reference fan, earlier preliminary cascade case and newly designed theoretical rotor are not interchangeable.

**Course references for Design:** UPC, *Advanced Fluid Dynamic Design — Axial Fan*, P1 quality criteria; D1 *Fundamentals and dimensional analysis*; D2 *Mean-line analysis and 2D cascade*; D3 *Radial equilibrium equation* and its inverse/direct resource notebooks (adapted from Lewis, *Turbomachines Performance Analysis*, Chapter 5); D4 *Blade and rotor design* and `resources/utils.py`. The course materials are available in the [UPC course repository](https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan). The numerical tables in Section 10 are the group's own exported D3/D4 results.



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

The objective of the experimental study is to characterize the aerodynamic performance of the axial fan and establish a methodology for comparison with the theoretical design and CFD results.

The selected test specimen is the complete commercial SODECA **THT/IMP-C-UNI-50-2/4T-6**, corresponding to the STEP model selected by the group. The proposed experimental tests will be carried out at the low-speed setting of **1,445 rpm**.

The reference parameters adopted from Sections 1–3 are:

| Parameter | Symbol | Reference value |
|:--|:--:|--:|
| Rotational speed | $n$ | 1,445 rpm |
| Reference airflow | $Q$ | 9,770 m³/h (2.714 m³/s) |
| Nominal impeller diameter | $D_{nom}$ | 500 mm |
| Rotor diameter | $D_t$ | 494 mm |
| Hub diameter | $D_h$ | 130.5 mm |
| Geometric outlet diameter | $D_{out}$ | 514 mm |
| Number of blades | $Z$ | 6 |
| Reference air density | $\rho$ | 1.20 kg/m³ |
| Nominal outlet air velocity | $v_{jet}$ | 13.09 m/s |
| Estimated jet dynamic pressure | $p_{d,jet}$ | 102.97 Pa |
| Nominal motor rating | $P_{nom}$ | 1.30 kW |
| Estimated electrical input power | $P_{el,est}$ | 558.88 W |

*Table 14. Reference fan parameters.*

These parameters are used as preliminary inputs for the selection of the measuring instruments and the sizing of the test bench.

The commercial test specimen is distinct from the theoretical rotor described in Design. Furthermore, the preliminary CFD model described in Section 11 corresponds to an earlier design iteration. A direct comparison between experimental, theoretical and numerical results will therefore require consistent geometries, operating conditions and pressure definitions.

The following magnitudes are considered relevant for the experimental characterization:

| Quantity | Proposed measurement or calculation | Purpose |
|:--|:--|:--|
| Air volume flow rate, $Q$ (m³/s) | Calibrated nozzle bank and differential-pressure sensor. | Determine the operating point. |
| Fan static and total pressures, $p_{fs}$ and $p_f$ (Pa) | Chamber pressure relative to ambient and calculation according to the test configuration. | Obtain pressure–flow characteristic curves. |
| Rotational speed, $n$ (rpm) | Optical tachometer. | Verify rotational speed and operating stability. |
| Air temperature, $T$ (°C) | Thermocouple and data logger. | Calculate air density. |
| Atmospheric pressure, $p_a$ (Pa) | Digital barometer. | Calculate air density. |
| Relative humidity, $RH$ (%) | Digital hygrometer. | Improve air density estimation. |
| Electrical active input power, $P_{\mathrm{el}}$ (W) | Three-phase power analyser connected to the test fan supply, excluding the auxiliary fan. | Determine actual electrical consumption. |
| Shaft torque, $M$ (N·m), if accessible | Torque sensor, provided that its installation does not modify the test configuration. | Determine mechanical shaft power. |

*Table 15. Experimental quantities and measurement methods.*

From these measurements, the air power can be estimated at low pressure rise:

$$
P_{\mathrm{air}}\approx Qp_f
$$

The overall electrical-input efficiency can then be calculated as:

$$
\eta_{\mathrm{el}}=\frac{P_{\mathrm{air}}}{P_{\mathrm{el}}}
$$

If shaft torque measurements are available, the mechanical shaft power can also be calculated:

$$
P_{\mathrm{shaft}}=\frac{2\pi nM}{60}
$$

The corresponding fan efficiency based on shaft power is:

$$
\eta_{\mathrm{fan}}=\frac{P_{\mathrm{air}}}{P_{\mathrm{shaft}}}
$$

The estimated jet dynamic pressure of approximately 103 Pa must not be interpreted as a measured fan total-pressure rise. Similarly, the nominal motor rating of 1.30 kW and the estimated electrical input of 558.88 W do not represent measured electrical consumption.


According to the group's CAD measurements, the STEP cross-section indicates an internal diameter of 514 mm at both ends.

The intended airflow direction through the commercial fan is shown in Figure 6. The proposed test chamber will be connected to the upstream end of the fan. The mounting plate, sealing system and structural supports will be defined in Section 14.2.

![SODECA cross-section](images/Experimentation/SODECA_cross_section.png)

*Figure 6. SODECA longitudinal section and intended airflow. Source: group's CAD model.*

### 12.1.- Flow measurement and preliminary nozzle sizing

The reference airflow of the selected SODECA THT/IMP-C-UNI-50-2/4T-6 axial fan is **9,770 m³/h at 1,445 rpm**, as described in Section 2.

Considering the relatively high airflow and low pressure levels expected for this fan, different differential-pressure flow measurement devices are evaluated.

| Flow measurement device | Characteristics | Suitability for the project |
|:--|:--|:--|
| ISA 1932 nozzle | Standard nozzle installed inside a duct. | Used in the E1 course example. Its suitability depends on the duct dimensions and available pressure budget. |
| Long-radius nozzle | Nozzle with a progressive inlet contraction. | Alternative for a duct-based test bench, requiring appropriate sizing and installation conditions. |
| Bellmouth inlet | Rounded inlet drawing air from free space. | Alternative for a free-inlet configuration. |
| Elliptical-entry chamber nozzles | Multiple nozzles installed in parallel inside a chamber. | Selected for the proposed test bench because the total throat area can be sized for the reference airflow. |

*Table 16. Flowmeter comparison.*

Following the inlet-chamber configuration introduced in the E3 course notebook [8] and UNE-EN ISO 5801:2019, Annex A.4 [17], a system of **two identical elliptical-entry nozzles installed in parallel** is proposed.

The nozzles are independent components of the experimental test bench and are located upstream of the selected SODECA fan.

The airflow passes through the nozzle bank, where a differential-pressure transmitter measures the pressure difference required to calculate the airflow.

Both nozzles will remain open simultaneously throughout the proposed experimental tests to maintain a symmetrical airflow distribution, according to the 2025 amendment of ISO 5801 [24].

The preliminary flow measurement arrangement is illustrated in Figure 7.

![Preliminary airflow measurement arrangement](images/Experimentation/flow_measurement_system.png)

*Figure 7. Airflow measurement arrangement. Source: own elaboration.*

The main disadvantages of this configuration are the space required for the test chamber and the additional flow resistance. These aspects, together with the auxiliary fan requirements, will be considered in the test bench design described in Section 14.

#### 12.1.1.- Preliminary nozzle sizing

The reference airflow is converted into SI units:

$$
Q_{\mathrm{ref}}=\frac{9770}{3600}
=\boxed{2.7139\;\mathrm{m^3/s}}
$$

ANSI/AMCA 210-25 is used as a complementary design reference [16]. Section 5.3.2 establishes a minimum mean nozzle discharge velocity of 14 m/s at the fan free-delivery airflow.

Using the catalogue airflow as a preliminary estimate of the free-delivery airflow, the maximum throat diameter for two identical nozzles is:

$$
d_{n,\max}=
\sqrt{\frac{4Q_{\mathrm{ref}}}
{N_{\mathrm{open}}\pi v_{\min}}}
$$

Substituting the reference values:

$$
d_{n,\max}=
\sqrt{\frac{4(2.7139)}
{2\pi(14)}}
=\boxed{0.3513\;\mathrm{m}}
$$

The initially considered diameter of 400 mm would result in a mean nozzle velocity of approximately 10.80 m/s, below the adopted complementary design criterion.

Therefore, a preliminary throat diameter of **340 mm** is selected.

| Parameter | Symbol | Value |
|:--|:--:|--:|
| Reference airflow | $Q_{\mathrm{ref}}$ | 2.7139 m³/s |
| Number of installed nozzles | $N$ | 2 |
| Nozzle throat diameter | $d_n$ | 340 mm |
| Reference air density | $\rho$ | 1.20 kg/m³ |
| Dynamic viscosity | $\mu$ | $1.81\times10^{-5}$ Pa·s |
| Minimum reference nozzle velocity | $v_{\min}$ | 14 m/s |

*Table 17. Nozzle sizing parameters.*

The air density and dynamic viscosity are consistent with the reference air properties adopted in Section 2.

The throat area of a single nozzle is:

$$
A_{n,1}=\frac{\pi d_n^2}{4}
=\frac{\pi(0.340)^2}{4}
=\boxed{0.09079\;\mathrm{m^2}}
$$

The total open throat area is:

$$
A_n=N_{\mathrm{open}}\frac{\pi d_n^2}{4}
$$

For two open nozzles:

$$
A_n=2(0.09079)
=\boxed{0.18158\;\mathrm{m^2}}
$$

The mean nozzle velocity at the reference airflow is:

$$
v_n=\frac{Q_{\mathrm{ref}}}{A_n}
=\frac{2.7139}{0.18158}
=\boxed{14.95\;\mathrm{m/s}}
$$

The selected diameter satisfies the adopted preliminary velocity criterion:

$$
14.95>14.00\;\mathrm{m/s}
$$

This condition must be confirmed using the actual free-delivery airflow during commissioning.

#### 12.1.2.- Nozzle geometry and material selection

The proposed nozzles are based on the geometry described in UNE-EN ISO 5801:2019, Annex A.4.2 and Figure A.3 [17].

An axisymmetric elliptical inlet followed by a cylindrical throat is selected.

The throat length is:

$$
L=0.6d_n
=0.6(340)
=\boxed{204\;\mathrm{mm}}
$$

The proposed geometrical specifications are summarized below.

| Parameter | Design criterion | Proposed specification |
|:--|:--:|:--|
| Number of nozzles | Selected configuration | 2 |
| Nominal throat diameter | $d_n$ | 340 mm |
| Inlet profile | ISO 5801, Figure A.3 | Elliptical |
| Throat length | $L=0.6d_n$ | 204 mm |
| Throat length tolerance | $\pm0.005d_n$ | ±1.70 mm |
| Diameter measurement accuracy | $0.001d_n$ | 0.34 mm |
| Diameter readings relative to their mean | $\pm0.002d_n$ | ±0.68 mm |
| Maximum surface waviness | $0.001d_n$ | 0.34 mm |
| Outlet edge | Geometry requirement | Square, sharp and free from burrs |
| Proposed material | Preliminary selection | Machined aluminium |

*Table 18. Nozzle geometry and material.*

The main nozzle dimensions are illustrated in Figure 8.

![Preliminary nozzle cross-section](images/Experimentation/nozzle_cross_section.png)

*Figure 8. Elliptical-entry nozzle cross-section. Source: own elaboration.*

Machined aluminium is proposed because of its corrosion resistance, machinability and suitability for producing a smooth internal surface.

The final manufacturing process must be selected considering dimensional accuracy, surface quality and cost.

#### 12.1.3.- Estimation of the discharge coefficient

The nozzle Reynolds number is estimated using the reference air properties adopted in Section 2 and the mean throat velocity:

$$
Re_n\approx\frac{\rho v_n d_n}{\mu}
$$

Substituting the reference values:

$$
Re_n\approx
\frac{1.20(14.9456)(0.340)}
{1.81\times10^{-5}}
=\boxed{3.37\times10^5}
$$

For the selected throat length-to-diameter ratio of 0.6, the discharge coefficient is estimated using the correlation described in ISO 5801, Annex A.4.4, and ANSI/AMCA 210-25 [16, 17]:

$$
C_d=0.9986-\frac{7.006}{\sqrt{Re_n}}
+\frac{134.6}{Re_n}
$$

Substituting the estimated Reynolds number:

$$
C_d\approx0.9986-
\frac{7.006}{\sqrt{336900}}
+\frac{134.6}{336900}
$$

$$
\boxed{C_d\approx0.98693}
$$

The estimated coefficient is close to the value of 0.985 used in the E3 course inlet-chamber example [8].

Since the discharge coefficient depends on the Reynolds number, it must be recalculated for different operating points.

The value obtained here is an engineering estimate for preliminary sizing, not an experimentally determined calibration coefficient. The complete standard calculation, including its Reynolds-number formulation and correction factors, will be applied during the definitive data reduction.

#### 12.1.4.- Estimated differential pressure

For preliminary sizing, neglecting compressibility and upstream velocity corrections, the volumetric airflow through the nozzle bank can be estimated as:

$$
Q\approx C_d A_n
\sqrt{\frac{2\Delta p_n}{\rho}}
$$

where:

- $Q$: volumetric airflow (m³/s).
- $C_d$: nozzle discharge coefficient.
- $A_n$: total open nozzle throat area (m²).
- $\Delta p_n$: nozzle differential pressure (Pa).
- $\rho$: upstream air density (kg/m³).

Rearranging the expression to estimate the differential pressure:

$$
\Delta p_n\approx
\frac{\rho}{2}
\left(\frac{Q}{C_d A_n}\right)^2
$$

At the reference airflow, with both nozzles open:

$$
\Delta p_n\approx
\frac{1.20}{2}
\left(
\frac{2.7139}{0.98693(0.18158)}
\right)^2
$$

$$
\boxed{\Delta p_n\approx137.6\;\mathrm{Pa}}
$$

Different operating conditions are considered to evaluate the pressure signal with both nozzles open.

| Airflow (m³/h) | Open nozzles | Approximate Reynolds number | Estimated $C_d$ | Estimated differential pressure (Pa) |
|--:|--:|--:|--:|--:|
| 9,770 | 2 | 336,900 | 0.98693 | 137.6 |
| 4,885 | 2 | 168,450 | 0.98233 | 34.7 |

*Table 19. Estimated nozzle differential pressures.*

At half the reference airflow, the estimated nozzle differential pressure is 34.7 Pa. The minimum usable airflow will depend on the pressure measurement uncertainty and the calibrated nozzle operating range.

The expected differential pressures will be used to select the pressure measurement instruments in Section 12.2.

The nozzle differential pressure must not be confused with the fan pressure rise or directly interpreted as the permanent pressure loss of the nozzle bank.

#### 12.1.5.- Nozzle verification and calibration requirements

According to UNE-EN ISO 5801:2019/A1:2025 [24], the multiple-nozzle installation will undergo a verification test and calibration against a traceable reference airflow measurement system.

The theoretical discharge coefficient calculated in Section 12.1.3 is used for preliminary sizing. The calibrated coefficient will be used for the final experimental data reduction.

The pressure ratio is defined as:

$$
r_d=1-\frac{\Delta p_n}{p_{\mathrm{up}}}
$$

where $p_{\mathrm{up}}$ is the absolute upstream pressure.

Assuming a preliminary upstream absolute pressure of 101,325 Pa:

$$
r_d\approx1-\frac{137.6}{101325}
=\boxed{0.99864}
$$

The estimated pressure ratio is above the specified limit:

$$
r_d>0.9
$$

At the reference operating point, the estimated nozzle Reynolds number is also above 12,000.

ISO 5801, Annex A.4.5, provides a discharge coefficient uncertainty of ±1.2% above this Reynolds number threshold [17]. Section 13 adopts a tighter expanded uncertainty target of 0.6% for the calibrated nozzle coefficient. This target must be demonstrated by calibration; it is not a confirmed performance specification.

The actual airflow calculation will use the measured nozzle dimensions, air properties and differential pressure, together with the applicable standard corrections.

Before experimental testing, the complete nozzle profile, dimensional tolerances, surface quality, pressure measurement stations and flow-settling arrangements must be verified.

The proposed dimensions and discharge coefficients therefore constitute the preliminary design of the airflow measurement system for Release 1. No physical calibration or experimental measurements have been performed at this stage.

### 12.2.- Selection of digital differential-pressure instruments

#### 12.2.1.- Pressure measurement requirements

Two independent differential-pressure measurement channels are required for the proposed experimental test bench.

| Channel | Measured quantity | Purpose |
|:--|:--|:--|
| 1 | Nozzle differential pressure, $\Delta p_n$ | Airflow determination |
| 2 | Chamber gauge pressure, $p_{\mathrm{ch},g}$ | Fan pressure characterization |

*Table 20. Pressure measurement channels.*

According to the nozzle calculations presented in Section 12.1, the expected differential pressure at the reference airflow of 9,770 m³/h is approximately 137.6 Pa, decreasing to 34.7 Pa at half the reference airflow with both nozzles open.

Therefore, the selected instruments must provide sufficient accuracy at low differential pressures. Bidirectional measurement is also required to measure positive and negative chamber gauge pressures.

#### 12.2.2.- Instrument comparison and selection

Following the recommendations of the E1 course notebook, the WIKA and Keller catalogues were consulted. A high-accuracy laboratory instrument from Furness Controls was also considered.

| Parameter | WIKA A2G-500 [10] | Keller PD-41X [19] | Furness FCO560 [18] |
|:--|:--|:--|:--|
| Evaluated range | ±250 Pa | 0–3,000 Pa | ±2,000 Pa |
| Basic accuracy | ±1.25 Pa | ±3 Pa | 0.1% of reading + 0.03 Pa |
| Relative error at 137.6 Pa | 0.91% | 2.18% | 0.12% |
| Relative error at 34.7 Pa | 3.60% | 8.65% | 0.19% |
| Relative error at 10 Pa | 12.50% | 30.00% | 0.40% |
| Communication | RS-485 | RS-485 | USB / RS-232 |

*Table 21. Differential-pressure instrument comparison.*

ISO 5801, Table 12 [17, 24], provides reference expanded uncertainty limits for pressure measurements. The complete measurement uncertainty will be evaluated in Section 13.

The relative basic instrument error is estimated as:

$$
e_r=\frac{e_{\mathrm{abs}}}{|\Delta p|}
\times100
$$


For the Furness FCO560, at half the reference airflow with both nozzles open:

$$
e_r=\frac{0.001(34.7)+0.03}{34.7}\times100=\boxed{0.19}
$$

The relative basic instrument error is 0.19%.

The WIKA and Keller instruments present higher relative errors at low differential pressures. Therefore, two **Furness Controls FCO560 precision digital manometers, 2 kPa version, are selected.**

![Furness Controls FCO560](images/Experimentation/FCO560.png)

*Figure 9. Furness Controls FCO560 [18].*

The main characteristics of the selected instruments are:

| Parameter | Selected specification |
|:--|:--|
| Manufacturer | Furness Controls |
| Model | FCO560 |
| Quantity | 2 units |
| Measuring range | ±2,000 Pa |
| Basic accuracy at 20 °C | 0.1% of reading + 0.03 Pa |
| Measurement medium | Air |
| Communication | USB |
| Operating temperature | 5–45 °C |

*Table 22. Selected differential-pressure instruments.*

Although the Furness instrument is more specialized and potentially more expensive, its higher accuracy at low differential pressures makes it more suitable for the proposed experimental application.

For preliminary test planning, a minimum nozzle differential pressure of 10 Pa is targeted, corresponding to a basic relative instrument error of 0.40%.

The complete measurement uncertainty will be evaluated in Section 13.

#### 12.2.3.- Instrument installation

The proposed pressure measurement arrangement is illustrated in Figure 10.

![Differential-pressure measurement arrangement](images/Experimentation/pressure_measurement_system.png)

*Figure 10. Differential-pressure measurement arrangement. Source: own elaboration.*

**Channel 1 — Nozzle differential pressure**

The pressure ports are connected upstream and downstream of the nozzle bank.

$$
\boxed{\Delta p_n=p_{\mathrm{up}}-p_{\mathrm{down}}}
$$

This pressure difference is used to determine the airflow according to Section 12.1.

**Channel 2 — Chamber gauge pressure**

The positive port is connected to the chamber pressure station, while the negative port is referenced to the laboratory atmosphere.

$$
\boxed{p_{\mathrm{ch},g}=p_{\mathrm{ch}}-p_a}
$$

This measurement is used to determine the fan pressure characteristics according to the test configuration described in Section 14.

Both instruments will be connected to the data acquisition computer through USB interfaces.

Static pressure taps will be drilled perpendicular to the chamber walls, with flush, burr-free openings to minimize measurement disturbances. Their arrangement is specified in Section 14.2.

Before testing, the instruments will be zeroed, their calibration status will be checked and the pressure connections will be inspected for leakage.

The data acquisition procedure and uncertainty assessment are described in Sections 12.5 and 13, respectively.

### 12.3.- Air temperature measurement and data recording

Air temperature must be measured to determine the air density required for airflow and fan performance calculations.

As a first approximation, dry air density can be calculated using the ideal gas equation:

$$
\boxed{\rho=\frac{p_{\mathrm{abs}}}{RT}}
$$

where $p_{\mathrm{abs}}$ is the absolute pressure, $T$ is the absolute temperature and $R=287.05\;\mathrm{J/(kg\,K)}$ is the specific gas constant for dry air.

The actual air properties will be determined from the measured operating conditions.

#### 12.3.1.- Thermocouple and data logger selection

Following the recommendations of the E1 course notebook, the TC Direct catalogue was consulted.

Two **TC Direct 405-388 Type T thermocouples** are selected because of their suitability for measurements at moderate temperatures.

A small probe diameter is selected to minimize airflow disturbance and favour a fast thermal response.

Both thermocouples will be connected to a **TC Direct 753-652 four-channel digital data logger**, allowing temperature measurements at different positions within the test bench.

The main characteristics of the selected instruments are presented below [20, 21].

| Parameter | Thermocouple | Data logger |
|:--|:--|:--|
| Manufacturer | TC Direct | TC Direct |
| Product reference | 405-388 | 753-652 |
| Quantity | 2 | 1 |
| Sensor type | Type T (copper-constantan) | Type T compatible |
| Probe diameter | 1.5 mm | — |
| Probe length | 300 mm | — |
| Sheath material | AISI 321 stainless steel | — |
| Junction | Insulated | — |
| Input channels | — | 4 |
| Temperature resolution | — | 0.1 °C |
| Logger accuracy | — | ±(0.1% of reading + 0.7 °C) |
| Selected recording interval | — | 1 s |
| Communication | Miniature connector | USB |

*Table 23. Thermocouples and data logger.*

![Selected Type T thermocouple](images/Experimentation/TC405388.png)

*Figure 11. TC Direct 405-388 Type T thermocouple [20].*

![Selected temperature data logger](images/Experimentation/TC753652.png)

*Figure 12. TC Direct 753-652 data logger [21].*

#### 12.3.2.- Installation and temperature recording

Two temperature measurement stations are proposed:

- $T_n$: upstream of the nozzle bank, to determine the air density required for airflow calculations.
- $T_1$: inside the fan inlet chamber, to determine the air conditions at the fan inlet.

The probes will be installed using sealed supports, with their sensing tips exposed to representative airflow and away from walls and external heat sources.

Both thermocouples will be connected to the same data logger. Temperature readings will be recorded at intervals of 1 second during a 30-second measurement window under stabilized operating conditions.

The recorded data will be transferred to the computer via USB and synchronized with the remaining experimental measurements described in Section 12.5.

The thermocouple and data logger will be calibrated as a complete measurement chain. Their calibration uncertainty and temperature measurement uncertainty will be included in Section 13.

### 12.4.- Complementary instrumentation

In addition to the airflow, differential-pressure and temperature measurements described in the previous sections, complementary instruments are required to determine the atmospheric conditions, rotational speed and electrical power consumption.

#### 12.4.1.- Instrument selection

The following instruments are selected based on the expected operating conditions of the SODECA axial fan.

| Instrument | Measured quantity | Main specifications |
|:--|:--|:--|
| Vaisala PTB330, Class A [23] | Atmospheric pressure | Total accuracy: ±0.15 hPa; long-term stability: ±0.10 hPa/year. |
| Testo 622 [12] | Relative humidity | Range: 0–100% RH; accuracy: ±(2 percentage points + 1 digit) at 25 °C and 10–90% RH. |
| WIKA A2G-500 [10] | Upstream nozzle gauge pressure | ±2,500 Pa hardware version; configured range: ±1,000 Pa; basic accuracy: ±12.5 Pa at 23 °C; Modbus RTU. |
| Testo 465 [13] | Rotational speed | Range: 1–99,999 rpm; accuracy: ±(0.02% of reading + 1 digit); resolution: 1 rpm at the reference speed. |
| HIOKI PW3337 [14] | Three-phase active electrical power | Three measurement channels; maximum direct inputs: 1,000 V and 65 A; LAN communication. |

*Table 24. Complementary instrumentation.*

The Vaisala PTB330 and Testo 622 will be installed in a representative laboratory location, away from the fan discharge jet and external heat sources.

The additional WIKA A2G-500 will measure the upstream nozzle gauge pressure relative to the laboratory atmosphere. Its accuracy is sufficient for this supplementary density correction, whereas the higher-accuracy Furness FCO560 instruments are retained for the primary pressure measurements described in Section 12.2.

The optical tachometer will measure the actual rotational speed using a reflective mark installed on a rotating component, with the fan stopped during installation and a safe optical access during operation.

The HIOKI PW3337 will measure the active electrical power supplied exclusively to the SODECA fan, excluding the auxiliary fan consumption. The electrical connections will be performed by qualified personnel according to the manufacturer instructions.

#### 12.4.2.- Application to fan performance calculations

The absolute pressure upstream of the nozzle bank is calculated as:

$$
\boxed{p_{\mathrm{up,abs}}=p_a+p_{\mathrm{up},g}}
$$

Similarly, the absolute pressure inside the fan inlet chamber is:

$$
\boxed{p_{\mathrm{ch,abs}}=p_a+p_{\mathrm{ch},g}}
$$

These pressures, together with the measured temperatures and humidity, are used to determine the air density. The ambient water vapour fraction is assumed to remain constant through the inlet system, since no humidification or condensation is intended.

The measured rotational speed will be used to verify the reference operating condition of 1,445 rpm.

The overall efficiency based on electrical input power is calculated as:

$$
\boxed{
\eta_{\mathrm{el}}\approx
\frac{Qp_f}{P_{\mathrm{el}}}
}
$$

where $Q$ is the volumetric airflow, $p_f$ is the fan total pressure and $P_{\mathrm{el}}$ is the measured active electrical power.

Direct shaft torque measurement is not included in the proposed test bench because the motor is integrated into the commercial fan assembly. Therefore, the reported efficiency will correspond to the overall electrical-input efficiency rather than the shaft-based fan efficiency.

The recording and synchronization of these measurements are described in Section 12.5.

### 12.5.- Data acquisition and recording

The selected instruments will be connected to a computer to record and process the experimental measurements.

Digital communication will be used whenever available, while atmospheric conditions and rotational speed will be recorded manually.

| Instrument | Recorded quantity | Communication | Acquisition |
|:--|:--|:--|:--|
| Furness FCO560 (2 units) | $\Delta p_n$, $p_{\mathrm{ch},g}$ | USB | Automatic |
| TC Direct 753-652 | $T_n$, $T_1$ | USB | Automatic |
| WIKA A2G-500 | $p_{\mathrm{up},g}$ | Modbus RTU via RS-485/USB adapter | Automatic |
| HIOKI PW3337 | $P_{\mathrm{el}}$ | Ethernet | Automatic |
| Vaisala PTB330 | $p_a$ | Digital display | Manual |
| Testo 622 | RH | Digital display | Manual |
| Testo 465 | $n$ | Digital display | Manual |

*Table 25. Data acquisition interfaces.*

The proposed data acquisition architecture is illustrated in Figure 13.

![Data acquisition system](images/Experimentation/data_acquisition_system.png)

*Figure 13. Data acquisition system. Source: own elaboration.*

The HIOKI PW3337 measurements will be recorded using the manufacturer's GENNECT ONE software [22]. Temperature and pressure data will be retrieved using the corresponding instrument software or communication interfaces.

For each operating point, the following preliminary acquisition parameters are adopted:

| Parameter | Selected value |
|:--|:--:|
| Target sampling interval | 1 s |
| Target sampling frequency | 1 Hz |
| Stable recording window | 30 s |
| Target samples per automatic channel | 30 |
| Repeated measurements per operating point | 3 |

*Table 26. Acquisition parameters.*

The selected sampling frequency is intended for steady-state fan performance measurements, not transient pressure fluctuations or blade-passing phenomena.

The instrument clocks and computer clock will be aligned before testing. Measurements will be associated using timestamps, operating-point identifiers and repetition numbers.

The instruments will record data after the operating conditions have stabilized. Atmospheric conditions and rotational speed will be recorded during the corresponding measurement window.

The original data will be preserved and exported or converted into CSV format for subsequent processing.

The mean value of each recorded quantity will be calculated as:

$$
\boxed{
\bar{x}=\frac{1}{N}\sum_{i=1}^{N}x_i
}
$$

Measurement variability and repeatability will be evaluated in the uncertainty assessment described in Section 13.

The experimental data will be processed using Python, pandas and Matplotlib, following the methodology introduced in the E1 course notebook.

The resulting dataset will be used to obtain the pressure-flow, electrical power-flow and overall efficiency-flow characteristic curves of the selected axial fan.

## 13.- Preliminary assessment of measurement uncertainty (E2)

Following the methodology introduced in the E2 course notebook, a preliminary uncertainty assessment is performed according to UNE-ISO 5168:2006 and UNE-EN ISO 5801:2019, including its 2025 amendment [17, 24, 27].

### 13.1.- Sources of measurement uncertainty

Two types of uncertainty are considered:

- Type A: evaluated from repeated experimental measurements.
- Type B: evaluated from instrument specifications, calibration information and dimensional measurements.

Since no experimental tests have been performed at the Release 1 stage, this assessment focuses on Type B uncertainty.

| Instrument or parameter | Specification or design requirement |
|:--|:--|
| Furness FCO560 [18] | Basic accuracy at 20 °C: ±(0.1% of reading + 0.03 Pa). |
| WIKA A2G-500 [10] | Basic accuracy: ±12.5 Pa. |
| Vaisala PTB330, Class A [23] | Total accuracy: ±0.15 hPa; long-term stability: ±0.10 hPa/year. |
| Testo 622 [12] | Relative humidity accuracy: ±(2 percentage points + 1 digit) at 25 °C, between 10% and 90% RH. |
| Testo 465 [13] | Accuracy: ±(0.02% of reading + 1 digit). |
| TC Direct Type T thermocouples [20] | Individual probe tolerance to be confirmed; sensor uncertainty will be included in the complete temperature-chain calibration. |
| TC Direct 753-652 [21] | Logger accuracy: ±(0.1% of reading + 0.7 °C). |
| HIOKI PW3337 [14] | Basic active-power accuracy at 45–66 Hz, below 50% of full scale: ±(0.1% of reading + 0.05% of full scale). |
| Nozzle throat diameter | Measurement error target: ±0.15 mm. |
| Nozzle discharge coefficient | Expanded relative uncertainty target: 0.6%. |
| Temperature measurement chain | Expanded uncertainty target: 0.4 K. |
| Fan outlet diameter | Measurement error target: ±0.50 mm. |

*Table 27. Instrument specifications and uncertainty targets.*

The multiple-nozzle installation and the temperature measurement chains will be calibrated and checked against the proposed uncertainty targets.

### 13.2.- Representative operating point

A representative operating point below the catalogue reference airflow of 9,770 m³/h is selected.

The actual best efficiency point (BEP) cannot be identified without a validated performance curve.

| Parameter | Symbol | Assumed value |
|:--|:--:|--:|
| Volume flow rate | $Q$ | 2.40 m³/s |
| Rotational speed | $n$ | 1,445 rpm |
| Number of open nozzles | $N_{\mathrm{open}}$ | 2 |
| Nozzle throat diameter | $d_n$ | 0.340 m |
| Estimated discharge coefficient | $C_d$ | 0.98622 |
| Nozzle differential pressure | $\Delta p_n$ | 107.77 Pa |
| Chamber gauge pressure | $p_{\mathrm{ch},g}$ | −25 Pa |
| Upstream gauge pressure | $p_{\mathrm{up},g}$ | 100 Pa |
| Atmospheric pressure | $p_a$ | 101,325 Pa |
| Air temperature | $T$ | 20 °C |
| Relative humidity | RH | 50% |
| Estimated air density | $\rho$ | 1.200 kg/m³ |
| Preliminary outlet diameter | $D_2$ | 0.514 m |
| Electrical input power | $P_{\mathrm{el}}$ | 600 W |

*Table 28. Representative operating point.*

These values constitute an illustrative design scenario and do not represent experimental measurements.

For this preliminary calculation, uniform air density throughout the test bench is assumed.

The volume flow rate is calculated using the nozzle equation:

$$
Q\approx C_d A_n
\sqrt{\frac{2\Delta p_n}{\rho}}
$$

Using the preliminary outlet area:

$$
A_2=\frac{\pi D_2^2}{4}
=0.2075\;\mathrm{m^2}
$$

The estimated fan dynamic pressure is:

$$
p_{fd}=
\frac{\rho}{2}
\left(\frac{Q}{A_2}\right)^2
=\boxed{80.27\;\mathrm{Pa}}
$$

For the preliminary inlet-chamber and free-discharge configuration, neglecting chamber dynamic pressure and additional inlet corrections:

$$
p_f\approx p_{fd}-p_{\mathrm{ch},g}
$$

$$
p_f\approx80.27-(-25)
=\boxed{105.27\;\mathrm{Pa}}
$$

The aerodynamic power is:

$$
P_{\mathrm{air}}\approx Qp_f
=\boxed{252.65\;\mathrm{W}}
$$

The overall electrical-input efficiency is:

$$
\eta_{\mathrm{el}}=
\frac{252.65}{600}=0.4211
$$

The estimated overall electrical-input efficiency is 42.11%.

### 13.3.- Uncertainty propagation

The standard uncertainty associated with an assumed rectangular error distribution is calculated as:

$$
u(x)=\frac{e_{\max}}{\sqrt{3}}
$$

For calibration targets expressed as expanded uncertainties with a coverage factor of 2:

$$
u(x)=\frac{U(x)}{2}
$$

The combined standard uncertainty is calculated using the propagation method described in the E2 notebook and the GUM [11, 28]:

$$
u_c(y)=\sqrt{
\sum_i
\left(
\frac{\partial y}{\partial x_i}u(x_i)
\right)^2
}
$$

The primary input quantities are assumed to be independent. Shared variables are retained throughout the calculations to account for correlations between derived quantities.

Humid air density is evaluated from the partial pressures of dry air and water vapour:

$$
\rho=\frac{p-p_v}{R_dT}+\frac{p_v}{R_vT}
$$

The standard uncertainties adopted for the representative operating point are:

| Input parameter | Standard uncertainty |
|:--|--:|
| Nozzle differential pressure | 0.0795 Pa |
| Chamber gauge pressure | 0.0318 Pa |
| Upstream gauge pressure | 7.22 Pa |
| Atmospheric pressure | 14.43 Pa |
| Temperature | 0.20 K |
| Relative humidity | 1.79 percentage points |
| Nozzle throat diameter | 0.0866 mm |
| Discharge coefficient | 0.30% relative |
| Fan outlet diameter | 0.289 mm |
| Electrical input power | 5.54 W |

*Table 29. Standard input uncertainties.*

The atmospheric pressure error bound includes the specified accuracy and one year of stability allowance. The relative humidity calculation assumes a conservative error bound of ±3.1 percentage points. The electrical power uncertainty is estimated using an assumed total error bound of ±9.6 W, including the instrument contribution for a provisional 6 kW full-scale setting and an additional measurement-chain allowance.

The nozzle discharge coefficient and temperature uncertainties are calibration targets rather than demonstrated instrument performance. The final uncertainty budget must avoid double counting throat-area uncertainty if it is already included in the calibrated flow coefficient.

The expanded uncertainty is calculated using:

$$
U(y)=2u_c(y)
$$

During experimental testing, the Type A contribution will also be evaluated using independent repeated measurements:

$$
u_A(\bar{x})=\frac{s}{\sqrt{N}}
$$

where $s$ is the experimental standard deviation and $N$ is the number of independent repeated measurements. The final propagation can be implemented in Python using the uncertainties package [29].

### 13.4.- Results and assessment

| Quantity | Estimated value | Expanded uncertainty | Relative expanded uncertainty | ISO 5801 reference limit [24] |
|:--|--:|--:|--:|--:|
| Volume flow rate | 2.400 m³/s | 0.0148 m³/s | 0.62% | 2.0% |
| Fan dynamic pressure | 80.27 Pa | 1.05 Pa | 1.31% | 4.0% |
| Fan total pressure | 105.27 Pa | 1.05 Pa | 1.00% | 1.4% |
| Aerodynamic power | 252.65 W | 4.01 W | 1.59% | 2.5% |
| Electrical input power | 600 W | 11.09 W | 1.85% | — |
| Overall electrical-input efficiency | 42.11% | 1.03 percentage points | 2.44% | — |

*Table 30. Preliminary expanded uncertainties.*

The calculated uncertainties are below the corresponding ISO 5801 Table 13 reference limits for the evaluated aerodynamic quantities, provided that the proposed calibration targets are achieved.

The electrical-input efficiency is not directly compared with the standard impeller efficiency limit because shaft power is not measured.

This assessment remains preliminary. Final uncertainty evaluation requires actual calibration results, confirmation of the electrical measurement range, experimental repeatability, flow uniformity and verification of the measurement geometry.

The assumed operating point does not represent a verified best efficiency point.

## 14.- Preliminary test bench and application of UNE-EN ISO 5801 (E3)

### 14.1.- Mounting category and reference setups

#### 14.1.1.- Installation category

The following installation categories studied in the E3 course notebook [8] are considered, based on UNE-EN ISO 5801:2019 [17]:

| Category | Inlet | Outlet |
|:--:|:--|:--|
| **A (selected)** | Free | Free |
| B | Free | Ducted |
| C | Ducted | Free |
| D | Ducted | Ducted |

*Table 31. Installation categories studied in E3.*

A **Category A inlet-chamber configuration** is selected for the proposed experimental test bench.

The SODECA axial fan will be mounted directly on the downstream wall of the chamber, without additional inlet or outlet ducts.

This configuration is particularly suitable for low-pressure axial fans because the large chamber cross-sectional area reduces the mean airflow velocity, allowing the inlet total pressure to be approximated from the chamber static pressure.

Following the design criterion introduced in E3:

$$
\boxed{A_3>5A_1}
$$

where:

- $A_3$: chamber cross-sectional area.
- $A_1$: fan inlet cross-sectional area.

The chamber dimensions and verification of this condition are presented in Section 14.2.

Since the selected commercial SODECA is a jet fan, ISO 13350 [15] is the specific standard for jet-fan performance testing. The proposed test bench is intended for academic aerodynamic characterization rather than certified jet thrust measurement.

#### 14.1.2.- Reference experimental test benches

Two existing experimental facilities have been investigated as references for the proposed test bench.

**EP BTB15,000 industrial fan test bench [25]**

This industrial facility uses measuring nozzles and follows AMCA 210. It covers airflow rates from 150 to 15,000 m³/h, including the reference airflow of our SODECA fan (9,770 m³/h).

![EP BTB15000](images/Experimentation/EP_BTB15000.png)

*Figure 14. EP BTB15,000 test bench [25].*

**Stellenbosch University axial fan test facility [26]**

This facility uses a Category A configuration based on ISO 5801. It incorporates flow-conditioning devices, a settling chamber, adjustable flow louvres and an auxiliary fan to compensate for pressure losses.

![Stellenbosch University test bench](images/Experimentation/Stellenbosch_test_bench.png)

*Figure 15. Stellenbosch Category A test facility [26, Fig. 3].*

Based on these reference installations, the proposed test bench will incorporate:

- Two calibrated measuring nozzles of 340 mm diameter.
- An inlet chamber.
- Flow-conditioning screens.
- An auxiliary fan and airflow regulation system.
- The measurement instrumentation selected in Section 12.

The dimensions of the proposed test bench will be adapted to the geometry and operating conditions of the selected SODECA fan.

### 14.2.- Sketch and preliminary dimensions

#### 14.2.1.- Inlet chamber dimensions

A rectangular inlet chamber is proposed for the selected Category A configuration.

The preliminary internal dimensions are:

| Parameter | Symbol | Selected value |
|:--|:--:|--:|
| Chamber width | $b_3$ | 2.40 m |
| Chamber height | $h_3$ | 1.70 m |
| Chamber length | $L_3$ | 5.00 m |
| Fan inlet diameter reference | $D_1$ | 0.514 m |
| Reference airflow | $Q$ | 2.714 m³/s |
| Reference air density | $\rho$ | 1.20 kg/m³ |

*Table 32. Inlet chamber dimensions.*

According to ISO 5801, Clause 9.4 [17], the rectangular chamber aspect ratio must satisfy:

$$
\frac{2}{3}<\frac{b_3}{h_3}<\frac{3}{2}
$$

$$
\frac{2.40}{1.70}=\boxed{1.412}
$$

Using the geometric diameter as a preliminary reference for the fan inlet area, the fan inlet and chamber cross-sectional areas are:

$$
A_1=\frac{\pi D_1^2}{4}=0.2075\;\mathrm{m^2}
$$

$$
A_3=b_3h_3=4.08\;\mathrm{m^2}
$$

Therefore:

$$
\boxed{\frac{A_3}{A_1}=19.66>5}
$$

Both chamber transverse dimensions also exceed twice the reference fan inlet diameter.

At the reference airflow, the mean chamber velocity is:

$$
v_3=\frac{Q}{A_3}
=\boxed{0.665\;\mathrm{m/s}}
$$

The corresponding dynamic pressure is:

$$
p_{d3}=\frac{1}{2}\rho v_3^2
=\boxed{0.265\;\mathrm{Pa}}
$$

The low chamber velocity supports the preliminary approximation of inlet total pressure from the chamber static pressure.

#### 14.2.2.- Nozzle arrangement and flow conditioning

Two identical nozzles with a throat diameter of 340 mm will be installed symmetrically in the chamber and calibrated before testing.

According to ISO 5801, Annex A.4.1, including its 2025 amendment [17, 24], the following geometric requirements are considered.

| Parameter | Minimum distance | Selected distance |
|:--|--:|--:|
| Nozzle centre-to-centre distance | $3d_n=1.020$ m | 1.200 m |
| Nozzle centre to lateral wall | $1.5d_n=0.510$ m | 0.600 m |
| Nozzle centre to upper and lower walls | $1.5d_n=0.510$ m | 0.850 m |

*Table 33. Nozzle spacing.*

Both nozzles will operate simultaneously to maintain a symmetrical airflow distribution.

Two groups of flow-conditioning screens will be installed upstream and downstream of the nozzle bank. Each group initially consists of three screens with decreasing open-area ratios in the airflow direction, following the recommendations of AMCA 210 [16].

The chamber hydraulic diameter is:

$$
D_{h3}=
\frac{2b_3h_3}{b_3+h_3}
=\boxed{1.99\;\mathrm{m}}
$$

The preliminary axial distances are selected according to ISO 5801, Clause 9.4 and Figure A.2, together with the complementary recommendations of AMCA 210, Figure 15.

| Distance | Reference minimum | Selected distance |
|:--|--:|--:|
| Upstream settling means to nozzle inlet | 0.995 m | 1.150 m |
| Nozzle exit to downstream settling means | 0.850 m | 0.910 m |
| Final settling screen to pressure plane 3 | 0.398 m | 0.550 m |
| Pressure plane 3 to fan inlet | 0.597 m | 0.800 m |

*Table 34. Axial distances.*

The effectiveness of the settling screens will be verified during commissioning according to ISO 5801, Clause 9.3.

#### 14.2.3.- Test bench layout and instrumentation

The proposed test bench arrangement is shown in Figure 16.

![Dimensioned experimental test bench](images/Experimentation/test_bench_dimensions.png)

*Figure 16. Dimensioned test bench layout. Source: own elaboration [16, 17, 24].*

The longitudinal coordinate $x$ is measured from the upstream chamber wall.

| Component or station | Axial position |
|:--|--:|
| Upstream screen group | 0.65, 0.80 and 0.95 m |
| Nozzle inlet | 2.10 m |
| Nozzle outlet | 2.44 m |
| Downstream screen group | 3.35, 3.50 and 3.65 m |
| Chamber pressure plane 3 | 4.20 m |
| SODECA mounting plane | 5.00 m |

*Table 35. Component axial positions.*

Three static-pressure measurement stations are incorporated:

- Station 7: upstream of the nozzle bank.
- Station 5: downstream of the nozzle bank.
- Station 3: inside the fan inlet chamber, downstream of the settling screens.

Each station will initially incorporate four wall pressure tappings, positioned at the centre of each chamber side.

A tapping diameter of 3 mm is selected, with perpendicular, flush and burr-free openings. Equal-length pressure connections will be used to obtain representative mean static-pressure readings, following ISO 5801, Clause 12.8 [17].

The precise nozzle pressure tapping offsets will follow the selected calibrated nozzle installation geometry.

The two thermocouples will measure air temperature upstream of the nozzle bank and at the fan inlet chamber.

The SODECA fan will be mounted on a sealed interface at the downstream chamber wall and supported by an independent structural frame. No additional test ducts will be connected to the fan inlet or outlet, maintaining the selected Category A concept.

#### 14.2.4.- Airflow regulation

A variable-speed auxiliary fan and an upstream throttling device will be incorporated to modify the operating point while maintaining the SODECA fan at its low-speed operating setting.

The auxiliary fan must provide sufficient airflow and pressure to compensate for the test bench losses.

Its final selection will be based on the calculated system resistance and required operating range.

The preliminary design satisfies the geometrical checks evaluated above. Final construction will require verification of the mounting interface, nozzle calibration, chamber airtightness, flow uniformity and structural integrity.

The experimental operating procedure is presented in Section 14.3.

### 14.3.- Experimental procedure and operating-point regulation

#### 14.3.1.- Airflow regulation

The airflow will be modified using a variable-speed auxiliary fan and an upstream throttling device, while maintaining the SODECA fan at its low-speed operating setting of approximately 1,445 rpm.

The auxiliary fan will compensate for the pressure losses of the test bench, while the throttling device will regulate the airflow.

Both measuring nozzles will remain open simultaneously throughout the proposed test sequence.

Six preliminary operating points are selected:

| Operating point | Reference airflow percentage | Target airflow (m³/h) |
|:--:|--:|--:|
| P01 | 30% | 2,931 |
| P02 | 45% | 4,397 |
| P03 | 60% | 5,862 |
| P04 | 75% | 7,328 |
| P05 | 90% | 8,793 |
| P06 | 100% | 9,770 |

*Table 36. Proposed operating points.*

These values represent target operating conditions rather than measured airflow rates. The actual achievable range will depend on the auxiliary fan capacity, test bench resistance and stable operating range of the SODECA fan.

Additional operating points may be introduced near the maximum measured efficiency.

#### 14.3.2.- Experimental procedure

The proposed experimental procedure consists of the following steps:

1. Check the mechanical installation, safety protections, electrical connections and chamber airtightness.
2. Verify instrument calibration and zero the differential-pressure instruments.
3. Record the initial atmospheric conditions.
4. Start the SODECA fan at its low-speed operating setting.
5. Adjust the auxiliary fan speed and throttling device to reach the desired operating point.
6. Allow the airflow, pressure, rotational speed and electrical power to stabilize.
7. Record the experimental measurements during a 30-second window, following Section 12.5.
8. Repeat the measurement three times at each operating point.
9. Repeat the procedure for the remaining operating points, starting at high airflow and progressively reducing it while avoiding unstable or unsafe operating conditions.
10. Stop the installation safely and export the recorded data for processing.

The actual rotational speed will be recorded at every operating point.

#### 14.3.3.- Data processing and characteristic curves

The experimental measurements will be processed using Python, following the methodology introduced in the E1, E2 and E3 course notebooks.

For each operating point, the following quantities will be calculated:

- Humid air density.
- Volumetric and mass airflow rates.
- Fan static, dynamic and total pressures.
- Aerodynamic power.
- Overall electrical-input efficiency.
- Flow and pressure coefficients.

The definitions and governing equations presented in Sections 12 and 13 will be used consistently throughout the data processing.

The resulting characteristic curves will include:

- Fan static and total pressure versus airflow.
- Electrical input power versus airflow.
- Overall electrical-input efficiency versus airflow.
- Pressure coefficient versus flow coefficient.

Measurement uncertainties will be represented using error bars with a coverage factor of $k=2$, following the methodology established in Section 13.

The experimental results will be compared with the theoretical design and CFD predictions where the geometry, rotational speed, pressure definitions and boundary conditions are equivalent.

Since shaft torque is not directly measured, the maximum measured electrical-input efficiency will not be interpreted as a verified shaft-efficiency BEP.

The proposed procedure defines the experimental methodology for Release 1. Actual characteristic curves will require experimental measurements.


## 15.- References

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
