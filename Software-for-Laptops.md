These are the software programs we need on all of the software laptops:
* Chrome
* [Git](https://git-scm.com)
  * UNLESS specified otherwise bellow, use default settings
  * set default editor to notepad(not notepad++)
  * override the default branch name to 'main'
  * Set line endings: Checkout as-is, commit as Unix-style
  * Use the windows default console
  * make git pull to only ever fast-forward
* [Intellij](https://www.jetbrains.com/toolbox-app/)
  * Create a new `tool/jetbrains` directory in a convenient location
  * Run the installer downloaded from the above link
  * Agree to user agreement but not helping with usage statistics
  * Open the gear menu in the top right
    * Go to Settings -> Tools
    * Enter the path to `tools/jetbrains` created above into the "Tools installation location"
    * Enable "Update all tools automatically"
    * Click "Apply"
  * Install Android Studio
    * You will probably need to scroll to the bottom to find it.
    * Scroll back to the top to watch the progress
* Install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
  * UNLESS specified otherwise bellow, use default settings
  * Go through the setup screens
  * Check IntelliJ IDEA desktop shortcut
  * Add "Open Folder as Project"
  * .java file association
* FTC Code and Configuration
  * Install Base FTC Project Code
    * Create a new FTC_code folder on the Desktop (if it doesn't exist)
    * Download zip file from https://github.com/FIRST-Tech-Challenge/FtcRobotController/archive/refs/heads/master.zip
    * Right click on the file and pick "Extract All..."
    * Click `browse` and select the newly created `FTC_code` folder
    * Rename the newly extracted folder to replace "master" with the current year (e.g. 2025)
  * Install Team 519 Code 
    * Open the FtcRobotController-[year] folder
    * Right click on the explorer background and select "Open in Terminal"
    * Run `git clone https://github.com/FTC-Team-519/519-[year].git` (replace [year])
    * Open the `settings.gradle` file in Notepad
    * Add a line to the bottom of the file `include ':519-[year]'` (replace [year])
    * Save file
  * Run IntelliJ
    * Right click on the `FtcRobotController-[year]` folder -> Show more options -> Open Folder as IntelliJ IDEA Project
    * Check Trust all projects
    * Click Trust 'FTC_code' folder
  * Install JDK via IntelliJ
    * Once project is open in IntelliJ, click on hamburger menu in top row and select Project Structure...
    * Select the SDK: ComboBox option where it probably says "<No SDK>" (in red),  Pull down the menu to Download JDK...
    * Set Version to 17 (supports compiling JDK 1.8 binaries necessary for Android)
    * Select IBM Semeru...
    * Leave default Installation Location
    * Press Download
    * Set Language Level to 8
    * Press OK
  * Installation of Android SDK
    * Start up Android Studio
    * Shortly after starting, the Android Studio Setup Wizard will appear.  Click the Next button.
    * Select Custom Install Type, press Next.
    * Make sure that Android 16 that supports API 36 is being installed (that is backwards compatible to Android 11, API 30 which is what we need).  Press Next
    * Press Next, and on the following screen press the radio button next to Accept, press Next again.  Android SDK will being downloading and will take a while to install (at least 5 minutes and may even appear to stall - don't worry, it's going!). At some point it will pop up a prompt for the Windows Command Processor to make changes to your device - press Yes.  Shortly after that, the Finish button should be enabled, so click on that.
    * Android Studio will finally start, prompting you do create or select a project to work on.  Press Open.
    * Explore to reveal the `FtcRobotController-[year]` folder, and select it and press Open
    * Check Trust all projects
    * Click Trust 'FTC_code' folder.  Android Studio will now open the code and prepare the project, including creating the local.properties file, which points to the Android SDK.
    * In the top right portion of the window, click on the gear icon (for Settings)
    * Open Build, Execution, Deployment -> Build Tools -> Gradle.  On the right side of the window find the ComboBox labeled GradleJDK.  Pull that down to Download JDK...  (just like we did in IntelliJ).  We're again going to select Version 17, and Vendor IBM Semeru, then press Download.  Back on the main Settings window, press OK.
    * On the lower left edge, click the Hammer icon to open the Build panel.
    * In the Build panel, press the upper left icon that looks like a Hammer to kick off a build.  The Build should complete, but will have deprecation warnings - that is okay!
* [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client/gs/install)
* [LEGO Education SPIKE Prime Software](https://education.lego.com/en-us/downloads/spike-app/software/)

Here are things we need to do to start using the laptops for FTC
* Set up git token for intellij
  * use the ftc519 github token
  * it should be the same one on all of the laptops
* log into github with ftc519 on chrome, this will take a while and require Spencer(the mentor) to use 2FA to do
  * please NEVER log out of ftc519, it is a pain to relog in