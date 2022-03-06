# Default Settings
![image](https://user-images.githubusercontent.com/86853030/156905062-ce4fb05d-c3cf-432b-927b-8c84dfe42ffe.png)
* **AutoFindTargetFlags** - Auto find Target on failing checked flags. If proper flag **set** then trying find new Target. 
    * **TargetInvalidation** flag - Auto find new Target after previous invalidation (e.g. destroying Target/HelperComponent).
    * **OutOfLostDistance** flag - Auto find new Target after previous leaving Lost distance.
    * **LineOfSightFail** flag - Auto find new Target after the end of Line of Sight Timer. If LineOfSight is enabled and LostTargetDelay >= 0.f.
    * **HelperComponentDiscard** flag - Auto find new Target after negative method call CanBeTargeted() (Can be overridden) in HelperComponent.
* **bScreenCapture** - Capture Target that only on screen.
* **FindingScreenOffset** - Narrows the screen borders(x and y) from both sides as a percentage when `finding new Target`.   
	                    Useful for not capturing Target near screen border. 
* **SwitchingScreenOffset** - Same as above but while `switching Target`.
* **CaptureAngle** - Angle to Target relative to the forward vector of the camera (if not exists owner Actor).

# Default Solver
Default Solver that calculate Target modifier. (Target with less modifier will be captured as the result).  
With CalculateTargetModifier override without calling parent Method will have no Affect. 

![image](https://user-images.githubusercontent.com/86853030/156905834-54c41440-cd4a-497a-be87-9c2debc306d9.png)
* **bCalculateDistance** - Should modifier use `Distance to Target` or Default modifier = 1000.f.
* **AngleWeightWhileFinding** - Angle weight determines the effect of angle between captured Target's **socket** and **screen center**  
                                (basically, without camera rotation clamping) modifier while `finding best Target`.  
	                        i.e. smaller value will reduce Angle affect on the resulted modifier and increase Distance weight to Target.  
                                For finding closest Target this value should be 0.f.  
* **AngleWeightWhileSwitching** - Same as above, but while `switching Target`.
* **TrigonometricInputWeight** - Only have affect while `switching Target`.   
	                         This parameter increase influence of player input switch direction.  
	                         Better Target's modifier will be closest to this trigonometric angle(of player input).  
* **ScreenCenterOffsetWhileFinding** - Maybe useful for Capturing Target not closest to screen center. Measured in degrees.

# Target Switching 
![image](https://user-images.githubusercontent.com/86853030/156905866-3eb8167b-7b75-4c95-aded-4a48a659cbc4.png)
* **TrigonometricAngleRange** - The Targets in this range will be processed.  
	                        Trigonometric Angle added to both side of player analog input direction.  
	                        Player input converts to 2D space vector with direction value of player Analog input.  
	                        Trigonometric Angle calculates from screen right X axis (x = 1, y = 0) and player Analog input.  
                                i.e. player Analog input = 90deg = (x = 0, y = 1) and this value = 30deg.  
	                        Then Capturing target range(from, to) will be [60 , 120] => 60deg.  
	                        Any Target off this trigonometric range [60, 120] i.e. down side off screen (270deg)  
	                        can't be captured and Target modifier will not be calculated for it.  

# Line Of Sight 
![image](https://user-images.githubusercontent.com/86853030/156905892-238fb36b-a4a5-4d4f-bd07-651bd2887d20.png)
* **bLineOfSightCheck** - Does Target should be Traced before capturing it.    
	                  While Target locked checks successful trace to it.  
	                  If Target while Targeting out of Line Of Sight the **timer begins** work.  
	                  Target may **return to Line Of Sight** and **stop timer**.  
	                  After timer finished Target will be unlocked.  
* **TraceObjectChannel** - Object channel for tracing. `If trace hit something then Line of Sight fails`. Target and Owner will be ignored. 
* **LostTargetDelay** - The timer Delay after which the Target will be **unlocked**.  
	                Timer stops if Target returns to Line Of Sight.  
	                If < 0.f will never unlock Target. This means Line of Sight used only for finding Target.  

# Debug
![image](https://user-images.githubusercontent.com/86853030/156905915-10ed7a4c-fcbe-4d5d-8bf6-3fd2e8900a41.png)
* **bDisplayModifier** - Display Target temporary modifier for debugging while calculation.  
![image](https://user-images.githubusercontent.com/86853030/156906153-012cc04a-55e4-4562-9ce7-a705fd3804f7.png)
* **ModifierColor** - Temporary modifier color.
* **ModifierDuration** - Temporary modifier duration.

