# Meetings

## First Meeting - 20.10.2015

1. Name of project changed to ReSyLib
2. Three namespaces: RSL, RSL_core, RSL_ext
3. First design draft:
  ![Diagramm](https://github.com/deeplyembedded/ReSyLib/blob/master/doc/diagrams/img/151020_RSL_ClassDiagram.jpg)
  [View full size](https://raw.githubusercontent.com/deeplyembedded/ReSyLib/master/doc/diagrams/img/151020_RSL_ClassDiagram.jpg)
4. Example usage for switch:  

  ```c++
switch s(GPIOPIN.P9_12);
s.setActiveState(GPIOSTATE.HIGH);
s.isPressed(); // result is of type boolean
```  
5. TODOs until next meeting: Each team writes interfaces for their modules.  
  * **Rübe** - Periphery, Sensor, Actor, Bus
  * **Oliver, Viktor** - GPIO, GPIO_Digital, GPIO_PWM
  * **Duc, Marc** - LED
  * **Moritz, Yannis** - Servo
  * **Easy, Jannik, Daniel** - Switch

