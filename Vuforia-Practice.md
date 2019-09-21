# Develop Vuforia Software
## Create a branch in terkel
   * Go to your terkel working directory (hint: you can use your goterkel alias if you set it up)
   * Go to the master branch in terkel (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "vuforia". If you already have a 'vuforia' branch, call it something else.  (hint: git checkout -b vuforia)
## Create a branch in FTC-Team-25 or FTC-Team-5218
   * Go to your FTC-Team-??  working directory (hint: you can use your go25 or go5218 alias if you set it up)
   * Go to the master branch in FTC-Team-?? (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "vuforia". If you already have a 'vuforia' branch, call it something else.  (hint: git checkout -b vuforia)
## Bring up Android Studio
   * [Android Studio Tutorial](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-tutorial.pdf) 
   * Bring up Android Studio and click on your SkyStone project
   * If a 'test' package does not already exist under TeamCode/java (same directory that contains the 'examples' and 'team25core' packages), then create one
     * Right click on the 'java' directory and select New->Package
       * Then in the 'Choose Destination Directory' pop-up window, on the 'Directory Structure' tab, click on TeamCode  /Users/<your_acct_name>/Desktop/FIRST/terkel/java, then click the OK button
       * Then in the New Package pop-up window, enter 'test' in the text box under "Enter new package name:', then click OK
     * You should now see a 'test' package under TeamCode/java
## How to get a Vuforia license key
   * [How Get Vuforia License Key Video](https://www.youtube.com/watch?v=ZFD39myo2wM)
   * [Link to Vuforia Developer Portal](https://developer.vuforia.com/)
   * Click on the **Develop** tab once you get to the Vuforia Developer Portal website
   * Create an account
   * Then click on the **Get Development Key** button and provide an **App Name** (e.g., ftc_app) and click the **Confirm** button
   * Now click on the **App Name** link (e.g., the ftc_app link if that's what you used) and the Vuforia License Key will appear.  Copy it and put it in your program on the **parameters.vuforiaLicenceKey* line.
     * Example:  parameters.vuforiaLicenseKey = "slfksfldkl;f_.etc.etc.etc.";
## Navigation Targets
   [Navigation Targets](https://firstinspiresst01.blob.core.windows.net/ftc/2020/igation-gets-us.pdf)
## Location of Game Manual
   * [Skystone Game Manual](https://firstinspiresst01.blob.core.windows.net/ftc/2020/gbrm-pt-2.pdf)
## Vuforia Skystone targets XML location
   * In Android Studio they can be found under FtcRobotController->assets
## Copy VuforiaNavigationExample to your 'test' package
   * Copy VuforiaNavigationExample from TeamCode->java->examples by right-clicking and selecting 'Copy'
   * Then paste it into your TeamCode->java->test package by right-clicking on the 'test' package and selecting 'Paste'
   * Give it a "New name" in the "Copy Class" pop-up window and change the name, "VuforiaNavigationExample" to make it 'VuforiaNavigation', leave the "Destination package:" as 'test', and the "Target destination directory:" should be "[TeamCode] ~/Desktop/FIRST/terkel/java/test" then click OK
     * There will be a pop-up window "Add File to Git" that will ask if you want to add the file to Git.  The answer is 'yes' so click on the 'Add' button
   * Now click on the TeamCode->java->test expand arrow to see your new file, 'VuforiaNavigation'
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
 
