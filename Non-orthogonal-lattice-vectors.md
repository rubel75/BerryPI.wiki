### GaAs (2-atom basis)
***

1. Creating a template structure file _l1.struct_

```
GaAs
F   LATTICE,NONEQUIV.ATOMS:  2
MODE OF CALC=RELA unit=bohr
 10.683093 10.683093 10.683093 90.000000 90.000000 90.000000
ATOM  -1: X=0.00000000 Y=0.00000000 Z=0.00000000
          MULT= 1          ISPLIT= 8
Ga         NPT=  781  R0=0.00005000 RMT=    2.0000   Z: 31.0
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -2: X=0.25100000 Y=0.25200000 Z=0.25300000
          MULT= 1          ISPLIT= 8
As         NPT=  781  R0=0.00005000 RMT=    2.0000   Z: 33.0
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
   1      NUMBER OF SYMMETRY OPERATIONS
 1 0 0 0.00000000
 0 1 0 0.00000000
 0 0 1 0.00000000
       1
```

We are intended to displace As and give the least symmetric coordinates (not just `1/4 1/4 1/4`). This will give us a maximum flexibility for editing them latter.

2. Initialize calculation

`init_lapw -b -vxc 5 -rkmax 7 -numk 800`

3. Edit the structure file _l1.struc_

Introduce a displacement of 0.001 fractional units along Z-axis

```
...
ATOM  -2: X=0.25000000 Y=0.25000000 Z=0.25100000
...
```

4. Initialized the electron density only

`x dstart`

Do not rerun `init_lapw` as it may realize a higher symmetry.

5. Run SCF sycle

`run_lapw`

6. Run BerryPI

`berrypi -k 6:6:6`