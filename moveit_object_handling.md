The package [moveit_object_handling][moveit_object_handling] provides the "MoveIt! Collision Object generator"
[described on this wiki page][object_info_wiki]
along with other useful functions related to MoveIt!, for example a MoveIt! collision matrix
manipulator in class [MoveItCollisionMatrixManipulator][MoveItCollisionMatrixManipulator].

The package is called "moveit_object_handling" because it focuses on the MoveIt! support of objects received as
[Object.msg][Object.msg] messages, or with the [ObjectInfo.srv][ObjectInfo.srv] service.
Please also refer to the [general-message-pkgs][general-message-pkgs] which contains the general
object message and service.

[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[moveit_object_handling]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/moveit_object_handling
[object_info_wiki]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[MoveItCollisionMatrixManipulator]: https://github.com/JenniferBuehler/moveit-pkgs/blob/master/moveit_object_handling/include/moveit_object_handling/MoveItCollisionMatrixManipulator.h
