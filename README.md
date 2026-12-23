# SAS UR Control Template

> [!TIP]
> Repository for this template: https://github.com/MarinhoLab/sas_ur_control_template \
> More information about SmartArmStack is available in https://smartarmstack.github.io/.

This is a control template for [Universal Robots](https://www.universal-robots.com) robotic manipulators. It relies on [`sas_robot_driver_ur`](https://github.com/MarinhoLab/sas_robot_driver_ur) to communicate
with the robot via [URCL](https://github.com/UniversalRobots/Universal_Robots_Client_Library).

## Docker

Sample containers for real robot and simulated robot motion are available. Those can be tested without cloning this repository. For more advanced use, users are advised to clone and modify the sample cpp code in `src` or the sample Python code in `scripts`.

### Real robot

> [!CAUTION]
> For using the real robot, you **must** have the risk assessments in place. 
> This guide is meant to be helpful but holds absolutely no liability whatsoever. More details are available in the software license.

> [!WARNING]
> This code will move the robot. Be sure that the workspace is free and safe for operation.
> Be sure that the robot is in a joint configuration in which it will not hit itself or anything around it. 

> [!IMPORTANT]
> Be sure that the teaching pendant is in `Remote Control` mode.

> [!IMPORTANT]
> The driver reads the settings of your robot from `config.yaml`, in the block `ur_1`. Update them to match your robot, at least its IP address (`ip`).
> The steps below download this file. If you cloned this repository, update `config/config.yaml` instead, and build the package again.

> [!TIP]
> If this computer has a firewall, it must allow incoming TCP connections from the robot to ports 50001 to 50004. For `ufw`, run this with the IP address of your robot instead of `<ROBOT_IP>`:
> ```bash
> sudo ufw allow from <ROBOT_IP> to any port 50001:50004 proto tcp
> ```

#### Communication test

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_connection_test
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_connection_test
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/robot_connection_test/compose.yml
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/config/config.yaml
```

Set `ip` of `ur_1` in `config.yaml` to the IP address of your robot, then run

```commandline
docker compose up
```

#### Robot driver

This starts the robot driver only. The robot moves when a client sends joint targets to the driver.

https://github.com/user-attachments/assets/62ac7ccd-d7c8-41f7-8af8-1b17919d90f2

![](./sas_urct_realrobot.mp4)

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/robot/compose.yml
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/config/config.yaml
```

Set `ip` of `ur_1` in `config.yaml` to the IP address of your robot, then run

```commandline
docker compose up
```

### Joint control simulation

https://github.com/user-attachments/assets/bfee1148-bfe3-4425-80da-04fcd65d2b18

![](./sas_urct_simulation.mp4)

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/coppeliasim/simulation_demo_v2/compose.yml

xhost +local:root
docker compose up
```

### Kinematics simulation

The desired pose can be controlled via the `xd` dummy on the CoppeliaSim simulation.

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/coppeliasim/simulation_demo_v2_kinematic/compose.yml

xhost +local:root
docker compose up
```

The robot, `x` and `xd` in the scene `scenes/UR3e_4100rev0_sas.ttt` have the
[scripts of `sas_robot_driver_coppeliasim`](https://github.com/MarinhoLab/sas_robot_driver_coppeliasim#adding-capabilities-to-your-own-scenes),
which connect them with ROS 2.

### Example programs

The launch files start these programs, with their parameters from `config/config.yaml`. All of them move the robot with
the topic prefix `robot_topic_name`, also if it is the real one.

| Program | Parameter | Default | Purpose |
|---|---|---|---|
| `joint_interface_example.py` | `robot_topic_name` | `ur_sim_1` | Moves the joints |
| `joint_interface_example_cpp` | `robot_topic_name` | `ur_sim_1` | The same in C++ |
| `kinematic_control.py` | `robot_topic_name` | `/sas_robot_driver_coppeliasim/UR3e` | Moves the end effector to the pose of an object |
| | `xd_topic_name` | `/sas_robot_driver_coppeliasim/object/xd` | Topic prefix of that object |
| `kinematic_control_basic.py` | `robot_topic_name` | `ur_sim_1` | Moves the end effector in fixed steps of up to 35 cm. No launch file starts it |

# Configuration

> [!CAUTION]
> Changing network settings can increase [cybersecurity](https://ros2-tutorial.readthedocs.io/en/latest/cybersecurity/index.html) vulnerabilities.
> This guide is meant to be helpful but holds absolutely no liability whatsoever. More details are available in the software license.

## Universal Robots Software 5.25.0

> [!TIP]
> Teaching pendant must be in `Manual` mode.

Necessary settings are shown below.

### Enable Networking

Set the network as needed in your application.

- Hamburger → Settings → System → Network → Static Address

### Enable Remote Control

- Hamburger → Settings → System → Remote Control → Enable

### Enable Services


> [!NOTE]
> Fewer permissions than these might be sufficient, if so please open an [issue](https://github.com/MarinhoLab/sas_ur_control_template/issues).

- Hamburger → Settings → System → Services → Services

|         |                                |
|---------|--------------------------------|
| Enabled | Dashboard Server               |
| Enabled | Primary Client Interface       |
| Enabled | Secondary Client Interface     |
| Enabled | Real-Time Client Interface     |
| Enabled | Real-Time Data Exchange (RTDE) |
| Enabled | Interpreter Mode Socket        |
