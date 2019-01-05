Welcome to the Flneur wiki!

Flneur creates an interactive triangle for displaying the distance between points in a set.

More technically Flneur allows to display the weight between each points in a non-directed graph (it assumes the weight is the same in any direction). It will be possible to use of Turf.js and OpenStreetMap for the routing and display but the component is completely agnostic. It does not care about the coordinates and is not able to calculate the distance, it expects to receive already the set with the information to display.

It will allow to use any of three ways for interaction:
* Observables
* Callbacks
* Events

```
 ___ ___
|_B_|___|___
|_C_|___|___|___
|_D_|___|___|___|___
|_E_|___|___|___|___|
|___|_A_|_B_|_C_|_D_|

```