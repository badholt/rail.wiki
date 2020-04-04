# RAIL Software Installation
| One-Time Setup ❕ |
|---|

Installation of the Rodent Automated and Integrated Learning system requires one-time setup of 2 device components:
1. The **Hub**, serving both the web-based application and the database for storing received data
2. The **Box**, the device(s) rodents interact with during each experiment session

## 💻  Installing the Hub
### 1️⃣ Install System Requirements
- [Install Meteor](https://www.meteor.com/install)
- [Install Git](https://git-scm.com/download/win)

### 2️⃣ Install the RAIL Application
1. Open command line, `cmd.exe`, and [clone RAIL repository](https://github.com/thebadh/rail)
`git clone https://github.com/thebadh/rail.git`
2. Create meteor app folders:
`meteor create rail`
3. Change the command line directory to the RAIL folder:
`cd rail`
4. [Download the folder `private/`](https://drive.google.com/drive/folders/19JSH6Kp4Oh0BZ0N9Jj6dFxkdZyn7phTr) and extract to the RAIL folder just created
5. Remove conflicting meteor packages:
`meteor remove autopublish insecure standard-minifier-css`
6. Add necessary meteor packages:
`meteor add d3js:d3 aldeed:template-extension dburles:mongo-collection-instances jquery raix:handlebar-helpers spacebars underscore kadira:blaze-layout kadira:flow-router zimme:active-route less semantic:ui accounts-base accounts-google accounts-password accounts-ui mizzao:user-status service-configuration useraccounts:core useraccounts:flow-routing useraccounts:semantic-ui`
7. Run the RAIL server:
`meteor --settings private/settings.json`


## 📦  Installing the Box
Each box used in experiment sessions needs to be setup according to the following instructions:

**Software**

1. [Install Raspbian with NOOBS](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started/4)
2. Open Chromium web browser & sign-in to *mysorelab@gmail.com*
3. Download  [`box.tar`](https://tinyurl.com/installrail) from Mysore Lab's Google Drive, available at `tinyURL.com/installrail`.
4. Extract the compressed folder in `Downloads` (*RIGHT CLICK > Extract Here*)
5. Within the extracted `box` folder, double-click `install.sh` and select `execute in terminal`.
6. `Reboot`

**Hardware**

| [🛠](https://github.com/badholt/rail/wiki/Hardware) | View our [Hardware](https://github.com/badholt/rail/wiki/Hardware) page for a complete parts list + assembly instructions
|---|---|

1. [Assemble Raspberry Pi touchscreen interface](https://www.element14.com/community/docs/DOC-78156?ICID=rpiaccsy-access-products)
2. Plug `IR Touchscreen` into **USB** port
3. Connect `camera` to Raspberry Pi with extended `ribbon cable`