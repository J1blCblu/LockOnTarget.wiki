
### Missing cooked content in shipping builds

The plugin uses soft references and loads all assets on demand. But, for some reason, they're not cooked by the engine. I still haven't found a workaround for this. So, if you are using the default widget from the plugin and it doesn't show up in the packaged game:

* Add the plugin content folder "***/LockOnTarget***" to *Additional Asset Directories to Cook* in **Project Settings**.  
![image](https://user-images.githubusercontent.com/86853030/160714707-2ce175d4-2974-4f86-b1fa-1116065aa94d.png)



### How to register Target's death

Although you can just destroy the **TargetComponent** or its owner. The most correct way is to call `SetCanBeCaptured(false)` in the **TargetComponent**. 

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/63ab2139-8007-4d0b-af30-91fded724dc7)  

*This also can be applied to a pooling system.* 



### How to disable Target capturing

This can be useful in lobbies, safe zones, cut-scenes, tutorials, etc.

Call the `SetCanCaptureTarget(false)` method from the **LockOnTargetComponent**.

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/152617d8-0cfb-4fcd-a98b-507c6c2e335c)



### How to avoid capturing teammates or allies

Override `ShouldSkipTargetCustom()` in the **WeightedTargetHandler** subclass and return whether the Target should be skipped during finding.

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/862339ab-d7c2-4976-aaf4-4573d4bc4eb4)

*In the example above, any Target in the same team will be skipped.*



### How to manually control the Target

Sometimes you may need to capture a specific Target or clear it in response to an event.

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/868d14ac-299c-49c2-bb88-addc50f09ccf)



### How to disable Controller/Pawn rotation

If you're using the default **ControllerRotationExtension**, disable the extension tick by calling `SetTickEnabled(false)`.

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/5c044437-f1d7-4c3e-8843-86b987a3780d)



### How to disable auto finding for a new target

Some users may not like the auto finding feature, and you can disable this feature by disabling all or individual flags in `AutoFindTargetFlags` in **WeightedTargetHandler**.

![image](https://github.com/J1blCblu/LockOnTarget/assets/86853030/9a6167a4-a4e5-476c-8bf8-a716dac44a81)



### How to capture multiple Targets

**LockOnTargetComponent** by default only stores a single Target for performance reasons. However, you can retrieve multiple Targets by requesting a detailed response from **WeightedTargetHandler** and store the result somewhere.

*Refer [here](https://github.com/J1blCblu/LockOnTarget/wiki/2.2-Weighted-Target-Handler#detailed-response) for additional info.*
