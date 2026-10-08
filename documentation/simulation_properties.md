# Simulation Properties

This document contains key properties and configurations of the OpenFOAM simulation case.

## Mesh Statistics
The mesh metrics are extracted from [constant/polyMesh/owner](../constant/polyMesh/owner):

| Metric                                | Count     |
|---------------------------------------|-----------|
| **Cells (`nCells`)**                  | 948,954   |
| **Points (`nPoints`)**                | 5,525,529 |
| **Faces (`nFaces`)**                  | 6,484,073 |
| **Internal Faces (`nInternalFaces`)** | 6,377,450 |

## Solver & Physical Modeling
The simulation setup is configured as follows:

* **Solver Application**: `pimpleFoam`
  * In OpenFOAM version 11, this is executed via `foamRun` using the `incompressibleFluid` solver module.
  * Configured in [system/controlDict](../system/controlDict#L17).
* **Simulation Type**: `LES` (Large Eddy Simulation)
  * Configured in [constant/momentumTransport](../constant/momentumTransport#L17).
* **LES Model**: `SpalartAllmarasDDES` (Delayed Detached Eddy Simulation)
  * Configured in [constant/momentumTransport](../constant/momentumTransport#L21).
