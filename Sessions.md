# Operation Guide
These instructions detail the procedure for starting a RAIL Session *after* [one-time setup](https://github.com/badholt/rail/wiki/Installation).  Instructions listed under `💻 Server computer` take place on the Hub computer, or the device where the main RAIL application server is installed, while instructions listed under `🐁 Boxes` should be implemented on all devices needed to run a session.

Possible bugs and their corresponding solutions are included alongside the instructions when relevant, designated by an expandable `❕ Troubleshooting` tag.

## 1️⃣ Running the Server
<img src="https://badholt.github.io/rail/images/figures/devices.png" width=500>

### 💻 Server computer

1. 💻 Confirm the computer is powered on and logged into a user account with access to RAIL
2. Double-click on the **"<sub>↗️</sub>Run RAIL"**  shortcut on the Desktop

⮎ or, manually:

2. ➕ Enter **`cmd`** in the Windows search bar to open a command line terminal
3. ▶️ Enter **`cd %HOMEPATH%/Documents/GitHub/rail && meteor --settings private/settings.json`** in the terminal

<details>
<summary><code>❕ Troubleshooting</code></summary>

---

|⚠️|<em>The path to the "rail" folder may vary with RAIL installation method</em>
|---|:--|
+ 📁 Use absolute folder paths to navigate to the proper "rail" folder
  + _ex:_ If RAIL is installed w/Github Desktop, the command to navigate to default folder location is: **`cd %HOMEPATH%/Documents/GitHub/rail`**
+ 📦 Install with the dedicated RAIL installer if possible (see)

| ❗ |<em>TypeError: Cannot read property 'oAuth' of undefined</em>
|---|:--|

+ 📁 RAIL requires a `rail/private` folder with a `rail/private/settings.json` file to securely access Google accounts.  Confirm this folder and file exist.  If not, download the lab's "private" folder or create a new one.
+ If RAIL was started manually:
  + ✔️ Confirm **`--settings private/settings.json`** was used in the command entered into the terminal
  + ✔️ Confirm the path **`private/settings.json`** is the correct address for the **`settings.json`** file

| ❗ |<em>Error: The @babel/runtime npm package could not be found in your node_modules directory. Please run the following command...</em>
|---|:--|
+ While installing RAIL support software:
  + 🛑 Close the current RAIL command line window
  + ➕ Enter **`cmd`** in the Windows search bar to open a new command line terminal
  + ➕ Enter **`cd %HOMEPATH%/Documents/GitHub/rail && meteor npm i -S @babel/runtime`** into the terminal
  + ▶️ Ignore any error or warning messages, then try running the server again by entering **`cd %HOMEPATH%/Documents/GitHub/rail && meteor --settings private/settings.json`** into the terminal

| ❗ |<em>Issues w/packages or modules (i.e. MeteorToys)</em>
|---|:--|
+ 👥 Type **`cmd`** in the Windows search bar, right-click on "Command Prompt," and select **"Run as Administrator"** to start a command line terminal with admin privileges, then:
  + ➕ Enter **`meteor npm i -g windows-build-tools`** into the terminal to install software dependencies (Visual Studio & Python) globally
  + ➕ Enter **`meteor npm i -g node-gyp`** into the terminal to install node-gyp globally
  + ➕ Enter **`meteor npm i `** followed by the module name to reinstall the module

---

</details>

## 2️⃣ Connecting Devices

### 🐁 Boxes
<img src="https://badholt.github.io/rail/images/figures/power.png" width=500>

1. Confirm all box components are plugged into the power strip:
    + ✔️ 1️⃣ pi
    + ✔️ 2️⃣ usb
    + ✔️ 3️⃣ reward
2. 🔴 Power on the box by pressing the big **red button** on the master power strip (as shown) and confirming the red button is lit
4. Confirm the box's Raspberry Pi has turned on:
    + ✔️ The red light is on, with a green light occasionally flashing
    + ✔️ The screen lit, then faded to black


### 💻 Server computer

6. 🌐 Open your browser of choice (Chrome is preferred), then navigate to **`localhost://3000`** or **`redirect.railpage.org`**<sup title="Sign-in with Google won't work unless using the localhost IP address">⚠️</sup> (as shown)

<details>
<summary><code>❕ Troubleshooting</code></summary>

---

|❗|<em>redirect.railpage.org not found</em>
|---|:--|

+ Ensure the IP address for **`redirect.railpage.org`** is still valid by comparing it to Hub computer's current IP address
  + ➕ Enter **`cmd`** in the Windows search bar to open a command line terminal
  + ➕ Enter **`ipconfig`** into the terminal
  + 🌐 Go to **`freedns.afraid.org`** and compare the redirect URL under "Subdomains" to the IP address in the terminal
  + 🔍 If the IP addresses do not match, update the IP address listed on **`freedns.afraid.org`**

---
</details>

7. 🌐 Open the devices tab to confirm the boxes needed for the session are online (as shown)

<details>
<summary><code>❕ Troubleshooting</code></summary>

---

|❗|<em>No devices are listed</em>
|---|:--|

+ ➕ Enter **`vnc`** into the search bar to open VNC Viewer (as shown)
+ Double-click on a listed box to gain access
  + ⮎ or, you may manually connect to the box's Raspberry Pi with a monitor, keyboard, and mouse
  + ⮎ or, you may manually connect to the box using visual SSH
+ 👤 Within the box's web browser, [register a new account for the box](https://github.com/badholt/rail/wiki/Accounts "Accounts")
  + ✔️ Once logged in, you should see a black screen with a sign-out button and box name that appear when you move the mouse or press near the top of the screen

|❗|<em>Devices appear offline</em>
|---|:--|

+ ➕ Enter **`vnc`** into the search bar to open VNC Viewer (as shown)
+ Double-click on a listed box to gain access
  + ⮎ or, you may manually connect to the box's Raspberry Pi with a monitor, keyboard, and mouse
  + ⮎ or, you may manually connect to the box using visual SSH
+ 👤 Within the box's web browser, enter the username and password for the box's RAIL account
  + ✔️ Once logged in, you should see a black screen with a sign-out button and box name that appear when you move the mouse or press near the top of the screen

---
</details>


## 3️⃣ Navigating to an Experiment

1. Select the experiment to be run from the tabs along the navigation menu at the top of the screen.

⮎ or, if the experiment hasn't been created yet:

1. Create a new experiment according to [the instructions on the Experiments page](https://github.com/badholt/rail/wiki/Experiments#creating-an-experiment "Creating an Experiment").  You will be automatically redirected to the session creation page.


## 4️⃣ Starting a Session

### 🐁 Boxes (Hardware checks)

1. 💧 Fill **water reward tube** with sufficient water for the experiment session (at least 30mL or a quarter of the tube)
2. _(Optional)_ Run a short test session, tapping the screen with a finger, pencil, etc. to simulate a mouse nose poke


### 💻 Server computer

1. 🌐 Navigate to the experiment page, selecting the tab with the appropriate experiment title (as shown)
2. 📋 Select the box(es) that will run the experiment session from the **devices dropdown** menu
3. 📋 Select the subject(s) participating in the experiment session from the **subjects dropdown** menu, assigning each subject to a box

<details>
<summary><code>❕ Troubleshooting</code></summary>

---

|❗|<em>No subjects listed (as shown)</em>
|---|:--|

+ 🌐 Go to the "Subjects" tab
+ ➕ Click the "New Subject" button (as shown)
+ 📋 Complete the form, assigning your experiment to the subject (as shown)
+ ✔️ Submit form
+ ♻️ Repeat for all subjects

---
</details>

|⚙️| Settings have been auto-filled from the default [template](https://github.com/badholt/rail/wiki/Templates "Templates").  However, the settings can also be modified and saved as a new [template](https://github.com/badholt/rail/wiki/Templates "Templates").  For more information, see the [Experiments creation page](https://github.com/badholt/rail/wiki/Experiments).
|---|---|

4. 📋 Confirm or modify session **settings** (i.e. ITI)
5. 📋 Confirm or modify session **inputs** (i.e. tone frequency)
6. 📋 Confirm or modify session **conditions** (i.e. "If click left, play tone")
7. ✔️ Submit the form