**NOTE:** _Since the 1st of December 2015 Redback is officially in MOOSE's [repos](https://moosebuild.org). This will cause a bit of rearrangement on the way Redback is being developed, maintained and updated. For any issues you encounter do not hesitate to contact us._

***

Welcome to the wiki of Redback, an application developed to model multi-physics Rock mEchanics with
Dissipative feedBACKs in a tightly coupled manner.

The purpose of this wiki is to show some user-friendly documentation eventually... :-)  
Currently we have 
* the ongoing draft of Redback  [[LaTeX documentation|https://github.com/pou036/redback/blob/master/doc/theory/theory.pdf]] in the source code.
* the [RedbackDoxygen](automatic Doxygen-generated files)

Here are some other useful pages
* [GettingStarted](Getting started)
* [TimeStepper](TimeSteppers)
* How to deal with [Porosity](Porosity)
* New [Gmsh reader](Gmsh reader) : reading lower-dimensional elements
* (Partial) [RedbackBranches](List of Redback branches) to keep track of current developments
* A [list of things that need to be done](list of things that need to be done).
* [Setting up Atom](Setting up Atom)

We are working towards merging our code upstream:
* Passing [the preliminary tests](Passing moose_tests)

**References** 

See the [List of Publications](List of Publications)
The technical details of the code together with some state-of-the-art applications are summarised in the following publications:
* Poulet T. and E. Veveakis, 2016. A viscoplastic approach for pore collapse in saturated soft rocks using REDBACK: an open-source parallel simulator for Rock mEchanics with Dissipative feedBACKs, _Computers and Geotechnics_, accepted for publication on the 27th of December, 2015. (describing the mechanics of Redback)
* Poulet T., M. Paesold and E. Veveakis, 2016. Multiphysics modelling for fault mechanics using REDBACK: A parallel open–source simulator for tightly coupled problems, Submitted to _Rock Mechanics and Rock Engineering_ (describing the full multi physics approach)