# Switch Statements, Gamepad Task, Servos

## Initial Setup
We will be starting from the FourWheelDriveTaskExample in Teamcode/java/examples

* right click FourWheelDriveTaskExample
* select copy
* paste to your test directory
* rename the file to ServoTestExample

## Update the Annotation
Your annotation should look like this
~~~
@TeleOp(name = "ServoTestExample")
//@Disabled
~~~

## Declare Your Servo Variables
You can name these whatever you would like. Feel free to give your servo variables more descriptive names.
~~~
    private Servo rightServo;
    private Servo leftServo;
~~~

## Call HardwareMap.Servo.get in init()
Use HardwareMap.Servo.get to get your Servo Configuration and set initial Servo positions
~~~
    rightServo = hardwareMap.servo.get("rightServo");
    leftServo = hardwareMap.servo.get("leftServo");

    rightServo.setPosition(0);
    leftServo.setPosition(0);

~~~

## Add Constants for Servo Open and Close positions
Note: These will not be the final open and close positions, you will need to test the Servo motors to determine the open/close values.

**Important:** Remember that Servo values range from 0.0 to 1.0. The Servo can take one of 256 discrete positions across 180 degrees. Since it is easier to work with whole numbers we will divide our constants by 256.
~~~
    private final double OPEN_RIGHT_SERVO = 0/256;
    private final double OPEN_LEFT_SERVO = 0/256;

    private final double CLOSE_RIGHT_SERVO = 100/256;
    private final double CLOSE_LEFT_SERVO = 100/256;
~~~

## Instantiate your GamepadTask in init()
~~~
    GamepadTask gamepad = new GamepadTask(this, GamepadTask.GamepadNumber.GAMEPAD_1);
    addTask(gamepad);
~~~

## Update your handleEvent function to handle a GamepadEvent
We are using a switch statement to handle the button logic.

This is how it works:
* The switch expression is evaluated once.
* The value of the expression is compared with the values of each case.
* If there is a match, the associated block of code is executed.

The **break** Keyword:

When Java reaches a break keyword, it breaks out of the switch block.

This will stop the execution of more code and case testing inside the block.
When a match is found, and the job is done, it's time for a break.
~~~
    @Override
    public void handleEvent(RobotEvent e)
    {
        if (e instanceof GamepadTask.GamepadEvent) {
            GamepadTask.GamepadEvent event = (GamepadTask.GamepadEvent) e;

            switch (event.kind) {
                case BUTTON_X_DOWN:
                    rightServo.setPosition(OPEN_RIGHT_SERVO);
                    leftServo.setPosition(OPEN_LEFT_SERVO);
                    break;
                case BUTTON_B_DOWN:
                    rightServo.setPosition(CLOSE_RIGHT_SERVO);
                    leftServo.setPosition(CLOSE_LEFT_SERVO);
                    break;
            }
        }
    }
~~~
The **default** Keyword
The default keyword specifies some code to run if there is no case match.

