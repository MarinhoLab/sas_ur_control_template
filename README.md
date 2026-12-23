# SAS UR Control Template

> [!TIP]
> Repository for this template: https://github.com/MarinhoLab/sas_ur_control_template \
> More information about SmartArmStack is available in https://smartarmstack.github.io/.

This is a control template for [Universal Robots](https://www.universal-robots.com) robotic manipulators. It relies on
[`sas_robot_driver_ur`](https://github.com/MarinhoLab/sas_robot_driver_ur) to communicate with the robot via
[URCL](https://github.com/UniversalRobots/Universal_Robots_Client_Library).

| Demo | What it does |
|---|---|
| [Gazebo](#gazebo) | Moves the joints of a simulated UR3e |
| [CoppeliaSim](#coppeliasim) | Moves the joints of a simulated UR3e, or its end effector |
| [Real robot](#robot-demo) | **Moves the joints of your robot** |
| [Real robot, driver only](#robot-driver) | Connects to your robot, for your own programs |

All demos run in Docker. To make your own controller, clone this repository and change the sample code in `scripts`
(Python) or `src` (C++). See [Example programs](#example-programs).

## Simulation

The simulators open a window, so run these demos on a Linux computer with a screen.

### Gazebo

![The simulated UR3e moves all its joints in Gazebo](media/gazebo_simulation.gif)

Run

```commandline
git clone https://github.com/MarinhoLab/sas_ur_control_template.git
cd sas_ur_control_template

xhost +local:root
docker compose -f docker/gazebo/compose.yml up
```

When the robot is visible, move its joints from another terminal:

```commandline
docker exec -it sas_ur_control_template_gazebo bash -c "ros2 run sas_ur_control_template joint_interface_example.py"
```

### CoppeliaSim

The robot and the frames `x` and `xd` in the scene `scenes/UR3e_4100rev0_sas.ttt` have the
[scripts of `sas_robot_driver_coppeliasim`](https://github.com/MarinhoLab/sas_robot_driver_coppeliasim#adding-capabilities-to-your-own-scenes),
which connect them with ROS 2.

#### Joint control

https://github.com/user-attachments/assets/bfee1148-bfe3-4425-80da-04fcd65d2b18

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/simulation_demo
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/coppeliasim/simulation_demo_v2/compose.yml

xhost +local:root
docker compose up
```

#### Kinematic control

The end effector follows the frame `xd`. Move `xd` in CoppeliaSim to move the robot.

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/kinematic_simulation_demo
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/kinematic_simulation_demo
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/coppeliasim/simulation_demo_v2_kinematic/compose.yml

xhost +local:root
docker compose up
```

## Real robot

> [!CAUTION]
> For using the real robot, you **must** have the risk assessments in place.
> This guide is meant to be helpful but holds absolutely no liability whatsoever. More details are available in the software license.

> [!WARNING]
> The robot can move. Be sure that the workspace is free and safe for operation.
> Be sure that the robot is in a joint configuration in which it will not hit itself or anything around it.

### Before you start

1. Change the [settings on the teaching pendant](#settings-on-the-teaching-pendant), once for each robot.
2. Set the teaching pendant to `Remote Control` mode.
3. If this computer has a firewall, let the robot connect to the TCP ports 50001 to 50004. For `ufw`, run this with the
   IP address of your robot instead of `<ROBOT_IP>`:

   ```bash
   sudo ufw allow from <ROBOT_IP> to any port 50001:50004 proto tcp
   ```

The demos below download `config.yaml`. Its block `ur_1` has the settings of your robot. Change them to match your
robot, at least its IP address (`ip`).

### Communication test

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_connection_test
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_connection_test
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/robot_connection_test/compose.yml
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/config/config.yaml
```

Set `ip` in `config.yaml`, then run

```commandline
docker compose up
```

### Robot demo

https://github.com/user-attachments/assets/62ac7ccd-d7c8-41f7-8af8-1b17919d90f2

After a countdown of 10 seconds, every joint moves by up to 3 degrees to both sides of where it is, for about 30 seconds.

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_demo
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot_demo
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/robot_demo/compose.yml
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/config/config.yaml
```

Set `ip` in `config.yaml`, then run

```commandline
docker compose up --build
```

Press `CTRL+C` to stop. During the countdown, this ends the demo before the robot moves. It does not replace the
emergency stop.

`--build` gets the latest version of the demo from GitHub. Without an internet connection, leave it out after the
first time.

> [!NOTE]
> If the driver says that the calibration parameters don't match, `calibration_checksum` in `config.yaml` is that of
> another robot. This demo works anyway, because it only moves the joints.

### Robot driver

This starts the driver only. The robot moves when a program sends joint targets to `ur_1`.

Run

```commandline
mkdir -p ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot
cd ~/sas_tutorial_workspace/docker/sas_ur_control_template/robot
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/docker/robot/compose.yml
curl -OL https://raw.githubusercontent.com/MarinhoLab/sas_ur_control_template/refs/heads/main/config/config.yaml
```

Set `ip` in `config.yaml`, then run

```commandline
docker compose up
```

### Settings on the teaching pendant

> [!CAUTION]
> Changing network settings can increase [cybersecurity](https://ros2-tutorial.readthedocs.io/en/latest/cybersecurity/index.html) vulnerabilities.
> This guide is meant to be helpful but holds absolutely no liability whatsoever. More details are available in the software license.

These are the settings for Universal Robots Software 5.25.0. The teaching pendant must be in `Manual` mode to change them.

| Setting | Where |
|---|---|
| Network, as needed for your application | Hamburger → Settings → System → Network → Static Address |
| Remote control | Hamburger → Settings → System → Remote Control → Enable |
| Services, see below | Hamburger → Settings → System → Services → Services |

Enable these services:

- Dashboard Server
- Primary Client Interface
- Secondary Client Interface
- Real-Time Client Interface
- Real-Time Data Exchange (RTDE)
- Interpreter Mode Socket

> [!NOTE]
> Fewer services than these might be sufficient, if so please open an [issue](https://github.com/MarinhoLab/sas_ur_control_template/issues).

## Example programs

> [!WARNING]
> These programs move the robot whose name is in `robot_topic_name`, also if it is the real one.

| Program | Parameter | Default | Purpose |
|---|---|---|---|
| `joint_interface_example.py` | `robot_topic_name` | `ur_sim_1` | Moves the joints |
| `joint_interface_example_cpp` | `robot_topic_name` | `ur_sim_1` | The same in C++ |
| `kinematic_control.py` | `robot_topic_name` | `/sas_robot_driver_coppeliasim/UR3e` | Moves the end effector to the pose of an object |
| | `xd_topic_name` | `/sas_robot_driver_coppeliasim/object/xd` | Topic prefix of that object |
| `kinematic_control_basic.py` | `robot_topic_name` | `ur_sim_1` | Moves the end effector in fixed steps of up to 35 cm. No launch file starts it |

The robots have these names:

| Name | Robot |
|---|---|
| `ur_1` | The real robot |
| `ur_sim_1` | The robot in Gazebo |
| `sas_robot_driver_coppeliasim/UR3e` | The robot in CoppeliaSim |

The launch files take all parameters from `config/config.yaml`, which has a block for each node. To use another file, add
`config_file:=<path>`. After a change in this repository, build the package again.
