#  Definitions
In the RAIL system, every **`Experiment`** is comprised of modular components organized into **3 distinct categories**:

1. **`Session`** - _a single run of an experiment, which contains several trials and controls progression between trials_
2. **`Trial`** - _one of several discrete tests of a behavioral training paradigm within a session, which contains several stages and controls progression between stages_
3. **`Stage`** - _one of several discrete states within a trial, in which outputs are delivered and inputs measured according to a set of preconfigured parameters_

Within each of these organizational categories, hardware and software events are linked to one another through a series of logical rules:
* **`Elements`** - _hardware or software states, which serve as a basic building blocks for more complex stage and trial operations and include both inputs, or received response data, and outputs, or delivered cues_
* **`Conditions`** - _stage-specific or trial-specific rules determining which outputs are delivered and which inputs are read at any given point during a session_

# Creating an Experiment
1. Click on the ➕ symbol to open up the experiment creation page (as shown)
2. 📋 Complete the new experiment form (as shown)
3. ✔️ Submit the form

# Creating a Session

|🌐| 1️⃣ Navigate to the session creation page by selecting the menu tab with the appropriate experiment title
|---|---|

A behavioral paradigm may be implemented multiple ways within RAIL's customizable and modular UI.  However, for simplicity, a single approach is provided in the example below.

## Implementation Example - "Shaping II"
### Session Setup
Session setup involves answering a series of straightforward questions:
1. _Which **template** should be used for a session's base settings?_
2. _Which **device(s)** should run a given session?_
3. _Which **subject(s)** will be interacting with each listed device?_

Templates, devices, and subjects may be selected from dropdown menus populated by all templates, devices, and subjects registered to a given experiment.  Once a device or subject has been registered, it will appear within its respective dropdown menu.  See device registration or subject registration for more details.

Upon selection of a device in the device dropdown menu, a new dedicated subjects dropdown will spawn.  The subjects dropdown menu will link all listed subject profiles to the session data collected via the specific device. 

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_session.PNG)

### Stage and Trial Setup
As featured in a recent paper (You et al, Nat Comm, 2020, [in press](https://doi.org/10.1101/550822)), the paradigm below trains rodents to associate the appearance of a zeroing cross with the delivery of an auditory tone (1s, 600Hz).  The paradigm involves the presentation of visual and auditory cues, tracking of rodent nose touches, and conditional water reward delivery and trial progression.

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/figures/shapingII.png)

1. #### Inventorying Elements

First, we overview the various [elements](https://github.com/badholt/rail/wiki/Running-an-Experiment-Session/_edit#elements---hardware-or-software-states-which-serve-as-a-basic-building-blocks-for-more-complex-stage-and-trial-operations-and-include-both-inputs-or-received-response-data-and-outputs-or-delivered-cues "hardware or software states, which serve as a basic building blocks for more complex stage and trial operations and include both inputs, or received response data, and outputs, or delivered cues") involved and group them into inputs and outputs:

| **Outputs** | **Inputs** |
|:--------------------:|:-----------------------------:|
| `tone (30 ms, 600 Hz)` | `nose touch to zeroing cross` |
| `tone (1 s, 600 Hz)` | `port entry (IR sensor)` |
| `water dispensed` |  |
| `port light on` |  |

2. #### Identifying Conditions

Some of the outputs will only occur if certain [conditions](https://github.com/badholt/rail/wiki/Running-an-Experiment-Session/_edit#conditions---stage-specific-or-trial-specific-rules-determining-which-outputs-are-delivered-and-which-inputs-are-read-at-any-given-point-during-a-session "a stage-specific or trial-specific rules determining which outputs are delivered and which inputs are read at any given point during a session") are met.  For example, water dispenses only if a nose touch to the zeroing cross is detected.  Therefore, we next identify which conditions to create:

| **Condition** | **Result** |
|:--------------------:|:-----------------------------:|
| `nose touch to zeroing cross` | `tone (1 s, 600 Hz)`, `water dispensed`, `port light on`, enable `port entry` |
| `5 s` or `port entry` | disable `port entry`, _proceed to next trial_ |


If a nose touch is detected, the system outputs a tone (1 s 600 Hz), delivers a water reward, turns on a light in the reward port, and begins listening to the IR sensor that detects when a rodent enters the reward port.

If a port entry is detected or if 5 seconds pass without detection of a port entry, the system stops listening to the IR sensor and ends the trial.

3. #### Organizing Stages and Trials

In this example, the inputs and outputs of each trial will be organized into a single [stage](https://github.com/badholt/rail/wiki/Running-an-Experiment-Session/_edit#stage---one-of-several-discrete-states-within-a-trial-in-which-outputs-are-delivered-and-inputs-measured-according-to-a-set-of-preconfigured-parameters "") for simplicity.  Instead of packaging the results listed in the table above into an initial stage and results stages, then progressing through stages via conditions, we directly output responses whenever conditions are met.  In other words, each condition corresponds directly to a set of hardware and software events, instead of predefined stages.

4. #### Inputting Information

Default templates come complete with several preconfigured [elements](https://github.com/badholt/rail/wiki/Running-an-Experiment-Session/_edit#elements---hardware-or-software-states-which-serve-as-a-basic-building-blocks-for-more-complex-stage-and-trial-operations-and-include-both-inputs-or-received-response-data-and-outputs-or-delivered-cues "hardware or software states, which serve as a basic building blocks for more complex stage and trial operations and include both inputs, or received response data, and outputs, or delivered cues") and [conditions](https://github.com/badholt/rail/wiki/Running-an-Experiment-Session/_edit#conditions---stage-specific-or-trial-specific-rules-determining-which-outputs-are-delivered-and-which-inputs-are-read-at-any-given-point-during-a-session "a stage-specific or trial-specific rules determining which outputs are delivered and which inputs are read at any given point during a session"), but elements may be removed or added using two dropdown title menus.  Simply, hover the cursor over the title "Elements" or "Inputs" to view a list of insertable modules.

An expandable accordion will be added for each element inserted, displaying configurable values, which researchers may customize from session to session.

> Time units are currently displayed in milliseconds, but a unit customization feature will be added in the future.

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/clip_stages.PNG)