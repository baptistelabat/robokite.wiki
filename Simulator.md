# This page describes the simulator used to test system.

# Objective

The idea is not to make a simulator from scratch but to reuse existing environment and add only physical model into it.

Many simulators use ODE (Open Dynamics Engine).
A list can be found at http://ode-wiki.org/wiki/index.php?title=Products_that_use_ODE

There are 3 main  open source robotic simulators (http://en.wikipedia.org/wiki/Robotics_simulator).
- ARS (Autonomous Robot Simulator) has the asset to be in Python.
- VREP is open source but was proprietary
- gazebo is the default simulator of ROS (Robot Operating System).

There is as well Morse which is emerging and based on Blender.

The choice is so far going to gazebo which is already included in ROS.

# Current approximation

- Rigid lines
- Rigid kite
- Instantaneous alignment to incoming airflow
- Instantaneous angle of attack equilibrium
- Fixed angle of attack
# Current state of development

So far, only a simple 2D kinematic simulator was developped in a few lines.
It is available at http://code.google.com/p/robokite/source/browse/KiteModel/kinematic_kite_model.py.
The kite is represented by a white box on a white background. Kite and background could easily be replaced by images.
The model represents a two lines kite. The difference beetween the two lines can be ajusted by the lateral mouse position.

# Future work

Add a socket interface for the kite control with:
- line length (m): example  25l
- control line difference (from -1 to 1): example -1d
- power tuning (from 0 to 1): example 0.4p