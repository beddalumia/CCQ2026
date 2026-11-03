## Slides for my invited talk at the CCQ (Flatiron Institute)
[![Netlify Status](https://api.netlify.com/api/v1/badges/2a72f05c-0ab8-4c2f-9007-72fb2fe71459/deploy-status)](https://app.netlify.com/projects/ccq2026bellomia/deploys)

You can view the slides hosted at [netlify](https://ccq2026bellomia.netlify.app/), or...

To start the slide show locally:

- `pnpm install`
- `pnpm dev`
- visit <http://localhost:3030>

Edit the [slides.md](./slides.md) to see the changes.

Learn more about Slidev at the [documentation](https://sli.dev/).

----

### Local and quasilocal quantum resources in Hubbard systems

Assessing quantum resources is a crucial task for certifying the usefulness of a given platform for novel applications, such as quantum information processing, quantum sensing, quantum thermodynamics, etc.

The field has thus drawn intense attention over the last decades, with a wealth of results for pure quantum states and/or low-dimensional systems, where tensor network techniques can be optimally leveraged. 

For more general systems, naturally found in a mixed quantum state, the endeavor gets much harder and even the most basic questions can become intractable. In this space, quantum embedding approaches are well suited to address some of these issues, focusing on local and quasilocal open subsystems with no explicit treatment of their  environment.

I will review some recent developments I have contributed to in this direction, including the absence of local quantum magic [1] and local quantum correlations between electrons [2,3] in Hubbard systems, the role of operationally accessible two-site entanglement in Mott-Hubbard insulators and adjacent bad metals [4,5], the overdoping and overheating death of its spin-singlet component, with a tight relation to the closing of the spectral pseudogap [5,6].

[1] E. Zavatti, **G. Bellomia**, and M. Capone, Quantum magic of strongly correlated fermions − the Hubbard dimer, arXiv:2605.18494 (2026)

[2] **G. Bellomia**, A. Amaricci, and M. Capone, Local classical correlations between physical electrons in Hubbard systems, Phys. Rev. B 113, 155158 (2026)

[3] E. Zavatti, **G. Bellomia** et al., More is uncorrelated: Tuning the local correlations of SU(N) Fermi-Hubbard systems via controlled symmetry breaking, arXiv:2512.03689 (2025)   

[4] **G. Bellomia** et al., Quasilocal entanglement across the Mott-Hubbard transition, Phys. Rev. B 109, 115104 (2024)  

[5] **G. Bellomia** et al., Symmetry-resolved quasilocal entanglement as a key to Mott and pseudogap physics in plaquette CDMFT, arXiv:2610.34470 (2026)  

[6] F. Bippus, T. Chalopin, **G. Bellomia** et al., Emergence of spin entanglement with the pseudogap onset in the Fermi-Hubbard model, arXiv:2605.31240 (2026)