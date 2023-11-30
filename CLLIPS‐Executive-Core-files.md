# CLIPS-Executive Core files

The cx_clips_executive package [contains a number of useful CLIPS files](https://github.com/fawkesrobotics/ros2-clips-executive/tree/master/cx_clips_executive/clips/core) that can be loaded in.

On startup, the following files are always loaded:
 - [saliences.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/saliences.clp)
   This file contains some general saliences that are used acrose the CLIPS rules of the CLIPS-Executive.
   
   A general advice is to avoid saliences for two-way inter-area synchronization like:
    - Rule area A: assert (something)
    - Rule area B: trigger on (something) with higher salience
    - Rule area A: remove (something) with normal or lower salience

   This leads to confusing interactions. Saliences should only shield areas
   completely and enforce some one-way chain, for example:
    - Rule area A: assert (something)
    - Rule area B: trigger on (something), assert (this-thing) with higher salience
    - Rule area C: trigger on (this-thing) (but avoid firing before area B is done, and this "before" cannot be encoded more nicely in a direct dependency.

   Micromanaging individual rules through different saliences will lead to troubles when extending the system, hence we advise to use them sparsely.
 - [init.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/init.clp)
   Load the features and files according the configuration files. This procedure is finished without errors once the `(executive-initialized)` fact is asserted.

Aside from that, there are more useful files that can be loaded:
 - [goal.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/goal.clp)
   A representation of goals.
 - [plan.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/plan.clp)
   A representation of plans and plan-actions.
 - [domain.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/domain.clp)
   A representation of domain facts, objects, pddl formulas and formula groundings.
   It requires the loading of goal.clp and plan.clp (or compatible templates)
- [skills.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/skills.clp)
  Basic functionalities to interact with the SkillExecutionFeature (see TODO: Features Wiki, Skill Execution Wiki).
- [skills-action.clo](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/skills-actions.clp)
  Link between skills.clp and actions as defined in plan.clp
- [worldmodel.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/worldmodel.clp)
  A template with features to store general information in a key-value format that is also translated to a unique path-like ID.
- [wm-config.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/wm-config.clp)
  Translates confval facts that are provided by the config feature (see TODO: Features Wiki TODO: its broken, due to config) to wm-facts
- [wm-domain-sync.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/wm-config.clp)
  Translates domain information from `domain.clp` to wm-facts defined in `worldmodel.clp`.
- [goal-tree.clp](https://github.com/fawkesrobotics/ros2-clips-executive/blob/master/cx_clips_executive/clips/core/goal-tree.clp)
  Functions to build goal trees (see TODO: goal trees)
- 