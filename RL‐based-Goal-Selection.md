# (WIP) Goal Selection using Reinforcement Learning

Initially, it is assumed that the [major-cleanup version of the ROS2 Clips Executive](https://github.com/fawkesrobotics/ros2-clips-executive/tree/tviehmann/major-cleanup) is used.
To make use of reinforcement-learning-based goal selection, the following CLIPS-Executive core files need to be loaded in:
- goal-rl.clp instead of goal.clp as the corresponding goal template features additional fact slots which are important for RL compatibility.
- reinforcementlearning.clp defines the CLIPS rules for RL-based goal selection.
- reset-game.clp handles resetting the environment during the training phase.
- all clips-based ros2 services and action servers need to be loaded as plugins.

Here is an example agent.yaml to show how these files need to be loaded:
```yaml
clips_manager:
  ros__parameters:
    environments: ["main"]
    main:
        plugins: ["executive",
                  "clips_pddl_parser",
                  "ament_index",
                  "config",
                  "create_rl_env_state",
                  "exec_goal_selection",
                  "get_domain_objects",
                  "get_domain_predicates",
                  "get_goal_list",
                  "get_goal_list_robot",
                  "set_rl_mode",
                  "get_free_robot",
                  "goal_selection",
                  "reset_cx",
                  "files"]
        log_clips_to_file: true
        watch: ["facts", "rules"]
        unwatch_facts: ["time"]
        unwatch_rules: ["time-retract"]

    ament_index:
      plugin: "cx::AmentIndexPlugin"
    
    config:
      plugin: "cx::ConfigPlugin"

    clips_pddl_parser:
      plugin: "cx::PddlParserPlugin"

    executive:
      plugin: "cx::ExecutivePlugin"
      publish_on_refresh: false
      assert_time: true
      refresh_rate: 10
    
    create_rl_env_state:
      plugin: "cx::CXCxRlInterfacesCreateRLEnvStatePlugin"

    exec_goal_selection:
      plugin: "cx::CXCxRlInterfacesExecGoalSelectionPlugin"

    get_domain_objects:
      plugin: "cx::CXCxRlInterfacesGetDomainObjectsPlugin"
    
    get_domain_predicates:
      plugin: "cx::CXCxRlInterfacesGetDomainPredicatesPlugin"

    get_goal_list:
      plugin: "cx::CXCxRlInterfacesGetGoalListPlugin"

    get_goal_list_robot:
      plugin: "cx::CXCxRlInterfacesGetGoalListRobotPlugin"

    set_rl_mode:
      plugin: "cx::CXCxRlInterfacesSetRLModePlugin"

    get_free_robot:
      plugin: "cx::CXCxRlInterfacesGetFreeRobotPlugin"

    goal_selection:
      plugin: "cx::CXCxRlInterfacesGoalSelectionPlugin"

    reset_cx:
      plugin: "cx::CXCxRlInterfacesResetCXPlugin"

    files:
      plugin: "cx::FileLoadPlugin"
      pkg_share_dirs: [CUSTOM PACKAGE NAME, "cx_goal_reasoning", "cx_reinforcement_learning_plugin"]
      load: [
        "clips/cx_goal_reasoning/plan.clp",
        "clips/cx_goal_reasoning/goal-rl.clp",
        "clips/cx_goal_reasoning/goal-tree.clp",
        "clips/cx_goal_reasoning/pddl-action.clp",
        "clips/cx_goal_reasoning/action-selection/sequential.clp",
        "clips/cx_goal_reasoning/reinforcementlearning.clp",
        "clips/cx_goal_reasoning/reset-game.clp",
        "clips/rl_plugin/rl-utils.clp",
        "clips/rl_plugin/create-rl-env-state-srv.clp",
        "clips/rl_plugin/exec-goal-selection-srv.clp",
        "clips/rl_plugin/get-domain-objects-srv.clp",
        "clips/rl_plugin/get-domain-predicates-srv.clp",
        "clips/rl_plugin/get-goal-list-srv.clp",
        "clips/rl_plugin/get-goal-list-robot-srv.clp",
        "clips/rl_plugin/set-rl-mode-srv.clp",
        "clips/rl_plugin/get-free-robot-action.clp",
        "clips/rl_plugin/goal-selection-action.clp",
        "clips/rl_plugin/reset-cx-action.clp",
        CUSTOM AGENT FILES HERE...
        ]
```

# Setting up a Reinforcement Learning Agent

To create a new RL agent, one can largely follow the [tutorial on setting up a regular agent](https://github.com/fawkesrobotics/ros2-clips-executive/wiki/Setting-up-a-new-Agent) without adding a rule for selecting a goal, i.e. setting the mode of a goal from FORMULATED to SELECTED. For that, a python-based RL agent is used which is given the current state of the environment and selects an executable action according to its policy.

## Goal Executability

The RL agent employs invalid action masking, filtering out all goals not executable in the current state. For that, it needs to be ensured that each goal fact's `is-executable` slot is set accordingly. This can be done by adding a rule for each goal checking if the goal's preconditions in the domain are fulfilled and setting the slot value to TRUE if this is the case. When a new goal has been selected all other goals are automatically set back to FALSE so that the custom executability rules can check the new state again.

## Environment Reset

During training, the environment needs to be reset at the end of each episode. For that, a well-defined initial state must be set which is done by calling `(save-facts reset-save)` **right after** loading all initial domain facts and objects. The saved fact-base is then loaded during each environment reset.\
To trigger the reset, the `rl-episode-end` fact must be asserted which features a `success` slot indicating if the episode reached a desired state (possible values: TRUE or FALSE).

## Custom environment class

While the already existing `cxrl_gym` implements most of the necessary gym-functions, a custom environment class is still needed to define the action space and to adjust the existing functions to fit the custom domain (e.g. adding special logging). This class inherits from `CXRLGym` and can overwrite the gym-specific functions (step, reset, action_masks, render, close). However, it is only necessary to define a function `generate_action_space` which returns a list of all possible action strings. An action string consists of the goal class and its parameters as follows: 
```python
"GOAL-CLASS#param-name1#param-value1#param-name2#param-value2#..."
```
This is done for all selectable goals and their different configurations. 

## CXRL Config

As the underlying multi-robot maskable PPO agent takes a lot of parameters, a config file is needed which sets parameters for the CXRL Node. In the following such a file is shown and the different components are explained:
```yaml
cxrl_node/custom_agent_rl_node:
  ros__parameters:
    package_dir: "cxrl_ws/src/cx_reinforcement_learning/cx_reinforcement_learning" # Path to cx_reinforcement_learning package

    agent_name: "TestAgent" # Name with which the agent will be saved/loaded
    rl_mode: "TRAINING" # RL-Mode, either "TRAINING", "EVALUATION" or "EXECUTION"
    number_of_robots: 1 

    training:
      retraining: false # if true, existing agent will be trained further; if false, a new agent will be generated
      max_episodes: 500 # maximum number of episodes per training session
      timesteps: 100000000 # maximum number of timesteps per training session

    env:
      entrypoint: "example_ws.custom_env:CustomEnv" # Reference to the custom environment

    model:
      learning_rate: 0.0003 
      gamma: 0.99
      gae_lambda: 0.95
      ent_coef: 0.0
      vf_coef: 0.5
      max_grad_norm: 0.5
      batch_size: 64
      n_steps: 50
      seed: 42
      verbose: 1
      time_based: false # For now keep at false
      n_time: 300
      deadzone: 5
      wait_for_all_robots: false # Wait for all robots to finish their goal before updating the policy
```
In this tutorial it is assumed that the config is saved as `rl-config.yaml` in the `params` folder of the custom agent's package.

## Adding CXRL node to launchfile
To start the CXRL node, one can simply add the following lines to the `launch_with_context` function in the launchfile:
```python
 custom_agent_dir = get_package_share_directory(<NAME OF CUSTOM AGENT PACKAGE>)
 rl_config = os.path.join(custom_agent_dir, 'params', 'rl-config.yaml')
 cxrl_node = Node(
        package='cx_reinforcement_learning',
        executable='cxrl_node',
        namespace='cxrl_node',
        name='custom_agent_rl_node',
        output='screen',
        emulate_tty=True,
        parameters= [rl_config]
    )
 return [cx_node, cxrl_node] # Add "cxrl_node" to already existing return list
```

# Using the Agent
The three modes for the RL-based goal selection (training, evaluation and execution) are all covered in the CXRL Node. Setting the mode is done using the aforementioned CXRL config file using `rl_mode`.
## Training
When setting `TRAINING` mode, the value of the `retraining` option determines if a new RL model should be created using the parameters at the end of the file (Setting: false) or if an existing model with the name set in `agent_name` should be loaded and further trained. In both cases, the model is saved after the desired number of `max_episodes` and saved under the `agent_name`.
## Evaluation
In `EVALUATION` mode, a trained RL agent is loaded and works the training loop for a certain number of episodes but without updating its policy. Right now this is only available for single-robot agents.
## Execution
Using `EXECUTION` mode, an existing RL agent can be loaded and tasked to do a single episode in the environment independent from the training loop, i.e. instead of being in the cycle of selecting an action and receiving a new state and reward, the model is now available on demand and the CX agent can now request goal selections from it. This is done everytime there is a robot waiting in the domain and there are executable tasks which the robot can be assigned to. Then, the RL plugin automatically transmits the current state and available actions to the model which returns its action prediction so that the corresponding goal can be selected. 