# Reinforcement Learning for Quadruped Robotics

**Undergraduate research | Department of Automation, Tsinghua University**

This repository documents my individual research engineering work in reinforcement learning and intelligent robotic systems under the supervision of Professor Yuqi Bai. It is a personal research overview, not the official laboratory codebase.

## Research focus

The broader research direction is multi-agent reinforcement learning (MARL) for robotic systems. My current work focuses on the single-robot foundations: quadruped locomotion, hierarchical reinforcement learning for goal-directed behavior, policy evaluation, and engineering toward simulation-to-real transfer.

## Research engineering contributions

| Area | Individual work |
| --- | --- |
| Simulation and training | Set up and validated GPU-accelerated simulation environments; reproduced PPO training workflows for quadruped robots. |
| Locomotion and control | Worked on locomotion policy training, actuator-aware control, and simulation-based stability evaluation. |
| Experimental evaluation | Conducted controlled policy evaluations, reward and curriculum experiments, failure analysis, and diagnostic testing. |
| Deployment engineering | Worked on ROS 2 and LCM integration, observation and joint-data validation, and C++ policy inference in read-only shadow execution. |

## Technical toolkit

Python, C++, PyTorch, PPO, NVIDIA Isaac Sim, Isaac Lab, ROS 2, LCM, Linux, Git and GPU-accelerated experimentation.

## Research status

Research is ongoing. Simulation experiments and read-only deployment validation are distinct from autonomous physical robot deployment. Closed-loop physical policy execution and multi-agent coordination are future research directions, not completed results claimed here.

For further context, see the [research overview](docs/research-overview.md).

## Attribution and disclosure

This work builds on existing laboratory research and implementations. The descriptions here concern my individual involvement and do not imply ownership of the underlying research code or sole authorship of the project. Laboratory-owned source code, unpublished experimental results, model checkpoints, internal materials and demonstrations are not included without appropriate authorization.

[GitHub profile](https://github.com/LabibBD)
