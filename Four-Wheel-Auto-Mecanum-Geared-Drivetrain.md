# Develop Four Wheel Autonomous Dead Reckon Path Software
## Verify that you are still on the "fourwheel" branch in terkel
   * Go to your terkel working directory (hint: you can use your goterkel alias if you have one)
   * Verify that you are still on the "fourwheel" branch in terkel (hint: if you set up your prompt to show your branch, you can see if you are on your "fourwheel" branch.  
   * If you are not on your "fourwheel" branch, you can use "git checkout fourwheel" to switch to that branch
## Verify that you are still on the "fourwheel" branch in your FTC-Team-?? directory
   * Go to your FTC-Team-?? working directory (hint: you can use your go25 or go5218 alias if you have one)
   * Verify that you are still on the "fourwheel" branch in FTC-Team-?? (hint: if you set up your prompt to show your branch, you can see if you are on your "fourwheel" branch.  
   * If you are not on your "fourwheel" branch, you can use "git checkout fourwheel" to switch to that branch
## Make sure you are on the correct branch in your SkyStone directory (~/Desktop/FIRST/SkyStone)
   * Look at your prompt to see if it has the correct branch for your team
   * If not, then switch to the correct branch for your team
     * 'git checkout master-25'  if you are on team 25
     * 'git checkout master-5218'  if you are on team 5218
## Bring up Android Studio
   * [Android Studio Tutorial](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-tutorial.pdf) 
   * Bring up Android Studio and click on your SkyStone project
   * If a 'test' package does not already exist under TeamCode/java (same directory that contains the 'examples' and 'team25core' packages), then create one
     * Right click on the 'java' directory and select New->Package
       * Then in the 'Choose Destination Directory' pop-up window, on the 'Directory Structure' tab, click on TeamCode  /Users/<your_acct_name>/Desktop/FIRST/terkel/java, then click the OK button
       * Then in the New Package pop-up window, enter 'test' in the text box under "Enter new package name:', then click OK
     * You should now see a 'test' package under TeamCode/java
## Copy the FourWheelDeadReckonPath from last week's assignment and create a new file into to your 'test' package called 'FourWheelGearedMecanumWheel'
   * Copy FourWheelDeadReckonPath from TeamCode->java->test by right-clicking and selecting 'Copy'
   * Then paste it into your TeamCode->java->test package by right-clicking on the 'test' package and selecting 'Paste'
   * Give it a "New name" in the "Copy Class" pop-up window and change the name, "FourWheelDeadReckonPath" to make it 'FourWheelGearedMecanumWheel', leave the "Destination package:" as 'test', and the "Target destination directory:" should be "[TeamCode] ~/Desktop/FIRST/terkel/java/test" then click OK
     * There will be a pop-up window "Add File to Git" that will ask if you want to add the file to Git.  
       * The answer is 'no' if you do NOT want to automatically add the file to GIT. We are currently recommending to select 'no' so you become familiar with how to manually add files to GIT using the GIT commands on the command line.
       * The answer is 'yes' if you want to automatically add the file to GIT, so click on the 'Add' button
   * Now click on the TeamCode->java->test expand arrow to see your new file, 'FourWheelGearedMecanumWheel'
## Now look at the imports and notice that it is importing the Autonomous annotation
   * import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
   * Verify that your opmode is @Autonomous (versus Teleop) since we are developing an Autonomous opmode
## How to Auto-Import in Android Studios (if you haven't already done it)
   * Android Studios->Preferences->Editor->General->Auto Import->Java and make the following change:
     * Change 'Insert imports on paste' to 'All'
     * Check the 'Add unambiguous imports on the fly' checkbox
     * Check the 'Optimize imports on the fly' checkbox, which automatically removes unnecessary imports
## Comment out @Disabled by pre-pending it with '//' 
   * If the @Disabled is commented out (i.e., //@Disabled) that means that opmode will show up on your driver station phone in the list of Autonomous opmodes
   * If the @Disabled is NOT commented out (i.e., @Disabled) that means that the opmode will NOT show up on your driver station phone in the list of Autonomous opmodes
## Change the name in the @Autonomous() annotation to the name you want to display in the Driver Station phone for the opmode name (e.g., @Autonomous(name = "FourWheelGearedMecanumWheel") )
## Add a constant for TICKS_PER_INCH
* [Neverrest-40 Motor Ticks Per Revolution](https://www.andymark.com/products/neverest-classic-40-gearmotor)
  * [Encoders vs Distance](https://www.robotc.net/wikiarchive/Tutorials/Arduino_Projects/Mobile_Robotics/VEX/Using_encoders_to_drive_some_distance)
  * Ticks Per Revolution: 1120
  * [Diameter of Andy Mark 4 in. Standard Mecanum Wheel](https://www.andymark.com/products/4-in-standard-mecanum-wheel-set)
  * circumference = pi * diameter
  * circumference = 3.14 * 4 = 12.56
  * distance = num_wheel_rotations * wheel_circumference
    * Example, if the circumference of a wheel 2 inches and the wheel turns 3 times, the distance travelled is 6 inches
    * distance = 3 wheel rotations * 2 inch wheel circumference = 6 inches travelled
  * one wheel turn is 360 degrees
    * Example, if the circumference of a wheel is 2 inch 
      * if the wheel is turned 1 time, then the distance travelled is 2 inch * 1 wheel turn = 2 inches travelled
      * if the wheel is turned 1/2, then the distance travelled is 2 inch * 1/2 wheel turn = 1 inch travelled
      * if the wheel is turned 2 times, then the distance travelled is 2 inc * 2 wheel turns = 4 inches travelled
  * number of times a wheel is turned = num_degrees_turned / 360
    * if a wheel is turned 360 degrees, then 360 degrees turned/ 360 degrees = 1 wheel turn
    * if a wheel is turned 180 degress, then 180 degrees turned/360 degrees = 1/2 wheel turn
    * if a wheel is turned 720 degrees, then 720 degrees turned/360 degrees = 2 wheel turns
  * distance = (degrees_turned/360) * circumference
  * the number of encoder ticks for one revolution is 1120 ticks
  * the number of degrees for one revolution is 360 degrees
  * distance travelled = (num_ticks/1120) * circumference
  * num_ticks = distance_travelled/circumference * 1120 
  * num_ticks = 1 inch_travelled/12.56 inch_circumference * 1120 ticks
  * num_ticks = ~90 ticks per inch (as measured by inspection was ~106, probably due to slippage)
  * distance = (106 ticks_measured/1120 ticks_per_rev) * 12.56 inch_wheel_circumference = 1.19
## Inspect/Update the drivetrain type declaration and instantiation
* was:        private FourWheelDirectDrivetrain drivetrain;
* change to:  private MechanumGearedDrivetrain drivetrain;
* was:        drivetrain = new FourWheelDirectDrivetrain(frontRight, rearRight, frontLeft, rearLeft);
* change to:  drivetrain = new MechanumGearedDrivetrain(TICKS_PER_INCH, frontRight, rearRight, frontLeft, rearLeft) ;
## Make sure that Encoders have been Reset and Turned on
* Under the drivetrain instantiation line, there should be code to set the current encoder position to zero
  * drivetrain.resetEncoders();
* Also add code to turn the encoders on
  * drivetrain.encodersOn();
## Now build your code and run it on the robot
* Click on the green hammer on the top of the Android Studio window
* Fix any errors
* Upload the opmode to the Robot Controller phone or Control Hub and test out the code
## If the robot is going backwards, when you think it should be going forward or vice versa, then use the setNonCanonicalMotorDirection() method
* drivetrain.setNoncanonicalMotorDirection();







## [FTC Programming Notes](https://docs.google.com/presentation/d/11YGjNHSj0U4rMIyiJjfheWWH_4SBN2p-Thgo0-FeARk/edit#slide=id.g4876f696c9_0_177)
   * [DcMotor.RunMode Enums](https://ftctechnh.github.io/ftc_app/doc/javadoc/com/qualcomm/robotcore/hardware/DcMotor.RunMode.html)


# Useful Terms
## What is a Method?
   * [Method](https://mathbits.com/MathBits/Java/Methods/Lesson1.htm)
   * A method is a set of code which is referred to by name and can be called (invoked) at any point in a program simply by utilizing the method's name. 
   * A Java method is a collection of statements that are grouped together to perform an operation. 
     * When you call the System.out.println() method, for example, the system actually executes several statements in order to display a message on the console.
       * System is a class in the java.lang package. 
       * The 'out' is a static member of the System class and is an instance of the java.io.PrintStream
       * println() is a method of java.io.PrintStream
       * [System.out.println](https://javapapers.com/core-java/system-out-println/)
## What is static?
   * [static](https://www.geeksforgeeks.org/static-keyword-java/)
   * When a member is declared static, it can be accessed before any objects of its class are created, and without reference to any object.
   * When a variable is declared as static, then a single copy of variable is created and shared among all objects at class level. 
     * Static variables are, essentially, global variables. All instances of the class share the same static variable.   
     * Can create static variables at class-level only
   * Most common example of a static method is the main() method.
     * Any static member can be accessed before any objects of its class are created, and without reference to any object
       * They can only directly call other static methods.
       * They can only directly access static data.
       * They cannot refer to this or super in any way.
## [Hardware Map](https://ftctechnh.github.io/ftc_app/doc/javadoc/com/qualcomm/robotcore/hardware/HardwareMap.html)
   * HardwareMap provides a means of retrieving runtime HardwareDevice instances according to the names with which the corresponding physical devices were associated during robot configuration.
   * hardwareMap.get() - Returns the (first) device with the indicated name.
## Look at instantiation of FourWheelDirectDriveTrain in init()
   * Super
     * [super](https://www.javatpoint.com/super-keyword)
     * super() is used to invoke parent class constructor  
## Look at this.addTask() in start
   * [this](https://www.javatpoint.com/this-keyword)
   * 'this' is a reference variable that refers to the current object
## What is abstract class
   * Abstract class in java can't be instantiated. An abstract class is mostly used to provide a base for subclasses to extend and implement the abstract methods and override or use the implemented methods in abstract class.
   * [Abstract classes in java](https://www.geeksforgeeks.org/abstract-classes-in-java/)
   * [What is an abstract class](https://www.javacoffeebreak.com/faq/faq0084.html)
## [Interface](https://www.guru99.com/java-interface.html)
   * [Interface in Java](https://www.geeksforgeeks.org/interfaces-in-java/)
   * An interface is a collection of abstract methods (i.e., methods that are declared, but contain no implementation). A class implements an interface, thereby inheriting the abstract methods of the interface. Along with abstract methods, an interface may also contain constants, default methods, static methods, and nested types.
   * Interfaces specify what a class must do and not how. It is the blueprint of the class.
 
