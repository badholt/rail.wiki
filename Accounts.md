# Creating an Account
## Account Types
There are **2 types** of user accounts:

1. **`Device`** - intended for use within RAIL boxes or devices.

After a device account logs in, the device’s IP address is stored within its user profile and the Raspberry Pi touchscreen is darkened for the comfort of light-sensitive mice.  A device account is incapable of creating new experiments or sessions within the database, and the on-screen GUI only updates when an experiment session begins on that particular RAIL box.

2. **`Experimenter`** - intended for use from a dedicated machine.

An experimenter account retains a bright display screen and is granted access to the database and system management functions, such as experiment or session creation and viewing collected data, user profiles, or configuration settings.

## Signup Methods
After navigating to the main RAIL application URL address (https://localhost:3000 by default), you should see the following landing page:

![Landing Page](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_landing.PNG)

You may register using one of two methods:
1. Register using a Google account <sub>(**`Experimenter`** accounts only)</sub>
2. Register using an email address

With a Google account, registration simply requires pressing the Google sign-in button and signing into a Google Account.  However, the resulting account will always be an **`Experimenter`** account.

The email method requires completion of an account registration form, but may also be used for creating **`Device`** accounts.  Within the "Account Types" field of the registration form, select `This account will be assigned to an experimenter` if creating an account for a researcher, or select "This account will be assigned to a training box" if creating an account for a device, such as a RAIL box.

| ✨👤 | Usernames will belong to a local network, so more generic usernames (i.e. "Box1" or "Jane") may be used without conflict! |
|:---:|---|

![Account Registration](https://github.com/badholt/rail/blob/master/docs/images/screenshots/page_register.PNG)
