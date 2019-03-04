# Analysis of the obtainment of camera pose using inertial information
## Tracking
After analyzing the code, the IMU data is used in the Tracking module. This module calculates the pose of the camera (position as 3d vector and orientation expressed as a quaternion) when a new frame is given. The data flow in the Tracking module is the following one:
<p align="center">
[[https://github.com/RoboticsURJC-students/2018-tfm-javier-martinez/blob/master/docs/tracking_basic_flow.gif]]
</p>

Firstly and most importantly for our case, the "Prediction" step estimates the camera pose using a motion model embedded on an EKF (Extended Kalman Filter). This motion model can be based on a Constant Velocity or fed with inertial information (obtained from an IMU).
This predicted pose is subsequently improved with the next steps: image alignment and the projection of 3D points. This final pose is used to update the EKF model (as well as the angular speed and linear acceleration provided by the IMU when used).

## Prediction model
The state of the system (<img src="https://latex.codecogs.com/gif.latex?\hat&space;X" title="state estimation" />) of EKF used with an inertial motion model is described as:

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?X&space;=&space;[p,&space;q,&space;v,&space;w,&space;a]" title="State of the system" />
</p>   
 
where p is the camera position as 3d vector, q is the orientation expressed as a quaternion (w,x,y,z), v is the linear velocity, w is the angular velocity and a is the linear acceleration (v, w and a are expressed as 3d vector).
The transition model which allows the generation of a new estimation of the state (<img src="https://latex.codecogs.com/gif.latex?\hat&space;X" title="state estimation" />) from the previous state (<img src="https://latex.codecogs.com/gif.latex?X" title="state of the system" />) is described as it follows:

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?\hat&space;X_t=f(X)+w_t,\&space;where&space;\&space;f(X)&space;=&space;\begin{cases}&space;\hat&space;p&space;=&space;p&space;&plus;&space;v&space;\Delta&space;t\\&space;\hat&space;q&space;=&space;q&space;\odot&space;q\{w&space;\Delta&space;t\}\\&space;\hat&space;v&space;=&space;v&space;&plus;&space;a&space;\Delta&space;t\\&space;\hat&space;w&space;=&space;w\\&space;\hat&space;a&space;=&space;a&space;\end{cases}\right." title="Transition model f(X)" />
</p>

where <img src="https://latex.codecogs.com/gif.latex?q\{\Theta\}" title="q" /> represents a 3D rotation expressed as quaternion: 

<p align="center">
<img src="https://latex.codecogs.com/gif.latex?q\{{\Theta}\}&space;=&space;\begin{cases}&space;if&space;\&space;|\Theta|&space;>&space;0,&space;&&space;q=[cos(\frac{|\Theta|}{2}),&space;\frac{\Theta_x}{|\Theta|}&space;sin(\frac{|\Theta|}{2}),&space;\frac{\Theta_y}{|\Theta|}&space;sin(\frac{|\Theta|}{2}),&space;\frac{\Theta_z}{|\Theta|}&space;sin(\frac{|\Theta|}{2})]&space;\\&space;otherwise,&space;&&space;q=[1,&space;0,&space;0,&space;0]&space;\end{cases}" title="Quaternion conversion" />
</p>

## Observations