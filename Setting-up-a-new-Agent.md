## Building the Project
To build the project we can just run `colcon build --symlink-install` in the project directory, or (preferably) in the *workspace* directory. We use the `symlink-install` flag, so that script files (e.g., launch files), or CLIPS files, do not require a new build to be updated after making changes.
#### CLIPS PDDL Parser
We run the local version of the CLIPS PDDL parser, so no package is installed that provides that capabilities. 

To install it after building use:  ``sudo make install``
## Launching an Agent
Use the command `ros2 launch` to run the project. Set up a launch file for your specific agent in the bringup, and run: `ros2 launch cx_bringup <launch-file>`. Do not forget to define the spec you plan on using in the config file you are defining in the launch script, or to adapt the default `clips_executive.yaml`.

## Setting up a new Agent 
When setting up a new agent in the ROS CX, we need to follow a sequence of steps.
- Set up a CLIPS spec which defines which files to load and how the action mapping looks like
- Create a ROS launch file that specifies the parameters and nodes to start
- Create a PDDL domain description for integrated planning
- Create the CLIPS files that describe your actual agent behaviour
- Implement skills and define the action mappings to be used 
#### CLIPS Files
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

#### CLIPS Specs
The file `cx_bringup/params/clips_executive.yaml` stores the specs known from the Fawkes CX. Create a new a new spec containing parameter, init, and action mapping. An example might be:
```YAML
spec: demo
specs:
  demo:
	parameters:
	  coordination:
		mutex:
		  renew-interval: 5
		  max-age-sec: 15

	init:
	  #load the plugins
	  stage-1:
		- name: plansys2
		- name: clips_pddl_parser
		- name: skill_execution
	  #load clips files
	  stage-3:
		- name: psys2-planner-clips-plugin
		  file: pddl.clp
		- name: domain
		  file: <agent-directory>/domain.clp
		- name: action-execution
		  files:
			- <agent-directory>/print-action.clp
			- skills-actions.clp
	#map actions
	action-mapping:
	  say-hello: say{text="Hello ?(name)y", wait=true}
```

#### PDDL and Planning Integration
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

#### ROS Launch File
To launch your agent, you need to create a ROS launch file that defines the CX nodes that you want to launch and their launch arguments. To coordinate the startup, the a `cx_bringup` node is used. The bringup concept of ROS allows programmers to set up a state machine that allows for proper sequencing of the startup of nodes based on their dependencies.

Launch files are placed in  `cx_bringup/launch/<launch-file>` and follow the following structure:
```python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, SetEnvironmentVariable
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    bringup_dir = get_package_share_directory('cx_bringup')
    cx_dir = get_package_share_directory('cx_clips_executive')

    namespace = LaunchConfiguration('namespace')
    cx_params_file = LaunchConfiguration('cx_params_file')
    log_level = LaunchConfiguration('log_level')
    model_file = LaunchConfiguration('model_file')

    clips_executive_params_file = LaunchConfiguration(
        'clips_executive_params_file')

	# list of nodes to be managed
    lc_nodes = ["domain_expert", "problem_expert",
                "planner", "clips_features_manager", "clips_executive"]

    stdout_linebuf_envvar = SetEnvironmentVariable(
        'RCUTILS_CONSOLE_STDOUT_LINE_BUFFERED', '1')

    declare_log_level_ = DeclareLaunchArgument(
        "log_level",
        default_value='debug',
        description="Logging level for cx_node executable",
    )

    declare_namespace_ = DeclareLaunchArgument(
        'namespace', default_value='',
        description='Default namespace')

    declare_cx_params_file = DeclareLaunchArgument(
        'cx_params_file',
        default_value=os.path.join(bringup_dir, 'params', 'cx_params.yaml'),
        description='Path to the ROS2 cx_params.yaml file')

    declare_clips_executive_params_file = DeclareLaunchArgument(
        'clips_executive_params_file',
        default_value=os.path.join(
            bringup_dir, 'params', 'clips_executive.yaml'),
        description='Path to Clips Executive params file')

	# use this if you want to launch a plansys node using the same domain file the CX uses  
	declare_model_file_cmd = DeclareLaunchArgument(
        'model_file',
        default_value=os.path.join(cx_dir + "/clips/<agent-directory>/<domain-file>.pddl"),
        description='PDDL Model file')
        
    plansys2_node_cmd = Node(
        package='cx_bringup',
        executable='plansys_node',
        output='screen',
        namespace=namespace,
        parameters=[
            {
                'model_file': model_file,
            },
            cx_params_file
        ])

    cx_node = Node(
        package='cx_bringup',
        executable='cx_node',
        output='screen',
        emulate_tty=True,
        namespace=namespace,
        parameters=[
            cx_params_file,
            clips_executive_params_file
        ],
        arguments=['--ros-args', '--log-level', log_level]
        # arguments=[('--ros-args --log-level debug')]
    )

    cx_lifecycle_manager = Node(
        package='cx_lifecycle_nodes_manager',
        executable='lifecycle_manager_node',
        name='cx_lifecycle_manager',
        output='screen',
        emulate_tty=True,
        namespace=namespace,
        parameters=[{"node_names_to_manage": lc_nodes}]
    )

	# use a skill node if you want to be able to interface with externally provided skills, these might be started using an external launch file as below:
    example_skill_node = Node(
		package='cx_example_skill_nodes',
		executable='skills_launch_node',
		name='<skill-node-name>',
		output='screen',
		emulate_tty=True,
		parameters=[]
	)
    

    # The lauchdescription to populate with defined CMDS
    ld = LaunchDescription()

    ld.add_action(stdout_linebuf_envvar)
    ld.add_action(declare_log_level_)

    ld.add_action(declare_namespace_)
    ld.add_action(declare_cx_params_file)
    ld.add_action(declare_clips_executive_params_file)
    ld.add_action(declare_model_file_cmd)

    ld.add_action(plansys2_node_cmd)
	ld.add_action(example_skill_node)
    ld.add_action(cx_node)
    ld.add_action(cx_lifecycle_manager)

    return ld
```
