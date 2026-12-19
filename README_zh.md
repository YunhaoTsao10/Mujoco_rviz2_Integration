# 基于 ROS2 的 MuJoCo + RViz2 集成

[English](README.md) | **简体中文**

此项目在 ROS2 Humble 下实现了 MuJoCo 与 RViz2 的集成。

## 示例展示

### 宇树 H1

![uni](https://github.com/user-attachments/assets/f077c1fb-4d2a-4735-94b9-fe90219aef8c)

### 我的外骨骼项目（源代码不开源）

![exo](https://github.com/user-attachments/assets/223cfe22-d198-4dd0-92d1-8bbef3944406)

## 节点图

![rosgraph](https://github.com/user-attachments/assets/e8f3aba1-f23f-4146-bda1-f0f6779cb85b)

## 安装与启动

### 第 1 步：创建工作空间并克隆 mj2rviz 仓库

确保你已经在 ROS2 工作空间的 `src` 文件夹下。例如：

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

克隆 mj2rviz 仓库：

```bash
git clone https://github.com/YunhaoTsao10/Mujoco_rviz2_Integration.git mj2rviz
```

### 第 2 步：编辑 .bashrc 文件

打开 `.bashrc` 文件进行编辑：

```bash
nano ~/.bashrc
```

在文件的最后一行添加以下内容：

```bash
export CONFIG_FILE_PATH="[paths.yaml 文件的绝对路径]"
```

保存并退出。在 nano 中，按下 Ctrl+O 保存文件，按下 Enter 确认，接着按 Ctrl+X 退出。

刷新环境变量：

```bash
source ~/.bashrc
```

### 第 3 步：配置 config 文件夹里的 paths.yaml 文件

将 `[ ]` 中的内容替换为你电脑上对应的绝对路径，`old_mesh_dir` 行内容请勿更改！

### 第 4 步：运行 config 文件夹里的 formater.py

### 第 5 步：运行 ROS2 Humble 版本的环境设置脚本

如果此命令之前没有添加到 `~/.bashrc`：

```bash
source ~/ros2_ws/install/setup.bash
```

### 第 6 步：安装缺少的包和依赖

```bash
sudo apt update
sudo apt install ros-humble-joint-state-publisher-gui
pip install -r requirements.txt
```

### 第 7 步：编译 mj2rviz 包

```bash
colcon build --packages-select mj2rviz
```

### 第 8 步：运行 ROS2 启动命令

```bash
ros2 launch mj2rviz state_pub_launch.py
```

**注意：** 请确保所有的项目依赖已正确安装！

## 使用自己的机器人模型

在使用自己项目的模型时，生成 URDF 与对应 XML 文件的过程是少不了的。自己生成的模型描述文件与开源的 Unitree H1 的可能会有差别。下面我会对我生成 URDF 文件的过程进行简单描述。

### 1. 机械模型的设计与创建

机械模型的设计与创建可以使用 Catia、Creo、UG、SolidWorks、Fusion360 等工业设计软件。这里推荐 SolidWorks 或 Fusion360，因为这两款软件的插件库里有支持装配文件转 URDF 文件的快捷插件。

此项目中，我全程使用的是 Fusion360 进行零部件装配与导出。可以在 Fusion360 的官方插件库中搜索 “urdf” 关键词找到插件。安装完插件后如下：

<img width="342" alt="1" src="https://github.com/user-attachments/assets/22fac213-d48a-41db-b685-7b5022ca624b">

### 2. 装配模型时的注意事项

1. 模型的站立方向与世界坐标系的 Z 方向一致。
2. 每一个关联关节不能有嵌套关系。链接方式必须是 `a->b->c->d`，不可以是 `a->(b->c->d)`。
3. 每个关节的自由度不能大于 2，我全程采用 revolute joint。
4. **重要！装配后的模型必须高于 Z0 平面，否则导出 URDF 文件时会报错。**

完成的装配模型大致如下：

<img width="640" alt="2" src="https://github.com/user-attachments/assets/93994f0d-e353-479d-a936-fd8679d5493e">

### 3. 导出 URDF 文件

装配完成后，使用先前安装的插件导出 URDF 文件：

<img width="318" alt="3" src="https://github.com/user-attachments/assets/c11b8afe-faa1-45e9-a893-5b3363fd5128">

### 4. STL 文件转化与路径修改

1. 导出 URDF 文件后，打开文件检查 `filename` 标签引用的文件路径。默认情况下，URDF 文件中引用的是 `.stl` 格式文件。
2. 为了增强兼容性，需要将 `meshes` 文件夹中的 `.stl` 模型转换为 `.dae` 格式，同时在 URDF 文件中将对应路径更新为 `.dae` 文件路径。
3. 保留原始的 `.stl` 模型文件，**不要删除**。后续 XML 文件需要使用这些 `.stl` 文件。可以使用工具（例如 Blender 或 Meshlab）完成文件格式转换和模型编辑。**MuJoCo 对于单个 STL 模型的要求是面数不能高于 100000。**

### 5. 修改根基零件的惯性描述

1. 找到 URDF 文件中的根基零件。它的名字通常是 `base_link`，但在您的项目中可能有其他命名，例如 `EB`。
2. 根基零件是所有其他零件的父级零件，决定了机器人相对于世界坐标系的位置和关系。**删除根基零件的 `<inertia>` 部分，仅保留 `<visual>` 和 `<collision>` 部分。** 如果未删除 `<inertia>`，RViz 无法加载该 URDF 文件。

### 6. 使用 MuJoCo 转换为 XML 并添加控制器

将修改完成的 URDF 文件通过 MuJoCo 提供的 `compile` 程序转换为 XML 文件：

```bash
<path_to_mujoco_bin>/compile <path_to_urdf_file> <output_xml_file>
```

转换完成后，请按以下步骤完善 XML 文件。

#### 添加控制器（`<actuator>`）

为机器人模型的关节添加控制器（例如电机）。具体配置方法请参考 MuJoCo 官方文档。

#### 忽视间隙碰撞（`<contact>` / `<exclude>`）

在 XML 文件中，可以通过 `<contact>` 标签使用 `<exclude>` 子标签忽视因模型间隙引发的非正常碰撞问题。

#### 手动添加根基零件的 `<body>` 标签

默认情况下，URDF 转换生成的根基零件只有 `<geom>` 描述，而没有 `<body>` 标签。为了明确根基零件相对于世界坐标系的初始位置，您需要手动添加 `<body>` 标签，并将其设置为 6 自由度的 `freejoint`：

<img width="734" alt="截屏2024-11-28 20 27 17" src="https://github.com/user-attachments/assets/e480874c-8525-4a3a-931e-9661acf11472">

例如，在此项目中，其位置为 (0m, 0m, 1.6m)。

## 节点代码部分

### pub_test 节点

`pub_test` 节点的内容无需更改。

### simulation 节点

`simulation` 节点需要注意以下事项：

1. 发布的 `/mujoco_joint_states` 话题的数据结构（包括关节数量和名称）必须与 `joint_state_publisher` 节点发布的 `/joint_states` 话题完全一致。
2. `/mujoco_tf` 话题的数据结构应与 `joint_state_publisher` 节点的 `/tf` 话题一致。此外，还需要增加根基零件与世界坐标系 `world` 的 TF 关系。
3. 如果发现不一致，需根据项目的 XML 模型结构修改 `simulation.py` 文件中的相关代码。

## 调试工具

**问：如何查看 ROS2 项目运行时的所有话题及其内容结构？**

使用以下命令列出所有话题：

```bash
ros2 topic list
```

使用以下命令查看指定话题的内容和结构（仅打印一次）：

```bash
ros2 topic echo <topic_name> --once
```

祝你成功完成项目移植！:)
