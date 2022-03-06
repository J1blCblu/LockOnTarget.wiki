# Default Settings
![image](https://user-images.githubusercontent.com/86853030/156904919-c810795d-2f8d-4658-b463-cd26e969e192.png)
* **TargetHandlerImplementation** - Implementation of Handling Target(find, switch, maintenance).
## DefaultTargetHandler implementation
![image](https://user-images.githubusercontent.com/86853030/156905062-ce4fb05d-c3cf-432b-927b-8c84dfe42ffe.png)
* **AutoFindTargetFlags** - Auto find Target on failing checked flags.  
                            If proper flag set then trying find new Target.  
	                    i.e. if only checked TargetInvalidation then after Target Destroying will trying find new Target.   
	                    If Target goes out of LostDistance then auto Finding new Target will not be triggered.  
    * **TargetInvalidation** flag - Auto find new Target after previous invalidation (e.g. destroying Target/HelperComponent).
    * **OutOfLostDistance** flag - Auto find new Target after previous leaving Lost distance.
    * **LineOfSightFail** flag - Auto find new Target after the end of Line of Sight Timer. If LineOfSight is enabled and LostTargetDelay >= 0.f.
    * **HelperComponentDiscard** flag - Auto find new Target after negative method call CanBeTargeted() (Can be overridden) in HelperComponent.
* **bScreenCapture** - Capture Target that only on screen.
* **FindingScreenOffset** - Narrows the screen borders(x and y) from both sides as a percentage when finding new Target.   
	                    Useful for not capturing Target near screen border. 
* **SwitchingScreenOffset** - Narrows the screen borders(x and y) from both sides as a percentage when switching Target.   
	                      Useful for not capturing Target near screen border. 
* **CaptureAngle** - Angle to Target relative to the forward vector of the camera(if not exists owner Actor).

# Lock Settings
![image](https://user-images.githubusercontent.com/86853030/156904933-234ac2cb-954e-4aac-bbe1-ff5bc4c66dc4.png)
* **ControlRotationModeConfig** - 
* **OwnerRotationModeConfig** - 

# Target Switching
![image](https://user-images.githubusercontent.com/86853030/156904955-d22885ae-acd1-449c-bf05-2ed9c1c71ff4.png)
* **InputBufferThreshold** - 
* **BufferResetFrequency** - 
* **ClampInputVector** - 
* **SwitchDelay** - 
* **bFreezeInputAfterSwitch** - 

# Debug
![image](https://user-images.githubusercontent.com/86853030/156904988-01f6e222-2276-44ef-856d-34948e53d6ed.png)
* **bShowTargetInfo** - 
* **bShowPlayerInput** - 
* **DebugInfoColor** - 

