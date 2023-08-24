1. [Network Structure](https://github.com/shivammehta220/rover_bot/wiki/Development-Enviroment-and-ROS2#network-structure)
2. [Ubuntu and Tools](https://github.com/shivammehta220/rover_bot/wiki/Development-Enviroment-and-ROS2#ubuntu-and-tools)
3. [ROS2](https://github.com/shivammehta220/rover_bot/wiki/Development-Enviroment-and-ROS2#ROS2)

# Network Structure
To ensure efficient communication and rapid data transfer between the Raspberry Pi and dev machienes, as well as to establish a dependable connection for sending ROS messages, a dedicated router-network setup has been implemented.

## Hardware Setup

The ASUS RT-N66U router has been repurposed for this project due to its Gigabit ports and 5GHz wireless capability. This router serves as the central hub for the rover's and dev network operations.

### Advantages of the Dedicated Network

1. **High-Speed Data Transfer**: The inclusion of Gigabit ports on the router for data transfer between the Raspberry Pi, the development machine, and any other linked devices. This helps when downloading and installing ROS packages on both the Raspberry Pi and the development machine.

2. **Reliable Communication**: The isolated network ensures a reliable communication pathway for sending ROS messages between the rover and the base station. This is crucial for real-time control and immediate feedback during rover operations.

3. **Static IP Addresses**: The router permits the assignment of static IP addresses to devices connected to the network. This feature guarantees that each device, including the Raspberry Pi, retains a steady and easily identifiable IP address. This is notably beneficial when configuring network settings for ROS communication.

# Ubuntu and Tools
The project utilizes Ubuntu 22.04 on the development machine and Ubuntu 22.04 server edition for the Raspberry Pi 4. The development machine is responsible for simulations and heavy workloads, while the final deployment will be on the Raspberry Pi.

### Terminator

Terminator is the preferred terminal shell for this project due to its highly useful split view feature. This feature is particularly beneficial when working with ROS, allowing multiple terminal views to be opened simultaneously.

### Visual Studio Code

Visual Studio Code is the chosen integrated development environment (IDE), which is seamlessly synced with GitHub. This IDE serves as the primary code compiler and editor throughout the project.

# ROS2

To facilitate the project's requirements, ROS2 is the chosen middleware framework. The installation instructions can be found at: [https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)

The provided instructions are followed meticulously, and the project will utilize the Humble version of ROS2.
