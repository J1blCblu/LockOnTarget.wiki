# LockOnTarget
Fast and Efficient plugin for Unreal Engine which gives the ability to capture the Target and follow it.   
System consist of 2 components which can be extendent and customized in different ways via C++/BP.

* **LockOnTargetComponent** - Main component which capture TargetingHelperComponent  
 and wraps the following systems:
    * Target storage.
    * Processing input.
    * Delegating Target handling (find, switch, maintenance).
    * Delegating Control/Owner rotation.

* **TargetingHelperComponent** - Captured by LockOnTarget component:
    * Target specific storage.
    * Useful methods and delegates.

# Installation
* **Source** - Clone [repository](https://github.com/J1blCblu/LockOnTarget) to Project's `Plugins` folder. 
If necessary add public dependency to Project build.cs. Build Project.
* **Unreal Marketplace** - Download from Marketplace and `install` to specific Engine version. Enable plugin in editor.

# Setup
* [Initial setup](https://github.com/J1blCblu/LockOnTarget/wiki/Initial-Setup).
* [Full setup](https://github.com/J1blCblu/LockOnTarget/wiki/Full-Setup).

# License
Source code of the plugin is licensed under MIT license, and other developers are encouraged to fork the repository,   
open issues & pull requests to help the development.