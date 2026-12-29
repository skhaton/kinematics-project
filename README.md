
# 🦴 Computer Graphics: Kinematics

**Language:** C++

## 💡 Overview

This project explores character animation through kinematics. I animated articulated characters, including hands, arms, and a knight, using a skeleton of connected bones to control how each 3D shape moves and bends.

## 🎬 Project Demos

### Hand

<img width="520" height="604" alt="kinematics-demo-3" src="https://github.com/user-attachments/assets/ff48e7bc-9ecd-4eb9-ab4c-a5d01ce26188" />


### Arm

<img width="520" height="415" alt="kinematics-demo-2" src="https://github.com/user-attachments/assets/15613265-7693-4fa3-8050-71ec67192698" />


### Knight

<img width="600" height="622" alt="kinematics-demo-1" src="https://github.com/user-attachments/assets/b9153e63-2fcc-46cb-b9e1-de08af513498" />


## ✨ Concepts and Techniques

- **Forward Kinematics:** Computes each bone's position by combining its rotation with those of its parent bones.
- **Keyframe Animation:** Creates motion from poses set at key moments.
- **Catmull-Rom Interpolation:** Smooths the transitions between keyframes.
- **Linear Blend Skinning:** Deforms a character's mesh by blending the movement of nearby bones.
- **Inverse Kinematics:** Solves for the joint angles that move a bone's tip toward a target, using projected gradient descent with line search.

## 🛠️ Technologies

- C++
- Eigen
- CMake

## 📁 Project Structure

| Path | Contents |
| --- | --- |
| `src/` | Source code and implementations |
| `include/` | Header files |
| `images/` | Project images and GIF demos |
| `data/` | Project assets and data |
| `cmake/` | CMake configuration files |
| `main.cpp` | Main application entry point |

## 🎓 Acknowledgments

Completed as part of COMS 4160 at Columbia University. Built using course-provided starter code and assignment materials.
