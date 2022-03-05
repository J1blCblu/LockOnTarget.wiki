# Initial Setup
## Setting up the plugin
* **Engine plugin** - enable plugin in Edit/Plugins/LockOnTarget.
* **Project plugin** - clone the repository to Project's Plugins folder. Generate project files and build Project.

***

## Initial Character setup
1. Add `LockOnTargetComponent` to your character.

![image](https://user-images.githubusercontent.com/86853030/156900106-314e3808-7e7e-4675-b330-d6a2c71df9aa.png)

2. Add `DefaultTargetHandler` to **TargetHandlerImplementation**.

![image](https://user-images.githubusercontent.com/86853030/156900134-a5e115df-5830-4240-84a9-92ef2f6bfd62.png)

3. Add `LazyInterpolationMode` in **ControlRotationModeConfig**.

![image](https://user-images.githubusercontent.com/86853030/156900146-418457bf-cf97-4939-9308-88b5462d6ff0.png)

4. Update Character **input**.
* Capturing and Releasing Target:

![image](https://user-images.githubusercontent.com/86853030/156900816-f4e040d7-d0a6-4a9f-af95-6fbeaa81c341.png)

* Switching Target with axis input:

![image](https://user-images.githubusercontent.com/86853030/156900797-1fd8c551-cd9a-45f1-ae5e-3a5ec231189f.png)

***

## Initial Targets setup
1. Add `TargetingHelperComponent` to every **Target**.

![image](https://user-images.githubusercontent.com/86853030/156900319-bb8eea1d-0e6e-4c22-a763-67733b5b491f.png)

2. Change  *None* socket to the desired.
3. Change *MeshName* to the desired (if multiple Meshes).

![image](https://user-images.githubusercontent.com/86853030/156900343-2627914e-e179-44d4-bb2a-553bbf87aa11.png)
