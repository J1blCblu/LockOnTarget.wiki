# LockOnTarget
Fast and Efficient plugin for Unreal Engine which gives the ability to capture the Target and follow it.  
The system consist of 2 components which can be extendent and customized in different ways via C++/BP.

* [**LockOnTargetComponent**](https://github.com/J1blCblu/LockOnTarget/wiki/3.-LockOnTarget-Configuration) - LockOnTargetComponent is a wrapper over the next systems:
    * Target storage (TargetingHelperComponent and Socket). Synchronized with the server.
    * Processing the input. Processed locally.
    * [**TargetHandler**](https://github.com/J1blCblu/LockOnTarget/wiki/3.1-DefaultTargetHandler-Configuration) subobject - used for Target handling (find, switch, maintenance). Processed locally.
    * [RotationMode](https://github.com/J1blCblu/LockOnTarget/wiki/3.2-Rotation-Modes) subobject - used to get the rotation for the Control/Owner rotation. Mostly processed locally.

* [**TargetingHelperComponent**](https://github.com/J1blCblu/LockOnTarget/wiki/4.-TargetingHelper-Configuration) - Used by the LockOnTargetComponent to capture and provide specific information about the Target.

# Installation
* **Source** - Clone the [repository](https://github.com/J1blCblu/LockOnTarget) to the `Plugins` folder of the project.
Optionally add the *LockOnTarget* dependency to the project.build.cs file. Generate project files and build the project.
* **Unreal Marketplace** - Download from the [Marketplace](https://www.unrealengine.com/marketplace/en-US/product/lock-on-target) and `install` on a specific Engine version. `Enable` the plugin in the editor.

# Setup
* [Initial setup](https://github.com/J1blCblu/LockOnTarget/wiki/1.-Initial-Setup).
* [Full setup](https://github.com/J1blCblu/LockOnTarget/wiki/2.-Full-Setup).

# License
Source code of the plugin is licensed under MIT license, and other developers are encouraged to fork the repository,   
open issues & pull requests to help the development.