**Important Note: on the older Indigo or Jade versions, you need use ``indigo`` branch!**

### Dependencies
 
* [geometric_shapes][geometric_shapes] (on Indigo or Jade, you need [shape_tools][shape_tools] instead: ``sudo apt-get install ros-indigo-shape-tools``)
* [moveit_core][moveit_core]
* [moveit_ros_planning_interface][moveit_ros_planning_interface]
* [moveit_planners_ompl][moveit_planners_ompl]
* [moveit_ros_visualization][moveit_ros_visualization]
* [eigen_conversions][eigen_conversions]
* [roslint][roslint] (only while the packages are still in beta)
* [object_msgs][object_msgs] from repository [general-message-pkgs][general-message-pkgs]
* This repository itself: [moveit-pkgs][moveit-pkgs]

**Installation**

Install the dependencies (most of the MoveIt packages come with the `ros-<distro>-moveit` package, but in case you would like a light install, this lists the MoveIt packages you really need):

```
sudo apt-get install \
    ros-<distro>-moveit-core \
    ros-<distro>-moveit-ros-planning-interface \
    ros-<distro>-moveit-planners-ompl \
    ros-<distro>-moveit-ros-visualization \
    ros-<distro>-geometric-shapes \
    ros-<distro>-eigen-conversions \
    ros-<distro>-roslint
```
Also, if you would like to use the MoveIt simple controller manager:

```
sudo apt-get install ros-<distro>-simple-controller-manager
```


Follow instructions on [general-message-pkgs][general-message-pkgs-install] to install
the message package dependencies.

Then, add the git repository to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/moveit-pkgs.git
```

*Hint*: Alternatively to cloning the repositry directly into the catkin source folder, you
may also clone the repository elsewhere and then create a softlink to the main folders
in your catkin source directory:    
``ln -s <path to moveit-pkgs>`` 
 
To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```


   
[eigen_conversions]: http://wiki.ros.org/eigen_conversions
[moveit_core]: http://wiki.ros.org/moveit_core
[moveit_ros_planning_interface]: http://wiki.ros.org/moveit_ros_planning_interface
[roslint]: http://wiki.ros.org/roslint
[moveit-pkgs]: https://github.com/JenniferBuehler/moveit-pkgs
[shape_tools]: http://wiki.ros.org/shape_tools
[geometric_shapes]: http://wiki.ros.org/geometric_shapes 
[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[general-message-pkgs-install]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/README.md 
[object_msgs]: https://github.com/JenniferBuehler/general-message-pkgs/tree/master/object_msgs
[moveit_ros_visualization]: http://wiki.ros.org/moveit_ros_visualization
[moveit_planners_ompl]: http://wiki.ros.org/moveit_planners_ompl