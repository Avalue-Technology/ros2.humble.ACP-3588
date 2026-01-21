# Introduction
This article primarily introduces how to install ROS2 Humble on the ACP-3588 Ubuntu 22.04 environment provided by Avalue Technology Inc.

## Configure ROS2 apt Repository
### Ensure that the Ubuntu Universe repository is enabled
```bash
sudo apt update
sudo apt install -y software-properties-common curl
sudo add-apt-repository universe
```

## Add ROS2 GPG Key and Repository
```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

## Install ROS2 Humble
```bash
sudo apt update
sudo apt install -y ros-humble-desktop
```

## Configure ROS2 Environment
```bash
sudo nano ~/.bashrc
```
Please add the following content to the end of the file: ~/.bashrc.
```
# ROS 2 Humble
source /opt/ros/humble/setup.bash
export ROS_DISTRO=humble
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

## Testing
```bash
# In one terminal
. ~/ros2_humble/ros2-linux/setup.bash
ros2 run demo_nodes_cpp talker

# In another terminal
. ~/ros2_humble/ros2-linux/setup.bash
ros2 run demo_nodes_py listener
```

![ros2_run_demo_nodes.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_run_demo_nodes.png "ros2_run_demo_nodes.png")

## ROS2 Desktop Packages
![ros2_packages.01.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.01.png "ros2_packages.01.png")
![ros2_packages.02.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.02.png "ros2_packages.02.png")
![ros2_packages.03.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.03.png "ros2_packages.03.png")
![ros2_packages.04.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.04.png "ros2_packages.04.png")
![ros2_packages.05.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.05.png "ros2_packages.05.png")
![ros2_packages.06.png](https://raw.githubusercontent.com/Avalue-Technology/ros2.humble.ACP-3588/refs/heads/main/MarkdownDocumentImages/ros2_packages.06.png "ros2_packages.06.png")

# Reference.
[Ubuntu (binary) — ROS2 Documentation: Humble documentation](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#)
