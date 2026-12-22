
# ECE5603 Intelligent Robotics

## Reach, Move, and Hold
Trajectory-Tracking Control of a Simulated Robotic Arm

## Student Information

- Name: Moustafa Salama
- Student ID: 221002970
- Instructor: Dr. Amr Khamis
- Variant: E
- Academic Semester: First Semester 2026/2027

## Robot Specifications

- Robot Type: Planar RRRR
- Degrees of Freedom: 4
- Workspace: Two-dimensional
- Joint Type: Revolute
- Link Lengths: [0.4, 0.3, 0.2, 0.1] meters
- Target Position: [0.6, 0.4] meters
- Joint Limits: [[-170.0, 170.0], [-170.0, 170.0], [-170.0, 170.0], [-170.0, 170.0]]
- Initial Angles: [20.0, 25.0, -15.0, 10.0]
- Final Angles: [-17.756, 68.297, 24.425, 28.613]

The geometry, joint limits and target coordinates
were selected as design parameters for Variant E.

## Project Objectives

The project implements a redundant four-joint
robotic manipulator capable of reaching a single
target, tracking a smooth trajectory and maintaining
its final configuration using PID feedback control.

## Implementation

1. Modified DH modeling
2. Forward kinematics
3. Numerical FK verification
4. Workspace reachability analysis
5. Constrained inverse kinematics
6. Redundancy resolution
7. Jacobian singularity analysis
8. Quintic trajectory planning
9. PID controller design
10. Gain tuning and stability analysis
11. Controlled robot animation
12. Quantitative performance evaluation

## Simulation Parameters

- Movement duration: 5.0 seconds
- Holding duration: 3.0 seconds
- Sampling time: 0.005 seconds
- Selected PID set: B
- Selected PID gains: (80, 2, 16)

## Performance Results

Overall joint RMS error: 0.058439 degrees

Cartesian RMS error: 0.441385 mm

Maximum Cartesian error: 0.821491 mm

Final position error: 0.052421 mm

  Joint  RMS Error (deg)  Overshoot (%)  Settling Time (s)  Final Error (deg)
Joint 1         0.078022       0.134062                0.0           0.006012
Joint 2         0.072322       0.102665                0.0           0.005757
Joint 3         0.046075       0.058741                0.0           0.004234
Joint 4         0.014813       0.031878                0.0           0.001510

## Requirements

- Python
- NumPy
- SciPy
- Matplotlib
- Pandas
- Robotics Toolbox for Python
- SpatialMath
- Pillow

## How to Run

1. Open Moustafa_Salama_221002970_Robot_E.ipynb
   in Google Colab.
2. Select Runtime and restart the session.
3. Select Run All.
4. Allow the dependency installation cell to finish.
5. The notebook generates all figures, performance
   metrics, animation and report automatically.

## Reproducing Results

All numerical results are generated from the robot
parameters defined at the beginning of the notebook.

Run the entire notebook after changing any parameter.

The inverse kinematics solver uses a fixed random
seed to improve reproducibility.

## Limitations

The independent joint model neglects gravity,
inter-joint coupling, friction nonlinearities,
motor saturation and sensor noise.

The simulation demonstrates tracking performance
under idealized modeling assumptions.

## Author

Moustafa Salama
221002970
