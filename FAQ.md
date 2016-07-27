1. How to add STOMP planner to MoveIt config package?
   
   This [package](https://github.com/ros-industrial/industrial_moveit/tree/indigo-devel/stomp_test_kr210_moveit_config) is a great example for items related to setting up STOMP. To setup STOMP it requires two new files and modification to the move_group.launch file as described below.

   * Step 1 - Create required files:
     * [Config File](https://github.com/ros-industrial/industrial_moveit/blob/indigo-devel/stomp_test_kr210_moveit_config/config/stomp_config.yaml)
     * [Planning Pipeline File](https://github.com/ros-industrial/industrial_moveit/blob/indigo-devel/stomp_test_kr210_moveit_config/launch/stomp_moveit_planning_pipeline.launch.xml)
   * Step 2 - Make changes to the move_group.launch file:
     * Add argument to the file [here](https://github.com/ros-industrial/industrial_moveit/blob/indigo-devel/stomp_test_kr210_moveit_config/launch/move_group.launch#L17). `<arg name="pipeline" default="stomp"/>`
     * Change the value [here](https://github.com/ros-industrial/industrial_moveit/blob/indigo-devel/stomp_test_kr210_moveit_config/launch/move_group.launch#L26) from ompl to `$(arg pipeline)`

