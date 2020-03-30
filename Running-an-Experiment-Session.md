Implementation of a behavioral paradigm in RAIL may be accomplished multiple ways using RAIL's customizable and modular UI.  However, for simplicity, an example of a single approach to a given paradigm is provided in the example below.

## Definitions
In the RAIL system, every experiment is comprised of modular components organized into 3 categories:
#### _1. Session_
"Session" refers to a single run of an experiment, which contains several _trials_ and controls progression between _trials_.

#### _2. Trial_
"Trial" refers to one of many behavioral testing scenarios, which contains several _stages_ and controls progression between _stages_.

#### _3. Stage_
"Stage" refers to discrete states within an individual _trial_, in which outputs are delivered and inputs measured according to a set of preconfigured parameters.

#### _Conditions_
#### _Elements_
#### _Inputs_
#### _Outputs_

## Implementation Example
### Shaping II
![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/figures/shapingII.png)

As featured in Wen-Kai You's..., the paradigm above involves the presentation of both a visual and auditory cue, followed by another auditory cue, reward delivery, and trial progression if an input is detected.

In this example, the inputs and outputs are organized into a single stage.  Progression is controlled by a set of conditional statements, dictating what conditions must be met in order to display chosen outputs, such as the auditory tone.

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_session.PNG)

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/clip_stages.PNG)

![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/clip_conditions.PNG)

## Devices
![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_devices.PNG)

## Subjects
![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_subjects.PNG)
![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_cross.PNG)

## Templates
When creating a new experiment within RAIL, users may select from a series of default templates during experiment setup.  However, all template parameters may be reconfigured and saved as a new template within the new experiment's home tab.  Templates are private, unique to each user, but an experiment administrator may choose to share templates with other authorized users.
![Behavioral Training Paradigm](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_create.PNG)