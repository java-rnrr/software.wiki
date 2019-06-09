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
  * Copy TeamCode/java/examples/FourWheelDriveTaskExample and copy it to TeamCode/java/test/TwoWheelDriveTaskExample
  * Change the name in the @Autonomous annotation from "FourWheelDriveTaskExample" to "TwoWheelDriveTaskExample"
  * Replace the frontLeft, frontRight, rearLeft, rearRight DcMotor declarations (e.g., "private DcMotor frontLeft;") to two declarations of leftWheel and rightWheel
  * Change the drivetrain declaration (e.g., private FourWheelDirectDrivetrain drivetrain;) from FourWheelDirectDriveTrain to TwoWheelDirectDriveTrain
  * Change the hardware mapping from frontLeft, frontRight, backLeft, backRight to only two hardware mappings for leftWheel and rightWheel (e.g., leftWheel = hardwareMap.get(DcMotor.class, "leftWheel");)