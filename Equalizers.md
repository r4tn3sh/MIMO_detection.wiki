## Zero-forcing (ZF) equalizer
Directly calculates the inverse or pseudo-inverse of the channel matrix.

## Minimum Mean Square Error (MMSE) equalizer
<img src="https://latex.codecogs.com/gif.latex?(H^H&space;{C_z}^{-1}&space;H&space;&plus;&space;{C_x}^{-1})^{-1}&space;H^H" title="(H^H {C_z}^{-1} H + {C_x}^{-1})^{-1} H^H" />

Requires the following parameters
* Covariance matrix of input signal 'x' across Nt antennas
* Covariance matrix of noise signal 'z' across Nr antennas
* Channel estimate, H
