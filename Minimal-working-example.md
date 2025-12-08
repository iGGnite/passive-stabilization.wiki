!OUTDATED for 6DOF! Update soon 

The current code comes in two main files: spacecraft_body.py and simulation.py. The PassiveStabilization object is initialised with `sim = PassiveStabilization()`, which automatically loads the DefaultSimulator.yaml file in the SimulatorConfigs directory, if no other name is specified. If you wish to make your own YAML file, I suggest making a copy. To choose it, only pass the name of the file, without the file extension, to the initialisation of the simulator object, like so: `sim = PassiveStabilization("MySimConfig")`, for a config named MySimConfig.yaml.

The Satellite object is initialised with the `sim.create_cubesat()` command. NB: the Satellite object thus belongs to the PassiveStabilization object. The same logic regarding custom config files applies here. The simulation is started using `state, particle_count = sim.run_simulation()`, where possible arguments are useful for debugging purposes. The state output is a numpy array, the first column of which is the timestamp, 1:5 are the quaternion elements (with q0 the scalar term), 5:8 the body rates, 8:11 the instantaneous torque ($$M$$), and 11:14 the kinematic term in [Euler's equations for rigid body dynamics](https://en.wikipedia.org/wiki/Euler's_equations_(rigid_body_dynamics)) ($$-\omega \times(I\omega)$$):

$$\dot\omega = I^{-1}\left(M - \omega \times(I\omega)\right)$$

To install dependencies please run `pip install -r requirements.txt` in your terminal.
An example file is given here:

```
from processing import *
from simulation import *
import matplotlib.pyplot as plt

# Create simulation and CubeSat
sim = PassiveStabilization()
sim.create_cubesat()
CubeSat = sim.sat
state, particle_count = sim.run_simulation(False)

# Processing
animate_rotations(CubeSat,state)
plot_angular_rate(state)
plt.show()
plot_attitude(state,False)
plt.show()
plot_attitude(state,True)
plt.show()
plot_angular_momentum(CubeSat.get_inertia(),state)
plot_torque(state)
plt.show()
plot_impacts(particle_count)

```