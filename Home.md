# Welcome to the SIMPLB wiki!

## Intro
SIMPLB is a simple, accurate, and object-oriented lattice Boltzmann code for researchers. Generally, simplicity is prefered over performance. Therefore, new idea's can be implemented easily. The core of the code is kept easy-to-understand, brief, and accurate. I validate each part and upload them. The current focus is on multiphase pseudopotential (Shan-Chen) lattice Boltzmann. However, it is open for any development. 

### Contribution 
Even addition of a function is highly appreciated and your name will be on this page. 

### Progress and Goals
The current goals are:

* Namespace (or Struct) _D2Q9_ lattice -----done!
* _Node _class -----done!
* Bounce-Back via _mirror_ function in Node() class ----- done!
* _Subdomain _class -----done!
* Serial D2Q9 _stream_ -----done!
* BGK collision -----done!
* MPI-Parallel D2Q9 stream ----- testing!
* Node-Collision connection -----
* BGK collision + Force -----
* Running Serial Poiseuille flow -----
* Running Parallel Poiseuille flow -----
* Adding Shan-Chen model (single-phase) -----
* Adding Multipseudopotential Scheme -----
* Adding Zou-He Velocity boundary condition -----
