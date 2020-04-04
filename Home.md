The Rodent Automated and Integrated Learning (RAIL) platform, an inexpensive, reliable, and scalable system for providing automated rewards, punishments, and stimuli as necessary for training rodents on a chosen behavioral paradigm.

By leveraging the power of web development tools, open source software, and Internet of Things (IoT) hardware, mass behavioral training is easily configured, implemented, and monitored.

| 👩‍🔧 | Automated | 💠 | Modular | 🎛 | Flexible | 🌐 | Scalable | 💰 | Inexpensive |
|---|---|---|---|---|---|---|---|---|---|

# <sub>Getting Started with the</sub><br>[R]()odent [A]()utomated and [I]()ntegrated [L]()earning (RAIL) System

| [🔨 ](https://github.com/badholt/rail/wiki/Hardware "Hardware Assembly") | 1️⃣  View our [Hardware Assembly](https://github.com/badholt/rail/wiki/Hardware "Hardware Assembly") guide to build your first box
|---|---|

| [👥 ](https://github.com/badholt/rail/wiki/Creating-an-Account "Create an Account") | 2️⃣ View [Creating an Account](https://github.com/badholt/rail/wiki/Creating-an-Account "Create an Account") to set up new user accounts
|---|---|

| [⚗️](https://github.com/badholt/rail/wiki/Creating-an-Experiment "Create an Experiment") | 3️⃣ View [Creating an Experiment](https://github.com/badholt/rail/wiki/Creating-an-Experiment "Create an Experiment") to begin a new project
|---|---|

| [📦](https://github.com/badholt/rail/wiki/Installation "RAIL Software Installation") | 4️⃣ View our [Software Installation](https://github.com/badholt/rail/wiki/Installation "RAIL Software Installation") guide to install RAIL on your devices
|---|---|

| [⚗️](https://github.com/badholt/rail/wiki/Running-an-Experiment "Running RAIL") | 5️⃣ View our guide for [Running an Experiment](https://github.com/badholt/rail/wiki/Running-an-Experiment "Running RAIL") to start collecting data
|---|---|

## Creating an Account
### Account Types
There are **2 types** of user accounts:
1. **`Device`** - intended for use within RAIL boxes or devices.

After a device account logs in, the device’s IP address is stored within its user profile and the Raspberry Pi touchscreen is darkened for the comfort of light-sensitive mice.  A device account is incapable of creating new experiments or sessions within the database, and the on-screen GUI only updates when an experiment session begins on that particular RAIL box.

2. **`Experimenter`** - intended for use from a dedicated machine.

An experimenter account retains a bright display screen and is granted access to the database and system management functions, such as experiment or session creation and viewing collected data, user profiles, or configuration settings.

### Signup Methods
After navigating to the main RAIL application URL address (https://localhost:3000 by default), you should see the following landing page:

![Landing Page](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_landing.PNG)

You may register using a Google account or manually by click "Register" on the lower portion of the message window.  Then, complete the account registration form, selecting "Experimenter" if creating an account for a researcher and "Device" if creating an account for a device, such as a RAIL box.

> All usernames will be tied only to the local network, so more generic usernames, such as "Box1" or "Jane," may be used without conflict!

![Account Registration](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_register.PNG)

## Creating an Experiment
While logged into an Experimenter account, select the "+" icon located in the top left corner of your browser to navigate to the experiment creation page.

![Experiment Creation](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_create.PNG)

Simply, select a default template from the templates dropdown menu, enter the experiment title and the first and last name of the experiment's Principal Investigator, and then press "Create."

A new tab should appear within the RAIL navigation bar.  Selecting this tab takes you to the main experiment page, where sessions may be run, data reviewed, and experiment settings changed.