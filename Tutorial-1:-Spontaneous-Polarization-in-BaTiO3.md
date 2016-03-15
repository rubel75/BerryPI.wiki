### Spontaneous Polarization in BaTiO3

For the calculation of spontaneous polarization of BaTiO3 two reference structures has been chosen. One is tetragonal non-centrosymmetric (lambda1) where the atoms were moved from their equilibrium centrosymmetric positions in Z direction and another structure is a centrosymmetric structure.

1. We begin with the low symmetry structure lambda1 (non-centrosymmetric). The structure file is located in `../BerryPI/tutorials/tutorial1/lambda1`. The head of the file _lambda1.struct_ is shown below
  ```
BaTiO3min                                                                      
P                            4 99 P4mm                                         
             RELA                                                              
  7.547566  7.547566  7.626934 90.000000 90.000000 90.000000                   
ATOM  -1: X=0.00000000 Y=0.00000000 Z=0.00000000
          MULT= 1          ISPLIT=-2
Ba1        NPT=  781  R0=0.00001000 RMT=    2.5000   Z:  56.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -2: X=0.50000000 Y=0.50000000 Z=0.51517436
          MULT= 1          ISPLIT=-2
Ti1        NPT=  781  R0=0.00005000 RMT=    1.6400   Z:  22.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -3: X=0.50000000 Y=0.50000000 Z=0.97356131
          MULT= 1          ISPLIT=-2
O 1        NPT=  781  R0=0.00010000 RMT=    1.5400   Z:   8.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -4: X=0.50000000 Y=0.00000000 Z=0.48343742
          MULT= 2          ISPLIT= 8
      -4: X=0.00000000 Y=0.50000000 Z=0.48343742
O 2        NPT=  781  R0=0.00010000 RMT=    1.5400   Z:   8.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
   8      NUMBER OF SYMMETRY OPERATIONS
...
  ```
  Note Z-coordinates of atoms that deviate from "ideal" centrosymmetric positions.

2. Initialize calculation

 `init_lapw -b -vxc 13 -ecut -6 -numk 230`

 This should produce a k-mesh of 6x6x6.


3. Run SCF sycle

 `run_lapw`

 You are welcome to specify additional convergence criteria using `-ec` and `-cc` flags. However, the experience shows that the polarization calculations are not very demanding in terms of the convergence.


4. Run BerryPI

 `berrypi -k 6:6:6`

 Here we use the same k-mesh density as in the SCF calculation. It does not have to be that way. The density can be increased and tested for convergence. However, the experience shows that the polarization converges rapidly with increasing k-mesh.

 The results of the calculation are

  ```
  ...
  CALCULATION OF ELECTRONIC POLARIZATION
=======================================================================================
Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
Berry phase (rad) [-pi ... +pi]    sp(1)  [-3.149704e-11, -5.662171e-13,  1.526306e+00]
Berry phase (rad)                  up+dn  [-6.299408e-11, -1.132434e-12,  3.052611e+00]
Berry phase (rad) [-pi ... +pi]    up+dn  [-6.299408e-11, -1.132434e-12,  3.052611e+00]
Electronic polarization (C/m2)     sp(1)  [-9.964856e-12, -1.791366e-13,  4.879618e-01]
=======================================================================================

CALCULATION OF IONIC POLARIZATION
=======================================================================================
Elem.|  Fractional coord.  |  spin | Zion |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
                                          +------------ Ionic phase (rad) ------------+
Ba  (0.0000, 0.0000, 0.0000)  sp(1) 10.00 [ 0.000000e+00,  0.000000e+00,  0.000000e+00]
Ti  (0.5000, 0.5000, 0.5152)  sp(1) 12.00 [ 3.769911e+01,  3.769911e+01,  3.884323e+01]
 O  (0.5000, 0.5000, 0.9736)  sp(1)  6.00 [ 1.884956e+01,  1.884956e+01,  3.670240e+01]
 O  (0.5000, 0.0000, 0.4834)  sp(1)  6.00 [ 1.884956e+01,  0.000000e+00,  1.822516e+01]
 O  (0.0000, 0.5000, 0.4834)  sp(1)  6.00 [ 0.000000e+00,  1.884956e+01,  1.822516e+01]
---------------------------------------------------------------------------------------
Total ionic phase (rad)       sp(1)       [ 7.539822e+01,  7.539822e+01,  1.119960e+02]
Total ionic phase wrap. (rad) sp(1)       [ 0.000000e+00,  0.000000e+00, -1.101384e+00]
Ionic polarization (C/m2)     sp(1)       [ 0.000000e+00,  0.000000e+00, -1.760570e-01]
=======================================================================================

SUMMARY OF POLARIZATION CALCULATION
=======================================================================================
Value                           |  spin   |    dir(1)    |    dir(2)    |    dir(3)
---------------------------------------------------------------------------------------
Electronic polarization (C/m2)     sp(1)  [-9.964856e-12, -1.791366e-13,  4.879618e-01]
Ionic polarization (C/m2)          sp(1)  [ 0.000000e+00,  0.000000e+00, -1.760570e-01]
Tot. spin polariz.=Pion+Pel (C/m2) sp(1)  [-9.964856e-12, -1.791366e-13,  3.119048e-01]
---------------------------------------------------------------------------------------
TOTAL POLARIZATION (C/m2)          both   [-9.964856e-12, -1.791366e-13,  3.119048e-01]
=======================================================================================
  ...
  ``` 
 It is tempting to interpret the results as the presence of spontaneous polarization in Z-direction of the magnitude 0.31 C/m2. However this conclusion is premature at this point, since any observable polarization is a difference with respect to a reference structure (in our case, the centrosymmetric structure).


5. Next we proceed with the case lambda0 (centrosymmetric). The structure file is located in `../BerryPI/tutorials/tutorial1/lambda0`. The head of the file _lambda0.struct_ is shown below
  ```
BaTiO3min                                                                      
P                            4 99 P4mm                                         
             RELA                                                              
  7.547566  7.547566  7.626934 90.000000 90.000000 90.000000                   
ATOM  -1: X=0.00000000 Y=0.00000000 Z=0.00000000
          MULT= 1          ISPLIT=-2
Ba1        NPT=  781  R0=0.00001000 RMT=    2.5000   Z:  56.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -2: X=0.50000000 Y=0.50000000 Z=0.50000000
          MULT= 1          ISPLIT=-2
Ti1        NPT=  781  R0=0.00005000 RMT=    1.6400   Z:  22.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -3: X=0.50000000 Y=0.50000000 Z=0.00000000
          MULT= 1          ISPLIT=-2
O 1        NPT=  781  R0=0.00010000 RMT=    1.5400   Z:   8.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
ATOM  -4: X=0.50000000 Y=0.00000000 Z=0.50000000
          MULT= 2          ISPLIT= 8
      -4: X=0.00000000 Y=0.50000000 Z=0.50000000
O 2        NPT=  781  R0=0.00010000 RMT=    1.5400   Z:   8.00000              
LOCAL ROT MATRIX:    1.0000000 0.0000000 0.0000000
                     0.0000000 1.0000000 0.0000000
                     0.0000000 0.0000000 1.0000000
   8      NUMBER OF SYMMETRY OPERATIONS
...
  ```
 Note Z-coordinates of atoms that correspond to the centrosymmetric positions and the symmetry operations are identical (!) to the lambda1 case, in spite of a higher symmetry of the lambda0 structure. It is done intentionally to keep both calculations as identically as possible. If we let Wien2k realize the inversion symmetry, it will switch to the "real" mode and the electronic phase will disappear.

6. Now we need to perform polarization calculation for this structure. In order to preserve settings, the following commands are executed, presumably you are still located in `../BerryPI/tutorials/tutorial1/lambda1` directory 

 `cp * ../lambda0`  # Copy all files from lambda1 to lambda0 directory

 `cd ../lambda0`  # Change the current directory to lambda0

 `rm lambda1.struct`  # Remove the lambda1.struct file

 `rename_files lambda1 lambda0`  # Rename all lambda1.* files to lambda0.* files

 `x kgen`  # Restore original k-mesh taking into account the symmetry with 230 k-points (Shifted)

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