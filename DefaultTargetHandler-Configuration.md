# Default Settings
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