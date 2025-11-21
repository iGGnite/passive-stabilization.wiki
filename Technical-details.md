### CubeSat Generation
The CubeSat's geometry is defined in the YAML files contained in the SatelliteGeometries folder, which already includes DefaultSat.yaml, which is automatically loaded if no other file is specified. The spacecraft (S/C) body is made up of ten Panel objects, which are generated in accordance with the specified geometry. They are created in the xy plane, and are then by use of a rotation matrix oriented in accordance with their position on the spacecraft. The first six panel objects constitute the body of the spacecraft, and the final four are the aft panels. The panels are numbered as such:
![Panel_numbering](https://github.com/user-attachments/assets/b6758f8b-6eba-4c08-874c-9bfed25bd644)



### Particle generation
Particles are generated in a plane normal to the incoming particles. The smaller we can make this plane, the better. For this reason, we calculate a 'geometric center', on which we will center the origin of the normal plane. We place it on the body x-axis, at the midpoint between the front plane and the furthest vertex on the rear panels, all along the x-axis. We then calculate the maximum distance of any vertex in the entire body to this point. This will define one dimension of the 'shadow plane'. The second dimension is the maximum distance of any given particle from the body longitudinal axis. Using these two parameters, a plane centered at the 'geometric center' can be rotated in any direction to contain the entire CubeSat body within its outline. The orientation of this plane is found by aligning the x-axis of the shadow plane as much as possible with the body frame x-axis. The generated setup is shown here:

![20251120-2124-06 2059052](https://github.com/user-attachments/assets/9f359309-04a8-400b-a1e5-7ea4ff5b5876)

In yellow is the CubeSat center of mass. In cyan is the plane in which impacting particles can be generated, and is normal to the velocity vector in black. The red vector is the shadow plane x vector, and is as close as possible to the body x vector. The green vector is normal to both the red and velocity vector (reproduced at the origin in blue), and defines the second direction along which particles can be generated. The particles generated are represented in purple:

![20251120-2136-39 9155902](https://github.com/user-attachments/assets/513304cb-d0cf-4c2f-9a2b-c604f74712e9)

This results in the following impacts:

<img width="516" height="551" alt="image" src="https://github.com/user-attachments/assets/a2163a1a-0504-48ec-b65f-7c0bf9769946" />

