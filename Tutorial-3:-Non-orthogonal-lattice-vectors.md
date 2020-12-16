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
   However, we cannot use dPtot directly to calculate Z*. Here we deal with a situation where the electronic phase "jumps" by almost 2*pi (it is too much for such a small change in atomic positions) between two structures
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

9. The phase of 2*pi needs to be subtracted from first and second components and added to the third component
   ```
Berry phase (rad) [-pi ... +pi]    up+dn  [-3.010348e+00, -3.010348e+00,  3.056869e+00]
   ```
   to achieve a smooth change in the electronic phase. Thus our phase (PSI) correction vector is
   ```
PSIel_correction = [-2*pi, -2*pi,  pi]
   ```
   The associate electronic polarization correction is (for direction 1)
   ```
Pel(1) = e*PSIel_correction(1)/(2*pi)*R(1)/Omega 
       = 1.60218e-19*(-2pi)/2pi*norm([-1.625727e-16,  5.341546e+00,  5.341546e+00])/304.81128
       = -3.970638 C/bohr3 = 1.41794 C/m2
   ```
Compute the electronic phase difference (rad) between _GaAs1_ and _GaAs2_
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
 Here `(0^2 + 5.341546^2 + 5.341546^2)^0.5 = 7.5541` Bohr is the length of real space _primitive_ lattice vectors (_a_, _b_, and _c_ have the same length).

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