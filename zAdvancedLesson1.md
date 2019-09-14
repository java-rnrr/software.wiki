# Develop freezebot software
A freezebot uses a two-wheel drivetrain and two  touch sensors (red for stop and green for go)
## Get the terkel freezebot branch from the java-rnrr remote repository into your terkel 'freezebot' branch
   * Go to your terkel working directory (hint: you can use your goterkel alias if you set it up)
   * Go to the master branch in terkel (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "freezebot". If you already have a 'freezebot' branch, call it something else.  (hint: git checkout -b freezebot)
   * Check your remote branches to see if you have a remote repository called java-rnrr (hint: git remote -v)
   * If you don't have a remote repository then add one. (hint: git add java-rnrr https://github.com/java-rnrr/terkel.git). You can verify that you have added it by 'git remote -v'
   * Then pull the 'freezebot' branch from the java-rnrr remote repository into your current 'freezebot' branch (hint: git pull java-rnrr freezebot).  
     * A pull first fetches the 'freezebot' branch into your local repository, then it merges the 'freezebot' branch from your local repository into your current working branch.
## Get the FTC-Team-25 freezebot branch from the java-rnrr remote repository into your FTC-Team-25 'freezebot' branch
* Go to your FTC-Team-25 or FTC-Team-5218 working directory (hint: you can use your go25 or go5218 alias if you set it up)
   * Go to the master branch in FTC-Team-???? (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "freezebot". If you already have a 'freezebot' branch, call it something else.  (hint: git checkout -b freezebot)
   * Check your remote branches to see if you have a remote repository called java-rnrr (hint: git remote -v)
   * If you don't have a remote repository then add one. (hint: git add java-rnrr https://github.com/java-rnrr/FTC-Team-25.git). You can verify that you have added it by 'git remote -v'
   * Then pull the 'freezebot' branch from the java-rnrr remote repository into your current 'freezebot' branch (hint: git pull java-rnrr freezebot).  
     * A pull first fetches the 'freezebot' branch into your local repository, then it merges the 'freezebot' branch from your local repository into your current working branch.
## Create two-wheel direct drive train from a four-wheel direct drive train
* Bring up Android Studios
  * Copy TeamCode/java/examples/FourWheelDriveTaskExample to TeamCode/java/test/TwoWheelDriveTaskExample
  * Change the name in the @Autonomous annotation from "FourWheelDriveTaskExample" to "TwoWheelDriveTaskExample"
  * Replace the frontLeft, frontRight, rearLeft, rearRight DcMotor declarations (e.g., "private DcMotor frontLeft;") to two declarations of leftWheel and rightWheel
  * Change the drivetrain declaration (e.g., private FourWheelDirectDrivetrain drivetrain;) from FourWheelDirectDriveTrain to TwoWheelDirectDriveTrain
    * When you do this, TwoWheelDirectDriveTrain will be read because it needs the import statement, so click on TwoWheelDirectDriveTrain and type alt-enter and select "Import class"
  * Change the hardware mapping from frontLeft, frontRight, backLeft, backRight to only two hardware mappings for leftWheel and rightWheel (e.g., leftWheel = hardwareMap.get(DcMotor.class, "leftWheel");)
  * Change the drivetrain instantiation from a FourWheelDirectDrivetrain to a TwoWheelDirectDrivetrain (drivetrain = new FourWheelDirectDrivetrain(frontRight, backRight, frontLeft, backLeft);) 
    * Don't forget to change the number of arguments in the instantiation of the TwoWheelDirectDrivetrain since it only requires two arguments.  
      * To see the arguments, right click on TwoWheelDirectDrivetrain and select "Go To->Declaration", so you can look at the constructor in the TwoWheelDirectDrivetrain file in order to see what the arguments to pass to the TwoWheelDirectDrivetrain constructor.
        * A constructor in Java is a block of code similar to a method that’s called when an instance of an object is created. 
          * The name of the constructor must be the same as the name of the class.
          * A constructor doesn’t have a return type.
      * Note that the setPowerLeft() and setPowerRight() methods in the TwoWheelDirectDrivetrain are empty, but need to have content in order to drive.  Look at the the setPowerLeft() and setPowerRight() methods in the FourWheelDirectDrivetrain file and try to figure out what changes you need to make in those methods in order to make the two-wheel drivetrain robot move.  Note that the contents of the setPowerLeft() and setPowerRight() methods in the TwoWheelDirectDrivetrain file are not the same as the ones in the FourWheelDirectDrivetrain because they have a different number of wheels. 

## Compiling
* Now try to build (click on the hammer icon) and fix any errors
* Also look at the "Validation and Marker" sidebar, which performs “on-the-fly code analysis”. 
  * What this essentially means is that as you are typing code, the editor is analyzing the code to check for warnings and syntax errors. The indicator at the top of the validation sidebar will change from a green check mark (no warnings or errors detected) to a yellow square (warnings detected) or red alert icon (errors have been detected). Clicking on this indicator will display a popup containing a summary of the issues found with the code in the editor [Basics of the Android Studio Code Editor](https://www.techotopia.com/index.php/The_Basics_of_the_Android_Studio_Code_Editor)
  * Fix the warnings, as appropriate

## Set up your adb in the terminal window of Android Studios
* [ADB command reference](http://adbshell.com/)
* Plug in the Android phone to your laptop via the USB charging cable.
* Print a list of all attached emulator/devices
  * adb devices
* Restart ADB in USB mode.
  * adb usb
* Set the target device to listen for a TCP/IP connection on port 5555.
  * adb tcpip 5555
* Connect to the device (Android phone) by its IP address.
  * adb connect <device_ip_address>    (where you can find <device_ip_address> on your phone)
    * Find the IP address of the Android device. For example, on your Android phone, you can find the IP address at Settings > About phone > Status > IP address
* Download your robot software from Android Studio on your laptop to the Android phone
  * Press the green play arrow button.

## Now it's Time to Test!
* Don't forget to set up the robot configuration on your phone
* Plug in the Rover Control (RC) phone to the robot
* Plug in the Driver Station (DS) phone to the gamepad controller using the USB On-The-Go (OTG) cable
* Select the gamepad by pressing Start-A or Start-B to select either gamepad1 or gamepad2
* Now test out your program on the 2-wheel-drive squarebot

Before moving on to the next lesson, test to see if your software works so far.
