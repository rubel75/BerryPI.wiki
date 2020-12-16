### GaAs (2-atom basis)

Here we perform calculation of a Born effective charge in GaAs. When lattice angles are not 90 deg, a complication arises due to the real space lattice vectors (used to express ionic polarization) being non-collinear with reciprocal space lattice vectors (used to express electronic polarization). As a result, you cannot simply add ionic and electronic polarizations. One needs to go through an additional step of a coordinate transformation (linear algebra) as shown below.

1. Creating a template structure file _GaAs1.struct_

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
  It is the best to get the file from a repository [BerryPI/tutorials/tutorial3/GaAs1/GaAs1.struct](https://github.com/spichardo/BerryPI/blob/master/tutorials/tutorial3/GaAs1/GaAs1.struct) and modify `ATOM  -2: X=0.25100000 Y=0.25200000 Z=0.25300000`, since some spaces may not be correctly displayed above. We intend to displace As and give it the least symmetric displacement from ideal `1/4 1/4 1/4`. This will give us a maximum flexibility in the choice of a displacement vector later.

2. Initialize calculation

 `init_lapw -b -vxc 5 -rkmax 7 -numk 800`

3. Edit the structure file _GaAs1.struct_

 Introduce a displacement of +0.001 fractional units along Z-axis
  ```
  ...
  ATOM  -2: X=0.25000000 Y=0.25000000 Z=0.25100000
  ...
  ```
  Alternatively, you can get the file at [BerryPI/tutorials/tutorial3/GaAs1/GaAs1.struct](https://github.com/spichardo/BerryPI/blob/master/tutorials/tutorial3/GaAs1/GaAs1.struct)

4. Initialize the electron density only

 `x dstart`

 (!) Do not rerun `init_lapw` as it may realize a higher symmetry. The intention is to keep symmetry unchanged between subsequent runs.

5. Run SCF sycle

 `run_lapw`

6. Run BerryPI

 `berrypi -k 6:6:6`

 The results of the calculation are

  ```
CALCULATION OF ELECTRONIC POLARIZATION (primitive lattice coordinates)
=======================================================================================
Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
Berry phase (rad) [-pi ... +pi]    sp(1)  [-1.613155e+00, -1.613155e+00, -1.505167e+00]
Berry phase (rad)                  up+dn  [-3.226310e+00, -3.226310e+00, -3.010334e+00]
Berry phase (rad) [-pi ... +pi]    up+dn  [ 3.056875e+00,  3.056875e+00, -3.010334e+00]
Electronic polarization (C/m2)     sp(1)  [ 6.898534e-01,  6.898534e-01, -6.793503e-01]
=======================================================================================

The electronic polarization vector is presented in this coord. system:
   dir(1) = [-1.625727e-16,  5.341546e+00,  5.341546e+00] bohr
   dir(2) = [ 5.341546e+00,  0.000000e+00,  5.341546e+00] bohr
   dir(3) = [ 5.341546e+00,  5.341546e+00,  0.000000e+00] bohr
and will be transformed into Cartesian coordinates.

CALCULATION OF IONIC POLARIZATION (conventional lattice coordinates)
=======================================================================================
Elem.|  Fractional coord.  |  spin | Zion |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
                                        +------------ Ionic phase (rad) ------------+
Ga  (0.0000, 0.0000, 0.0000)  sp(1) 13.00 [ 0.000000e+00,  0.000000e+00,  0.000000e+00]
As  (0.2500, 0.2500, 0.2510)  sp(1) 15.00 [ 2.356194e+01,  2.356194e+01,  2.365619e+01]
---------------------------------------------------------------------------------------
Total ionic phase (rad)       sp(1)       [ 2.356194e+01,  2.356194e+01,  2.365619e+01]
Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.476549e+00]
Ionic polarization (C/m2)     sp(1)       [-5.013188e-01, -5.013188e-01, -4.712397e-01]
=======================================================================================

The ionic positions and associated polarization vector is presented in this coord. system:
   dir(1) = [ 1.068309e+01,  0.000000e+00,  0.000000e+00] bohr
   dir(2) = [ 0.000000e+00,  1.068309e+01,  0.000000e+00] bohr
   dir(3) = [ 0.000000e+00,  0.000000e+00,  1.068309e+01] bohr

SUMMARY OF POLARIZATION CALCULATION IN CARTESIAN COORDINATES
=======================================================================================
Value                           |  spin   |       X      |       Y      |       Z
---------------------------------------------------------------------------------------
Electronic polarization (C/m2)     sp(1)  [ 7.426816e-03,  7.426816e-03,  9.756000e-01]
Ionic polarization (C/m2)          sp(1)  [-5.013188e-01, -5.013188e-01, -4.712397e-01]
Tot. spin polariz.=Pion+Pel (C/m2) sp(1)  [-4.938920e-01, -4.938920e-01,  5.043603e-01]
---------------------------------------------------------------------------------------
TOTAL POLARIZATION (C/m2)          both   [-4.938920e-01, -4.938920e-01,  5.043603e-01]
=======================================================================================
  ``` 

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
CALCULATION OF ELECTRONIC POLARIZATION (primitive lattice coordinates)
=======================================================================================
Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
Berry phase (rad) [-pi ... +pi]    sp(1)  [-1.505174e+00, -1.505174e+00, -1.613158e+00]
Berry phase (rad)                  up+dn  [-3.010348e+00, -3.010348e+00, -3.226316e+00]
Berry phase (rad) [-pi ... +pi]    up+dn  [-3.010348e+00, -3.010348e+00,  3.056869e+00]
Electronic polarization (C/m2)     sp(1)  [-6.793535e-01, -6.793535e-01,  6.898520e-01]
=======================================================================================

The electronic polarization vector is presented in this coord. system:
   dir(1) = [-1.625727e-16,  5.341546e+00,  5.341546e+00] bohr
   dir(2) = [ 5.341546e+00,  0.000000e+00,  5.341546e+00] bohr
   dir(3) = [ 5.341546e+00,  5.341546e+00,  0.000000e+00] bohr
and will be transformed into Cartesian coordinates.

CALCULATION OF IONIC POLARIZATION (conventional lattice coordinates)
=======================================================================================
Elem.|  Fractional coord.  |  spin | Zion |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
                                        +------------ Ionic phase (rad) ------------+
Ga  (0.0000, 0.0000, 0.0000)  sp(1) 13.00 [ 0.000000e+00,  0.000000e+00,  0.000000e+00]
As  (0.2500, 0.2500, 0.2490)  sp(1) 15.00 [ 2.356194e+01,  2.356194e+01,  2.346770e+01]
---------------------------------------------------------------------------------------
Total ionic phase (rad)       sp(1)       [ 2.356194e+01,  2.356194e+01,  2.346770e+01]
Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.665044e+00]
Ionic polarization (C/m2)     sp(1)       [-5.013188e-01, -5.013188e-01, -5.313979e-01]
=======================================================================================

The ionic positions and associated polarization vector is presented in this coord. system:
   dir(1) = [ 1.068309e+01,  0.000000e+00,  0.000000e+00] bohr
   dir(2) = [ 0.000000e+00,  1.068309e+01,  0.000000e+00] bohr
   dir(3) = [ 0.000000e+00,  0.000000e+00,  1.068309e+01] bohr

SUMMARY OF POLARIZATION CALCULATION IN CARTESIAN COORDINATES
=======================================================================================
Value                           |  spin   |       X      |       Y      |       Z
---------------------------------------------------------------------------------------
Electronic polarization (C/m2)     sp(1)  [ 7.423557e-03,  7.423557e-03, -9.607510e-01]
Ionic polarization (C/m2)          sp(1)  [-5.013188e-01, -5.013188e-01, -5.313979e-01]
Tot. spin polariz.=Pion+Pel (C/m2) sp(1)  [-4.938953e-01, -4.938953e-01, -1.492149e+00]
---------------------------------------------------------------------------------------
TOTAL POLARIZATION (C/m2)          both   [-4.938953e-01, -4.938953e-01, -1.492149e+00]
=======================================================================================
   ```

8. Total polarization difference
  ```
dPtot = Ptot(GaAs1) - Ptot(GaAs2)
      = [-4.938920e-01, -4.938920e-01,  5.043603e-01]
       -[-4.938953e-01, -4.938953e-01, -1.492149e+00]
      = [ 3.3e-06,       3.3e-06,       1.9965093e+00] C/m2
  ```

  However, we cannot use `dPtot` directly to calculate `Z*`. Here we deal with a situation where the electronic phase "jumps" by almost 2*pi (it is too much for such a small change in atomic positions) between two structures

   ```
Berry phase (rad) [-pi ... +pi]    up+dn  [ 3.056875e+00,  3.056875e+00, -3.010334e+00]
Berry phase (rad) [-pi ... +pi]    up+dn  [-3.010348e+00, -3.010348e+00,  3.056869e+00]
   ```

   while the ionic phase changes "smoothly"

   ```
Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.476549e+00]
Total ionic phase wrap. (rad) sp(1)       [-1.570796e+00, -1.570796e+00, -1.665044e+00]
   ```

   It is an artefact related to 2*pi wrapping, and some manual correction is required.

9. The phase of 2*pi needs to be subtracted from first and second components and added to the third component of
  ```
Berry phase (rad) [-pi ... +pi]    up+dn  [ 3.056875e+00,  3.056875e+00, -3.010334e+00]
  ```
  to achieve a smooth change in the electronic phase. Thus our phase (PSI) correction vector is
  ```
PSIel_correction = [-2*pi, -2*pi,  pi]
  ```
  The associate electronic polarization correction is (for direction 1)
  ```
Pel_correction(1) = e*PSIel_correction(1)/(2*pi)*R(1)/Omega 
       = 1.60218e-19*(-2pi)/2pi*norm([-1.625727e-16,  5.341546e+00,  5.341546e+00])/304.81128
       = -3.970638 C/bohr3 = -1.41794035 C/m2
  ```
  Here `R(1)` is the _primitive_ lattice vector length in direction (1), `Omega` is the volume of the unit cell (can be found in `case.outputberry` file), and `e` is the elementary charge. The remaining components can be calculated in the same way
  ```
Pel_correction = [-1.41794035, -1.41794035,  1.41794035] C/m2
  ```
  Next we transform `Pel_correction` vector from primitive to Cartesian coordinates using the following octave script:
  ```octave
% Electronic polarization vector in the primitive coord. system
Pel = [-1.41794035  -1.41794035   1.41794035];
% Primitive lattice vectors
U = [-1.625727e-16,  5.341546e+00,  5.341546e+00
5.341546e+00,  0.000000e+00,  5.341546e+00
5.341546e+00,  5.341546e+00,  0.000000e+00];
% New coordinate system (Cartesian)
Upr = [1 0 0; 0 1 0; 0 0 1];
% renormalize unit vectors
for i = 1:3
    U(i,:) = U(i,:)/norm(U(i,:));
    Upr(i,:) = Upr(i,:)/norm(Upr(i,:));
end
% Vector Pel in the new (Cartesian) coord. system
disp('Pelcart =');
disp((Upr*(U'*Pel'))');
  ```
  The resultant vector in the **Cartesian** coordinate system is
  ```
Pel_correction = [0, 0,    -2.0052705] C/m2
  ```

10. The total polarization difference between two structures including 2*pi wrapping correction is
  ```
  dPtot = [3.3e-06, 3.3e-06, 1.9965093e+00]
        + [0, 0, -2.0052705]
        = [3.3e-06, 3.3e-06, -8.76115e-03] C/m2
  ```

11. Change in the position of As atom is
  ```
dr(j) = sum_j [du(i)*R_cov(i,j)]
  ```
  where `i,j = 1,2,3` are components of **conventional** lattice vectors. In WIEN2k all fractional coordinates are related to conventional (not primitive!) lattice vectors. For some (but not all!) lattices conventional and primitive lattices are the same. Here we find for the cubic lattice
  ```
dr = [0, 0, 0.251-0.249]*10.66309
   = [0, 0, 0.02137] bohr
   = [0, 0, 1.13065e-12] m
  ```
  Here 10.66309 bohr is the length of conventional lattice vectors (see output below CALCULATION OF IONIC POLARIZATION section).

  Note: If conventional lattice vectors are not aligned with Cartesian coordinates, `dr` needs to be additionally converted to Cartesian!

12. Finally, the effective charge is
  ```
Z*_As(3,3) = (Omega/e) * dPtot(3)/dr(3)
           = (304.81128*(5.29177e-11)^3/1.60217657e-19) * (-8.76115e-03)/1.13065e-12
             = -2.185
  ``` 
 Here the factor `(5.29177e-11)^3` accounts for the Bohr3 -> m3 units conversion.

 Obtained result is remarkably close the the value of Z* = -2.185 found in tutorial 2 using the supercell. The negative sign indicates a more electronegative element. Other components of the effective charge tensor _Z*(i,j)_ (_i,j=1,2,3_) can be found in a similar way. For this particular structure, the symmetry implies identical diagonal components _Z*(i,i)_ and almost zero off-diagonal components _Z*(i,j)_. Eventually, the effective charge tensor takes the form
  ```
          | -2.19  0     0    |
  Z*_As = |  0    -2.19  0    |
          |  0     0    -2.19 |
  ```

Note: completed using WIEN2k 19.2, BerryPI v. Dec 13 2020, Python 3.8.3, Numpy 1.19.1