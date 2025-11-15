Welcome to the Passive Attitude Stabilization Wiki! This software is meant to help assess if, to what degree, and under which circumstances, a CubeSat is able to stay or become stable when deployed in Earth orbit. Secondarily, we wonder: how can the panels be used to influence orbital parameters? (for use in relative manoeuvring with multiple similar spacecraft). The current structure of the software can be found on the "[Software Structure](https://github.com/iGGnite/passive-stabilization/wiki/Software-Structure)" page.

These are some preliminary results after the latest adjustments. The cubesat geometry was initialised with the parameters specified in the Default config. The initial attitude, to push the dynamics, was initialised at 170 degrees of yaw at t=0.
![20251115-1811-58 7924579](https://github.com/user-attachments/assets/fc7dcfb5-510d-49b3-abcd-9826c1dfb1f2)

The corresponding body rotation rates
<img width="713" height="562" alt="image" src="https://github.com/user-attachments/assets/5e8b6f53-d90c-46af-aaf0-0eacb0dda867" />

And the instantaneous angular momentum over time
<img width="735" height="536" alt="image" src="https://github.com/user-attachments/assets/bf39acd4-f5d3-4817-b2c2-e90401524be9" />

Development remains ongoing.