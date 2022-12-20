## Missing cooked content in shipping builds

The plugin uses soft references and loads all assets on demand. But, for some reason, they're not cooked by the engine.
I still haven't found a workaround for this. So, if you are using the default widget from the plugin and it's not showing
in the packaged game or the ZoomModule doesn't work:

* Add the plugin content folder "***/LockOnTarget***" to the *Additional Asset Directories to Cook* in the **Project Settings**.  
![image](https://user-images.githubusercontent.com/86853030/160714707-2ce175d4-2974-4f86-b1fa-1116065aa94d.png)
