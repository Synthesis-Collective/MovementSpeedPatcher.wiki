**The Settings Menu**  
![](https://i.imgur.com/ef3Fo5f.png)  
*You can find documentation on each of the sections below.*

# Game Settings
Type: *object*  

  - **Enabled**  - *boolean*  
    Unchecking this box will disable all settings in this category.

  - **Fast Walk Interpolation**  - *float*  
    This is the value of the "***fFastWalkInterpolationBetweenWalkAndRun***" Game Setting.  
    I believe it is associated with how quickly the player transitions between walking and running when using a controller, but this needs verification.    

  - **Jog Interpolation**  - *float*  
    This is the value of the "***fJogInterpolationBetweenWalkAndRun***" Game Setting.  
    I believe it is associated with how quickly the player transitions between walking and running when using a controller, but this needs verification.

# Movement Type Settings
Type: *array*  
  - **Movement Speed**  - *object*  
    - **Left** | **Right** | **Forward** | **Back**  - *object*
      - **Walk**  - *float*  
        This is the speed of an actor when they are walking toward the associated direction.
      - **Run**  - *float*  
        This is the speed of an actor when they are running toward the associated direction.
  - **Rotation Speed**  - *object*  
    - **In Place**  - *object*  
      - **Walk**  - *float*  
        This is the in-place turning speed of an actor when walking.  
      - **Run**  - *float*  
        This is the in-place turning speed of an actor when running.  
        I believe the difference between in-place walk/run speeds is whether the actor is currently in "run mode" or "walk mode".  
        For the player, this is toggled with a keybind *(Caps Lock by default)*
    - **Running**  - *float*
      This is the turning speed of an actor when sprinting.
  
  This section is divided into elements, each element looks like this:  
  ![](https://i.imgur.com/dXBUK4Z.png)  
  You can add new elements with the **Add new item** button at the top:  
  ![](https://i.imgur.com/GtuYCuP.png)  
  You can remove elements by clicking on the background to select it, then using the **Delete selected items** button:  
  ![](https://i.imgur.com/rtBPvRy.png)  

# Blacklisted Mods
Type: *array*  
  If you have a mod that also modifies **MOVT** records (check in xEdit for the *Movement Type* record group) you can add the name of the plugin here to prevent the patcher from modifying its changes.   
Any configured movement types that do not conflict will still be applied.  

  You can add new elements with the **Add new item** button.  
![](https://i.imgur.com/pzclkEa.png)