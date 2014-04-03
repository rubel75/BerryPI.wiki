### GaAs (2-atom basis)
***

#. Creating a template structure file _l1.struct_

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

Introduce a displacement of +0.001 fractional units along Z-axis

```
...
ATOM  -2: X=0.25000000 Y=0.25000000 Z=0.25100000
...
```

4. Initialized the electron density only

`x dstart`

Do not rerun `init_lapw` as it may realize a higher symmetry. The intention is to keep symmetry unchanged between subsequent runs.

5. Run SCF sycle

`run_lapw`

6. Run BerryPI

`berrypi -k 6:6:6`

The results of the calculation are

```
...
CALCULATION OF ELECTRONIC POLARIZATION
=======================================================================================
Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
Berry phase (rad) [-pi ... +pi]    sp(1)  [-1.611000e+00, -1.611000e+00, -1.503032e+00]
Berry phase (rad)                  up+dn  [-3.222001e+00, -3.222001e+00, -3.006064e+00]
Berry phase (rad) [-pi ... +pi]    up+dn  [ 3.061185e+00,  3.061185e+00, -3.006064e+00]
Electronic polarization (C/m2)     sp(1)  [ 9.769755e-01,  9.769755e-01, -9.593836e-01]
=======================================================================================

CALCULATION OF IONIC POLARIZATION
=======================================================================================
Elem.|  Fractional coord.  |  spin |valence|    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
                                          +------------ Ionic phase (rad) ------------+
Ga  (0.0000, 0.0000, 0.0000)  sp(1) 13.00 [ 0.000000e+00,  0.000000e+00,  0.000000e+00]
As  (0.2500, 0.2500, 0.2510)  sp(1) 15.00 [ 2.356194e+01,  2.356194e+01,  2.365619e+01]
---------------------------------------------------------------------------------------
Total ionic phase (rad)       sp(1)       [ 2.356194e+01,  2.356194e+01,  2.365619e+01]
Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.476549e+00]
Ionic polarization (C/m2)     sp(1)       [-5.013188e-01, -5.013188e-01, -4.712397e-01]
=======================================================================================
...
```

7. Perform a similar run for the displacement of As by -0.001 along the Z-axis

Copy case: `cp -r ../l1 ../l2; cd ../l2`

Rename files: `rename_files l1 l2`

Edit structure file _l2.struct_:

```
...
ATOM  -2: X=0.25000000 Y=0.25000000 Z=0.24900000
...
```

Restore k-mesh: `x kgen` with 800 points (shifted)

Reinitialize the electron density: `x dstart`

Run SCF cycle: `rm *scf; rm *broy*; run_lapw`