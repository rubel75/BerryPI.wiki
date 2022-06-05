In this tutorial, we calculate the chirality of a Weyl point in Te using `WIEN2K` density functional package. The entire procedure will be done by `WloopPHI` code. We construct a small loop in _k_ space (a Wilson loop) and translate the loop such that it forms a cylinder which encloses the Weyl point of interest. `WloopPHI` is a python code that calculates the Berry phase along each Wilson loop. For the calculation of Berry phase it uses the `BerryPI` code implemented in `WIEN2k`. More details about the method can be found in [arXiv:2008.08124 [cond-mat.mtrl-sci] (2020)](https://arxiv.org/abs/2008.08124). This tutorial demonstrates possibility of characterization of Weyl point with chirality greater than 1 as discussed in Tsirkin et al. Phys. Rev. B 96, 045102 (2017).

<img src="https://github.com/spichardo/BerryPI/raw/master/wiki/Te/structure.PNG" alt="Crystal structure of Te" width="400"/>

<img src="https://github.com/spichardo/BerryPI/raw/master/wiki/Te/BZ-k-path.PNG" alt="Brillouin zone (k path)" width="600"/>

<img src="https://github.com/spichardo/BerryPI/raw/master/wiki/Te/BZ-loop.PNG" alt="Brillouin zone (Wilson loop)" width="400"/>

<img src="https://github.com/spichardo/BerryPI/raw/master/wiki/Te/berry-phase.PNG" alt="Berry phase" width="400"/>