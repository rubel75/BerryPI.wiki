Run non spin-polarized calculation with 6x6x4 k-mesh

`$ berrypi -k6:6:4`

Subsequent rerun of BerryPI in the same folder without changing k-mesh (skipping LAPW1)

`$ berrypi -l`

Spin-polarized calculation

`$ berrypi -s -k6:6:4`

Spin-polarized constrained calculation (up=dn, non-magnetic)

`$ berrypi --sp_c -k6:6:4`

Spin-polarized calculation with spin-orbit coupling

`$ berrypi -s -j -k6:6:4`

Spin-polarized calculation with an additional orbital potential (no need for -s option since it is implicitly assumed)

`$ berrypi -o -k6:6:4`

Compute Berry phase along a specific k-path given in the `case.klist` file. It is used to characterize Weyl-points. This option must be combined with (-b XX:YY) to specify the band range and (-j) to enable spin-orbit coupling.

`$ berrypi -j -w -b XX:YY`

Enable parallel calculation where it run `x lapw1 -p`, `x lapwso -p` and `x w2w -p` in parallel mode. It implies that you have `.machines` file prepared according to Wien2k documentation

`$ berrypi -p -k6:6:4`

Weyl point - calculation of Chern number using Wloop.in input file (spin-orbit coupling is implied)

`$ python ${WIENROOT}/SRC_BerryPI/BerryPI/WloopPHI.py Wloop.in [-s] [-o]`