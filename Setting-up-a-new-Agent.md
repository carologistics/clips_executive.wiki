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

### Initial Package Setup

Let us start by creating a new workspace with an empty package inside.

```shell
mkdir -p ~/tutorial_ws/src/cx_tutorial_agent/{launch,params,tutorial-agent}
cd ~/tutorial_ws/src
ros2 pkg create --build-type ament_cmake cx_tutorial_agent
```

Then, we will adjust the CMakeLists.txt file: right before the `ament_package()` call, insert the folowing line

```cmake
install(DIRECTORY tutorial-agent launch params DESTINATION share/${PROJECT_NAME})
```

This installs the important directories in the share directory.

### 1.2 Configuration files

Now, let's add a basic configuration files in the `~/tutorial_ws/src/cx_tutorial_agent/params` directory. 

The params directory stores parameters that are used to configure the plugins (features) you want to load, which clips files to included, the action mapping (we'll get into thislater), and additional parameters like IP addresses and ports that you can use within your agent.

First, we configure the basic settings for the clips engine. We will create a file called `agent.yaml` (however, this file can be named however you want, since we need to specify it in the launch file). The first section of this YAML file will look something like this:

```yaml
clips_manager:
  ros__parameters:
    # logs clips activities in a file at the location of ros logs
    log_clips_to_file: true
    # CLIPS events to log.
    watch: [rules, facts]
```

We enable additional logging of the CLIPS environment to a distinct file. This is a handy feature as this file will provide extensive information about the execution trace. Also, for this tutorial, we will configure the CLIPS engine to watch facts and rules (For further information about what can be watched and, consult the CLIPS basic programming guide).

Next, we will start creating a basic configuration of our agent itself. For this we will add a new section to our `agent.yaml` file as follows:

```yaml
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

	# Add core CLIPS code for basic CX functionality
	init:
		- name: clips-executive
		  files:
          - core/plan.clp
          - core/goal.clp
          - core/domain.clp
          - core/skills.clp
          - core/worldmodel.clp
          - core/wm-config.clp
          - core/wm-domain-sync.clp
			  
```

We have set the refresh rate of the CLIPS environment and unwatched some information regarding the time, as this would clutter our logs without much additional information. 

Finally, we also defined some core CLIPS files to be loaded into our environment. These files are part of the standard functionality provided by the CX for goal reasoning, domain and skill handling, and world model management. Including these files here, allows us to work with a functioning bare minimum setup.

Currently, our config is incomplete and we will add to it later on.

Lastly, we create a `clips_features_manager.yaml` file with the following content:

```yaml
clips_features_manager:
  ros__parameters:
    clips_features_list: ["clips_pddl_parser", "skill_execution"]
    clips_features:
      clips_pddl_parser:
        plugin: "cx::ClipsPddlParserFeature"
      skill_execution:
        plugin: "cx::SkillExecutionFeature"
```

This configures additional features for the CX. Features are a form of plugin for the CLIPS executive, which provide additional capabilities to our agent, that we can directly access within CLIPS.  (see TODO article about clips features). 

In this tutorial, we will utilize two features:
- the first feature allows us to parse planning domain descriptions written in PDDL into a set of CLIPS facts, allowing us to reason and plan over the same domain.
- the second feature allows the agent to request the execution of actions through external components. This allows us to have a hierarchical abstraction of the skills of our robot and to access many different skills (e.g., a skill for driving, a skill for grasping, and a skill for exploration) through a unified interface. 

Notice that features are defined two times. First there is a `clips_features_list`, and then there is `clips_features` which again has the names of all features. The reason for this structure is a technicality within ROS2 configurations that we have to adhere to. It is important that you enter the features that you want to load in both places.

We have now completed a basic configuration of our agent. However, we need a launch file to start all of the ROS2 components first. 
## 2 Launch File

To launch the CLIPS Executive, we will create a launch file `agent.launch.py` in `~/tutorial_ws/src/cx_tutorial_agent/launch/`.

Our launch file will consist of three main parts:
- first we load the config files we just created, define some launch configurations, and set environment variables and launch arguments for the different components. 
- then we define the ROS2 nodes we actually want to launch and pass them our desired configurations and arguments
- finally, we configure an order in which items are loaded using the `LaunchDescription` object and the `add_action` function.

```python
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
        default_value=os.path.join(cx_tutorial_dir, 'params', 'agent.yaml'),
        description='Path to the file containing clips_manager node params')
    declare_clips_executive_params_file = DeclareLaunchArgument(
        'clips_executive_params_file',
        default_value=os.path.join(
            cx_tutorial_dir, 'params', 'agent.yaml'),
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

This launch file utilizes a basic clips_executive lifecycle node of the [`cx_bringup` package](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_bringup/src/cx_node.cpp) and passes the path and configurations of this tutorial package to the managed nodes. It is important to not only pass the configurations, but also the paths to the configuration files to the `cx_node`, as we did here:

```python
            {"agent_dir": cx_tutorial_dir},
            {"clips_executive_config": clips_executive_params_file},
            {"clips_features_manager_config": clips_features_manager_params_file},
```

The reason for that is simple: we need that information from within the CLIPS environment, hence the node needs to pass this through.

Now we can build the package using colcon (which is the standard build tool for ROS2). Passing the `symlink-install` flag, creates symlinks to files instead of copies. Thus we can make changes to non-compiled files without re-triggering the colcon build. Note, however, that symlinks are created file-wise (so in case you add a file like a CLIPS source file, you need to re-trigger the build).
```bash
cd ~/tutorial_ws/
colcon build --symlink-install
```

We have now prepared everything to launch our agent. However, as you can imagine, it won't do much yet as we haven't implemented any.

```shell
source install/setup.bash
ros2 launch cx_tutorial_agent agent.launch.py
```

Implementing some basic behaviours will be the main content of the following session.

##  3 Agent

We can now start building our tutorial agent, which will show you the basics of how you can use CLIPS to model your desired behaviour and how you interact with some of the core features (remember: features are just like plugins for extending the capabilities of CLIPS).

In the previous parts we created the following directory: `~/tutorial_ws/src/cx_tutorial_agent/tutorial-agent`. This will be the home to all the CLIPS source code files that make up our agent. 

### A Brief Reminder on Goal Reasoning in the CX
Let us briefly go over some of the core concepts of goal reasoning in the CX before we continue with implementing our agent. Goals are the core data structure used by the CX. Each goal defines a small task that a robot can execute by using a planner to compute a sequence of actions. Goals are grouped by goal classes. Each goal is of a certain goal class. The class of a goal defines its abstract behaviour. For example, there could be a goal class `pick-up` which defines the behaviour of a robot moving to a certain location and picking up an item. A specific goal of that class would then define which location to go to and what item to pick up. The plan for the goal then is a sequence of actions that the robot can execute, in order to achieve picking up the defined item. 

In the CX goals follow a basic lifecycle.
- FORMULATED: Goals start their life in the formulated state. A goal is formulated, when, according to definitions defined in your agent, the goal is feasible and desirable to execute. Many goals of different classes might be formulated at each point in time.
- SELECTED: a user-defined selection mechanism picks one goal, amongst the formulated ones to create a plan for
- EXPANDED: a plan to reach the desired outcome of the goal is computed (or picked from a plan library/picking up a pre-defined plan) 
- DISPATCHED: the actions of the plan are executed.

Actions are usually executed through a skill call. I.e., invoking a lower level component of the robot through the interface provided by the skill feature. However, skills can also be some other function calls that can be executed straight from CLIPS or with the help of another feature (e.g., sending a message via the network), or just a mockup. 

As a result of the behaviour detailled above, a basic CX agent should have the following functionality:
- setting up the initial state
- defining the types of goals and their formulation condition (e.g, in which world state do we want which goal to be formulated)
- defining a goal selection mechanism (e.g, priority, precondition-based)
- defining a goal expansion mechanism (e.g., planner call, plan library, pre-defined plan)
- defining an action execution mechanism (e.g., skill call, other function call, mockup)
### Init Procedures
Let us first create a file `init.clp` in the directory `~/tutorial_ws/src/cx_tutorial_agent/tutorial-agent`. This file will handle our initial setup procedure. Specifically our goal here is to load a PDDL domain file, and add some functions and rules for the basic procedures. 

A basic principle of the CX is the fact `(executive-init)`. This fact is asserted once the CX finished loading all the features and core CLIPS files defined in your config.  Therefore, we can use this as a precondition in our rules as to only load them when the CX is already set up. 

Let us start writing our init file by parsing a PDDL domain file (note that we haven't created the file yet). 

```CLIPS
(defrule load-domain
  (executive-init)
  (not (domain-loaded))
=>
  (parse-pddl-domain (path-resolve "tutorial-agent/domain.pddl"))
  (assert (domain-loaded))
)
```

Once our domain is loaded, we can populate it with an initial state as follows:
```CLIPS
(deffunction domain-load-local-facts ()
	(assert
		(domain-fact (name clear) (param-values block1))
		(domain-fact (name clear) (param-values block2))
		(domain-fact (name clear) (param-values block3))
		(domain-fact (name on-table) (param-values block1))
		(domain-fact (name on-table) (param-values block2))
		(domain-fact (name on-table) (param-values block3))
		(domain-fact (name can-hold))
	)
	(assert 
		(domain-object (name block1) (type block))
		(domain-object (name block2) (type block))
		(domain-object (name block3) (type block))
	)
)

(defrule domain-load-initial-facts
	(domain-loaded)
=>
	(domain-load-local-facts )
	(assert (domain-facts-loaded))
)
```

This basically populates the facts and objects in our domain to indicate a state where all the objects are on the table and none of them are stacked.

To load our CLIPS source file, we need to add it to our config file `agent.yaml` as follows

```CLIPS
clips_executive:
  ros__parameters:

	....

    init:
		...
		- name: init
		  file: tutorial-agent/init.clp
```

This means that our file will be loaded by the CX after the files from the core are loaded. 

### A Word on PDDL and Planning Integration
Let us now define a simple PDDL domain for the blocksworld problem. This file can be used for planning, but is also the basis for our world model of our simple CX agent. 
```PDDL
(define (domain blocksworld)
(:requirements :strips :typing)

(:types
	block - object
)

(:predicates 
	(clear ?a)
    (on-table ?a)
    (can-hold)
    (holding ?a)
    (on ?a ?b)
)

(:action pickup
  :parameters (?b - block)
  :precondition (and (clear ?b) (on-table ?b) (can-hold))
  :effect (and (holding ?b) (not (clear ?b)) (not (on-table ?b)) 
               (not (can-hold))))

(:action putdown
  :parameters  (?b - block)
  :precondition (and (holding ?b))
  :effect (and (clear ?b) (can-hold) (on-table ?b) 
               (not (holding ?b))))

(:action stack
  :parameters  (?b - block ?u - block)
  :precondition (and  (clear ?u) (holding ?b))
  :effect (and (can-hold) (clear ?u) (on ?b ?u)
               (not (clear ?u)) (not (holding ?b))))

(:action unstack
  :parameters  (?b - block ?u - block)
  :precondition (and (on ?b ?u) (clear ?b) (can-hold))
  :effect (and (holding ?b) (clear ?u)
               (not (on ?b ?u)) (not (clear ?b)) (not (can-hold)))))
                      
)
```

Remember that we load this file in our `init.clp` using the function `(parse-pddl-domain (path-resolve "tutorial-agent/domain.pddl.pddl"))`.

While in a normal PDDL planning setting, you would provide an initial state and a goal to plan for, the CX is designed to integrate PDDL domain descriptions natively.  The domain description provided in the PDDL file is used two-fold. On the CLIPS side, it populates `domain-object-type` and `domain-predicate` facts, which are the possible object types and predicates, as relevant to planning. On the planner side, it provides the planning domain definition as usual with PDDL. The planning problem instance is defined by the current state of our world knowledge (i.e., the `domain-fact` and `domain-object` facts).

In our `init.clp`, we already populated `domain-fact` and `domain-object` facts to model our initial state. This initial state basically describes that all our objects are on the table and none are stacked. 

In this tutorial, we did not rely on using a planner but instead used pre-defined, fixed plans. However, the CX already comes with a feature that allows the integration of PlanSys2, the standard planning system of ROS2. If we were to load the planning feature, we could use the following call to compute plans for goals on demand.

```clips
;plan for the goal <goal-id> based on <goal-description> (in PDDL)
(pddl-request-plan <goal-id> "<goal-description>")
```

### Setting up a Simple Goal Class
Let us now set up a basic goal class for our agent together with rules for goal formulation, selection, and dispatching. For this we will create a new CLIPS source file called `goals.clp`, which we will add to the loader just like we did with `init.clp`.

Now we can create our first goal formulation rule:
```
(defrule goal-stack-all-formulate
	(domain-facts-loaded)
	(domain-loaded)
	(executive-init)
	(not
		(and
			(domain-object (type block) (name ?b))
			(not (domain-fact (name on-table) (param-values ?b)))
		)
	)
	(not (goal (class STACK-ALL)))
	=>
	(assert 
		(goal 
			(id STACK-ALL1) 
			(class STACK-ALL) 
			(params)
		)
	)
 
)
```

This rule can be read as follows: If the domain facts are loaded, the domain is loaded and the executive is initialised and there is no object of type block that is not on the table and no goal of class STACK-ALL has been created yet, create one. Note that our goal has no parameters. Usually parameters would be of a key-value type notation (e.g. `(params param-name1 param-value1 param-name2 param-values2`).

We now need a rule to select this goal. Since we only ever create one goal, we will just add a simple rule that always selects this goal when it exists:

```
(defrule goal-reasoner-select
	?g <- (goal (id ?goal-id) (mode FORMULATED))
	=>
	(modify ?g (mode SELECTED))
)
```

We will do the same for the commit stage and the dispatch stage:
```
(defrule goal-reasoner-commit
	?g <- (goal (mode EXPANDED))
	=>
	(modify ?g (mode COMMITTED))
)

(defrule goal-reasoner-dispatch
	?g <- (goal (mode COMMITTED))
	=>
	(modify ?g (mode DISPATCHED))
)

```

What is missing is a rule that takes us from SELECTED to EXPANDED. For this we need to assert a plan. This plan could be computed by a planner as discussed previously. But we will just assert one static plan for simplicity:

```
(deffunction plan-assert-action (?name $?param-values)
" Assert an action with a unique id."
	(bind ?id-sym (gensym*))
	(bind ?id-str (sub-string 4 (length$ ?id-sym) (str-cat ?id-sym)))
	(assert (plan-action (id (string-to-field ?id-str)) (action-name ?name) (executor "fawkes_skiller") (param-values $?param-values)))
)

(deffunction plan-assert-sequential (?plan-name ?goal-id $?action-tuples)
	(bind ?plan-id (sym-cat ?plan-name (gensym*)))
	(assert (plan (id ?plan-id) (goal-id ?goal-id)))
	(bind ?actions (create$))
	; action tuples might contain FALSE in some cases, filter them out
	(foreach ?pa $?action-tuples
		(if ?pa then
			(bind ?actions (append$ ?actions ?pa))
		)
	)
	(foreach ?pa $?actions
		(modify ?pa (id ?pa-index) (plan-id ?plan-id) (goal-id ?goal-id))
	)
)

(defrule goal-expander-demo-goal
	?g <- (goal 
			(id ?goal-id) 
			(class STACK-ALL) 
			(mode SELECTED)
		)

		=>
	(plan-assert-sequential (sym-cat STACK-ALL-PLAN- (gensym*)) ?goal-id
		(plan-assert-action pickup block2)
		(plan-assert-action stack block2 block1)
		(plan-assert-action pickup block3)
		(plan-assert-action stack block3 block2)
	)
	(modify ?g (mode EXPANDED))
)
```

We also added two helper functions that allow us to easier create static plans. These are just wrappers which automatically name and Note that all the plan-actions we assert are named the same way as in our planning domain. 

Our plan is now to pickup block2, stack it on block1, and then do the same with block3 on block2. 

### Actions and Action Mapping
The final piece of the CX puzzle is action mappings. With action mappings, we can take the  PDDL actions defined by our domain, and map them onto actual robot behaviour in the form of skills. 

Skills are realised as ROS2 nodes, inheriting from _SkillExecution_ and managed through the SkillExecutionFeature. By default (i.e., when you base your action execution on the default execution model), the _SkillExecutionFeature_ looks up available skill nodes from the list of active _SkillExecution_ nodes. Upon invocation the `perform_execution` function is called, which implements the (launch) functionality, and again might communicate with a different system. The state of the execution is periodically updated and the resulting state updates are applied on the CLIPS side to inform your agent.

Skill nodes should be started through a launch file. On the most basic level, a skill can be launched using 4 commands:

```c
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

To map your PDDL actions onto your skills, you can define a skill mapping in your config file (in our case the previously defined `agent.yaml`). 
```CLIPS
clips_executive:
  ros__parameters:

	....

    init:

	...
   # Map plan actions to skill strings.
    action_mapping:
      pickup:
        mapped_to: pick_object{object=b}
        executor: <skiller_id>
```

In this example it would look for a skiller with id `skiller_id` and ask it to execute it's action `pick_object` with the given parameters whenever we want to execute the action `pickup` from a PDDL plan for a goal.
### Concluding
If we now start our agent, we will see behaviour very different from before. Our agent now is actually able to create goals, select them, and execute the static plans we assigned to it. The only thing missing now is an action mapping for this action (or a mockup behavior). This is a good starting point for your own ventures with the CX. You can start by adapting the domain, or by creating your own skill executors! 