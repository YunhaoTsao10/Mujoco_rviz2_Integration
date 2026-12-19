# MuJoCo + RViz2 Integration with ROS2

**English** | [简体中文](README_zh.md)

This project implements the integration of MuJoCo and RViz2 under ROS2 Humble.

## Demos

### Unitree H1

![uni](https://github.com/user-attachments/assets/f077c1fb-4d2a-4735-94b9-fe90219aef8c)

### My exoskeleton project (the source code will NOT be open-sourced)

![exo](https://github.com/user-attachments/assets/223cfe22-d198-4dd0-92d1-8bbef3944406)

## Node diagram

![rosgraph](https://github.com/user-attachments/assets/e8f3aba1-f23f-4146-bda1-f0f6779cb85b)

## Installation and launch

### Step 1: Create a workspace and clone the mj2rviz repository

Make sure you're in the `src` folder of your ROS2 workspace. For example:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

Clone the mj2rviz repository:

```bash
git clone https://github.com/YunhaoTsao10/Mujoco_rviz2_Integration.git mj2rviz
```

### Step 2: Edit the .bashrc file

Open the `.bashrc` file for editing:

```bash
nano ~/.bashrc
```

Add the following line at the end of the file:

```bash
export CONFIG_FILE_PATH="[absolute path to the paths.yaml file]"
```

Save and exit. In nano, press Ctrl+O to save, press Enter to confirm, and press Ctrl+X to exit.

Refresh the environment variables:

```bash
source ~/.bashrc
```

### Step 3: Configure the paths.yaml file in the config folder

Replace the contents inside `[ ]` with the absolute paths on your machine. Do not modify the `old_mesh_dir` line!

### Step 4: Run the formater.py script in the config folder

### Step 5: Run the ROS2 Humble environment setup script

If this command has not been added to `~/.bashrc` before:

```bash
source ~/ros2_ws/install/setup.bash
```

### Step 6: Install packages and dependencies

```bash
sudo apt update
sudo apt install ros-humble-joint-state-publisher-gui
pip install -r requirements.txt
```

### Step 7: Build the mj2rviz package

```bash
colcon build --packages-select mj2rviz
```

### Step 8: Run the ROS2 launch command

```bash
ros2 launch mj2rviz state_pub_launch.py
```

**Note:** Make sure all project dependencies are correctly installed!

## Using your own robot model

You need to generate a URDF file and an XML file for your own model. These files may differ from those of open-source models like Unitree H1. Below is a step-by-step guide to how I created mine.

### 1. Design and creation of the mechanical model

You can use industrial design software such as Catia, Creo, UG, SolidWorks, or Fusion360 to design and create the mechanical model. I recommend SolidWorks or Fusion360 because they have convenient plugins for exporting assembly files to URDF format.

In this project, I used Fusion360 throughout for component assembly and export. You can find the plugin by searching for "urdf" in the Fusion360 official plugin library. After installation, it looks like this:

<img width="342" alt="1" src="https://github.com/user-attachments/assets/22fac213-d48a-41db-b685-7b5022ca624b">

### 2. Precautions during model assembly

1. Align the model's standing direction with the Z-axis of the world coordinate system.
2. Joint connections must not be nested. The linking must be `a->b->c->d`, not `a->(b->c->d)`.
3. Each joint must have no more than 2 degrees of freedom. I used revolute joints throughout.
4. **Critical! Ensure the assembled model is above the Z0 plane. Otherwise, exporting to a URDF file will cause errors.**

The completed assembly model looks like this:

<img width="640" alt="2" src="https://github.com/user-attachments/assets/93994f0d-e353-479d-a936-fd8679d5493e">

### 3. Export the URDF file

After assembly, use the installed plugin to export the URDF file:

<img width="318" alt="3" src="https://github.com/user-attachments/assets/c11b8afe-faa1-45e9-a893-5b3363fd5128">

### 4. STL to DAE conversion and path modification

1. After exporting the URDF file, open it and check the file paths referenced by the `filename` tags. By default, the URDF file references `.stl` files.
2. For better compatibility, convert the `.stl` models in the `meshes` folder to `.dae` format, and update the corresponding file paths in the URDF file to reference the `.dae` files.
3. Keep the original `.stl` model files. **Do not delete them.** The XML file will need them later. You can use tools such as Blender or Meshlab for file format conversion and model editing. **MuJoCo requires a single STL model to have no more than 100000 faces.**

### 5. Modify the base component's inertia description

1. Locate the base component in the URDF file. Its name is typically `base_link`, but in your project it might have a different name, such as `EB`.
2. The base component is the parent of all other components and determines the robot's position relative to the world coordinate system. **Remove the `<inertia>` section of the base component and keep only the `<visual>` and `<collision>` sections.** If `<inertia>` is not removed, RViz will fail to load the URDF file.

### 6. Convert to XML with MuJoCo and add controllers

Use MuJoCo's `compile` program to convert the modified URDF file into an XML file:

```bash
<path_to_mujoco_bin>/compile <path_to_urdf_file> <output_xml_file>
```

After conversion, complete the XML file with the following steps.

#### Add actuators (`<actuator>`)

Add actuators (e.g., motors) for the robot's joints. Refer to the MuJoCo documentation for detailed configuration.

#### Ignore collisions caused by gaps (`<contact>` / `<exclude>`)

Use the `<exclude>` tag inside `<contact>` in the XML file to ignore abnormal collisions caused by model gaps.

#### Add a `<body>` tag for the base component

By default, the URDF-to-XML conversion generates only a `<geom>` description for the base component without a `<body>` tag. To define the base component's initial position relative to the world coordinate system, manually add a `<body>` tag and set it as a 6-DOF `freejoint`:

<img width="734" alt="截屏2024-11-28 20 27 17" src="https://github.com/user-attachments/assets/e480874c-8525-4a3a-931e-9661acf11472">

In this project, its position is (0m, 0m, 1.6m).

## Node code

### pub_test node

No changes are required for the `pub_test` node.

### simulation node

For the `simulation` node, ensure the following:

1. The `/mujoco_joint_states` topic published by this node must have the same structure (including joint count and names) as the `/joint_states` topic published by the `joint_state_publisher` node.
2. The `/mujoco_tf` topic should have the same structure as the `/tf` topic from the `joint_state_publisher` node. Additionally, include the TF relationship between the base component and the `world` frame.
3. If you find inconsistencies, update the relevant code in `simulation.py` based on your project's XML model structure.

## Debugging

**Q: How can I check all topics and their structures while the ROS2 project is running?**

Use the following command to list all topics:

```bash
ros2 topic list
```

Use the following command to inspect the content and structure of a specific topic (print once):

```bash
ros2 topic echo <topic_name> --once
```

Wishing you success with your project migration! :)
