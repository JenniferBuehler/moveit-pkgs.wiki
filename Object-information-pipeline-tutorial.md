This tutorial demonstrates how the object information pipeline can be tested.
As an example, the Jaco arm is used, which can be found in the repository
[jaco-arm-pkgs][jaco-arm-pkgs] which you will need to install /  add to your catkin workspace.
The tutorial will also require you to have the packages of repository [gazebo-pkgs][gazebo-pkgs].

* The object information service used in this tutorial is the "Gazebo object information" service
described on [this gazebo-pkgs wiki page][gazebo_object_info_wiki]. 
* The object recognition is the "fake object recognition" also described on [the same gazebo-pkgs wiki page][gazebo_object_info_wiki]. 

Please also refer to [this wiki page][object_info_wiki] for a description of the object information pipeline.

**Step 1. Load required parameters for object information service and fake object recognition**

First, you need to set the required ROS parameters for loading the Gazebo "World plugin" (see also
[this gazebo-pkgs wiki page][gazebo_world_plugins]). This will be needed as soon as Gazebo is launched.
At the same time, this launch file loads up the MoveIt! collision object generator:

``roslaunch moveit_object_handling gazebo_object_recognition.launch``


**Step 2. Start up Gazebo, MoveIt! and RVIz**

First, start jaco_on_table with joint controls in Gazebo:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|Gazebo]]

And then, in another terminal, also start MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|Gazebo]]

**Step 3. Spawn a cube in Gazebo**

Spawn a cube named "cube1" into the gazebo world. For example, 
drop it at height *z=1* so that it falls on the table.

In a new terminal:

``rosrun gazebo_test_tools cube_spawner cube1 0 0 1``

This test spawner takes as agruments:

* the name of the cube which you must use later to refer to it
* The x,y,z coordinates where to spawn the cube

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCube.png|Gazebo]]

**Step 4. Test Gazebo object information**

Now test if the object information service of Gazebo is working.
You may use the same terminal which you just used to spawn the
object:

``rosrun gazebo_state_plugins gazebo_request_object_info cube1``

Details about the cube should be printed.
If this does not work, please refer to this [gazebo-pkgs wiki page][gazebo_object_info_wiki] for more details.

**Step 5. Check if the cube is seen in RViz**

This is a "sanity check": 
Check whether MoveIt! also got the cube as collision object,
which you should see in the RViz window.

The cube **should not appear** as bright green cube
where it has been spawned in Gazebo!

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|Gazebo]]

If it is visible, make sure the following ROS parameter is set to false:

```yaml
gazebo_state_plugins/publish_world_objects: false
```

This ROS parameter is set with the following yaml file, which was loaded by the launch file in Step 1:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

For more information about this subject, please also refer to the
[this gazebo-pkgs wiki page][gazebo_object_info_wiki].
After you set the parameter to false, start the tutorial from the beginning again.


**Step 6. "Recognize" the cube**

Now you can "recognize" the cube so that it gets forwarded as collision object
to MoveIt!. Because our example set-up does not have sensors
and real object recognition running, we are going to do this manually, using
the "fake" object recognition in the gazebo-pkgs repository. 
The "fake object recognisier" is a node which continuously "recognises" the 
specified objects in the scene (in this case, it queries Gazebo to do this).
It then publishes its current details to Moveit!.

You can start the fake object recognition for "cube1" with the following command.

``rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 1``

**Step 7. Check for the cube in RViz again**

After we have "recognized" the object, the cube should now be seen
in RViz in **bright green** at the exact same pose as it is in Gazebo.

If the cube does *not* pop up in Gazebo, probably the publishers/subscribers
and servers/clients are not properly connected.

The table should **not appear in red!**. This would mean that MoveIt detects a collision
with the table (which is actually part of the robot in the URDF of the jaco_on_table example).
While this may seem reasonable, it will actually detect the robot as in state "collision" and
therefore prohibit motion planning. So we have to disable MoveIt! collisions with the table.

The image below shows table in collision on the left (this is how it *should not* look like),
and without collision on the right.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubeBothScenarios.png|Gazebo]]

If the table appears red, check the YAML parameter *allowed_collision_links* which should
contain the link name of the robot which is allowed to collide with objects (in the case of jaco_on_table, it
is *"table_top"*).

``rosed moveit_object_handling CollisionObjectsGenerator.yaml`` 

Unfortunately, allowing collisions between all MoveIt! collision objects and the table top,
means that now when the robot picks up the object and moves it around,
it will also be allowed to collide with the table. A way to fix this would be to spawn
a MoveIt! collision object *instead* of the table top, with exactly the same shape and position
as the table top. This would make the table a "separate" collision entity of the robot.     
Because this is only a test scenario, this is not implemented at this stage. The small risk
for collisions of the object and the table are acceptable in this testbed.
The arm itself will still not be allowed to collide with the table (i.e. with the robot itself).
The rule will only apply to the MoveIt *collision objects* (bright green in RViz).



[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins 
[moveit_object_handling]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/moveit_object_handling
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/general-message-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[gazebo_object_info_wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[gazebo_world_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Gazebo-world-plugins
[object_info_wiki]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
