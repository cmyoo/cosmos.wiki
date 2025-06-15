# COSMOS API DOCUMENTATION :: Overview

- COSMOS is an independent tool for numerical relativity simulations in the three dimensional box.

## File list

- Definition of classes, variables and functions

|name|description|
|:-|:-|
|ahf2d.h|Ahf2d class is defined for Apparent Horizon Finder.|
|cosmos.h|Fmv0, Fmv and Fmv1 classes are defined for physical variables in the three dimensional box.| 

- Implementation of functions defined in the class

|name|description|
|:-|:-|
|cosmos\_ahf.cpp|for Apparent Horizon Finder|
|cosmos\_boundary.cpp|for Boundary Conditions|
|cosmos\_bssn.cpp|for BSSN variables|
|cosmos.cpp|main file|
|cosmos\_fluid.cpp|for Fluid variables|
|cosmos\_fmr.cpp|for Fixed Mesh Refinement|
|cosmos\_initial.cpp|for Initial condition|
|cosmos\_ipol.cpp|for interpolation|
|cosmos\_output.cpp|for output|

- Makefile for compilling the code

|name|description|
|:-|:-|
|makefile| slightly dependent on computer you want to compile|


- Parameter files for the COSMOS simulation setup

|name|description|
|:-|:-|
|par\_ahf.d| for Apparent Horizon Finder|
|par\_fmr.d| for Fixed Mesh Refinement |
|par\_ini.d| for general setup |


## Inclusion of Standard Library

|Library name|
|:-|
|cmath|
|iostream|
|iomanip|
|fstream|
|cstdio|
|cstdlib|

## Global parameters

|name|value|description|
|:-|:-|:-|
|M_PI|3.14159265358979323846|Pi|
|M_E|2.71828182845904523536|Napier's number|


## Class List

|name|description|
|:-|:-|
|[Fmv0](COSMOS-API-FMV0)|Evolution Tools for Physical variables defined in the three dimensional box|
|[Fmv](COSMOS-API-FMV)|Controller for other Fixed Mesh Refinement levels|
|[Fmv1](COSMOS-API-FMV1)|Evolution Tools for variables in the refinement grid|
|[Ahf2d](COSMOS-API-AHF2D)|Tools to detect Apparent Horizon in the three dimensional box|


