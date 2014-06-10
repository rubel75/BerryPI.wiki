Here we compute the polarization difference between wurtzite (W) and zinc-blende (ZB) structure of GaN. This polarization difference is responsible for the presence of a build-in electric field in heterostructures of group-III nitrides. The two structures (wurtzite and zinc-blende) are shown below.

![Wirtzite structure of GaN](https://github.com/spichardo/BerryPI/raw/master/wiki/GaN-W.PNG)![Wirtzite structure of GaN](https://github.com/spichardo/BerryPI/raw/master/wiki/GaN-ZB.PNG)

Our basic steps will include obtaining SCF electron density for these structures followed by calculation of polarization and their subsequent difference
```
Ps = P(ZB) - P(W)
```
Note: `Ps` is a property of the interface rather than GaN alone.

### Wurtzite GaN

Let's create a work directory _GaN-W_

1. Creating the structure file _GaN-W.struct_

  ```
  GaN 4 atoms
  H   LATTICE,NONEQUIV.ATOMS:  2186_P63mc
  MODE OF CALC=RELA unit=bohr
    5.963131  5.963131  9.722374 90.000000 90.000000120.000000
  ATOM  -1: X=0.33333333 Y=0.66666666 Z=0.50000000
            MULT= 2          ISPLIT= 4
        -1: X=0.66666667 Y=0.33333333 Z=0.00000000
  Ga1        NPT=  781  R0=0.00005000 RMT=    1.9300   Z: 31.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -2: X=0.33333333 Y=0.66666666 Z=0.87639300
            MULT= 2          ISPLIT= 4
        -2: X=0.66666667 Y=0.33333333 Z=0.37639300
  N 1        NPT=  781  R0=0.00010000 RMT=    1.5000   Z:  7.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
    12      NUMBER OF SYMMETRY OPERATIONS
   1 0 0 0.00000000
   0 1 0 0.00000000
   0 0 1 0.00000000
         1
  ...
  ```
  It is the best to get the file from a repository [BerryPI/tutorials/tutorial4/GaN-W/GaN-W.struct](https://github.com/spichardo/BerryPI/blob/master/tutorials/tutorial4/GaN-W/GaN-W.struct). Here the lattice parameters as well as atomic positions are fully optimized.

2. Initialize calculation

 `init_lapw -b -vxc 5 -rkmax 7 -numk 300`

 Here we opt for LDA exchange-correlation functional and the resultant `8x8x4` k-mesh, which is dense enough for the purpose of this calculations.

3. Run SCF calculation

 `run_lapw`

 It might be a good idea to speed up the process by getting more cores involved `export OMP_NUM_THREADS=4`

4. Run BerryPI

 `berrypi -k 8:8:8`

 The results of the calculation are

  ```
  ...
  SUMMARY OF POLARIZATION CALCULATION
  =======================================================================================
  Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
  ---------------------------------------------------------------------------------------
  Electronic polarization (C/m2)     sp(1)  [ 2.223396e-10,  1.205149e-07, -5.612307e-02]
  Ionic polarization (C/m2)          sp(1)  [ 1.750356e-10, -2.049427e-07, -4.386009e-01]
  Tot. spin polariz.=Pion+Pel (C/m2) sp(1)  [ 3.973752e-10, -8.442784e-08, -4.947239e-01]
  ---------------------------------------------------------------------------------------
  TOTAL POLARIZATION (C/m2)          both   [ 3.973752e-10, -8.442784e-08, -4.947239e-01]
  =======================================================================================
  ...
  ``` 
 As we can see the polarization (-0.4947 C/m2) is non-zero only along Z-axis, which corresponds to [0001] direction.


### Zinc-blende GaN

Now we can switch to another work directory _GaN-ZB_

1. Creating the structure file _GaN-ZB.struct_

  ```
  GaN cubic
  H   LATTICE,NONEQUIV.ATOMS:  6156_P3m1
  MODE OF CALC=RELA unit=bohr
    5.963131  5.963131 14.606628 90.000000 90.000000120.000000
  ATOM  -1: X=0.00000000 Y=0.00000000 Z=0.00000000
            MULT= 1          ISPLIT= 4
  Ga1        NPT=  781  R0=0.00005000 RMT=    1.9300   Z: 31.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -2: X=0.00000000 Y=0.00000000 Z=0.25000000
            MULT= 1          ISPLIT= 4
  N 1        NPT=  781  R0=0.00010000 RMT=    1.5000   Z:  7.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -3: X=0.33333333 Y=0.66666667 Z=0.33333333
            MULT= 1          ISPLIT= 4
  Ga2        NPT=  781  R0=0.00005000 RMT=    1.9300   Z: 31.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -4: X=0.33333333 Y=0.66666667 Z=0.58333333
            MULT= 1          ISPLIT= 4
  N 2        NPT=  781  R0=0.00010000 RMT=    1.5000   Z:  7.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -5: X=0.66666667 Y=0.33333333 Z=0.66666667
            MULT= 1          ISPLIT= 4
  Ga3        NPT=  781  R0=0.00005000 RMT=    1.9300   Z: 31.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
  ATOM  -6: X=0.66666667 Y=0.33333333 Z=0.91666667
            MULT= 1          ISPLIT= 4
  N 3        NPT=  781  R0=0.00010000 RMT=    1.5000   Z:  7.0
  LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                       0.0000000 1.0000000 0.0000000
                       0.0000000 0.0000000 1.0000000
     6      NUMBER OF SYMMETRY OPERATIONS
   1 0 0 0.00000000
   0 1 0 0.00000000
   0 0 1 0.00000000
         1
  ...
  ```
  It is the best to get the file from a repository [BerryPI/tutorials/tutorial4/GaN-ZB/GaN-ZB.struct](https://github.com/spichardo/BerryPI/blob/master/tutorials/tutorial4/GaN-ZB/GaN-ZB.struct). The structure has 6 atoms vs 4 atoms for the wurtzite structure. Here the lattice parameter _a = b = 5.963131_ Bohr is the same as for the wurtzite structure above (otherwise how do we imagine the heterointerface), however we cannot use the same _c_, even resealed. The ideal zinc-blende _c = a*sqrt(6) = 14.606628_ Bohr. Next steps are identical to the wirtzite case.

2. Initialize calculation

 `init_lapw -b -vxc 5 -rkmax 7 -numk 200`

 Here we opt for 200 k-points that results in `8x8x2` k-mesh. This is a consequence of smaller Brillouin zone for the ZB structure in comparison to W structure.

3. Run SCF calculation

 `run_lapw`

4. Run BerryPI

 `berrypi -k 8:8:8`

 Here we keep k-mesh used for the Berry phase integration identical to the wurtzite case. The results of the calculation are

  ```
  ...
  SUMMARY OF POLARIZATION CALCULATION
  =======================================================================================
  Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
  ---------------------------------------------------------------------------------------
  Electronic polarization (C/m2)     sp(1)  [-1.219101e-03,  1.219101e-03, -1.727041e-04]
  Ionic polarization (C/m2)          sp(1)  [ 1.165061e-10,  1.165088e-10, -4.644818e-01]
  Tot. spin polariz.=Pion+Pel (C/m2) sp(1)  [-1.219101e-03,  1.219101e-03, -4.646545e-01]
  ---------------------------------------------------------------------------------------
  TOTAL POLARIZATION (C/m2)          both   [-1.219101e-03,  1.219101e-03, -4.646545e-01]
  ======================================================================================= 
  ...
  ``` 
 This result can be quote puzzling, since we would expect the polarization to vanish in the ZB structure for symmetry reasons. As we can see the polarization is non-zero only along Z-axis, which corresponds to [0001] direction.

7. Perform a similar run for the displacement of As by -0.001 along the Z-axis
 * Copy case: `cp -r ../GaAs1 ../GaAs2; cd ../GaAs2`
 * Rename files: `rename_files GaAs1 GaAs2`
 * Edit structure file _GaAs2.struct_:

   ```
   ...
   ATOM  -2: X=0.25000000 Y=0.25000000 Z=0.24900000
   ...
   ```
   Alternatively, you can get the file at [BerryPI/tutorials/tutorial3/GaAs2/GaAs2.struct](https://github.com/spichardo/BerryPI/blob/master/tutorials/tutorial3/GaAs2/GaAs2.struct)
 * Restore k-mesh: `x kgen` with 800 points (shifted)
 * Reinitialize the electron density: `x dstart`
 * Run SCF cycle: `rm *scf; rm *broy*; run_lapw`
 * Run BerryPI: `berrypi -k 6:6:6`
 * Results of the calculation are

    ```
    ...
    CALCULATION OF ELECTRONIC POLARIZATION
    =======================================================================================
    Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
    ---------------------------------------------------------------------------------------
    Berry phase (rad) [-pi ... +pi]    sp(1)  [-1.503013e+00, -1.503013e+00, -1.611008e+00]
    Berry phase (rad)                  up+dn  [-3.006026e+00, -3.006026e+00, -3.222016e+00]
    Berry phase (rad) [-pi ... +pi]    up+dn  [-3.006026e+00, -3.006026e+00,  3.061169e+00]
    Electronic polarization (C/m2)     sp(1)  [-9.593715e-01, -9.593715e-01,  9.769706e-01]
    =======================================================================================

    CALCULATION OF IONIC POLARIZATION
    =======================================================================================
    Elem.|  Fractional coord.  |  spin |valence|    dir(1)    |    dir(2)    |    dir(3)
    ---------------------------------------------------------------------------------------
                                              +------------ Ionic phase (rad) ------------+
    Ga  (0.0000, 0.0000, 0.0000)  sp(1) 13.00 [ 0.000000e+00,  0.000000e+00,  0.000000e+00]
    As  (0.2500, 0.2500, 0.2490)  sp(1) 15.00 [ 2.356194e+01,  2.356194e+01,  2.346770e+01]
    ---------------------------------------------------------------------------------------
    Total ionic phase (rad)       sp(1)       [ 2.356194e+01,  2.356194e+01,  2.346770e+01]
    Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.665044e+00]
    Ionic polarization (C/m2)     sp(1)       [-5.013188e-01, -5.013188e-01, -5.313979e-01]
    =======================================================================================
    ...
    ```
   Here we deal with a situation where the electronic phase is computed for the **primitive** lattice vectors, whereas the ionic phase is computed for the **conventional** lattice. This situation is not _yet_ properly handled by BerryPI. Some manual work is required.

8. Compute the electronic phase difference (rad) between _GaAs1_ and _GaAs2_
  ```
  dPsi_el = [-3.222001e+00, -3.222001e+00, -3.006064e+00] -
            [-3.006026e+00, -3.006026e+00, -3.222016e+00]
          = [-0.21598,  -0.21598,   0.21595]
  ```
 Here it is preferable to deal with unwrapped phases because of the phase transitions through -pi.

9. Transform electronic phase into electronic polarization
  ```
  dPel(j) = e*dPsi_el(j)*R(j)/(Omega*2pi)
  ``` 
 here _e_ is the elementary charge, _dPsi_el(j)_ is the electronic phase difference for direction _j_, _R(j)_ is the corresponding real-space lattice vector length, _Omega_ is the primitive cell volume.

 For the primitive lattice vectors (Bohr):
  ```
  [oleg@feynman GaAs2]$ less GaAs2.outputkgen
   ortho=  T
    R1 =   0.000000  5.341546  5.341546
    R2 =   5.341546  0.000000  5.341546
    R3 =   5.341546  5.341546  0.000000
  ...
  ```

 For the volume (Bohr^3):
  ```
  [oleg@feynman GaAs2]$ grep :VOL *scf
  :VOL  : UNIT CELL VOLUME =     304.81128
  ...
  ```

 So we have the result for polarization difference in the **primitive** coordinates
  ```
  dPel = 1.60217657e-19/(304.81128*2*pi)*7.5541*[-0.21598,  -0.21598,   0.21595]
       = [-1.3649e-22  -1.3649e-22   1.3647e-22] (C/Bohr^2)
       = [-0.048741  -0.048741   0.048734] (C/m^2)
  ```

10. Convert the _dPel_ vector from primitive to **conventional** lattice coordinates using the following octave script:
  ```octave
  % Electronic polarization vector in the primitive coord. system
  Pel = [-0.048741  -0.048741   0.048734];
  %
  % Primitive lattice vectors
  u1 = [0.000000  5.341546  5.341546];
  u2 = [5.341546  0.000000  5.341546];
  u3 = [5.341546  5.341546  0.000000];
  %
  % New coordinate system (cartesian)
  u1pr = [1 0 0];
  u2pr = [0 1 0];
  u3pr = [0 0 1];
  %
  % renormalize unit vectors
  u1 = u1/sqrt(dot(u1,u1));
  u2 = u2/sqrt(dot(u2,u2));
  u3 = u3/sqrt(dot(u3,u3));
  u1pr = u1pr/sqrt(dot(u1pr,u1pr));
  u2pr = u2pr/sqrt(dot(u2pr,u2pr));
  u3pr = u3pr/sqrt(dot(u3pr,u3pr));
  %
  % Vector Pel in the new coord. system
  Pelpr = zeros(size(Pel));
  Pelpr(1) = Pel(1)*dot(u1pr,u1) + Pel(2)*dot(u1pr,u2) + Pel(3)*dot(u1pr,u3);
  Pelpr(2) = Pel(1)*dot(u2pr,u1) + Pel(2)*dot(u2pr,u2) + Pel(3)*dot(u2pr,u3);
  Pelpr(3) = Pel(1)*dot(u3pr,u1) + Pel(2)*dot(u3pr,u2) + Pel(3)*dot(u3pr,u3);
  disp('Pelpr ='), disp(Pelpr), disp('(units are the same as for Pel)');
  ```

 The resultant vector in the **conventional** (Cartesian) coordinate system is
  ```
  dPel' = [-4.9497e-06,  -4.9497e-06,  -6.8930e-02] (C/m^2)
  ```
 No surprise that Z-component of the electronic polarization dominates.

12. Compute the ionic polarization component.
  ```
  dPion' = [-5.013188e-01, -5.013188e-01, -4.712397e-01] -
           [-5.013188e-01, -5.013188e-01, -5.313979e-01]
         = [0.000000,   0.000000,   0.060158] (C/m^2)
  ```
 This polarization is already given in the conventional coordinate system.

13. Finally the polarization difference and the effective charge
  ```
  dP' = dPel' + dPion'
      = [-4.9497e-06,  -4.9497e-06,  -6.8930e-02] +
        [   0.000000,     0.000000,     0.060158]
      = [-4.9497e-06,  -4.9497e-06,  -8.7720e-03] (C/m^2)

  Z*_As(3,3) = (Omega/e) * dP'(3)/dr(3)
             = (304.81128/1.60217657e-19) * (-8.7720e-03)/((0.251-0.249)*10.683093)*(0.529177e-10)^2
             = -2.1872

  Z*_As(1,3) = (Omega/e) * dP'(1)/dr(3)
             = (304.81128/1.60217657e-19) * (-4.9497e-06)/((0.251-0.249)*10.683093)*(0.529177e-10)^2
             = -0.0012
  ``` 
 Here the factor _(0.529177e-10)^2_ accounts for the Bohr -> m units conversion.

 Obtained result is remarkably close the the value of Z* = -2.185 found in tutorial 2 using the supercell. The negative sign indicates a more electronegative element. Other components of the effective charge tensor _Z*(i,j)_ (_i,j=1,2,3_) can be found in a similar way. For this particular structure, the symmetry implies identical diagonal components _Z*(i,i)_ and almost zero off-diagonal components _Z*(i,j)_. Eventually, the effective charge tensor takes the form
  ```
          | -2.19  0     0    |
  Z*_As = |  0    -2.19  0    |
          |  0     0    -2.19 |
  ```

Note: completed using WIEN2k 13.1, WIEN2WANNIER 1.0-beta2, BerryPI 1.2, Python 2.7.4, Numpy 1.6.2