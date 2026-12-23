# CLAUDE.md

## What it is
ARDF, "An Adaptive ROS2 Node Deployment Framework in Mobile Edge-Robot Systems" (Yang and Hu, IROS 2025,
doi 10.1109/IROS60139.2025.11247728). Two ROS 2 Foxy nodes start, stop and move the nodes of an application
between a robot and an edge server, so that the critical path of the node graph is as short as possible.

## Layout
- `src/controller/controller/master_local.py` robot side: reads `src/controller/yaml/*.yaml`, profiles every
  movable node (local vs edge), finds the critical path, solves a 0-1 program (PuLP/CBC) and deploys.
  `tmr_cb` repeats the decision with new measurements and moves one node at a time.
- `src/controller/controller/master_edge.py` edge side: `node_control` (start/stop a node) and `LR_data`
  (echo of large messages, used to fit transfer time against size) services.
- `ip.py` constraints and objective; `linear_regression.py`; `base.py` YAML reading.
- `src/controller_api` messages and services.

## Build and run (upstream)
Ubuntu 20.04, ROS 2 Foxy, `pip install pulp psutil numpy`. Build with colcon and run from the workspace root,
because the paths `src/controller/...` and `data/` are relative:
`ros2 run controller edge` on the server, `ros2 run controller local` on the robot.
The managed application (package name in the YAML files) and `data/` are not in the repository.

## Protocol for managed nodes
Virtual node i publishes its execution time in seconds on `et<i>` (std_msgs/Float64). The receiver of edge (u, v)
publishes size and transfer time on `from_<u>_to_<v>` (controller_api/MsgTrans). Clocks must be synchronised.

## Docker (replication, not upstream)
- `Dockerfile`: Foxy image; applies `docker/patches/*.patch` (build argument `PATCHES`) to the copy in the image; tracked files are untouched.
- `docker/ardf_demo_tasks/`: synthetic six-node chain that stands in for the missing application.
- `docker/yaml/`: upstream YAML with the package name changed to the stand-in.
- `docker/run_demo.py`: starts the masters, compares the placement with a brute-force optimum, prints
  `[demo] RESULT: PASS|FAIL`.
- `docker/run_two_hosts.sh [RATE] [RATE2]`: robot and edge in two containers with a limited link that changes.
  Its last two runs FAIL: `send_data_request` waits without timeout for a lost 3-15 MB probe.
- `docker/udp_only.xml`: disables Fast DDS shared memory; with it on, nodes restarted in one container
  stopped being received.
