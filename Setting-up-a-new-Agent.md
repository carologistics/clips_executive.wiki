# Setting up a new Agent
Preface: This articles assumes that the reader is familiar with the basic concepts of the CLIPS-Executive as explained in TODO: Link to concepts of CX.

When setting up a new agent in the ROS CX, we need to follow a sequence of steps.
- Create a ros2 package and configuration files for your agent
- Create a ROS launch file that specifies the parameters and nodes to start
- Set up a CLIPS spec which defines which files to load and how the action mapping looks like
- Create a PDDL domain description for integrated planning
- Create the CLIPS files that describe your actual agent behaviour
- Implement skills and define the action mappings to be used 

## 1 Agent Package Setup

### 1.1 Initial Package Setup
Let us start by creating a new workspace with an empty package inside.

```bash
mkdir -p ~/tutorial_ws/src/cx_tutorial_agent/{launch,params,tutorial-agent}
cd ~/tutorial_ws/src
ros2 pkg create --build-type ament_cmake cx_tutorial_agent
```
Then, we will adjust the CMakeLists.txt file:
right before the `ament_package()` call, insert the folowing line
```CMake
install(DIRECTORY tutorial-agent launch params DESTINATION share/${PROJECT_NAME})
```
This installs the important directories in the share directory.

### 1.2 Configuration files
Then, lets add some basic configuration files in the `params` directory.

First, the basic settings for the clips engine itself in a file `clips_manager.yaml`:
```YAML
clips_manager:
  ros__parameters:
    # logs clips activities in a file at the location of ros logs
    log_clips_to_file: true
    # CLIPS events to log.
    watch: [rules, facts]
```
We will enable additional logging to files, which is a handy feature as this file will provide extensive information about the execution trace.
Also, for this tutorial, we will configure the CLIPS engine to watch facts and rules. For further information, conuslt the CLIPS basic programming guide.

Next, a `clips_executive.yaml` which will contain the main configuration of the agent we build with the following content:
```YAML
clips_executive:
  ros__parameters:

    # Sets the frequency, in which the clips agenda is being refresh
    # inside the CX (in HZ)
    refresh_rate: 1

    # If set to true, will trigger the assertion of a (time (now)) fact in
    # each loop. This can be used to trigger loop events in CLIPS.
    assert_time_each_loop: true

    unwatch_facts: ["time"]
    unwatch_rules: ["time-retract"]
```
This file is utilized in order to configure the agent itself. It is currently incomplete and we will add to it later on.
For now, we only configure the refresh rate of the CLIPS engine as well as the feature to have the current time in the environment, while also silencing the facts and rules around it, as they would continuously spam our log.


Lastly, a `clips_features_manager.yaml` file with the following content:
```YAML
clips_features_manager:
  ros__parameters:
    clips_features_list: ["clips_pddl_parser", "skill_execution"]
    clips_features:
      clips_pddl_parser:
        plugin: "cx::ClipsPddlParserFeature"
      skill_execution:
        plugin: "cx::SkillExecutionFeature"
```
This configures additional features for the CLIPS-Executive (see TODO article about clips features).
For this tutorial, we will utilize two features, one to automatically parse PDDL domain files to clips, and one to allow  the agent to request  request the execution of actions through external components.

## 2 Launch File
To launch the CLIPS-Executive, we will create a launch file `agent.launch.py` in `~/tutorial_ws/src/cx_tutorial_agent/launch/` with the following content:

```Python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, SetEnvironmentVariable
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    cx_tutorial_dir = get_package_share_directory('cx_tutorial_agent')

    clips_manager_params_file = LaunchConfiguration(
        'clips_manager_params_file')
    clips_executive_params_file = LaunchConfiguration(
        'clips_executive_params_file')
    clips_features_manager_params_file = LaunchConfiguration(
        'clips_features_manager_params_file')

    lc_nodes = ["clips_features_manager", "clips_executive"]

    declare_clips_manager_params_file = DeclareLaunchArgument(
        'clips_manager_params_file',
        default_value=os.path.join(cx_tutorial_dir, 'params', 'clips_manager.yaml'),
        description='Path to the file containing clips_manager node params')
    declare_clips_executive_params_file = DeclareLaunchArgument(
        'clips_executive_params_file',
        default_value=os.path.join(
            cx_tutorial_dir, 'params', 'clips_executive.yaml'),
        description='Path to the file containing clips_executive node params')
    declare_clips_features_manager_params_file = DeclareLaunchArgument(
        'clips_features_manager_params_file',
        default_value=os.path.join(
            cx_tutorial_dir,
            'params',
            'clips_features_manager.yaml'),
        description='Path to the file containing clips_features_manager params')

    cx_node = Node(
        package='cx_bringup',
        executable='cx_node',
        output='screen',
        emulate_tty=True,
        parameters=[
            # Important to let CLIPS know where the executive and features
            # config is
            {"agent_dir": cx_tutorial_dir},
            {"clips_executive_config": clips_executive_params_file},
            {"clips_features_manager_config": clips_features_manager_params_file},
            clips_features_manager_params_file,
            clips_manager_params_file,
            clips_executive_params_file
        ]
    )

    cx_lifecycle_manager = Node(
        package='cx_lifecycle_nodes_manager',
        executable='lifecycle_manager_node',
        name='cx_lifecycle_manager',
        output='screen',
        emulate_tty=True,
        parameters=[{"node_names_to_manage": lc_nodes}]
    )

    # The lauchdescription to populate with defined CMDS
    ld = LaunchDescription()

    ld.add_action(declare_clips_manager_params_file)
    ld.add_action(declare_clips_executive_params_file)
    ld.add_action(declare_clips_features_manager_params_file)

    ld.add_action(cx_node)
    ld.add_action(cx_lifecycle_manager)

    return ld
```
This launch file utilizes a basic clips_executive lifecycle node of the [`cx_bringup` package](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_bringup/src/cx_node.cpp) and passes the path and configurations of this tutorial package to the managed nodes.
It is important to not only pass the configurations, but also the paths to the configuration files to the `cx_node`, as we did here:
```Python
            {"agent_dir": cx_tutorial_dir},
            {"clips_executive_config": clips_executive_params_file},
            {"clips_features_manager_config": clips_features_manager_params_file},
```
The reason for that is simple, we also need that information from within the CLIPS environment, hence the node needs to pass this through.

Now after building the pacakge, we can launch the package, however, it will not do anything interesting yet...
```bash
cd ~/tutorial_ws/
colcon build --symlink-install
source install/setup.bash
ros2 launch cx_tutorial_agent agent.launch.py
```
## 3 Agent

In a first step, we need to create the CLIPS files that we will use to program our agent. While technically it should be possible to put these anywhere with proper pathing, I had limited success with that. Therefore, the most reliable way is to put them into the directory:

`cx_clips_executive/src/cx_clips_executive/clips/`

Within this directory, you can create a new directory with any name. To keep this general, we will call it `<agent-directory>` in the following. In the directory should go all the CLIPS files that you use to implement your agent. General CX concepts are already part of the project and therefore need not be included. 

Similarly, a PDDL domain file might also be stored here. It needs to be loaded from within CLIPS using the `(parse-pddl-domain (path-resolve "<agent-directory>/<domain-file>.pddl"))` function.

A basic CX agent should have the following functionality:
- setting up the initial state
- defining the types of goals and their formulation condition (e.g, world state)
- defining a goal selection mechanism (e.g, priority, precondition-based)
- defining a goal expansion mechanism (e.g., planner call, plan library, pre-defined plan)
- defining an action execution mechanism (e.g., skill call, other function call, mockup)

### PDDL and Planning Integration
The CX is designed to integrate natively with domain descriptions provided in PDDL. Recall the PDDL file loaded using `parse-pddl-domain` from above. The domain description provided in the PDDL file is used two-fold. On the CLIPS side, it populates `domain-object-type` and `domain-predicate` facts, which the possible object types and predicates, as relevant to planning. On the planner side, it provides the planning domain definition as usual with PDDL. The planning problem instance is defined by the current state of our world knowledge (i.e., the `domain-fact` and `domain-object` facts) and by the planning goal passed on call:

```CLIPS
;plan for the goal <goal-id> based on <goal-description> (in PDDL)
(pddl-request-plan <goal-id> "<goal-description>")
```

#### Actions and Action Mapping
Actions are mapped onto executable skills via the action-mapping of the CLIPS specs. Skills are realised as ROS2 nodes, inheriting from *SkillExecution* and managed through the SkillExecutionFeature. By default (i.e., when you base your action execution on the default execution model), the *SkillExecutionFeature* looks up available skill nodes from the list of running *SkillExecution* nodes. Upon invocation the ``perform_execution`` function is called, which implements the (launch) functionality, and again might communicate with a different system. The state of the execution is periodically queried through a CLIPS rule (this will be changed in future versions) and the resulting state updates are applied on the CLIPS side. 

Skill nodes should be started through a launch file.  On the most basic level, a skill
can be launched using 4 commands:

```C++
auto example_node = std::make_shared<cx::ExampleSkill>("<ID>", "<action-name>", <rate>); // where ExampleSkill is inherits from SkillExecution, which inherits from ROS2 LifecycleNode

//configure the node
example_node->
	set_parameter(rclcpp::Parameter(<parameters>));
example_node->
	trigger_transition(lifecycle_msgs::msg::Transition::TRANSITION_CONFIGURE);

//launch the node
rclcpp::spin(example_Node->get_node_base_interface());
```

This kind of skill execution abstraction, allows the integration of various different sub-system calls through a unified interface on the CLIPS level. 

