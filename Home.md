# LockOnTarget
Fast and Efficient plugin for Unreal Engine which gives the ability to capture the Target and follow it.  
The system consist of 2 components which can be extendent and customized in different ways via C++/BP.

* [**LockOnTargetComponent**](https://github.com/J1blCblu/LockOnTarget/wiki/3.-LockOnTarget-Configuration) - gives the Owner(Player) an ability to find a Target and store it. Wraps next systems:
    * Target storage (*TargetingHelperComponent* and *Socket*). Synchronized with the server.
    * Processing the input. Processed locally.
    * [**TargetHandler**](https://github.com/J1blCblu/LockOnTarget/wiki/3.1-DefaultTargetHandler-Configuration) subobject - used for Target handling (find, maintenance). Processed locally.
    * [Modules]() - piece of functionality that can be dynamically added/removed.

* [**TargetingHelperComponent**](https://github.com/J1blCblu/LockOnTarget/wiki/4.-TargetingHelper-Configuration) - Represents the Target that the *LockOnTargetComponent* can capture in addition to a specified *Socket*. Has all component's benefits and acts like a Target specific storage.

# Installation
* **Source** - Clone the [repository](https://github.com/J1blCblu/LockOnTarget) to the `Plugins` folder of the project.
Optionally add the *LockOnTarget* dependency to the project.build.cs file. Generate project files and build the project.
* **Unreal Marketplace** - Download from the [Marketplace](https://www.unrealengine.com/marketplace/en-US/product/lock-on-target) and `install` on a specific Engine version. `Enable` the plugin in the editor.

# Setup
* [Initial setup](https://github.com/J1blCblu/LockOnTarget/wiki/1.-Initial-Setup).
* [Full setup](https://github.com/J1blCblu/LockOnTarget/wiki/2.-Full-Setup).
* [Updates](https://github.com/J1blCblu/LockOnTarget/releases).

# License
Source code of the plugin is licensed under MIT license, and other developers are encouraged to fork the repository,   
open issues & pull requests to help the development.