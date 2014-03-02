# This page presents different level of kite modeling, from 1 to 5 dof (degree of freedom)

# 1 dof: bridle point equilirium

We consider the kite and bridle system.
The bridle point is directly anchored to the ground (only 3 dof remaining)
The kite is assumed to have a plane of symmetry


Bodies list:
- 0: the ground
- 1: top bridle (at leading edge) of length alpha*c
- 2: bottom bridle (at trailing edge) of lenght beta*c
- 3: kite of chord c (alpha+beta>1)

<img src="http://latex.codecogs.com/svg.latex?c=\sqrt{a^2+b^2-2ab\cos\gamma}" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?\alpha= \frac\pi2 - \frac\gamma2 + \arctan\left(\frac{a-b}{a+b}\cot\frac\gamma2\right)" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?\beta  = \frac\pi2 - \frac\gamma2 - \arctan\left(\frac{a-b}{a+b}\cot\frac\gamma2\right)" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?S      = \frac12 ab\sin\gamma" border="0"/>

Assumptions:
- Weight is neglected (light kite and strong wind, or no gravity)
- Buoyancy is neglected (thin kite and strong wind, or no gravity)
- Wind speed V is uniform (kite small compared to shear layer or no ground effect at all)
- The kite is rigid

With this assumption, the problem is invariant by rotation around the wind direction. If we consider an equilibrium, the only remaining point is the kite pitch angle.

Forces acting on kite:
- Aerodynamic force (can be decomposed in lift, drag and torque at aerodynamic center based on wind direction)
- Line tension

Note: The aerodynamic force can alternatively be described by the lift, drag, and center of pressure position (both lift and drag can not be zero)

The aerodynamic force can be described by the pitching moment, lift and coefficients.

Assumption 2:
The aerodynamic force can be described by the pitching moment, lift and coefficients (wind speed considered in a defined range, which ensures a defined range of Reynolds number, which ensures non changing flow regime).  
<img src="http://latex.codecogs.com/svg.latex?q = \frac12.\rho.V^2" border="0"/>  
<img src="http://latex.codecogs.com/svg.latex?L = q.S.CL(\alpha)" border="0"/>  
<img src="http://latex.codecogs.com/svg.latex?D = q.S.CD(\alpha)" border="0"/>  
<img src="http://latex.codecogs.com/svg.latex?M = q.S.CM" border="0"/>  

Conclusion (under above assumptions):  
- Angle of static equilibrium does not change with apparend wind speed
- Force in the tether is proportional to q.S
- The direction of the force acting on ground is defined by the anchor and center of pressure.

Algorithm:  
- For each angle of attack, compute lift and drag coefficient, and corresponding angle ("finesse")
- Compute the lever arm of the force <img src="http://latex.codecogs.com/svg.latex?l=M/\sqrt(L^2+D^2)" border="0"/> 
- Find the center of pressure position offset from aerodynamic center knowing that cos(AoA-atan(CD/CL)) = l/d





# 1 dof: elevation

Force acting:  
- Lift , drag, torque  
- Weight is neglected

Lift, drag and torque are varying with Vw^2 (with Vw, wind velocity).
As they are the only considered force, we can say that the equilibrium angle is independant of the wind speed.


We consider a kite with only one degree of freedom, its elevation. 
The kinematic model can be reduced to 2D and is composed of:

Bodies list:  
- 0: the ground
- 1: the line (rigid body)
- 2: the kite (rigid body)

Kinematic pairs list:
- L_0_1:  hinge at the anchor point
- L_1_2: "liaison encastrement" defined by the angle between the line and the kite cord (Angle of Keying, AoK)

A serial graph of the kinematic pairs is 0<->1<->2

We define a drag and lift curves for the wing profile of the kite. This curves depends on the Angle of Attack (AoA) that we consider in the range [0:pi/2].
We consider the drag to be of the form D=D0+f(AoA) with f(0)=0 with f a continous crescent function
We consider the lift to be of the form L=g(AoA) with g a continuous crescent function from g(0)=0 till a given angle of attack, then decreasing with g(pi/2) = 0
The Angle of Attack is AoA = AoK-elevation

The equilibrium condition is <img src="http://latex.codecogs.com/svg.latex?tan(elevation)=L/D=\frac{g(AoK-elevation)}{D0+f(AoK-elevation)}" border="0"/> 
The function tan(elevation) is going from 0 to infinity
The function g(x)/(DO+f(x)

Conclusion: from the theorem of intermediate values, there is an equilibrium point