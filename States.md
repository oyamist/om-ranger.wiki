
### Selftest
During selftest, Wireling availability is verified:

* *LED white* All OK
* *LED red* TOF laser rangefinder unavailable or non-responsive
* *LED dark* LED unavailable or non-responsive

Selftest is triggered during power up or by pointing straight up.

  |  StartState | Transition&rarr; |  EndState |
  | ---- | ---- | ---- |
  | Off | Power | Selftest |  
  | Selftest | Point Up | Selftest |  
  | Selftest | Point Down | Calibrate |  
  | Selftest | Move | Sweep |  
  | Selftest | Range < Rmin | Idle |
  | Selftest | Horizontal and still | Idle |
 
### Calibration
To calibrate the virtual length of the wand:

1. point the wand straight up to initiate Selftest
1. point the wand straight down to calibrate. The wand will buzz periodically as it takes measurements.
1. continue pointing the wand straight down till the wand hums steadily to indicate that the new wand length has been set.

  |  StartState | Transition&rarr; |  EndState |
  | ---- | ---- | ---- |
  | Calibrate | Point Up | Selftest |  
  | Calibrate | Point Down | Calibrate |  
  | Calibrate | Move | Sweep |  
  | Calibrate | Range < Rmin | Idle |
  | Calibrate | Horizontal and still | Idle |
 
### Sweep
Move the wand periodically to switch to the Sweep state.
During the sweep state, the wand 
will vibrate when anything approaches within the wand's calibrated length.
The wand does not vibrate when objects are moving away.

  |  StartState | Transition&rarr; |  EndState |
  | ---- | ---- | ---- |
  | Sweep | Point Up | Selftest |  
  | Sweep | Move | Sweep |  
  | Sweep | Range < Rmin | Idle |
  | Sweep | Horizontal and still | Idle |
 
### Idle
To save power, put the wand in Idle mode. To do so, you can:

* place the wand on a horizontal surface and cover the tip
* put the wand in your pocket

  |  StartState | Transition&rarr; |  EndState |
  | ---- | ---- | ---- |
  | Idle | Point Up | Selftest |  
  | Idle | Move | Sweep |  
  | Idle | Range < Rmin | Idle |
  | Idle | Horizontal and still | Idle |

