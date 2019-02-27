This package provides a MoveIt! plugin to execute robot trajectories. It adds the option to move the robot itself in the world (with its positional 'virtual joint'), in addition to execute regular joint trajectories (e.g. with its arm).

See also [this jaco-arm-pkgs wiki page (Section 6)](https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Setup-Jaco-with-MoveIt#6-integration-with-controllers-optional)
for an example on how to integrate it with the Jaco arm.

This is essentially a variation of [moveit_plugins/moveit_simple_controller_manager](http://wiki.ros.org/moveit_simple_controller_manager),
only that this implementation here supports only *one* type of controller: The "FollowRobotTrajectory" type.
Instead, it also supports navigation of Multi-DOF trajectories in which (1) a **virtual joint** is
given and the trajectory given for it is the path for the robot to navigate (2) a regular
joint trajectory for the arm is given.

This implementation supports the same configuration as for
[moveit_plugins/moveit_simple_controller_manager](http://wiki.ros.org/moveit_simple_controller_manager),
but only can add controllers of type "FollowRobotTrajectory".

Accordingly, parameters in the .yaml config are to be in the following format:

```
virtual_joint_name: <name of virtual joint>
path_navigation_action_topic: /navigate_path
joint_trajectory_action_topic: /jaco/joint_trajectory_action
controller_list:
 - name: choose-any-name
   action_ns: <not-currently-used>
   type: FollowRobotTrajectory
   default: true
   joints:
     - virtual_joint
     - arm_joint_1
     - arm_joint_2
     - arm_joint_3
     - ...
```

You can also find this template in the config folder:

``rosed moveit_controller_multidof moveit_multidof_controllers_template.yaml``

Note that

* the type "FollowRobotTrajectory" has to be specified and
* the "virtual_joint_name" can be specified. If it is not specified, then the robot is considered immobile, and only
    joint trajectory actions are supported.
* The topic for the joint trajectory action needs to be specified, and
* optionally also specify the path navigation topic if robot is mobile.
* The list of joints must include all joints including the virtual joint.
* The parameter *action_ns* doesn't have to be specified as it is not used
  at the moment, but it should be declared because otherwise the parameters can't be
  read uniformly with the code of MoveItSimpleControllerManager.

If you are using the jaco example, you can adjust the parameters in the following .yaml file:

``rosed jaco_moveit moveit_multidof_controllers.yaml``


### Under development

The package is in beta and will receive more testing in the near future.
