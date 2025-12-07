!NOT YET UPDATED TO 6DOF!
Welcome to the Passive Attitude Stabilization Wiki! This software is meant to help assess if, to what degree, and under which circumstances, a CubeSat is able to stay or become stable when deployed in Low Earth Orbit (LEO). Secondarily, we wonder: how can the panels be used to influence orbital parameters? (for use in relative manoeuvring with multiple similar spacecraft). 

The current structure of the software can be found on the [Software Structure](https://github.com/iGGnite/passive-stabilization/wiki/Software-Structure) page. Some details on technical implementation are discussed on the [Technical Details](https://github.com/iGGnite/passive-stabilization/wiki/Technical-details) page. For a guide on how to set up the software, please consult the [Minimal Working Example](https://github.com/iGGnite/passive-stabilization/wiki/Minimal-working-example) page. Below are some preliminary results after the latest adjustments. The cubesat geometry was initialised with the parameters specified in the Default config. The initial attitude was initialised at -20 degrees of yaw at t=0, with a body rate of 0.001 deg/s yaw rate.

![20251120-2102-35 6764244](https://github.com/user-attachments/assets/f2dde826-14e8-47cb-9162-81b90196dc49)

Here the attitude develops over time as:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/3c6b5c3d-1603-4117-b730-e933bf8e32ef" />

The registered instantaneous torque, for 1000 particles per timestep, is as follows:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/0e20a838-33f2-4419-95df-7dac8e6e338b" />

Note here the reason why I need to experiment with the number of particles per timestep. Since only about 20-30% of generated particles result in an impact, the generated torque between timesteps can vary noticeably. Hence the 'noisy' measurements.
