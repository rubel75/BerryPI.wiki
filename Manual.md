### EXECUTION:
***


Run non spin-polarized calculation with 6x6x4 k-mesh

`$ berrypi -k6:6:4`

Subsequent rerun of BerryPI in the same folder without changing k-mesh (skipping LAPW1)

`$ berrypi -l`

Spin-polarized calculation

`$ berrypi -s -k6:6:4`

Spin-polarized calculation with spin-orbit coupling

`$ berrypi -s -j -k6:6:4`

Spin-polarized calculation with an additional orbital potential (no need for -s option since it is implicitly assumed)

`$ berrypi -o -k6:6:4`