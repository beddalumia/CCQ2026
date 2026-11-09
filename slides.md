---
colorSchema: light
color: indigo
layout: cover
routerMode: hash
title: CCQ 2026
theme: neversink
neversink_slug: "CCQ 2026"
transition: slide-up
slide_info: false
---

## Local and quasilocal quantum resources in Hubbard systems

**GABRIELE BELLOMIA**    
Research assistant at the Technische Universität Wien --- _Institut für Festkörperphysik_     
<kbd> >> with E. Zavatti, S. Giuli, C. Mejuto-Zaera, A. Amaricci, M. Capone (ghost embedding, CDMFT) </kbd>    
<kbd> >> with F. Bippus, T. Chalopin, [...], A. Georges, A. Kauch, I. Bloch, K. Held (DΓA & cold atoms) </kbd>
    
<img src=/images/plaquette_cover.svg width=150 class="float-left ml-5 mt-9 mb-7">
<img src=/images/SISSAlogo_dark.svg width=300 class="float-left ml-29 mt-9 mb-7">
<img src=/images/TUWdark.svg width=150 class="float-right mr-0 ml-7 mt-8">

:: note ::  
**DMFT & Quantum Embedding meeting** -- CCQ, Flatiron Institute, New York, November 9, 2026

---
layout: default
title: Quantum resources
slide_info: true
---

# Quantum resources 

<div class="grid w-full grid-cols-5 gap-8 mt-2">

<div class="col-span-5">

<br />

Assessing **quantum resources** is crucial to certify a given platform (e.g. a material) as useful for

<v-clicks>

- quantum information processing
- quantum sensing
- quantum thermodynamics
- ...

</v-clicks>

<span style="display: block; height: 5px;"></span>

<v-click>

The quantum material's **bet** on the third quantum revolution:

</v-click>

<v-clicks>

- strong interactions grant **richer quantum resources** with respect to other platforms
- these resources are **operationally accessible** (hence useful for devices)

</v-clicks>

<v-click>

&nbsp;&nbsp;&nbsp;&nbsp; ==-> important to **quantify** them, with **appropriate monotones**==

</v-click>

</div>

</div>

---
layout: default
title: Different resource axes
slide_info: false
---

# Quantum resources: computational perspective

<div class="flex justify-center mt-8">
<img src="/images/resources.svg" class="w-full" />
</div>

<div class="absolute bottom-5 left-0 right-0 text-center">
<kbd> Adapted from P. Sierant, P. Stornati, and X. Turkeshi, PRX Quantum <b>7</b>, 010302 (2026) </kbd>
</div>

---
layout: default
title: Quantum resources of correlated fermions
transition: slide-up
slide_info: false
---

# Quantum resources: strongly correlated fermions

<br>

<div class="grid w-full grid-cols-6 gap-6 mt-4">

<div class="col-span-3 flex justify-center items-start">
<img src="/images/resources_axes.svg" class="w-full" />
</div>

<div class="col-span-3 mt-6">


For **correlated fermions** the usual focus is on

<v-clicks>

- **nonfreeness** (or nongaussianity)    
  -> inter-particle correlations

- **operationally accessible entanglement**     
  -> useful spatial correlations

</v-clicks>

<v-click>

<br />

... we also started looking at **quantum magic**     

&nbsp;&nbsp;&nbsp;&nbsp; -> relevant for digital quantum circuits    

&nbsp;&nbsp;&nbsp;&nbsp; -> very hard to assess in mixed states     

&nbsp;&nbsp;&nbsp;&nbsp; -> so far, only simple statements    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (local magic, Hubbard dimer)

</v-click>

</div>

</div>

---
layout: default
title: Total vs quantum correlations 1
transition: none
---

<div class="neversink-violet-light-scheme ns-c-bind-scheme"> 

# &nbsp; Total vs quantum correlations
</div>

<div class="grid w-full h-fit grid-cols-5 grid-rows-1 mt-8 mb-auto">

  <div class="grid-item col-span-2 ml-3.5"> 

  A (pseudo-)distance between states: the **quantum relative entropy**
  $$
  S(\rho\,\|\,\rho') = \mathrm{tr}\left(\rho\log\rho - \rho\log\rho'\right)
  $$

  <v-click>

  Distance of $\rho$ from the set of

  </v-click>

  <v-clicks>

  1. **product** states     
     -> $T_\rho$: mutual information
  2. **separable** states   
     -> $E_\rho$: entanglement
  3. **pseudo-classical** states     
     -> $Q_\rho$: quantum discord

  </v-clicks>


  </div>

  <div class="grid-item col-span-3 ml-6 relative h-90 img-stack">
  <img src="/images/fock_geometry_0.svg" class="absolute top-0 left-0 w-full" v-click.hide="2" />
  <img src="/images/fock_geometry_1.svg" class="absolute top-0 left-0 w-full" v-click="[2, 3]" />
  <img src="/images/fock_geometry_2.svg" class="absolute top-0 left-0 w-full" v-click="[3, 4]" />
  <img src="/images/fock_geometry_Q.svg" class="absolute top-0 left-0 w-full" v-click="[4, 5]" />
  <img src="/images/fock_geometry_3.svg" class="absolute top-0 left-0 w-full" v-click="5" />
  <div v-click="[2, 3]" class="absolute left-0 w-full text-center text-2xl" style="top: 318.5px">

  $\pi = \pi_\mathrm{A} \otimes \pi_\mathrm{B} \otimes \pi_\mathrm{C} \dots$

  </div>
  <div v-click="[3, 4]" class="absolute left-0 w-full text-center text-2xl" style="top: 309.5px">

  $\sigma = \sum_i p_i\, \sigma_\mathrm{A}^{(i)} \otimes \sigma_\mathrm{B}^{(i)} \otimes \sigma_\mathrm{C}^{(i)} \dots$

  </div>
  <div v-click="[4, 5]" class="absolute left-0 w-full text-center text-2xl" style="top: 309.5px">

  $\small \chi = \sum_{a,b,c,\dots} p_{abc\dots}\, |a\rangle\langle a| \otimes |b\rangle\langle b| \otimes |c\rangle\langle c|\dots$

  </div>
  <div v-click="5" class="absolute left-0 w-full text-center text-3xl" style="top: 305px">

  $T_\rho \;\geq\; Q_\rho \;\geq\; E_\rho$

  </div>
  </div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> V. Vedral, Rev. Mod. Phys. <b>74</b>, 197 (2002) </kbd><br/>
<kbd> L. Ding et al., Quantum Sci. Technol. <b>8</b>, 015015 (2023) </kbd>
</div>

---
layout: image-right
title: Total vs quantum correlations 2
image: /images/fock_geometry_zoom.svg
slide_info: false
---

<div class="neversink-violet-light-scheme ns-c-bind-scheme"> 

# &nbsp; Classical correlations
</div>

<br />

**Classical correlations:**    
Distance $\small C_\rho$ between the closest pseudo-classical state and the closest product state

<v-click>

$$
T_\rho \;\leq\; Q_\rho + C_\rho
$$

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (triangular inequality)

</v-click>

<span style="display: block; height: 5px;"></span>

<v-click>

When $\small Q_\rho = 0$ one simply has

$$
T_\rho \equiv C_\rho
$$

-> the total correlations of a pseudo-classical    
&nbsp;&nbsp;&nbsp; state are just its classical correlations

</v-click>

<div class="absolute bottom-4 left-14">
<kbd> Phys. Rev. Lett. <b>84</b>, 2263 (2000) </kbd><br/>
<kbd> Phys. Rev. Lett. <b>88</b>, 017901 (2001) </kbd><br/>
<kbd> J. Phys. A: Math. Gen. <b>34</b>, 6899 (2001) </kbd>
</div>

---
layout: default
title: Nongaussianity
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Nongaussianity: inter-particle fermionic correlations
</div>

<div class="grid w-full h-fit grid-cols-12 grid-rows-1 mt-6 mb-auto gap-x-6">

  <div class="grid-item col-span-6 ml-3.5"> 

  Free fermions are described by **Gaussian states**    

  -> Hartree-Fock thermal (Gibbs) states      
  &nbsp;&nbsp;&nbsp; [Slater determinants when pure]

  <v-click>

  -> the distance from the free set quantifies   
  &nbsp;&nbsp;&nbsp;&nbsp; **correlations between electrons**

  </v-click>

  </div>

  <div class="grid-item col-span-6">

  <v-click>

  **Nonfreeness:** distance from the closest free state<sup>1</sup>
  $$
  \begin{aligned}
  \mathcal{N}(\rho) &= \min_{\rho_\mathrm{free}} S(\rho\,\|\,\rho_\mathrm{free}) \\[1ex]
  &= S(\gamma_\rho) + S(\mathbb{1}-\gamma_\rho) - S(\rho) \\[1ex]
  \gamma_\rho &= \langle c_i^\dagger c_j \rangle\!: \, \text{one-body density matrix}
  \end{aligned}
  $$

  </v-click>

  </div>

</div>

<img src="/images/free_states_fock.svg" class="absolute left-0 right-0 mx-auto bottom-21" style="width: 690px" />

<div class="absolute bottom-4 left-14">
<kbd> <sup>1</sup> A. D. Gottlieb and N. J. Mauser, PRL <b>95</b>, 123003 (2005) </kbd><br/>
<kbd> D. Aliverti-Piuri et al., Faraday Discuss. <b>254</b>, 76 (2024) </kbd>
</div>

<!--
Figure caption (Aliverti-Piuri et al., Faraday Discuss. 254, 76 (2024), Fig. 3):
Illustration of the one-to-one relation between the set 𝔖 (light blue) of free states on the Fock space 𝓕 (gray) and the sets of 1RDMs ℰ¹_N for two different particle numbers N, N′. The red dots illustrate its extremal elements which are the Slater determinants. For fixed particle number N, the free states Γ corresponding to 1RDMs γ_Γ ∈ ℰ¹_N lie on a hyperplane with average particle number ⟨N̂⟩_Γ = N.
-->

---
layout: default
title: Stabilizer polytope
transition: slide-left
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Quantum magic: distance from the stabilizer polytope
</div>

<div class="grid w-full h-fit grid-cols-5 grid-rows-1 mt-8 mb-auto">

  <div class="grid-item col-span-2 ml-3.5"> 

  Mixtures of stabilizer states form a **polytope**, whose vertices are pure stabilizer states

  <v-click>

  <br />

  As for **nonfreeness** and **entanglement**:    
  magic is the **distance** of $\rho$ from this set

  </v-click>

  </div>

  <div class="grid-item col-span-3 ml-6 relative h-90 img-stack">
  <img src="/images/stabilizer_polytope.svg" class="absolute top-0 left-0 w-full" v-click.hide="1" />
  <img src="/images/stabilizer_polytope_dist.svg" class="absolute top-0 left-0 w-full" v-click="1" />
  </div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> V. Veitch et al., New J. Phys. <b>16</b>, 013009 (2014) </kbd>
</div>

---
layout: default
title: Stabilizer states in a nutshell
transition: slide-left
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Stabilizer states in a nutshell
</div>

<div class="ml-3.5 mt-10">

**Stabilizer states:**     
eigenstates of $\small N$ commuting Pauli strings, with eigenvalue $\pm 1$   
($\small N$ is the dimension of the one-body Hilbert space)    

-> every Pauli expectation value is pinned to $\pm 1$ or $0$

<v-click>

<br />

**Efficient representation:**     
an $N \times N$ tableau of Pauli matrices, instead of $2^N$ amplitudes    

-> just as the one-body density matrix $\gamma$ for free fermions

</v-click>

</div>

<div class="absolute bottom-4 left-14">
<kbd> Z.-W. Liu and A. Winter, PRX Quantum <b>3</b>, 020333 (2022) </kbd>
</div>

---
layout: default
title: Why magic is a resource
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Why magic is a quantum resource
</div>

<div class="ml-3.5 mt-10">

Stabilizer states are **classically cheap**:

<v-clicks>

- **classical simulation** in polynomial time (Clifford formalism)
- **efficient quantum error correction** (stabilizer codes)

</v-clicks>

<span style="display: block; height: 5px;"></span>

<v-clicks>

-> any genuine quantum advantage needs **quantum magic** (in digital quantum circuits)

-> but magic states are at the same time very **hard to handle in quantum computers**

</v-clicks>

<span style="display: block; height: 15px;"></span>

<v-click>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ==**quantum magic $\simeq$ complexity of quantum computation**==

</v-click>

</div>

<div class="absolute bottom-4 left-14">
<kbd> S. Aaronson and D. Gottesman, PRA <b>70</b>, 052328 (2004) </kbd><br/>
<kbd> B. M. Terhal, Rev. Mod. Phys. <b>87</b>, 307 (2015) </kbd>
</div>

---
layout: image-right
title: Pure versus mixed states
image: /images/mps_peps_crop.svg
backgroundSize: contain
slide_info: false
---

# Pure vs mixed states

<br />

A wealth of results for **pure states** and/or **low-dimensional** systems 

&nbsp;&nbsp;&nbsp;&nbsp; -> tensor networks are optimally applied


<v-click>

<br />

Real systems are usually **mixed**    

&nbsp;&nbsp;&nbsp;&nbsp; -> even the most basic questions    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; can become intractable for the      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; whole system...

</v-click>

<v-click>

<br />

**Quantum embedding:**   
Focus on **local and quasilocal open subsystems**, whose environment is    
not explicitly addressed

</v-click>

---
layout: default
title: Quantum embedding and open subsystems
transition: slide-up
---

<div class="neversink-rose-scheme ns-c-bind-scheme"> 

# &nbsp; Quantum embedding amounts to focus on open systems
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 h-100"><img src="/images/open_system.svg" class="h-full w-auto ml-3.5" /></div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  <span style="display: block; height: 5px;"></span>

  Take a **nondegenerate** system at **zero T**    
  -> surely in a pure quantum state

  <v-click>

  <span style="display: block; height: 5px;"></span>

  Any local orbital is an **open** quantum system described by a **mixed** reduced density matrix

  </v-click>

  <v-click>

  <span style="display: block; height: 5px;"></span>

  -> **its classical correlations** provide       
  &nbsp;&nbsp;&nbsp; an **_effective local description_** for    
  &nbsp;&nbsp;&nbsp; the nonlocal quantum correlations    
  &nbsp;&nbsp;&nbsp; with the rest of the lattice

  </v-click>

  <span style="display: block; height: 5px;"></span>

  <v-click>

  ==Natural setting for quantum embedding!==

  </v-click>

  </div>

</div>

---
layout: default
title: Diagonal local density matrix
transition: slide-left
---

<!-- <div class="neversink-yellow-light-scheme ns-c-bind-scheme"> 

# &nbsp; Hubbard-like systems: diagonal local density matrix
</div> -->

# ==**Hubbard** systems: the **local** density matrix is **diagonal**==

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-8 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  SU(2) ⊗ U(1) symmetry of Hubbard-like models   

  -> **spin-resolved charge** is globally conserved

  <img src="/images/hubbard_lattice.svg" class="w-full mt-8" />

  </div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  <v-click>

  Additive quantity: $N_\sigma = \sum_i n_{i\sigma}$
  
  
  
  -> a **local symmetry** holds for single orbitals

  $$ 
  \rho = \mathrm{e}^{\mathrm{i}N_\sigma} \rho\,\, \mathrm{e}^{-\mathrm{i}N_\sigma} \\
  \Downarrow \\[.5ex]
  \rho_i \coloneqq \mathrm{Tr}_{j\neq i}\,\rho = \mathrm{e}^{\mathrm{i}n_{i\sigma}} \rho_i\,\, \mathrm{e}^{-\mathrm{i}n_{i\sigma}}
  $$

  </v-click>

  <span style="display: block; height: 5px;"></span>

  <v-click>

  -> $\rho_i$ is **diagonal** and fixed by simple quantities<sup>1</sup>
  $$
  \small
  \rho_i = \begin{pmatrix} \delta_i + \mathcal{D}_i & 0 & 0 & 0 \\ 0 & \langle n_{i\uparrow}\rangle - \mathcal{D}_i & 0 & 0 \\ 0 & 0 & \langle n_{i\downarrow}\rangle - \mathcal{D}_i & 0 \\ 0 & 0 & 0 & \mathcal{D}_i \end{pmatrix}
  $$
  &nbsp;&nbsp;&nbsp;&nbsp; $\delta_i = 1-\langle n_i\rangle, \quad \mathcal{D}_i = \langle n_{i\uparrow}n_{i\downarrow}\rangle$

  </v-click>

  <!-- <v-click>

  -> readily built within **DMFT**, **gRISB**...

  </v-click> -->

  </div>

</div>

<div class="absolute bottom-4 left-14" v-click="2">
<kbd> <sup>1</sup> C. Walsh et al., PRX Quantum <b>1</b>, 020310 (2020) </kbd>
</div>

---
layout: default
title: No local quantum correlations
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Local ↑:↓ correlations are fully classical!
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  Additive quantity: $N_\sigma = \sum_i n_{i\sigma}$

  -> a **local symmetry** holds for single orbitals

  $$ 
  \rho = \mathrm{e}^{\mathrm{i}N_\sigma} \rho\,\, \mathrm{e}^{-\mathrm{i}N_\sigma} \\
  \Downarrow \\[.5ex]
  \rho_i \coloneqq \mathrm{Tr}_{j\neq i}\,\rho = \mathrm{e}^{\mathrm{i}n_{i\sigma}} \rho_i\,\, \mathrm{e}^{-\mathrm{i}n_{i\sigma}}
  $$

  <span style="display: block; height: 5px;"></span>

  -> $\rho_i$ is **diagonal** and fixed by simple quantities<sup>1</sup>
  $$
  \small
  \rho_i = \begin{pmatrix} \delta_i + \mathcal{D}_i & 0 & 0 & 0 \\ 0 & \langle n_{i\uparrow}\rangle - \mathcal{D}_i & 0 & 0 \\ 0 & 0 & \langle n_{i\downarrow}\rangle - \mathcal{D}_i & 0 \\ 0 & 0 & 0 & \mathcal{D}_i \end{pmatrix}
  $$
  &nbsp;&nbsp;&nbsp;&nbsp; $\delta_i = 1-\langle n_i\rangle, \quad \mathcal{D}_i = \langle n_{i\uparrow}n_{i\downarrow}\rangle$

  <kbd> <sup>1</sup> C. Walsh et al., PRX Quantum <b>1</b>, 020310 (2020) </kbd><br/>
  <kbd v-click="2"> <sup>2</sup> H. Ollivier and W. H. Zurek, PRL <b>88</b>, 017901 (2001) </kbd>

  </div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  Natural bipartition      
  -> **the local ↑ and ↓ spin-orbitals**    

  <v-click>

  In this basis the local density matrix reads
  $$
  \chi = \sum_{a,b} p_{ab}\, |a\rangle\langle a| \otimes |b\rangle\langle b|
  $$

  </v-click>

  <v-clicks>

  -> pseudo-classical:<sup>2</sup> ==**no quantum discord!**==

  -> in particular separable: ==**no entanglement!**==

  </v-clicks>

  <span style="display: block; height: 0px;"></span>

  <div v-click=1>

  <img src="/images/fock_geometry_3.svg" class="h-40 w-auto mx-auto mt-2" />

  </div>

  </div>

</div>

---
layout: default
title: Local nonfreeness
---

<div class="neversink-purple-light-scheme ns-c-bind-scheme"> 

# &nbsp; Local classical correlations = local nonfreeness
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  $\rho_i$ is **classically correlated** in the natural basis

  <v-click>

  Classical correlations are then measured with the **mutual information** between ↑ and ↓
  $$
  I(\uparrow{:}\downarrow) = s_{i\uparrow} + s_{i\downarrow} - s_i
  $$

  </v-click>

  <v-click>

  -> it coincides with the _local nonfreeness_<sup>1</sup>    
  &nbsp;&nbsp;&nbsp;&nbsp; $I(\uparrow{:}\downarrow) \equiv \mathcal{N}(\rho_i)$, thus **electrons are**       
  &nbsp;&nbsp;&nbsp;&nbsp; **classically correlated on a single site**

  </v-click>

  <v-click>

  <br />

  $\rho_i$ is also a classical mixture of stabilizer states        
  -> ==**no local quantum magic**<sup>2</sup>==

  </v-click>

  </div>

  <div class="grid-item grid-col-span-2 ml-7">

  <div class="relative h-44 img-stack">

  <div v-click=1 class="absolute top-0 left-0 w-full" v-click.hide="2">

  <br>

  $$
  \rho_{i\uparrow} = \mathrm{Tr}_\downarrow \rho_i = \begin{pmatrix} \langle n_{i\uparrow}\rangle & 0 \\ 0 & 1-\langle n_{i\uparrow}\rangle \end{pmatrix}
  $$

  $$
  \rho_{i\downarrow} = \mathrm{Tr}_\uparrow \rho_i = \begin{pmatrix} \langle n_{i\downarrow}\rangle & 0 \\ 0 & 1-\langle n_{i\downarrow}\rangle \end{pmatrix}
  $$

  </div>

  <div class="absolute top-0 left-0 w-full" v-click="2">

  <br>

  $$
  \rho_{i\uparrow} = \mathrm{Tr}_\downarrow \rho_i = \begin{pmatrix} {\color{#D8760E}\langle n_{i\uparrow}\rangle} & 0 \\ 0 & {\color{#A855F7}1-\langle n_{i\uparrow}\rangle} \end{pmatrix}
  $$

  $$
  \rho_{i\downarrow} = \mathrm{Tr}_\uparrow \rho_i = \begin{pmatrix} {\color{#D8760E}\langle n_{i\downarrow}\rangle} & 0 \\ 0 & {\color{#A855F7}1-\langle n_{i\downarrow}\rangle} \end{pmatrix}
  $$

  </div>

  </div>

  <div v-click="2">

  $$
  \mathcal{N}(\rho_i) = \underbrace{S({\color{#D8760E}\gamma_\rho}) + S({\color{#A855F7}\mathbb{1}-\gamma_\rho})}_{s_{i\uparrow}\,+\,s_{i\downarrow}} - \underbrace{S(\rho_i)}_{s_i}
  $$

  $$
  {\color{#D8760E}\gamma_\rho} = \begin{pmatrix} {\color{#D8760E}\langle n_{i\uparrow}\rangle} & 0 \\ 0 & {\color{#D8760E}\langle n_{i\downarrow}\rangle} \end{pmatrix}
  $$

  </div>

  </div>

</div>

<div class="absolute bottom-4 left-14">
<kbd v-click="2"> <sup>1</sup> G. Bellomia, A. Amaricci, and M. Capone, PRB <b>113</b>, 155158 (2026) </kbd><br/>
<kbd v-click="3"> <sup>2</sup> E. Zavatti, G. Bellomia, and M. Capone, arXiv:2605.18494 (2026) </kbd>
</div>

---
layout: default
title: Zero temperature
transition: slide-left
---

<div class="neversink-amber-light-scheme ns-c-bind-scheme"> 

# &nbsp; Local classical correlations at zero temperature
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 h-100"><img src="/images/open_system_env.svg" class="h-full w-auto ml-3.5" /></div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  <br />

  For a **pure state** ($\small T = 0$ and no degeneracy)

  - **no thermal source** of classical correlations
  - local classical correlations must come from **quantum correlations with the environment**
  - in the Hubbard model **all local correlations are classical** by spin and charge symmetry

  <v-click>

  <br />

  -> local nonfreeness should be very **sensitive to**  
  &nbsp;&nbsp;&nbsp;&nbsp; **nonlocal quantum fluctuations/correlations!**    

  </v-click>

  </div>

</div>

---
layout: default
title: Neel state in infinite dimensions
transition: slide-left
---

<div class="neversink-amber-light-scheme ns-c-bind-scheme"> 

# &nbsp; Néel ground state in infinite dimensions
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  <br />

  Bethe lattice: **DMFT is exact**

  <v-clicks>

  - the **antiferromagnetic insulator** is the ground state at all interaction strengths $U/D$
  - local embedding (Gutzwiller/RISB) is pretty **close to DMFT, especially with ghosts**
  - $\small I(\uparrow{:}\downarrow)$ reasonably **ranks** their ability to    
    capture **electron-electron correlations**
  - local correlations $I(\uparrow{:}\downarrow)$ are **small**      
    ($\leq$ 25 $\times$smaller then the maximum!)

  </v-clicks>

  </div>

  <div class="grid-item grid-col-span-2 mt-9 ml-7"><img src="/images/afm_bethe.svg" class="w-full h-auto" /></div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> DMFT data: courtesy of A. Amaricci  |  RISB and gRISB data: courtesy of A. M. Tagliente and I. Pasqua </kbd>
</div>

---
layout: default
title: Neel state on the square lattice
transition: slide-left
---

<div class="neversink-amber-light-scheme ns-c-bind-scheme"> 

# &nbsp; Néel ground state on the square lattice
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-6 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  <br />

  DMFT is no longer the benchmark (low dimension)

  <v-click>

  -> compare with the **Heisenberg model**  ($U \gg t$)  

  </v-click>

  <v-click>

  <br />

  Local embedding **dramatically underestimates** the local correlations at large $U$ 😨

  </v-click>

  <v-click>

  <br />

  -> AFM ordering introduces **nonlocal**    
  &nbsp;&nbsp;&nbsp;&nbsp; **quantum entanglement**, that local    
  &nbsp;&nbsp;&nbsp;&nbsp; embedding methods cannot model      
  &nbsp;&nbsp;&nbsp;&nbsp; (ideal Néel state <--> product state)

  </v-click>

  </div>

  <div class="grid-item grid-col-span-2 h-100 mt-3 ml-7"><img src="/images/afm_square_heisenberg.svg" class="h-full w-auto" /></div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> G. Bellomia, A. Amaricci, and M. Capone, PRB <b>113</b>, 155158 (2026) </kbd>
</div>

---
layout: default
title: Neel transition on the honeycomb lattice
---

<div class="neversink-amber-light-scheme ns-c-bind-scheme"> 

# &nbsp; Néel transition on the honeycomb lattice
</div>

<div class="relative w-full mt-6 h-96 img-stack">
<img src="/images/honeycomb_afqmc_1.svg" class="absolute top-0 left-0 right-0 mx-auto h-full w-auto" v-click.hide="1" />
<img src="/images/honeycomb_afqmc_2.svg" class="absolute top-0 left-0 right-0 mx-auto h-full w-auto" v-click="[1, 2]" />
<img src="/images/honeycomb_afqmc_3.svg" class="absolute top-0 left-0 right-0 mx-auto h-full w-auto" v-click="2" />
</div>

<div class="absolute bottom-5 left-0 right-0 text-center">
<kbd> AFQMC data: courtesy of M. Raczkowski and F. Assaad, PRB <b>113</b>, 155158 (2026) </kbd>
</div>

---
layout: image-right
title: Paramagnetic MIT
image: /images/pm_mit_square.svg
slide_info: false
backgroundSize: contain
---

<div class="neversink-emerald-light-scheme ns-c-bind-scheme"> 

# &nbsp; Mott-Hubbard physics
</div>

<br />

Square lattice, inhibiting the Néel order:    
interaction-driven **Mott transition** ($Z \to 0$)

<v-click>

<br />

$I(\uparrow{:}\downarrow)$ grows with $U$, approaching **1 bit**    

&nbsp;&nbsp;&nbsp;&nbsp; -> the maximum for a pseudo-classical    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; pair of qubits (↑ and ↓)

</v-click>

<v-click>

<br />

Paramagnetic **Mott-Hubbard insulators** are correctly certified as **strongly correlated**    

&nbsp;&nbsp;&nbsp;&nbsp; -> **local embedding** approaches somehow    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; do not miss nonlocal entanglement here

</v-click>

<br />

<div class="absolute bottom-4 left-14">
<kbd> G. Bellomia, A. Amaricci, and M. Capone, PRB <b>113</b>, 155158 (2026) </kbd>
</div>

---
layout: image-right
title: Why two-site entanglement
color: black
image: /images/nonlocal_mode_corr.svg
slide_info: false
---

## **Two-site entanglement**

<span style="display: block; height: 5px;"></span>

To explore **nonlocal entanglement** we     
start from the **simplest building block**: 

-> the entanglement between **two sites**     
&nbsp;&nbsp;&nbsp; (neighboring or farther in the lattice...)

<span style="display: block; height: 5px;"></span>

<v-click>

There are **physically distinct sources**:

</v-click>

<v-clicks>

- ${\color{#F59D13}\text{electron hopping}}$
- ${\color{#3D81F6}\text{spin singlets}}$
- ${\color{#FB2D45}\text{holon-doublon pairs}}$

</v-clicks>

<span style="display: block; height: 5px;"></span>

<v-click>

**How do these shape the paramagnetic phase diagram of the Hubbard model?**

</v-click>

---
layout: default
title: Symmetries of a mixed Hubbard dimer 1
---


<div class="neversink-green-light-scheme ns-c-bind-scheme"> 


# &nbsp; Symmetries of a (mixed) two-site Hubbard subsystem
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_symmetries.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Rotated to highlight two-site symmetries  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <v-clicks>

  - The Hubbard model conserves the total charge and magnetization in the lattice     
    --> $\rho_{ij}$ is **block-diagonal** in $N_{ij}$ and $M_{ij}$
  - Of course, this does **not** imply a local conservation of $n_{i\sigma}$, $n_{j\sigma}$
    in $\rho_{ij}$
  - Diagonal **classical probabilities** (black)
    compete with **quantum amplitudes** (colors)  
    ==**->** entanglement between $i$ and $j$==
    <div class="flex justify-center my-4">
    <img src="/images/dimer_entangled.svg" width="200" />
    </div>

  </v-clicks></div>

</div>

---
title: Symmetries of a mixed Hubbard dimer 2
transition: slide-up
---

<div class="neversink-green-light-scheme ns-c-bind-scheme"> 

# &nbsp; Amplitudes are labeled by local charge jumps

</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_ssr.svg" class="h-full w-auto ml-3.5 " />   
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Rotated to highlight single-site symmetries </kbd></div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  <div class="flex justify-center mb-4">
    <img src="/images/dimer_entangled.svg" width="200" />
  </div>

  <v-clicks>

  - $\Delta n = 1$: one electron changes site    
    --> **hopping** amplitudes    
    ${\color{#F59D13}\rho_{t} \!=\, \mid \uparrow \rangle\langle \bullet\!\mid \otimes \mid\!\bullet \rangle\langle \uparrow \mid}$ (and many others)
  - $\Delta n = 0$: charge frozen, spin exchanged    
    --> **antiferromagnetic** amplitude    
    ${\color{#3D81F6}\rho_{\uparrow\downarrow} \!=\, \mid \uparrow \rangle\langle \downarrow \mid \otimes \mid\downarrow\rangle\langle \uparrow\mid}$ (spin-singlets)
  - $\Delta n = 2$: holons and doublons swap sites    
    --> **holon-doublon** amplitude    
    ${\color{#FB2D45}\rho_{\mathrm{hd}} \!=\, \mid \uparrow\downarrow \rangle\langle \bullet\!\mid \otimes \mid\!\bullet \rangle\langle \uparrow\downarrow \mid}$ (like $\eta$-pairing)

  </v-clicks>

  </div>

</div>

---
layout: default
title: PSSR
---

# Operational accessibility: fermionic superselection rules

<br />

<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 
&nbsp; Operationally accessible entanglement: parity superselection rule (P-SSR)
</div>  
  <v-clicks>

  - **Fundamental rule** of quantum mechanics :   
    -> No superpositions of states with different parity of the electron number<sup>1</sup>   
  - It surely applies to whole and reduced states of a fermionic system   
    -> in practice applies to any _local_ operation<sup>2</sup> $\Rightarrow$ $\color{#F59D13}\Delta n = 1$ amplitudes are **operationally inaccessible**
  - Even stronger (physical/formal) arguments for the local P-SSR:   
    -> It is needed by the no-signaling theorem<sup>3</sup>    
    -> It is required for mathematical consistency<sup>4</sup>    
    -> It ensures a thermal death<sup>5</sup> (high-$T$ states should not be complex)<sup>6</sup>  

  </v-clicks>
   


<kbd v-click="1"> <sup>1</sup> Wick _et al._, *The Intrinsic Parity of Elementary Particles*, Physical Review **88**, 101 (1952) </kbd>  
<kbd v-click="2"> <sup>2</sup> Ding _et al._, _Physical entanglement between localized orbitals_, Quantum Sci. and Tech. **9**, 015005 (2023) </kbd>  
<kbd v-click="3"> <sup>3</sup> Friis, _Reasonable fermionic quantum information theories require relativity_, New J. Phys. **18**, 033014 (2016) </kbd>  
<kbd v-click="3"> <sup>4</sup> Szalay _et al._, _Fermionic systems for quantum information people_, J. Phys. A: Math. Theor. **54**, 393001 (2021) </kbd>  
<kbd v-click="3"> <sup>5</sup> Bellomia _et al._, _Impact of superselection rules on fermionic thermal entanglement_, in preparation </kbd>    
<kbd v-click="3"> <sup>6</sup> Bakshi _et al._, _High-temperature Gibbs states are unentangled and efficiently preparable_, arXiv:2403.16850  </kbd>

---
layout: default
title: Partial Transposing 1
transition: none
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 


# &nbsp; Quantifying entanglement via partial transposing
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_pretranspose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Rotated to highlight single-site symmetries  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  Thanks to the _Peres-Horodecki_ criterion we can quantify the entanglement encoded in $\rho_{ij}$ with a **partial transpose**

  <v-click>

  $$\rho = \begin{pmatrix} A_{11} & A_{12} & \dots & A_{1n} \\ A_{21} & A_{22} & & \\ \vdots & & \ddots & \\ A_{n1} & & & A_{nn} \end{pmatrix}$$
  &nbsp;&nbsp;&nbsp;&nbsp;where $n = \dim \mathcal{F}_\mathrm{A}$, and $\dim A_{ij} \equiv \dim \mathcal{F}_\mathrm{B}$

  </v-click>

  </div>

</div>

---
layout: default
title: Partial Transposing 2
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 


# &nbsp; Quantifying entanglement via partial transposing 
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_partial_transpose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Partial transposed on one of the two sites  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  Thanks to the _Peres-Horodecki_ criterion we can quantify the entanglement encoded in $\rho_{ij}$ with a **partial transpose**

  $$\rho = \begin{pmatrix} A_{11} & A_{12} & \dots & A_{1n} \\ A_{21} & A_{22} & & \\ \vdots & & \ddots & \\ A_{n1} & & & A_{nn} \end{pmatrix}$$
  &nbsp;&nbsp;&nbsp;&nbsp;where $n = \dim \mathcal{F}_\mathrm{A}$, and $\dim A_{ij} \equiv \dim \mathcal{F}_\mathrm{B}$

$$\rho^{\color{#EC4899}T\!_{_{_\mathrm{B}}}} = \begin{pmatrix} A_{11}^{\color{#EC4899}T} & A_{12}^{\color{#EC4899}T} & \dots & A_{1n}^{\color{#EC4899}T} \\ A_{21}^{\color{#EC4899}T} & A_{22}^{\color{#EC4899}T} & & \\ \vdots & & \ddots & \\ A_{n1}^{\color{#EC4899}T} & & & A_{nn}^{\color{#EC4899}T} \end{pmatrix}$$

  </div>

</div>

---
layout: default
title: Fermionic phases from local parity
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 

# &nbsp; Fermionic phases from local parity
</div>

<br />

&nbsp; &nbsp; &nbsp;
To account for the ==$\mathrm{fermionic}$== nature of the state the partial transpose is best written as
<br />

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
$\rho^{\color{#EC4899}T\!_{_{_\mathrm{B}}}} = \displaystyle\sum_{\Psi^\mathrm{A}_\lambda}\sum_{\Psi^\mathrm{A}_\nu}\sum_{\Psi^\mathrm{B}_\lambda}\sum_{\Psi^\mathrm{B}_\nu}
    \langle{\Psi^\mathrm{A}_\lambda\Psi_\lambda^\mathrm{B}}|{\rho}|{\Psi^\mathrm{A}_\nu\Psi_\nu^\mathrm{B}} \rangle
    |{\Psi^\mathrm{A}_\lambda}\rangle\langle{\Psi^\mathrm{A}_\nu}| \otimes 
    \Bigl(|{\Psi^\mathrm{B}_\lambda}\rangle\langle{\Psi^\mathrm{B}_\nu}|\Bigr)^{\color{#EC4899}\!\!T}$
<br />

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
$\,\,=\displaystyle\sum_{\Psi^\mathrm{A}_\lambda}\sum_{\Psi^\mathrm{A}_\nu}\sum_{\Psi^\mathrm{B}_\lambda}\sum_{\Psi^\mathrm{B}_\nu}
    \langle{\Psi^\mathrm{A}_\lambda\Psi^\mathrm{B}_{\color{#EC4899}\nu}}|{\rho}|{\Psi^\mathrm{A}_\nu\Psi^\mathrm{B}_{\color{#EC4899}\lambda}}\rangle
    |{\Psi^\mathrm{A}_\lambda}\rangle\langle{\Psi^\mathrm{A}_\nu}| \otimes |{\Psi^\mathrm{B}_\lambda}\rangle\langle{\Psi^\mathrm{B}_\nu}|$ ==$\exp\!\left(i\pi\phi_{\lambda\nu}^\mathrm{AB}\right)$==
<br />

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
where ==$\small \color{#D8760E} \phi_{\lambda\nu}^\mathrm{AB} = \tfrac{1}{2}{\left[\left(\mathrm{P}(\Psi^\mathrm{B}_\lambda)+\mathrm{P}(\Psi^\mathrm{B}_\nu)\right)\bmod 2\right]} + {\left(\mathrm{P}(\Psi^\mathrm{A}_\lambda)+\mathrm{P}(\Psi^\mathrm{A}_\nu)\right)}\times{\left(\mathrm{P}(\Psi^\mathrm{B}_\lambda)+\mathrm{P}(\Psi^\mathrm{B}_\nu)\right)}$==    
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
and $\small \mathrm{P}(|n_1, n_2, \dots \rangle) = \biggl(\displaystyle\sum_i n_i \biggr)\!\!\!\!\!\mod 2\,$ is the parity of the given Fock state $|n_1, n_2, \dots \rangle$.

<v-click>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
--> We can measure the entanglement with the so-called **fermionic negativity**
$$
\mathcal{N}^\mathrm{F}_\mathrm{AB} = \log_2 \!\!\left[1 + \sum_{\{\varepsilon^{T_{_\mathrm{B}}}\}}\Bigl(\varepsilon^{T_\mathrm{B}}\Bigr) - \mathrm{Tr}\bigl(\rho^{T_\mathrm{B}}\bigr)\right], \quad \left\{\varepsilon^{T_\mathrm{B}}\right\} = \mathrm{SVD}(\rho^{T_\mathrm{B}})
$$


</v-click>

<!-- 

If asked "why the negativity": for the superselected blocks, which are two-qubit states, the logarithmic negativity is the exact entanglement cost under PPT operations (Audenaert, Plenio, Eisert, PRL 90, 027901 (2003)), i.e. it counts ebits.

$$
\rho^{\color{#EC4899}T\!_{_{_\mathrm{B}}}}
    = \sum_{\Psi^\mathrm{A}_\lambda}\sum_{\Psi^\mathrm{A}_\nu}\sum_{\Psi^\mathrm{B}_\lambda}\sum_{\Psi^\mathrm{B}_\nu}
    \langle{\Psi^\mathrm{A}_\lambda\Psi_\lambda^\mathrm{B}}|{\rho}|{\Psi^\mathrm{A}_\nu\Psi_\nu^\mathrm{B}} \rangle
    |{\Psi^\mathrm{A}_\lambda}\rangle\langle{\Psi^\mathrm{A}_\nu}| \otimes 
    \Bigl(|{\Psi^\mathrm{B}_\lambda}\rangle\langle{\Psi^\mathrm{B}_\nu}|\Bigr)^{\color{#EC4899}\!\!T} \\
    = \sum_{\Psi^\mathrm{A}_\lambda}\sum_{\Psi^\mathrm{A}_\nu}\sum_{\Psi^\mathrm{B}_\lambda}\sum_{\Psi^\mathrm{B}_\nu}
    \langle{\Psi^\mathrm{A}_\lambda\Psi^\mathrm{B}_{\color{#EC4899}\nu}}|{\rho}|{\Psi^\mathrm{A}_\nu\Psi^\mathrm{B}_{\color{#EC4899}\lambda}}\rangle
    |{\Psi^\mathrm{A}_\lambda}\rangle\langle{\Psi^\mathrm{A}_\nu}| \otimes |{\Psi^\mathrm{B}_\lambda}\rangle\langle{\Psi^\mathrm{B}_\nu}|  \colorbox{#FDE589}{\color{#D8760E}$\exp{i\pi\phi_{nm}^\mathrm{AB}}$}
$$ -->

---
layout: default
title: Symmetry resolution
transition: slide-up
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 


# &nbsp; How to define our symmetry resolution 
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_ssr_transpose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Reshuffled to highlight PT symmetries  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-0"> 

  $$
  \scriptsize
  \mathcal{N}^\mathrm{F}_{ij} = \log_2 \!\!\left[1 + \sum_{\{\varepsilon^{T_{_j}}\}}\Bigl(\varepsilon^{T_j}\Bigr) - \mathrm{Tr}\bigl(\rho^{T_j}\bigr)\right],\; \left\{\varepsilon^{T_j}\right\} = \mathrm{SVD}(\rho^{T_j})
  $$

  - The local P-SSR (which **deletes** the ${\color{#F59D13}\Delta n=1}$ elements), recovers a block-diagonal form! 

  <v-clicks>   

  &nbsp;&nbsp;&nbsp;&nbsp;
  -> We can define ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{ij}}$ and ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{ij}}$ by restricting  
  &nbsp;&nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;&nbsp;
  the $\mathrm{SVD}$ to these blocks

  &nbsp;&nbsp;&nbsp;&nbsp;
  -> We would have $\mathcal{N}^{\tiny\text{P-SSR}}_{ij} = {\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{ij}} \overset{\star}{+} {\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{ij}}$     
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  $\tiny^\star\text{the composition rule for negativities involves a logarithm}$ 

  - Our way to define ${\color{#F59D13}\mathcal{N}^{\mathrm{F}t}_{ij}}$ is just as     
  ${\color{#F59D13}\mathcal{N}^{\mathrm{F}t}_{ij}} \equiv \mathcal{N}^\mathrm{F}_{ij} \overset{\star}{-} \mathcal{N}^{\tiny\text{P-SSR}}_{ij} = \mathcal{N}^\mathrm{F}_{ij} \overset{\star}{-} {\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{ij}} \overset{\star}{-} {\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{ij}}$

  <!-- &nbsp;&nbsp;&nbsp;&nbsp;
  -> Easy to do with $\mathcal{N}^\mathrm{F}_\mathrm{AB}$ as a measure of $E_\mathrm{AB}$ -->

  <!-- &nbsp;&nbsp;&nbsp;&nbsp;
  -> Hard open problem with monotones based    
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  $\,$on entropies, we can only dissect $E_{\tiny\text{P-SSR}}$ 🥲 -->
  <!-- NO TIME FOR THIS -->

  </v-clicks>

  </div>&nbsp;&nbsp;&nbsp;&nbsp;

</div>

<!--
If asked "why the negativity": for the superselected blocks, which are two-qubit states, the logarithmic negativity is the exact entanglement cost under PPT operations (Audenaert, Plenio, Eisert, PRL 90, 027901 (2003)), i.e. it counts ebits.
-->

---
layout: full
title: MIT 1
transition: none
---

<div class="neversink-rose-scheme ns-c-bind-scheme"> 

# &nbsp; Mott-Hubbard transition in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto">
<div class="grid-item grid-col-span-2 pt-10 mb-15"><img src="/images/half_sym_neg.svg" width=525/></div>
<div class="grid-item grid-col-span-1 text-left">

<img src="/images/2x2_plaquette.svg" class="w-45 ml-5 mt-0.5 mb-7" />

<!-- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <kbd> Our CDMFT/ED parametrization </kbd> -->

<v-clicks>

- Plaquette CDMFT at $\small T=0$

- ED-type diagonalization

- $\rho_{\langle ij \rangle}$ by tracing from the impurity ground state

- We disallow AFM ordering

</v-clicks>

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>

---
layout: full
title: MIT 2
transition: slide-left
---

<div class="neversink-rose-scheme ns-c-bind-scheme"> 

# &nbsp; Mott-Hubbard transition in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto">
<div class="grid-item grid-col-span-2 pt-10 mb-15"><img src="/images/half_sym_neg.svg" width=525/></div>
<div class="grid-item grid-col-span-1 text-left">

- ${\color{#F59D13}\mathcal{N}^{\mathrm{F}t}}$ is very large for $U\ll t$

<v-clicks>

- ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}}$ & ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}}$ are small for $U\ll t$
- ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}}$ rises and then saturates while
${\color{#FB2D45}\mathcal{N}^\mathrm{hd}}$ vanishes at $U\gg t$
</v-clicks>


<v-click>

&nbsp; &nbsp; &nbsp; -> _Strong-coupling hierarchy_

$$
\begin{aligned}
{\color{#3D81F6}\,\,\,\mathcal{N}^{\uparrow\downarrow}} &\sim \mathcal{O}(1) & &\Delta n = 0 \\
{\color{#F59D13}\,\,\,\mathcal{N}^{\mathrm{F}t}} &\sim \mathcal{O}(t/U) & &\Delta n = 1 \\
{\color{#FB2D45}\,\,\,\mathcal{N}^\mathrm{hd}} &\sim \mathcal{O}(t^2\!/U^2) & &\Delta n = 2
\end{aligned}
$$

</v-click>

<v-click>

- The full $\mathcal{N}^\mathrm{F}_{\langle ij \rangle}$ mixes all features

</v-click>

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>

<!-- SSR entanglement is killed in CDMFT at low U by the mixedness of the state, as we have a highly nonlocalized metal. At large U the MIT helps recovering it, finding Hubbard-dimer-like behavior.
Also hopping entanglement is depleted by mixing, and that's why it is enhanced at the MIT.

Strong-coupling hierarchy:    
- singlet O(1)    
- hopping O(t/U)
- holon-doublon O((t/U)^2)
  > one power of t/U per unit of charge jump

This is why the red curve dies fastest
-->

---
layout: full
title: Doped CDMFT 1
transition: none
---

<div class="neversink-rose-light-scheme ns-c-bind-scheme"> 

# &nbsp; Doping-driven delocalization in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto" style="grid-template-rows: 396px auto">
<div class="grid-item grid-col-span-2 pt-10 mb-16.3"><img src="/images/doped_sym_neg.svg" width=525/></div>
<div class="grid-item grid-col-span-1 ml-1 mr-2">

  - We **dope the Mott insulator** found at $U/D=2.3$

<v-clicks>

  - Local **density jumps** as predicted by Sordi et al.    
    PRL 104, 226402 (2010)

  - The **full entanglement** $\mathcal{N}^\mathrm{F}_{\langle ij \rangle}$ describes a **generic damping of correlations with doping** (super expected, boring 🥱)

  - Both ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{\langle ij \rangle}}$ and ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{\langle ij \rangle}}$ decrease in the bad metal up to $\delta\simeq0.2$

</v-clicks>

<v-click>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; $\,$ -> ==**Then what?** 👀==

</v-click>

  <!-- - ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}}$ **vanishes in the overdoped Fermi liquid**, while there is some residual ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}} < 10^{-3}$ 
  
  WE ALREADY SAY THIS IN THE NEXT SLIDE, stupid Claude...

  -->

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>

  <!--
  The gap in the data is the first-order transition between the pseudogap metal and the Fermi liquid (Sordi, Haule, Tremblay, PRL 104, 226402 (2010); PRB 84, 075161 (2011)): densities in between cannot be converged. 
  -->

---
layout: full
title: Doped CDMFT 2
transition: slide-up
---

<div class="neversink-rose-light-scheme ns-c-bind-scheme"> 

# &nbsp; Doping-driven delocalization in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto" style="grid-template-rows: 396px auto">
<div class="grid-item grid-col-span-2 pt-10 mb-18"><img src="/images/doped_sym_inset.svg" width=525/></div>
<div class="grid-item grid-col-span-1 text-left">

<br>

  - Remarkably, ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{\langle ij \rangle}}$ vanishes exactly in the Fermi liquid  

    --> spin singlets are killed by    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; overdoping the Mott phase

<v-clicks> 

  - ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{\langle ij \rangle}}$ is
    instead finite (but small)    

    --> holon-doublon pairs barely    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; survive the doping transition

  - ${\color{#F59D13}\mathcal{N}^{\mathrm{F}t}_{\langle ij \rangle}}$ stays large ($\sim\!0.3$ bit)    

    --> overdoped entanglement is    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dominated by the hoppings

</v-clicks>

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>

---
layout: image-right
title: Cold atom simulation!
color: black
image: /images/doped_diagrams.svg
slide_info: false
transition: none
---

## ==**And the "true" pseudogap?**==

<v-clicks>

We have been able to compute ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{ij}}$ from:

- Ladder version of the Dynamical Vertex Approximation (spin lambda correction)

- Ultracold atom gas simulation of the two-dimensional Hubbard model (Bloch group)

</v-clicks>

<v-click>

<img src="/images/bloch_bippus.svg" class="w-100 ml-0 mt-5 mb--5" />

F.Bippus, T.Chalopin, **GB**,... arXiv:2605.31240
</v-click>

<div style="height: 0.35rem"></div>

---
layout: image-right
title: RVB cartoon
color: black
image: /images/nonlocal_mode_corr.svg
slide_info: false
transition: slide-up
---

## ==**And the "true" pseudogap?**==

<img src="/images/bloch_bippus.svg" class="w-100 ml-0 mt-5 mb--3" />

<v-clicks>

- We verify that spin-singlet entanglement is **closely connected to the pseudogap** (thermal death around $T^*$, in DΓA...)

- Both DΓA and the cold atom experiment find it **confined to nearest neighbors**   
  -> like in Heisenberg-type magnets

</v-clicks>

<v-click>

&nbsp;&nbsp;&nbsp;&nbsp; --> ==_Hint_ of a **quasilocal [R]VB** state? 🤔==

</v-click>

---
layout: default
title: Hubbard dimer at finite temperature
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Hubbard dimer: quantum resources at finite temperature
</div>

<div class="flex justify-center mt-17">
<img src="/images/dimer_resources_NG.svg" class="w-full" />
</div>

<div class="absolute bottom-5 left-0 right-0 text-center">
<kbd> Adapted from E. Zavatti, G. Bellomia, and M. Capone, arXiv:2605.18494 (2026) </kbd>
</div>

---
layout: default
title: Thermal death of accessible entanglement
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Thermal death of accessible entanglement
</div>

<div class="flex justify-center mt-6">
<img src="/images/Thermal_Death_Teaser.svg" class="h-100 w-auto" />
</div>

<!--
The dimer shows a sudden thermal death of accessible entanglement (and of magic), while nongaussianity survives: is this general, beyond the dimer?

- fermionic entanglement, with all charge fluctuations, is robust at all temperatures
- restricted to local operations (superselection rules), it has a sudden thermal death
-->

---
layout: default
title: Take-home
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; What to take home?

</div>

<br />

- **Local** density matrices of Hubbard systems are **pseudo-classical** (no local quantum correlations, no local quantum magic), yet their **nongaussianity** is very sensitive to **nonlocal quantum correlations**.
- **Symmetry resolution** splits the **two-site entanglement** into ${\color{#F59D13}\text{hopping-induced}}$, ${\color{#FB2D45}\text{holon-doublon}}$ and ${\color{#3D81F6}\text{spin-singlet}}$ contributions. **The last two are operationally accessible.**
- **Mott insulator and pseudogap**: nearest-neighbor **singlet entanglement dominates**.     
  **Fermi liquid**: hopping-induced entanglement dominates. **Holon-doublon** important near the MIT.
- **Accessible entanglement has a thermal death**, close to $\small T^*$ for spin singlets within the pseudogap.    
  In the Hubbard dimer also quantum magic has a thermal death. Nonfreeness survives at all finite $\small T$.

<div class="flex justify-around mt-6">
  <div class="text-center text-sm"><QRCode value="https://doi.org/10.1103/cqfh-mbwk" :size="100" render-as='svg'/> Local classical </div>
  <div class="text-center text-sm"><QRCode value="https://arxiv.org/abs/2605.18494" :size="100" render-as='svg'/> Quantum magic</div>
  <div class="text-center text-sm"><QRCode value="https://doi.org/10.1103/PhysRevB.109.115104" :size="100" render-as='svg'/>
  MIT in CDMFT</div>
  <div class="text-center text-sm"><QRCode value="https://arxiv.org/abs/2610.34470" :size="100" render-as='svg'/> Doped CDMFT</div>
  <div class="text-center text-sm"><QRCode value="https://arxiv.org/abs/2605.31240" :size="100" render-as='svg'/> Pseudogap</div>
</div>

<!--
Optional bridge to the experiment: Sordi et al. (Sci. Rep. 2, 547 (2012)) identify T* with the Widom line emanating from this very transition, so the death across the jump at T = 0 and the death at T* in the experiment may be two faces of the same picture.

**But what about Jan von Delft's recent QCP at T = 0, from DCA/NRG?**
-->

---
layout: image
title: Thank you for your attention!
image: /images/ThankYou.svg
slide_info: false
---


---
layout: section
color: indigo
title: Backup
slide_info: false
backup_start: true
---

# Backup slides

---
layout: default
title: Why not the quasiparticle weight
---

<div class="neversink-blue-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: why not the quasiparticle weight?
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">
  <div class="grid-item grid-col-span-2 flex justify-center"><img src="/images/sun_mutual_info.svg" class="h-72 w-auto" /></div>
  <div class="grid-item grid-col-span-2 flex justify-center"><img src="/images/sun_quasiparticle.svg" class="h-72 w-auto" /></div>
</div>

<span style="display: block; height: 5px;"></span>

SU(2) and SU(4) MITs both destroy the quasiparticles ($\small Z \to 0$), with **very different** local correlations

<v-click>

&nbsp;&nbsp;&nbsp;&nbsp; -> ==**Mottness $\neq$ strong correlation**== &nbsp;&nbsp; <kbd> E. Zavatti, G. Bellomia et al., arXiv:2512.03689 (2025) </kbd>

</v-click>

---
layout: default
title: Backup quantum nongaussianity
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Hubbard dimer, quantum nongaussianity
</div>

<div class="flex justify-center mt-17">
<img src="/images/dimer_resources_QNG.svg" class="w-full" />
</div>

<div class="absolute bottom-5 left-0 right-0 text-center">
<kbd> Adapted from E. Zavatti, G. Bellomia, and M. Capone, arXiv:2605.18494 (2026) </kbd>
</div>

---
layout: default
title: What about real materials?
transition: slide-up
---

<div class="neversink-sky-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: what about real materials?

</div>

<br />

<v-clicks>

- For fully localized spins, $\langle S_i\!\cdot\!S_j\rangle$ (from **neutron scattering**) gives the concurrence:   
  $$
  C_{ij} = \max\{0,\, -2\langle S_i\!\cdot\!S_j\rangle - \tfrac{1}{2}\} \equiv 2^{\,\color{#3D81F6}\mathcal{N}^{\,\uparrow\downarrow}_{ij}} - 1
  $$

- **Out of the Heisenberg limit**, we can define the spin entanglement by symmetry resolution, but we need the weight of the $\Delta n = 0$ sector --> **need to measure the relevant diagonal elements**:
  $$
  \rho_{ij}[4,4] = \langle\downarrow\downarrow\mid\!\rho_{ij}\!\mid\downarrow\downarrow\rangle= \left\langle(\hat n_{i,\downarrow} - \hat n_{i\uparrow}\hat n_{i\downarrow})\left(\hat n_{j,\downarrow} -  \hat n_{j\uparrow} \hat n_{j\downarrow}\right)\right\rangle
  $$
    $$
  \rho_{ij}[13,13] = \langle\uparrow\uparrow\mid\!\rho_{ij}\!\mid\uparrow\uparrow\rangle= \left\langle(\hat n_{i,\uparrow} - \hat n_{i\uparrow}\hat n_{i\downarrow})\left(\hat n_{j,\uparrow} -  \hat n_{j\uparrow} \hat n_{j\downarrow}\right)\right\rangle
  $$

</v-clicks>

<div style="height: 0.35rem"></div>

<v-click>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;==**Unfortunately, we also need the charge response: EELS, RIXS?** 😶‍🌫️== 

</v-click>

<div style="height: 0.35rem"></div>

<v-click>

- The holon-doublon part ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}_{ij}}$ needs _pair correlations_ between sites: an **open experimental challenge**
<div style="height: 0rem"></div>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> to be fair, also in cold-atom experiments...

</v-click>

---
layout: full
title: ASCI
---

<div class="neversink-rose-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: CDMFT/ASCI for larger clusters

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto">
<div class="grid-item grid-col-span-2 pt-10"><img src="/images/4x2_ladder.svg" class="w-400 mb-10"/></div>
<div class="grid-item grid-col-span-1 text-center">

<img src="/images/shells_inkscaped.svg" class="w-150 ml-3 mt-15 mb--3" />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $\tiny \text{G. Bellomia, C. Mejuto-Zaera, M. Capone, A. Amaricci}$
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; $\tiny \text{Phys. Rev. B \textbf{109}, 115104 (2024)}$

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

$2\times4\,$ ladder via Adaptive Sampling Configuration Interaction

</div>
</div>

---
layout: default
title: Backup P-SSR amplitudes have trivial phases
transition: slide-up
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 


# &nbsp; Backup: P-SSR amplitudes have trivial phases
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_partial_transpose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Partial transposed on one of the two sites  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <br />

  **Note that**
  
  <v-clicks>

  - the ==$\exp(i\pi\phi_{\lambda\nu}^{ij})$== phase is nontrivial only for the elements in the dimer density matrix that ==break the local P-SSR==
  
  &nbsp;&nbsp;&nbsp;&nbsp;
  -> ${\Large \color{#3D81F6}\rho_{_{\uparrow\downarrow}}\!}$ and ${\Large \color{#F43F5E}\rho_{_\mathrm{hd}}}$ give qubit-like entanglement    
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   (e.g. thermal death, typically short range...)
  <br /><br />

  - If we __resolve__ the three contributions to $\mathcal{N}^\mathrm{F}_{ij}$ we
    might access meaningful physical insight    
    (RVB vs holon-doublon binding vs hopping)

  </v-clicks>

  </div>

</div>

---
layout: default
title: Why the negativity
---


<div class="neversink-pink-light-scheme ns-c-bind-scheme"> 


# &nbsp; Backup: Why the negativity? Is zero really zero?
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_ssr_transpose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Reshuffled to highlight PT symmetries  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <div style="height: 1.7rem"></div>

  - The superselected blocks are **two-qubit** states (no fermionic phase):    
    ${\color{#3D81F6}\{\uparrow,\downarrow\}\!\otimes\!\{\uparrow,\downarrow\}}$ and ${\color{#FB2D45}\{\bullet,\uparrow\!\downarrow\}\!\otimes\!\{\bullet,\uparrow\!\downarrow\}}$

  - For two qubits PPT is **faithful**<sup>1,2</sup>: ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{ij}} = 0$ means **true separability**

  - For two qubits the log-negativity is the **exact entanglement cost** under PPT operations<sup>3,4</sup>: it counts ebits

  <div style="height: 1.5rem"></div>

  <kbd> <sup>1</sup> Peres, PRL **77**, 1413 (1996) </kbd>    
  <kbd> <sup>2</sup> Horodecki et al., Phys. Lett. A **223**, 1 (1996) </kbd>    
  <kbd> <sup>3</sup> Audenaert, Plenio, Eisert, PRL **90**, 027901 (2003) </kbd>    
  <kbd> <sup>4</sup> Ishizaka, PRA **69**, 020301 (2004) </kbd>

  </div>

</div>

---
layout: default
title: Comparing entropy and negativity 1
transition: slide-up
---

<div class="neversink-teal-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: von Neumann entropy vs negativity on pure states

</div>

<div class="grid w-full h-fit grid-cols-5 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-3 h-91"><img src="/images/2-site.svg" class="h-full w-auto ml-3.5 " />   
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Analytical results for a pure Hubbard dimer  </kbd></div>

  <div class="grid-item grid-col-span-2 ml-7"> 

  ${S_\mathrm{A} = {\color{#3D81F6}S_{\uparrow\downarrow}} + {\color{#F59D13}S_{t}} + {\color{#FB2D45}S_\mathrm{hd}}}$

  $\mathcal{N}^\mathrm{F}_\mathrm{AB} = \log_2 \!\left[{\color{#3D81F6}N_{\uparrow\downarrow}} + {\color{#F59D13}N_{t}} + {\color{#FB2D45}N_\mathrm{hd}} \right]$

  <v-clicks>

  - It is well-known that $\mathcal{N}^\mathrm{F}_\mathrm{AB} \geq S_\mathrm{A}$ (the negativity equals the ½-Rényi entropy for pure states...)

  - The _qualitative_ behavior of the symmetry-resolved components matches in the two frameworks

  - ${\color{#3D81F6}E_{\uparrow\downarrow}}$ captures the well-known AFM singlet character in the atomic limit

  - Both ${\color{#F59D13}E_{t}}$ and ${\color{#FB2D45}E_\mathrm{hd}}$ simply decrease as the
  interaction grows stronger

  </v-clicks>

  

  </div>

</div>


---
layout: full
title: Comparing entropy and negativity 3
transition: slide-left
---

<div class="neversink-teal-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: relative entropy vs negativity in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto">
<div class="grid-item grid-col-span-2 pt-10 mb-15"><img src="/images/half_sym_comparison.svg" width=525/></div>
<div class="grid-item grid-col-span-1 text-left">

- ${\color{#F59D13}\mathcal{N}^{\mathrm{F}t}}$ is very large for $U\ll t$

- ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}}$ & ${\color{#FB2D45}\mathcal{N}^\mathrm{hd}}$ are small for $U\ll t$
- ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}}$ rises and then saturates while
${\color{#FB2D45}\mathcal{N}^\mathrm{hd}}$ vanishes at $U\gg t$

&nbsp; &nbsp; &nbsp; &nbsp; --> _Hubbard dimer at T = 0_
<img src="/images/2-site.svg" class="h-44.5 ml-3 mt-0 mb-0" />

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>


---
layout: full
title: Comparing entropy and negativity 3
transition: slide-up
---

<div class="neversink-teal-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: relative entropy vs negativity in CDMFT/ED

</div>

<div class="grid w-full h-fit grid-cols-3 grid-rows-1 mt-7 mb-auto">
<div class="grid-item grid-col-span-2 pt-10 mb-16"><img src="/images/doped_sym_comparison.svg" width=525/></div>
<div class="grid-item grid-col-span-1 text-left">

  - Remarkably, ${\color{#3D81F6}\mathcal{N}^{\uparrow\downarrow}_{\langle ij \rangle}}$ vanishes exactly in the Fermi liquid  

  &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; Small sector so a PPT is   
  &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; faithful: true separability!
  <img src="/images/cdmft_ssr_transpose.svg" class="w-50 ml-10 mt-0 mb-6.2" />

  - $\mathcal{N}^\mathrm{hd}_{\langle ij \rangle}$ is
    instead finite (but small)    

</div>
<div class="grid-item grid-col-span-2 text-center h-fit">

<hr/>

Full versus symmetry-resolved entanglement between sites $\langle i j \rangle$

</div>
</div>


---
layout: iframe-left
title: Entropies for mixed states are hard
url: https://arxiv.org/html/2303.14170v2
slide_info: true
transition: none
---

## Hardness of entropic entanglement measures

<br/>



  In fact even the susperselected contributions are very hard to evaluate with entropy-based measures (**mixed states are really cursed!**)

  <br/>  

<v-click>
On the left the only recipe that I know of
</v-click>

<v-clicks>

- works only for rank-16 density matrices    

- is defined for fully symmetric dimers    

- can be forced to AFM states, not CDW    

- it assumes also either particle-hole or
  global-singlet symmetries

- it is analytic, but sensitive to data noise

</v-clicks>

---
layout: iframe-left
title: Entropy vs Negativity on mixed states
url: https://arxiv.org/html/2303.14170v2
slide_info: true
transition: slide-left
---

## Comparing entropies and negativies on mixed states

<img src="/images/sudden_death_PPTvsQRE.svg" class="w-70 h-auto ml-10 mt-10" />

---
layout: default
title: Alternative Symmetry Resolutions
---


<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 


# &nbsp; Backup: alternative symmetry resolutions? 
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_imbalance_spy.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Partial transpose: charge imbalance sectors</kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <div style="height: 1.7rem"></div>

  - The imbalance-resolved negativity<sup>1</sup> puts ${\color{#3D81F6}\rho_{_{\uparrow\downarrow}}}$, ${\color{#FB2D45}\rho_{_\mathrm{hd}}}$ and the ${\color{#F59D13}\text{hopping}}$ elements coupling them in the **same** $q=0$ sector

  - For a single site the charge-resolved entropies are trivial: $S(q) = (0,1,0), ~\forall\,U$

  - For pure states, configurational vs number entanglement<sup>2,3</sup> gives $E_{\uparrow\downarrow}$ vs $E_t + E_\mathrm{hd}$

  <div style="height: 2.35rem"></div>

  <kbd> <sup>1</sup> Cornfeld, Goldstein, Sela, PRA **98**, 032302 (2018) </kbd>    
  <kbd> <sup>2</sup> Wiseman, Vaccaro, PRL **91**, 097902 (2003)</kbd>    
  <kbd> <sup>3</sup> Barghathi et al., PRL **121**, 150501 (2018) </kbd>

  </div>

</div>

---
layout: default
title: Symmetry resolution of pure two-site states (1)
transition: view-transition
---


<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 


# &nbsp; On pure two-site states our symmetry-resolution is exact
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_symmetries.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Generic mixed two-site state  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/dimer_symmetries.svg" class="h-full w-auto mr-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Pure two-site state in at half-filling </kbd></div>
  </div>

</div>

---
layout: default
title: Symmetry resolution of pure two-site states (2)
---


<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 


# &nbsp; On pure two-site states our symmetry-resolution is exact
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/cdmft_ssr_transpose.svg" class="h-full w-auto ml-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Generic mixed two-site state  </kbd></div>
  
  <div class="grid-item grid-col-span-2 ml-7"> 

  <div class="grid-item grid-col-span-2 h-91"><img src="/images/dimer_ssr_transpose.svg" class="h-full w-auto mr-3.5" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <kbd> Pure two-site state in at half-filling </kbd></div>
  </div>

</div>

---
layout: default
title: Backup Magic 1 stabilizer states
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Stabilizer states
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  **Pauli strings** on $N$ qubits
  $$
  P = \pm\, \sigma_1 \otimes \sigma_2 \otimes \dots \otimes \sigma_N, \quad \sigma_j \in \{I, X, Y, Z\}
  $$

  <v-click>

  <br />

  A **stabilizer state** is fixed by $N$ commuting Pauli strings, its *stabilizers*:
  $$
  g_k\,|\psi\rangle = |\psi\rangle, \qquad k = 1, \dots, N
  $$

  </v-click>

  </div>

  <div class="grid-item grid-col-span-2 ml-10 mt-2">

  <v-click>

  **Examples**

  $|0\rangle$ &nbsp;&nbsp; -> &nbsp; stabilized by $Z$

  $|+\rangle$ &nbsp;&nbsp; -> &nbsp; stabilized by $X$

  $\dfrac{|00\rangle + |11\rangle}{\sqrt{2}}$ &nbsp;&nbsp; -> &nbsp; stabilized by $XX$ and $ZZ$

  </v-click>

  </div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> Z.-W. Liu and A. Winter, PRX Quantum <b>3</b>, 020333 (2022) </kbd>
</div>

---
layout: default
title: Backup Magic 2 Clifford operations
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Clifford operations
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  **Clifford** unitaries map Pauli strings into Pauli strings
  $$
  U P\, U^\dagger = P'
  $$

  <v-click>

  -> they map stabilizer states into stabilizer states    
  &nbsp;&nbsp;&nbsp;&nbsp; (just relabel the stabilizers: $g_k \to U g_k U^\dagger$)

  </v-click>

  <v-click>

  <br />

  Generated by three gates: $H$, $S$, $\mathrm{CNOT}$

  </v-click>

  </div>

  <div class="grid-item grid-col-span-2 ml-10 mt-2">

  <v-click at="3">

  $H$: &nbsp; $X \leftrightarrow Z$

  $S$: &nbsp; $X \to Y$, &nbsp; $Z \to Z$

  $\mathrm{CNOT}$: &nbsp; $XI \to XX$, &nbsp; $IZ \to ZZ$

  </v-click>

  <v-click>

  <br />

  Not Clifford: the $T$ gate
  $$
  T X T^\dagger = \tfrac{1}{\sqrt{2}}\,(X + Y)
  $$

  </v-click>

  </div>

</div>

---
layout: default
title: Backup Magic 3 tableau
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Stabilizer states are classically cheap
</div>

<div class="grid w-full h-fit grid-cols-4 grid-rows-1 mt-10 mb-auto">

  <div class="grid-item grid-col-span-2 ml-3.5"> 

  A generic $N$-qubit state: $2^N$ complex amplitudes

  <v-click>

  <br />

  A stabilizer state: $N$ Pauli strings, $2N$ bits each    
  -> the **stabilizer tableau**: $N \times 2N$ bits

  </v-click>

  <v-click>

  <br />

  Exponential -> **quadratic** memory cost

  -> just as for **free fermions**:    
  &nbsp;&nbsp;&nbsp;&nbsp; a Gaussian state is fixed by its    
  &nbsp;&nbsp;&nbsp;&nbsp; $N \times N$ one-body density matrix $\gamma$

  </v-click>

  </div>

  <div class="grid-item grid-col-span-2 ml-10 mt-6">

  <v-click at="1">

  $$
  \frac{|00\rangle + |11\rangle}{\sqrt{2}}:
  \quad
  \begin{array}{c|cc|cc}
  & x_1 & x_2 & z_1 & z_2 \\ \hline
  XX & 1 & 1 & 0 & 0 \\
  ZZ & 0 & 0 & 1 & 1
  \end{array}
  $$

  </v-click>

  </div>

</div>

<div class="absolute bottom-4 left-14">
<kbd> S. Aaronson and D. Gottesman, PRA <b>70</b>, 052328 (2004) </kbd>
</div>

---
layout: default
title: Backup Magic 4 Gottesman-Knill
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Clifford circuits are classically cheap
</div>

<div class="ml-3.5 mt-10">

A Clifford gate maps each stabilizer into another Pauli string    
-> update the **tableau**, never the $2^N$ amplitudes

<v-click>

<br />

Each Clifford operation: at most $\mathcal{O}(N^2)$ bit operations on the tableau

</v-click>

<v-click>

<br />

**Gottesman–Knill theorem:**     
any Clifford circuit acting on stabilizer states is efficiently simulated on a classical computer

</v-click>

</div>

<div class="absolute bottom-4 left-14">
<kbd> D. Gottesman, arXiv:quant-ph/9807006 (1998) </kbd><br/>
<kbd> S. Aaronson and D. Gottesman, PRA <b>70</b>, 052328 (2004) </kbd>
</div>

---
layout: default
title: Backup Magic 5 error correction
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Stabilizers are friends to quantum error correction
</div>

<div class="ml-3.5 mt-10 w-4/5">

**Stabilizer codes:** the logical qubits live in a stabilizer subspace    
-> errors are detected by measuring the stabilizers (the *syndrome*)

<v-click>

<br />

Clifford gates map **Pauli errors into Pauli errors**    
-> errors propagate in a way that can be tracked classically

</v-click>

<v-click>

<br />

-> on stabilizer states and Clifford gates, **fault tolerance** is (comparatively) cheap

</v-click>

</div>

<div class="absolute bottom-4 left-14">
<kbd> B. M. Terhal, Rev. Mod. Phys. <b>87</b>, 307 (2015) </kbd>
</div>

---
layout: default
title: Backup Magic 6 the price
---

<div class="neversink-orange-light-scheme ns-c-bind-scheme"> 

# &nbsp; Backup: Nonstabilizerness and the cost of quantumness
</div>

<div class="ml-3.5 mt-10 w-4/5">

Stabilizer states + Clifford gates: classically simulable    
-> **no quantum advantage**

<v-click>

<br />

Universality needs a **non-Clifford** resource (e.g. the $T$ gate)    
-> injected as **magic states**, made fault tolerant by costly *distillation*

</v-click>

<v-click>

<br />

-> **quantum magic** (nonstabilizerness): how far a state is from the stabilizer states

</v-click>

</div>

<div class="absolute bottom-4 left-14">
<kbd> S. Bravyi and A. Kitaev, PRA <b>71</b>, 022316 (2005) </kbd>
</div>
