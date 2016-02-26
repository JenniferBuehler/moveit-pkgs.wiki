The recognition of objects is handled by several nodes.
There is a dataflow of object information between those nodes, which is explained
in the following.
Particular notion is given to ROS parameters required to connect the data flow.

[[https://github.com/JenniferBuehler/moveit-pkgs/wiki/images/ObjectPipeline.png|ObjectPipeline]]

**Node 1. Object information service**

The "Object information service" can be any node providing a service to request
the most recently known information of objects. This can be a database, or 
ia Gazebo plugin as the one provided in the package [gazebo_state_plugins][gazebo_state_plugins]
(also described on [this wiki page of gazebo-pkgs][gazebo_object_info_wiki]).

This node provides a service of type *object_msgs/ObjectInfo.srv*
(to be found in repository [general-message-pkgs][general-message-pkgs]) which can
be used to retrieve object information.

**Node 2. MoveIt! collision object generator**

The "MoveIt! collision object generator" in package [object_moveit][object_moveit]
subscribes to messages of type [object_msgs/Object][Object.msg] 
(to be found in repository [general-message-pkgs][general-message-pkgs]),
converts them to the right message type accepted by MoveIt!, and then forwards
that information to MoveIt! every time such a [object_msgs/Object][Object.msg] message arrives.

The collision object generator is a node which constantly runs in the background and
should have been launched with
*object_moveit/launch/collision_object_generator.launch*.

The parameters of this ROS node can be set in:

``rosed object_moveit CollisionObjectsGenerator.yaml``

* Make sure that *moveit_get_planning_scene_topic* and *collision_object_topic* are
    set to the right topic names of MoveIt!, but the defaults should normally work.
* Important is the parameter *request_object_service* which has to be the same as
    in the object information service (see Node 1. above).
* Also pay attention to the *world_objects_topic* which will need to be the same
    for the object detection (see Node 3. below).
* *use_planning_scene_diff* usually should be true as this works better, but you may
    also try to use *false* instead.

*Note*  
The collision object generator *only* queries the object
information in cases in which the geometry has to be re-aquired because the
MoveIt! node lost information about the object (e.g. the MoveIt! node is restarted).
This is necessary when only the *first* Object.msg message contains the geometry,
and follow-up messages only contain the current pose of the object.
This is why it is labeled "[Fallback]" an the graphic above.
Otherwise, the collision object generator is independent of the object
information.
The dependency is only linked to a service of type [object_msgs/ObjectInfo.srv][ObjectInfo.srv],
so the "object information" can be exchanged with any implementation
providing this service.


**Node 3. Object recognition**

The "object recognition" represents any object recognizer implementation.
For each object recognized, the node is expected to send out an [object_msgs/Object][Object.msg]
message which can be received by the MoveIt! collision object
generator (Node 2 above).

Object recognition can happen continuously (Object.msg messages sent repeatedly)
or only at random times when the object is recongized.

*Note:* Given that the object is expected to move (e.g. after it has been
picked up by the robot), it is better to have messages repeatedly being
sent, so that MoveIt! can consider it in future motion plans.


**Why so many nodes?**

The justification for this set-up is as follows:

* The object recognition should plug in with any other algorithm, in
    place of the object recognition (Node 3 above).
    Hence, the object recognition should be its own package which can be replaced individually.
* There will always be a need for a separate MoveIt! collision object generator (Node 2 above)
    which specifically sends on any object information to MoveIt!. This should be a node which
    can work with any way the object information is obtained - be it with a fake object recognition
    as described in [the gazebo-pgks wiki][gazebo_object_info_wiki], or a real
    object recognition. It should also not depend on any specific implementation such as the Gazebo
    object information service.
    Hence, it must be its own package.
* The object information service (Node 1 above) is specifically to obtain
    messages in the standard [object_msgs/Object][Object.msg] format. When using Gazebo,
    this is the *only* node which is a Gazebo plugin which
    *directly* queries Gazebo. There should not have to be other nodes which act as a
    Gazebo plugin.
* The general implementation of *object_msgs* was decided upon at the time to avoid
    dependencies of any of the packages to a specific message package, like for example
    [object_recognition_msgs][object_recognition_msgs]. While it would be good to use 
    a common message type like [object_recognition_msgs/RecognizedObject][RecognizedObject.msg] instead, it 
    will require a bit more work to make it compatible with [moveit_msgs/CollisionObject][CollisionObject.msg],
    which has the "primitives" field. Aside from that,
    specific services (like *ObjectInfo.srv*) have to be added as a message package anyway.
    A future migration away from [object_msgs][object_msgs] to
    [object_recognition_msgs][object_recognition_msgs] is possible,
    but it will require a bit more work.


*Additional info:* The package [gazebo_state_plugins][gazebo_state_plugins] which provides
an object information service for Gazebo, also offers
the functionality to publish *all* gazebo objects such that they
are received by the MoveIt! collision object generator directly, without the
"detour" around the fake object recognition. But we want more control, in that we
want it to use *only* the objects which we have explicitly set
as "recognized", and *only* for the duration as they have been set to be "recognized".
This more closely mimmicks the behaviour of a real object recognition system.



## Tutorial: test the pipeline with the Jaco arm in Gazebo

This tutorial demonstrates how the object information pipeline can be tested.
As an example, the Jaco arm is used, which can be found in the repository
[jaco-arm-pkgs][jaco-arm-pkgs] which you will need to install /  add to your catkin workspace.
The tutorial will also require you to have the packages of repository [gazebo-pkgs][gazebo-pkgs].

* The object information service used in this tutorial is the "Gazebo object information" service
described on [this gazebo-pkgs wiki page][gazebo_object_info_wiki]. 
* The object recognition is the "fake object recognition" also described on [the same gazebo-pkgs wiki page][gazebo_object_info_wiki]. 


**Step 1. Load required parameters for object information service and fake object recognition**

First, you need to set the required ROS parameters for loading the Gazebo "World plugin" (see also
[this gazebo-pkgs wiki page][gazebo_world_plugins]). This will be needed as soon as Gazebo is launched.
At the same time, this launch file loads up the MoveIt! collision object generator:

``roslaunch object_moveit gazebo_object_recognition.launch``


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

``rosed object_moveit CollisionObjectsGenerator.yaml`` 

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
[object_moveit]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/object_moveit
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
