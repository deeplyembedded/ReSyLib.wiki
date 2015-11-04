# Meeting protocols

## Third Meeting - 03.11.2015
1. Directories named by namespaces will be removed from the repository, directories named by usage (e. g. "periphery\sensors\switch.cpp") will be used instead.
2. First implementations will be merged to master branch.
3. When the first prototype is up and running, the draft for GPIO resource usage will be rethinked to allow for easier testing, using dependency injection.
4. TODO for next time: Have all implementations for current interfaces finished, plus a simple test application.

## Second Meeting - 27.10.2015
1. Design draft improved:
  ![Diagramm](https://github.com/deeplyembedded/ReSyLib/blob/master/doc/diagrams/img/151027_RSL_ClassDiagram.jpg)

  [View full size](https://raw.githubusercontent.com/deeplyembedded/ReSyLib/master/doc/diagrams/img/151027_RSL_ClassDiagram.jpg)
2. Specified interfaces for most classes:
![Diagramm](https://github.com/deeplyembedded/ReSyLib/blob/master/doc/diagrams/img/151027_RSL_ClassDiagramWithMethods.jpg)

  [View full size](https://raw.githubusercontent.com/deeplyembedded/ReSyLib/master/doc/diagrams/img/151027_RSL_ClassDiagramWithMethods.jpg)
3. Design decisions: The Periphery class manages all currently allocated GPIO-resources used by it's instance. Upon call of the Periphery class destructor, all bound resources are freed.
4. General decision: The project currently does not address low end non-OS microprocessors, such as Atmega family. It aims at Linux powered single-board computers like BeagleBone Black, Raspberry Pi or Odroid C1.
5. General decision: Performance/Memory optimizations will be performed when all functionality is incorporated.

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

