!NOT YET UPDATED TO 6DOF!
Welcome to the Passive Attitude Stabilization Wiki! This software is meant to help assess if, to what degree, and under which circumstances, a CubeSat is able to stay or become stable when deployed in Low Earth Orbit (LEO). Secondarily, we wonder: how can the panels be used to influence orbital parameters? (for use in relative manoeuvring with multiple similar spacecraft). 

The current structure of the software can be found on the [Software Structure](https://github.com/iGGnite/passive-stabilization/wiki/Software-Structure) page. Some details on technical implementation are discussed on the [Technical Details](https://github.com/iGGnite/passive-stabilization/wiki/Technical-details) page. For a guide on how to set up the software, please consult the [Minimal Working Example](https://github.com/iGGnite/passive-stabilization/wiki/Minimal-working-example) page. Below are some preliminary results after the latest adjustments. The cubesat geometry was initialised with the parameters specified in the Default config. An orbit was generated at an altitude of 500km, with an inclination of 40 degrees. From this, a Local-Vertical Local-Horizontal (LVLH) frame is constructed, where the initial attitude is defined. This initial attitude is set to [0, 0, 0] roll, pitch, yaw (i.e. pointing along the velocity vector).

The vehicle orbit is visualised for 1000 seconds.

![20251208-2016-49 7827278](https://github.com/user-attachments/assets/2ed6ead6-566f-4127-a17c-5899f808975e)

And the attitude develops in the inertial frame with 

![20251208-2031-26 1127871](https://github.com/user-attachments/assets/c16eab30-57e9-43f7-a481-6707d1785df8)

This exhibits near-zero dynamics, which can be largely attributed to the very low density of encountered particles.

The registered instantaneous torque, for 300 particles per timestep, is as follows:

<img width="1017" height="642" alt="image" src="https://github.com/user-attachments/assets/8d6637ec-e831-4d16-9b2f-2e18edc0b9a5" />

Note here the need to experiment with the number of particles per timestep.

<img width="786" height="593" alt="image" src="https://github.com/user-attachments/assets/ab2b7884-8b92-4a49-b179-ce14dbcc73c7" />

Since only about 20-30% of generated particles result in an impact, the generated torque between timesteps can vary noticeably. Hence the 'noisy' torque, where a smooth curve is realistic.
