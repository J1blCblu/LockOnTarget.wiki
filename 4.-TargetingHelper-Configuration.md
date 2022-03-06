# Default Settings
![image](https://user-images.githubusercontent.com/86853030/156904623-3c10c686-a448-412a-ab53-021fef28f635.png)
* **CanBeTargeted** - Can owner be captured by LockOnTargetComponent.  
                      May be useful for registering owner's death without destroying it by GC.  
                      Also method CanBeTarget() can be overriden for registering custom capture state  
                      (e.g. team system. CanBeTargeted() can be overwrittenfor not capturing friendies.  
* **MeshName** - Provide LockOnTargetComponent proper mesh component for finding Sockets and Widget attachment.  
                 If mesh component invalid or None then will try find first MeshComponent in Owner's components hierarchy.
* **Sockets** - Sockets for capturing. If num == 0 then Target can't be captured. NAME_None will attach widget to root component.
* **CaptureRadius** - Target capture radius. Should be < Lost radius.
* **LostRadius** - Target lost radius. Should be > Capture radius.
* **MinDistance** - Maybe helpful for not capturing Target behind owner back (distance calculates from camera location).
* **VisualizeDebugInfo** - Visualize debug info via FComponentVisualizer.

# Target Offset
![image](https://user-images.githubusercontent.com/86853030/156904856-a66f1053-f19c-406b-92c7-d73dde975217.png)
* **OffsetType** - Enum offset type. Custom offset added to socket location while target locked.
* **TargetOffset** - Target offset in camera space.
* **HeightOffsetCurve** - Curve based target height offset in camera space.

# Widget
![image](https://user-images.githubusercontent.com/86853030/156904861-49e1ffc5-b5df-439b-8169-27b2bdbfe2ee.png)
* **bEnableWidget** - Should Target be marked with Widget attached to Socket.
* **WidgetClass** - Widget Class. Safe to fill and not use. Uses soft class and load only if needed.
* **WidgetOffset** - Offset applied to Widget.
* **bAsyncLoadWidget** - Load UUserWidget class async, otherwise sync.
