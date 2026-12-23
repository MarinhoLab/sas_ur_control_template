# AGENTS.md — sas_ur_control_template

Template package for controlling UR robots via SmartArmStack (`sas_robot_driver_ur` for real robots, `sas_robot_driver_gazebo` for simulation). Repo: https://github.com/MarinhoLab/sas_ur_control_template/

## Layout quick map

- `config/config.yaml` — all node parameters, one top-level block per node name. The block name MUST match the node name passed via `name:=` to the launch files (e.g. `ur_sim_1`, `sas_object_server_gazebo_node`).
- `launch/` — `robot_example_*` (**move the real robot**), `robot_and_simulation_example_py_launch.py` (real robot, and CoppeliaSim follows it), `coppeliasim/` (simulation only) and `teleoperation/`. **No Gazebo launches live here** — the Gazebo stack is driven by `sas_robot_driver_gazebo`'s own launch files (in the driver package), invoked by `docker/gazebo/compose.yml`.
- `docker/gazebo/compose.yml` — the GazeboSim stack: `setup_vendor.sh ur` → `robot_driver_server_launch.py name:=ur_sim_1` → `object_server_launch.py` → `simulator_server_launch.py` → `gz sim ur3e_world.sdf` (all with `config_file:=<this repo's config.yaml>`).
- `docker/robot_demo/compose.yml` — **moves the real robot** after a countdown (`robot_example_py_launch.py`). `docker/robot/compose.yml` starts only the driver. In the demo, keep `trap`, the sourced `countdown.sh` and `exec`: without them, CTRL+C during the countdown is lost and the robot moves anyway.
- `docker/Dockerfile.Gazebo` — builds from `ghcr.io/marinholab/gazebo:jazzy` + `ros-jazzy-sas-*` from the smartarmstack apt repo; `ghcr.io/marinholab/sas-full:jazzy` already contains everything (colcon included).

## Running the GazeboSim stack headlessly (verified 2026-10 with sas-full:jazzy, gz-sim 8.15.0)

Minimal one-liner (mount the repo, run the 3 launches + `gz sim -s`):

```bash
docker run --rm -it -v "$PWD":/ws:ro ghcr.io/marinholab/sas-full:jazzy bash -lc '
  source /opt/ros/jazzy/setup.bash
  ros2 run sas_robot_driver_gazebo setup_vendor.sh ur   # clones UR meshes into ~/.sas/.../vendor (needs network)
  colcon build --base-paths /ws --install-base /root/install
  source /root/install/setup.bash
  CFG=$(ros2 pkg prefix sas_ur_control_template --share)/config/config.yaml
  ros2 launch sas_robot_driver_gazebo robot_driver_server_launch.py name:=ur_sim_1 config_file:=$CFG &
  ros2 launch sas_robot_driver_gazebo object_server_launch.py config_file:=$CFG &
  ros2 launch sas_robot_driver_gazebo simulator_server_launch.py config_file:=$CFG &
  sleep 15
  cd $(ros2 pkg prefix sas_robot_driver_gazebo --share)/sdf
  exec gz sim -s ur3e_world.sdf'
```

Gotchas that cost time (verified the hard way):
1. **`GZ_SIM_HEADLESS` does not exist** in gz-sim 8.x. Headless = `gz sim -s <world>`. Without `-s` the GUI tries to start and aborts (`qt.qpa.xcb: could not connect to display` → SIGKILL). The repo's compose command uses bare `gz sim ur3e_world.sdf`, which only works with a mounted X display.
2. Keep `$CFG`/`$(...)` expansions inside the container shell (use `bash -lc '...'` with single quotes, or a script mounted in the workspace) — if the host expands them you get `malformed launch argument 'config_file:='` and nodes silently don't get config.
3. `setup_vendor.sh ur` needs network (clones Universal_Robots_ROS2_Description). GZ resource path already includes the vendor dir via `environment/gz_sim_resource_path.sh`; don't unset `GZ_SIM_RESOURCE_PATH`.
4. Startup timeline: vendor clone ~10s, colcon ~3s, nodes init ~15s, `::Connected to robot.` → `::Robot initialized.` appears ~10-20s after `gz sim` starts. Use generous timeouts.
5. Verify with: `ros2 topic echo /ur_sim_1/get/joint_states` and `gz topic -l` / `gz topic --echo --topic /world/ur3e_world/...` (note: `gz topic --echo` never exits on its own; always wrap in `timeout`).

## Things to know about the simulation (image of 2026-12-22, gz-sim 8.16.0)

- **`frame_camera` is the camera of the teleoperation:** behind the base, z looks at the robot, and y points up. With a `sas_robot_driver_gazebo` from before 2026-12-23, `/frame_camera/get/pose` is silent, because its `ur3e_world.sdf` has only `frame_x` and `frame_xd`. The poses come from the `AbsolutePosePublisher` plugin in that world, on `/world/ur3e_world/absolute_pose/info`.
- **Control is velocity-limited:** each `JointPositionController` uses `cmd_max: 0.25` rad/s, so joints take seconds to reach a new target. When testing motion, command continuously and read back after >=5s; one-shot commands read as "no movement".
- Verified end-to-end: ROS `set/target_joint_positions` → bridge → gz `cmd_pos` (topic `/model/ur3e/joint/<name>/0/cmd_pos`, msg `gz.msgs.VelocityPI`) → robot moves; ROS `get/joint_states` reflects Gazebo state.

## Conventions

- Robot topic prefix: `ur_1` = real robot, `ur_sim_1` = Gazebo sim. Config block names must match node names exactly.
- ROS distro: jazzy (aarch64 image). `ros-jazzy-sas-*` come from the smartarmstack apt repo (`smartarmstack_lgpl.list`).
- Don't push/PR without explicit request; tests here are docker-based, not unit-test based.
