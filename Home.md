# How to use

Go to user directory

`cd user`

If you already have your final trees, you can just load the shared library.
The example code is available

(C++) `root -l example.C`

(Python) `python -i example.py`

This example code creates the shared library out of functionmacro.C 


- if you already have final trees 
-- You can load the shared library of functionmacro.C. The example code is avalable for both C++ and python

> python
python example.py


This will show you the example in python:
> python example.py

This will show you the example in C++:
> root -l example.C






> python shelf.py (will create Python shelve object, which stores tan(beta) vs Yukawa couplings from Stefan's file, locating in the producer/data directory) 
-> The resulting shelve object is already uploaded to the git (Yukawa_A.db) and not necessary to redo this step, unless we want to do the heavy Higgs (H) case

> python ReweightingTool.py
-> Produce reweighting file with the settings in config.ini (which should be easy to understand)
-> Compare the PY8 and MSSM distribution and derive the weight (MSSM/PY8 ratio) as a function of Higgs pT
-> Fit the ratio with 6th order polinominal
-> This will create Reweight.root in the user directory