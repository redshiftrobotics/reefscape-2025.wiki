# Test Plan for LED subsystem

Sponsored by A Random Giraffe 🦒  

## Procedure
1. Quickly modify RobotContainer.java to add binding for LED test command
    1. Make sure to check PWM port IDs for LED subsystem creation
    2. Also check that the ports actually have an LED strip connected on the physical bot
    3. Make sure that you gave enough delay to the LED test command constructor to **actually see** the changes **with your eyes**
2. Build and deploy code to robot
3. Enable robot and grab a controller
4. Press the binding you configured to start the test
5. Watch the LED strip to ensure that it goes through all valid colors
    1. It will go in reverse order of how it's seen in the `LEDPatterns` class in `LEDConstants.java`, from black to hot pink
6. If everything looks good, it's good!

🦒🦒🦒