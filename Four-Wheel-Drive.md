# Develop Four Wheel Drive Software
## Create a branch in terkel
   * Go to your terkel working directory (hint: you can use your goterkel alias if you set it up)
   * Go to the master branch in terkel (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "fourwheel". If you already have a 'fourwheel' branch, call it something else.  (hint: git checkout -b fourwheel)
## Create a branch in FTC-Team-25 or FTC-Team-5218
   * Go to your FTC-Team-??  working directory (hint: you can use your go25 or go5218 alias if you set it up)
   * Go to the master branch in FTC-Team-?? (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "fourwheel". If you already have a 'fourwheel' branch, call it something else.  (hint: git checkout -b fourwheel)
## Make sure you are on the correct branch in your SkyStone directory (~/Desktop/FIRST/SkyStone)
   * Look at your prompt to see if it has the correct branch for your team
   * If not, then switch to the correct branch for your team
     * 'git checkout master-25'  if you are on team 25
     * 'git checkout master-5218'  if you are on team 5218
## Bring up Android Studio
   * [Android Studio Tutorial](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-tutorial.pdf) 
   * Import project (Gradle, Eclipse ADT, etc.)
     * Navigate to your SkyStone directory (~/Desktop/FIRST/SkyStone), then click the Open button
   * If a 'test' package does not already exist under TeamCode/java (same directory that contains the 'examples' and 'team25core' packages), then create one
     * Right click on the 'java' directory and select New->Package
       * Then in the 'Choose Destination Directory' pop-up window, on the 'Directory Structure' tab, click on TeamCode  /Users/<your_acct_name>/Desktop/FIRST/terkel/java, then click the OK button
       * Then in the New Package pop-up window, enter 'test' in the text box under "Enter new package name:', then click OK
     * You should now see a 'test' package under TeamCode/java
## Copy FourWheelDriveTaskExample to your 'test' package
   * Copy FourWheelDriveTaskExample from TeamCode->java->examples by right-clicking and selecting 'Copy'
   * Then paste it into your TeamCode->java->test package by right-clicking on the 'test' package and selecting 'Paste'
   * Remove the 'Example' from the name, "FourWheelDriveTask" to make it 'FourWheelDriveTask', then click OK
     * There will be a pop-up window "Add File to Git" that will ask if you want to add the file to Git.  The answer is 'yes' so click on the 'Add' button
   * Now click on the TeamCode->java->test expand arrow to see your new file, 'FourWheelDriveTask'
## Now look at the imports and notice that it is importing the Autonomous annotation
   * import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
## Make the opmode a Teleop opmode, change it from Autonomous to Teleop
   * Now you will see that it turns red indicating that it "Cannot resolve the symbol 'Teleop'"
## How to Auto-Import in Android Studios
   * Android Studios->Preferences->Editor->General->Auto Import->Java and make the following change:
     * Change 'Insert imports on paste' to 'All'
     * Check the 'Add unambiguous imports on the fly' checkbox
     * Check the 'Optimize imports on the fly' checkbox, which automatically removes unnecessary imports
## Comment out @Disabled by pre-pending it with '//' 
## Remove TICKS_PER_INCH declaration, since it is not needed for this program
## [FTC Programming Notes](https://docs.google.com/presentation/d/11YGjNHSj0U4rMIyiJjfheWWH_4SBN2p-Thgo0-FeARk/edit#slide=id.g4876f696c9_0_177)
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
 
