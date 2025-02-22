THIS TEST PLAN IS SPONSORED BY WALRUSCORP, INC.  

# Configuration Procedure
1. Fetch the latest robot code from the `Wrist` branch (will eventually be in main)
2. Check `src/main/java/frc/robot/subsystems/wrist/WristConstants.java`
3. Go through each constant listed here:
    1. CAN IDs
    2. Gear ratio (may need to check CAD or motor specs for this)
    3. Arm length (check against physical arm)
**IF ANY VALUES SEEM QUESTIONABLE, CHECK THEM AGAINST THE ROBOT**
4. Build robot code and install on robot
3. Get Xbox controller and connect Driver Station to robot
4. **DO NOT ENABLE ROBOT YET**
5. Open AdvantageScope and connect to robot
6. Physically move wrist to desired match start configuration
    1. Make sure that this is within robot bounds (**not bumper bounds**) so that it's competition-legal
7. Check `Wrist/PositionRad` value in AdvantageScope
8. Update the `ROBOT_START` constant in `WristConstants.java` to put this value as the `Rotation2d.fromRadians` argument
9. Physically move wrist to desired coral intake rotation (recommended to do this by Coral Station for best results)
10. Check `Wrist/PositionRad` value in AdvantageScope
11. Update the `CORAL_INTAKE` constant in `WristConstants.java` to put this value as the `Rotation2d.fromRadians` argument
12. Physically move wrist to desired coral deposit rotation (recommended to do this by Reef for best results)
13. Check `Wrist/PositionRad` value in AdvantageScope
14. Update the `CORAL_DEPOSIT` constant in `WristConstants.java` to put this value as the `Rotation2d.fromRadians` argument

# 🛑 STOP! Is PID and Feedforward Tuning Complete? 🛑
Go check `WristConstants.java`, because moving the arm via software without proper PID or Feedforward tuning **could break it**!  
**IF ANYTHING SEEMS OFF, DO NOT PROCEED WITH THE BELOW INSTRUCTIONS AND FOLLOW TEAM PID TUNING PROTOCOL**

## Testing Once Configured
1. Enable robot
2. Check that the wrist is in the match start configuration
3. Press the Start and Back buttons on the controller to adjust wrist angle
    1. Remember to check the reported angle in Elastic/Shuffleboard to make sure that the angle in software matches the angle in reality
    2. You may need to measure this with a protractor to make sure that it's right

### If Preset Positions Have Been Made And Controller Mappings Set
1. Check the controller mappings reference for wrist controls
2. Press the button for each position and make sure that the wrist goes to the correct angle
    1. Follow the directions from Steps 5.i and 5.ii above to check the angles

yay