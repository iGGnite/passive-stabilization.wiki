The current code comes in two main files: spacecraft_body.py and simulation.py. All one needs to start is something like\
`sim = PassiveStabilization()`\
`sim.create_cubesat()`\
`state = sim.run_simulation()`\
The PassiveStabilization object is initialised with `sim = PassiveStabilization()`, which automatically loads the DefaultSimulator.yaml file in the SimulatorConfigs directory, if no other name is specified. If you wish to make your own YAML file, I suggest making a copy. To choose it, only pass the name of the file, without the file extension, to the initialisation of the simulator object, like so: `sim = PassiveStabilization("MySimConfig")`, for a config named MySimConfig.yaml.\

The Satellite object is initialised with the `sim.create_cubesat()` command. NB: the Satellite object thus belongs to the PassiveStabilization object. The same logic regarding custom config files applies here. The simulation is started using `state = sim.run_simulation()`, where possible arguments are useful for debugging purposes. The state output is a numpy array, the first column of which is currently the timestamp, 1,2,3 are the body rates and 4,5,6,7 are the quaternion elements (with q0 the scalar term).

More extensive documentation will follow, as I am in the middle of development.