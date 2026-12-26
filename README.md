# 6-DOF Robotic Arm — CAD, Structural FEA & ROS 2 Visualization

![ROS 2 Jazzy](https://img.shields.io/badge/ROS_2-Jazzy-22314E?logo=ros)
![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu-24.04_(WSL)-E95420?logo=ubuntu)
![SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-DA291C)
![Ansys Mechanical 2024](https://img.shields.io/badge/FEA-Ansys_Mechanical_2024-FFB71B)
![License](https://img.shields.io/badge/License-Apache_2.0-blue)

A 6-DOF industrial-scale robotic manipulator with a symmetric parallel-jaw prismatic gripper, designed in SolidWorks, structurally evaluated in Ansys Mechanical 2024, and migrated from a legacy `sw2urdf` ROS 1 export into a native **ROS 2 Jazzy (`ament_cmake`)** visualization package for RViz2.

## Previews & Analysis

### ROS 2 RViz2 Kinematic Visualization
![ROS 2 RViz2 Kinematic Visualization](docs/Riviz_view.png)

*6-DOF robotic manipulator and symmetric prismatic gripper articulated via `joint_state_publisher_gui` in RViz2.*

### Ansys Mechanical 2024 Structural FEA
<table>
  <tr>
    <td width="50%">
      <strong>Static Structural (Equivalent Stress)</strong><br />
      <img src="docs/ equivqlent_stress-preview.png" alt="Ansys Static Structural Stress" />
    </td>
    <td width="50%">
      <strong>Pre-Stressed Modal Analysis (Mode 1: 2.7443 Hz)</strong><br />
      <img src="docs/modal_analysis_view.png" alt="Ansys Modal 2.7443 Hz" />
    </td>
  </tr>
</table>

*Ansys FEA evaluating structural integrity under loaded payloads and identifying the 2.7443 Hz fundamental frequency.*

## Project Highlights

- **CAD & Kinematics:** 9 single-body links and 8 joints (`base_link` root, 3 continuous wrist/base joints, 3 revolute arm joints, and 2 coupled prismatic gripper jaws) with a total modeled mass of **641.47 kg**.
- **Structural & Modal Validation:** Static Structural and Pre-Stressed Modal analyses in Ansys Mechanical 2024 identifying a **2.7443 Hz** loaded first natural frequency to inform future dynamic trajectory acceleration limits.
- **Native ROS 2 Jazzy Package:** Rebuilt as an `ament_cmake` package (`last_try_robotic_arm`) with XML launch loading via `xacro`, `robot_state_publisher`, `joint_state_publisher_gui`, and RViz2.
- **Verified Dynamics Data:** Parsed cleanly through `check_urdf`, with positive-definite inertia tensors passing triangle-inequality checks across all 9 links.

## Kinematic Tree

```text
base_link (root, 324.31 kg)
└── Joint_1 [continuous] ── J1_link (50.13 kg)
    └── Joint_2 [revolute] ── J2_link (58.51 kg)
        └── Joint_3 [revolute] ── J3_link (87.14 kg)
            └── Joint_4 [continuous] ── J4_link (77.63 kg)
                └── Joint_5 [revolute] ── J5_link (7.74 kg)
                    └── Joint_6 [continuous] ── J6_link (21.23 kg)
                        ├── EEright_joint [prismatic, active] ── EEright_link (7.39 kg)
                        └── EEleft_joint  [prismatic, mimic]  ── EEleft_link  (7.39 kg)
```

## Joint Configuration

> **Note:** Revolute/prismatic limits, velocities, and efforts below are starter validation values configured for kinematic testing in RViz2 and will be replaced with measured physical stops and Ansys torque margins before physics simulation.

| Joint | Parent → Child | Type | Axis (`xyz`) | Origin `xyz` (m) | Range | Effort | Velocity |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `Joint_1` | `base_link` → `J1_link` | `continuous` | `0 0 -1` | `0, 0, 0.08` | Unbounded | `5000` N·m | `1.5` rad/s |
| `Joint_2` | `J1_link` → `J2_link` | `revolute` | `0 0 1` | `0.07895, 0.12234, 0.33787` | `[-1.57, 1.57]` rad | `5000` N·m | `1.0` rad/s |
| `Joint_3` | `J2_link` → `J3_link` | `revolute` | `0 0 1` | `-0.23639, 0.97166, -0.01` | `[-1.57, 1.57]` rad | `5000` N·m | `1.0` rad/s |
| `Joint_4` | `J3_link` → `J4_link` | `continuous` | `0 0 1` | `0.36733, 0.67164, -0.01` | Unbounded | `2000` N·m | `1.5` rad/s |
| `Joint_5` | `J4_link` → `J5_link` | `revolute` | `0 0 1` | `-0.061299, 0.051405, 0.519` | `[-1.57, 1.57]` rad | `1500` N·m | `1.5` rad/s |
| `Joint_6` | `J5_link` → `J6_link` | `continuous` | `0 0 1` | `0.19056, 0.041363, 0.08` | Unbounded | `1000` N·m | `2.0` rad/s |
| `EEright_joint` | `J6_link` → `EEright_link` | `prismatic` | `0 0 1` | `-0.093533, -0.13068, 0.1925` | `[0, 0.05]` m | `500` N | `0.1` m/s |
| `EEleft_joint` | `J6_link` → `EEleft_link` | `prismatic` (mimic) | `0 0 -1` | `-0.093533, -0.13068, 0.1925` | `[0, 0.05]` m | `500` N | `0.1` m/s |

`EEleft_joint` mirrors `EEright_joint` via `<mimic joint="EEright_joint" multiplier="1.0" offset="0.0" />`, driving both jaws symmetrically around their shared frame center (`z = 0.160 m`).

## Link Mass & Mesh Summary

| Link | Mesh File | Mass (kg) |
| :--- | :--- | :---: |
| `base_link` | `meshes/base_link.STL` | 324.31 |
| `J1_link` | `meshes/J1_link.STL` | 50.13 |
| `J2_link` | `meshes/J2_link.STL` | 58.51 |
| `J3_link` | `meshes/J3_link.STL` | 87.14 |
| `J4_link` | `meshes/J4_link.STL` | 77.63 |
| `J5_link` | `meshes/J5_link.STL` | 7.74 |
| `J6_link` | `meshes/J6_link.STL` | 21.23 |
| `EEright_link` | `meshes/EEright_link.STL` | 7.39 |
| `EEleft_link` | `meshes/EEleft_link.STL` | 7.39 |
| **Total** | **9 STL meshes** | **641.47** |

## Key Engineering & Exporter Fixes

- **ROS 1 to ROS 2 Migration:** Replaced legacy ROS 1 manifests and `display.launch` with an `ament_cmake` `CMakeLists.txt`, format-3 `package.xml`, and `launch/display.launch.xml`.
- **YAML Parsing Fix:** Removed the autogenerated `Commit Version:` header comment and enforced `type="str"` on `<param>` inside `display.launch.xml`.
- **Naming & Path Hygiene:** Eliminated whitespace in the package/robot name (`last_try_robotic arm` → `last_try_robotic_arm`), unified gripper filename casing (`EEright_link.STL` / `EEleft_link.STL`), and defined shared top-level materials.
- **Single-Body Link Isolation:** Fixed component grouping in `sw2urdf` so each exported `.STL` represents strictly one moving body.
- **Base Frame Alignment:** Aligned `base_link` so `Joint_1` sits at `z = 0.08 m` (with `base_link` COM at `z = 0.075059 m`), preventing offset/tilted base rendering in RViz2.
- **Symmetric Gripper Reparenting:** Reparented `EEleft_joint` from `EEright_link` directly to `J6_link` with opposing Z axes and a `<mimic>` constraint.

## Structural & Modal Analysis (Ansys Mechanical 2024)

- Conducted **Static Structural** (stress and deformation under payload) and **Pre-Stressed Modal** analyses across the full arm assembly.
- Identified a **2.7443 Hz loaded first natural frequency**, establishing a lower structural bound to guide acceleration profiles once dynamic simulation is implemented.

## Repository Structure

```text
last_try_robotic_arm/
├── CMakeLists.txt
├── package.xml
├── README.md
├── launch/
│   └── display.launch.xml
├── meshes/
│   ├── base_link.STL
│   ├── J1_link.STL
│   ├── J2_link.STL
│   ├── J3_link.STL
│   ├── J4_link.STL
│   ├── J5_link.STL
│   ├── J6_link.STL
│   ├── EEright_link.STL
│   └── EEleft_link.STL
├── rviz/
└── urdf/
    └── last_try_robotic_arm.urdf
```

## Prerequisites

- **OS:** Ubuntu 24.04 (native or WSL2)
- **ROS 2:** Jazzy Jalisco
- **Packages:** `robot_state_publisher`, `joint_state_publisher_gui`, `rviz2`, `xacro`, and `liburdfdom-tools`

```bash
sudo apt update && sudo apt install -y \
  ros-jazzy-robot-state-publisher \
  ros-jazzy-joint-state-publisher-gui \
  ros-jazzy-rviz2 \
  ros-jazzy-xacro \
  liburdfdom-tools
```

## Build, Validate & Launch

```bash
check_urdf ~/ros2_ws/src/last_try_robotic_arm/urdf/last_try_robotic_arm.urdf
cd ~/ros2_ws
colcon build --symlink-install --packages-select last_try_robotic_arm
source install/setup.bash
ros2 launch last_try_robotic_arm display.launch.xml
```

In RViz2, set **Fixed Frame** to `base_link`, add **RobotModel** with **Description Topic** set to `/robot_description`, and drag the sliders in **Joint State Publisher**.

## Planned Next Steps

- [ ] Save and auto-load `rviz/display.rviz` from `launch/display.launch.xml`.
- [ ] Replace starter joint limits and effort caps with measured physical stops and Ansys torque values.
- [ ] Refactor into modular **Xacro** files with simplified collision primitives and a `fixed` `world` anchor.
- [ ] Integrate **`ros2_control`** and **Gazebo Sim** (ROS 2 Jazzy) with trajectory accelerations bounded below the **3.81 Hz** sway mode.

## Author

**Ansh Dogra** — Mechanical Engineering Undergraduate

## License

Licensed under the Apache License, Version 2.0.
