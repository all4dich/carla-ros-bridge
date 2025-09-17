# Troubleshooting Guide: Building `carla-ros-bridge` on ROS 2 Humble

This guide provides a step-by-step process to resolve common compilation errors when building the `carla-ros-bridge`. These issues often arise from outdated build configurations, Python package conflicts, and missing dependency declarations in the source code.

## Prerequisites
* Audience: ROS 2 developers on Ubuntu 22.04 (Jammy)
* Summary:
    - This document explains how to resolve common build failures of carla-ros-bridge on ROS 2 Humble:
        1) Update outdated CMake minimum version in carla_msgs.
        2) Pin Python 'empy' to a ROS 2–compatible 3.x release.
        3) Fix incorrect header include path and declare missing 'tf2_eigen' dependency.
        4) Clean, source, and rebuild the workspace with colcon.

* Assumptions:
    - OS: Ubuntu 22.04 LTS (Jammy)
    - ROS: ROS 2 Humble Hawksbill installed from packages
    - Workspace root: ~/carla-ros-bridge

* Build Environment (reference)
    - Operating System: Ubuntu 22.04 LTS (Jammy)
    - ROS 2: Humble Hawksbill (/opt/ros/humble)
    - Shell: bash (with `source /opt/ros/humble/setup.bash` before building)
    - Compiler: GCC 11.x (default on Ubuntu 22.04) or Clang 14.x
    - CMake: >= 3.8 (system default on 22.04 is typically 3.22.x)
    - Python: 3.10.x
    - Pip: pip3 (ensure 'empy==3.3.4')
    - Build tool: colcon (colcon-common-extensions recommended)
    - Essential packages: build-essential, python3-pip, python3-colcon-common-extensions
    - Notable ROS dependencies: tf2, tf2_eigen, pcl (as used by pcl_recorder)

* Scope:
    - Targets Ubuntu 22.04 + ROS 2 Humble only. Steps may differ for other distributions or ROS releases.

---

## Step 1: Fix Outdated CMake Version Requirement

The first error often encountered is the build system complaining about an outdated CMake version.

**Problem:** The `CMakeLists.txt` file in `carla_msgs` specifies a version of CMake that is too old for modern build tools.

**Solution:**
1.  Open the file for editing:
    ```bash
    nano ~/carla-ros-bridge/src/carla_msgs/CMakeLists.txt
    ```
2.  Find the first line, which will look similar to `cmake_minimum_required(VERSION 2.8.3)`.
3.  Update the version number to a more modern one, such as `3.8`.
    ```cmake
    # Change this line
    cmake_minimum_required(VERSION 3.8)
    ```
4.  Save the file and exit (`Ctrl+X`, `Y`, `Enter`).

---

## Step 2: Resolve Python `empy` Version Conflict

The next common failure point is a Python dependency conflict within the ROS 2 message generation system.

**Problem:** The build fails with an `AttributeError` related to `module 'em' has no attribute 'BUFFERED_OPT'`. This is caused by an incompatible version of the `empy` Python package. ROS 2 Humble requires version 3.x, but a newer 4.x version may be installed.

**Solution:**
1.  Uninstall the current version of `empy`:
    ```bash
    sudo pip3 uninstall empy
    ```
2.  Install the specific, compatible version:
    ```bash
    sudo pip3 install empy==3.3.4
    ```

---

## Step 3: Correct Source Code and Build Dependencies

Even with the environment fixed, bugs or omissions in the bridge's source code can cause compilation to fail, especially when looking for specific ROS 2 libraries like `tf2_eigen`.

**Problem 1: Typo in Header File Path**
A typo in an `#include` directive prevents the compiler from finding a file.
* **Fix:**
    1.  Open `/home/ubuntu/carla-ros-bridge/src/ros-bridge/pcl_recorder/include/PclRecorderROS2.h`.
    2.  Locate the incorrect line: `#include <tf2_eigen/tf2_eigen/tf2_eigen.h>`.
    3.  Correct it by removing the duplicate folder: `#include <tf2_eigen/tf2_eigen.h>`.

**Problem 2: Missing Dependency in `CMakeLists.txt`**
The `pcl_recorder` package uses `tf2_eigen` but fails to declare it as a dependency in its build file, so the compiler doesn't know where to look.
* **Fix:**
    1.  Open `/home/ubuntu/carla-ros-bridge/src/ros-bridge/pcl_recorder/CMakeLists.txt`.
    2.  Add `find_package(tf2_eigen REQUIRED)` alongside the other `find_package(...)` commands.
    3.  Add `tf2_eigen` to the list inside the `ament_target_dependencies(...)` block.

---

## Step 4: Final Build Process

After applying all the fixes, you must ensure your environment is correctly set up before performing a clean build.

1.  **Clean the Workspace:** Remove any old, cached build artifacts that could interfere.
    ```bash
    cd ~/carla-ros-bridge
    rm -rf build/ install/ log/
    ```

2.  **Source the ROS 2 Environment:** Configure your terminal to find all the ROS 2 tools and libraries.
    ```bash
    source /opt/ros/humble/setup.bash
    ```
    *(**Pro Tip:** Add this command to your `~/.bashrc` file to run it automatically in every new terminal).*

3.  **Run the Build:** Compile your workspace.
    ```bash
    colcon build
    ```

Your `carla-ros-bridge` should now compile successfully. This structured approach addresses the most common pitfalls and ensures a clean, successful build.