The purpose of this section is to explain internal workflow of BerryPI. Details of the workflow depend on options selected when running BerryPI.

* Simplest case, 4x4x4 k mesh, no spin-polarization, no SOC, etc.

```
berrypi -k4:4:4
|
Checking prerequisite files
(case.struct, case.inc)
|
cp case.struct to case.ksym
|
echo "0 4 4 4 0" | x kgen -fbz
(generate non-shifted k mesh on the whole Brillouin zone)
|
cp case.klist case.klist_w90
|
x lapw1
(get wavefunctions)
|
x lapw2 -fermi
(get occupancy for bands)
|
read case.scf2 file
(determine the range of occupied bands [1, XX] unless specified as -b1:XX as a berrypi option)
|
write_inwf -mode MMN -bands 1 XX
(generate case.inwf)
|
BerryPI/win2nnkp.py case
(generate case.nnkp)
|
```

  Files created: `case.outputberry`