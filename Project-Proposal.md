## Overview

We propose an inverse kinematics solver package for simulating the motion of the 6-DOF articulated arm that will be used on the service rover project for industrial applications. Testing the software packages for performing various tasks using the actual arm such as picking and placing objects and operating machine interfaces such as levers, knobs and switches requires verification of the arm motion in a simulation environment. The IK solver package receives a target end-effector position from other software packages responsible for moving the arm to perform tasks. The output will be a stream of joint angles required to move the arm to the target coordinate.

<p align="center"><img src="https://github.com/armgits/808x-midterm/blob/documentation/images/SoftwareDiagram.png" height="250"></p>
<em><p align="center"> Proposed software diagram </p></em>

### Constraints

A middleware such as the ROS cannot be used which means existing solutions such as KDL cannot be used to solve the inverse kinematics problem. The project is also constrained by time which is only four weeks long.

### Assumptions

A 6-DOF articulated arm is considered as the target configuration for this project. The desired joint trajectory is assumed to make the end-effector follow a straight line trajectory. The precision of joint angles from the compute method using standard data types and the Eigen library is  adequate. Arm dynamics are not considered hence, all links are assumed to be rigid and joints are frictionless.

### Scope and Range

It is undecided whether a planner is required to generate joint trajectories. If a straight line trajectory is inadequate, a planner class with RRT* algorithm could be implemented. This software package could further be extended to be used on actual hardware, unifying simulation and actual implementation.

## Process

### Design and Development

An initial requirement elicitation is done to create an initial backlog of properties and functionality of the software package. Significant concepts from the backlog are then extracted and used to create a UML diagram consisting of classes and their relations which is further implemented [1].

The software package will be developed using Pair Programming with driver-navigator roles. To ensure the structure and timely progress of the project, a third person, the design keeper will oversee the project. Meticulous unit tests are prepared to ensure proper functioning of all the components of the software package. Code inspection by multiple people (navigator and design keeper), static code analysis, linting and memory leak checks are performed at every milestone in addition to unit tests to deliver high-quality code.

### Technical

Computing inverse kinematics is done analytically using the Jacobian method. This involves inverting the Jacobian to map the position space to joint space [3]. The planned component functionality is to receive a target position for the end-effector in 3D cartesian coordinates and output joint angles trajectory for the arm to achieve desired motion to follow the input trajectory. Algorithms from the Eigen library will be used for calculating the inverse of jacobian, matrix multiplication for obtaining transformation matrix for forward kinematics.

## Technologies

C++ with standard above 11 will be the preferred language to utilize object-oriented approach while having faster execution times to satisfy the real-time requirement of this software. CMake build system will be used to build the project, allowing for a modular approach towards maintaining code in different files. Since linear algebra is involved in computing the inverse kinematics, Eigen library will be used to leverage functions for matrix operations required for linear algebra [2]. This library is licensed under the Mozilla Public License (MPL).

## Deliverables

GitHub repository to the software package will be provided which contains the source code in the main branch with the steps to build and integrate the package for simulation. A separate branch consists of the documentation in the form of PDF files. The documentation can also be found in the Wiki page of the project repository.

## Organization

The team consists of a pair and a design keeper as discussed in the development process. The roles are as follows:

|       Person         |      Role       |
| -------------------- | --------------- |
|   Abhimanyu Saxena   |    Navigator    |
|   Abhishekh Reddy    |      Driver     |
|    Mudit Singal      |  Design Keeper  |

## Acronyms and Definitions

| Acronym |          Definition             |
| ------- | ------------------------------- |
|   DOF   |       Degrees of Freedom        |
|   FK    |       Forward Kinematics        |
|   IK    |       Inverse Kinematics        |
|   ROS   |     Robot Operating System      |
|   RRT   |  Rapidly-exploring Random Trees |
|   KDL   | Kinematics and Dynamics Library |

## Reference Materials

1. Software Engineering - The Current Practice - Textbook
2. Eigen Library - [Link](https://gitlab.com/libeigen/eigen)
3. Inverse Kinematics - [Link](https://en.wikipedia.org/wiki/Inverse_kinematics#:~:text=the%20original%20system.-,The%20Jacobian%20inverse%20technique,-%5Bedit%5D)
