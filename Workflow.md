The purpose of this section is to explain internal workflow of BerryPI. Details of the workflow depend on options selected when running BerryPI.

* Simplest case, 4x4x4 k mesh, no spin-polarization, no SOC, etc.

```
berrypi -k4:4:4
|
Checking prerequisite files
(case.struct, case.inc)
```

  Files created: `case.outputberry`