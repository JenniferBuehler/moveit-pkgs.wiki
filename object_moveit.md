The package [object_moveit][object_moveit] provides the "MoveIt! Collision Object generator"
[described on this wiki page][object_info_wiki]
along with other useful functions related to MoveIt!, for example a MoveIt! collision matrix
manipulator in class [MoveItCollisionMatrixManipulator][MoveItCollisionMatrixManipulator].

The package is called "object_moveit" because it focuses on the MoveIt! support of objects received as
[Object.msg][Object.msg] messages, or with the [ObjectInfo.srv][ObjectInfo.srv] service.
Please also refer to the [general-message-pkgs][general-message-pkgs] which contains the general
object message and service.

[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[object_moveit]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/object_moveit
[object_info_wiki]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[MoveItCollisionMatrixManipulator]: https://github.com/JenniferBuehler/moveit-pkgs/blob/master/object_moveit/include/object_moveit/MoveItCollisionMatrixManipulator.h
