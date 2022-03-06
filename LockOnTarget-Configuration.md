# Default Settings
![image](https://user-images.githubusercontent.com/86853030/156904919-c810795d-2f8d-4658-b463-cd26e969e192.png)
* **TargetHandlerImplementation** - Implementation of Handling Target(find, switch, maintenance).
    * [DefaultTargetHandler Configuration](https://github.com/J1blCblu/LockOnTarget/wiki/DefaultTargetHandler-Configuration).

# Lock Settings
![image](https://user-images.githubusercontent.com/86853030/156904933-234ac2cb-954e-4aac-bbe1-ff5bc4c66dc4.png)
* **ControlRotationModeConfig** - Rotation mode for Control Rotation.   
	                          Also note that you may need control yourself next fields:  
	                          + `bOrientRotationToMovement` in UCharacterMovementComponent.  
	                          + `bUseControllerRotationYaw` in APawn.  
	                          (e.g. via `OnTargetLocked`/`OnTargetUnlocked` delegates))  
    * [Rotation Modes](https://github.com/J1blCblu/LockOnTarget/wiki/Rotation-Modes).
* **OwnerRotationModeConfig** -  Rotation mode for Owner Rotation.  
	                         Also note that you may need control yourself next fields:  
	                         + `bOrientRotationToMovement` in UCharacterMovementComponent.  
	                         + `bUseControllerRotationYaw` in APawn.  
	                         (e.g. via `OnTargetLocked`/`OnTargetUnlocked` delegates))  
    * [Rotation Modes](https://github.com/J1blCblu/LockOnTarget/wiki/Rotation-Modes).
* **bDisableTickWhileUnlocked** - Should component tick while unlocked.

# Target Switching
![image](https://user-images.githubusercontent.com/86853030/156904955-d22885ae-acd1-449c-bf05-2ed9c1c71ff4.png)
* **InputBufferThreshold** - Calls Switch method on InputBuffer overflow with player input.  
	                     Player input converts to 2D space vector with direction value of player Analog input.  
	                     Resets to 0.f when InputBuffer overflows and at certain intervals(can be filled below).  
	                     i.e. if value = 0.5f, then for replenish player axis input(2D vector length) should have minimum 0.5f average value per sec.  
	                     Attention! Be careful with BufferResetFrequency low values. It can reset buffer too early.  
* **BufferResetFrequency** - Frequency with which InputBuffer resets to 0.f. After it for switching Player should replenish buffer from 0.f.
* **ClampInputVector** - Clamp player analog 2D space vector length input with this values.  
	                 Where X - min value, Y - max value. Usually these values should be opposite.
* **SwitchDelay** - Frequency with which target can be changed after switching to new Target.
* **bFreezeInputAfterSwitch** - Freeze player input until it reaches zero after successful switching. 

# Debug
![image](https://user-images.githubusercontent.com/86853030/156904988-01f6e222-2276-44ef-856d-34948e53d6ed.png)
* **bShowTargetInfo** - Display Target information.  
![image](https://user-images.githubusercontent.com/86853030/156905729-eb886e2e-f509-4091-9eb7-02039b7bd151.png)
* **bShowPlayerInput** - Display player trigonometric input on InputBufferThreshold overflow.  
![image](https://user-images.githubusercontent.com/86853030/156905754-c5ea95ef-ad03-491e-8719-7c274019d385.png)
* **DebugInfoColor** - Debug information color.

