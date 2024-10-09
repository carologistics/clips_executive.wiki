# (WIP) Goal Selection using Reinforcement Learning

To make use of reinforcement-learning-based goal selection, the following CLIPS-Executive core files need to be loaded in:
- goal-rl.clp instead of goal.clp as the corresponding goal template features additional fact slots which are important for RL compatibility.
- reinforcementlearning.clp defines the CLIPS rules for RL-based goal selection.
- reset-game.clp handles resetting the environment during the training phase.

# Setting up a Reinforcement Learning Agent

To create a new RL agent, one can largely follow the [tutorial on setting up a regular agent](https://github.com/fawkesrobotics/ros2-clips-executive/wiki/Setting-up-a-new-Agent) without adding a rule for selecting a goal, i.e. setting the mode of a goal from FORMULATED to SELECTED. For that, a python-based RL agent is used which is given the current state of the environment and selects an executable action according to its policy.

## Goal Executability

The RL agent employs invalid action masking, filtering out all goals not executable in the current state. For that, it needs to be ensured that each goal fact's `is-executable` slot is set accordingly. This can be done by adding a rule for each goal checking if the goal's preconditions in the domain are fulfilled and setting the slot value to TRUE if this is the case. When a new goal has been selected all other goals are automatically set back to FALSE so that the custom executability rules can check the new state again.

## Environment Reset

During training, the environment needs to be reset at the end of each episode. For that, a well-defined initial state must be set which is done by calling `(save-facts reset-save)` **right after** loading all initial domain facts and objects. The saved fact-base is then loaded during each environment reset.\
To trigger the reset, the `rl-episode-end` fact must be asserted which features a `success` slot indicating if the episode reached a desired state (possible values: TRUE or FALSE).

# Training the Agent

# Executing the Agent
(COMING SOON)
