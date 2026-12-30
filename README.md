# Dashboard (UNOFFICIAL)

An independent Fabric 1.21.1 port of [Dashboard by ThatGravyBoat](https://github.com/ThatGravyBoat/Dashboard/tree/931a8a4785d17411446871de46c4c98bc58dfc04), licensed under MIT. Original license included.

Install on the client with Fabric Loader 0.16.14 or later and Java 21. In a world with command permission level 2 or higher, hold F3 and press F5 for time, F6 for weather or F7 for difficulty. Repeat the second key to cycle, then release F3 to apply.

Changes include 1.21.1 GUI sprites, updated resource identifiers, background rendering before the controls, slot reset on reinitialization and a Fabric-only build. English and Russian translations are retained.

Build with JDK 21 and Gradle 8.14.3 using `gradle build`. The remapped JAR is in build/libs.

An isolated 1.21.1 client test called the keyboard handler in a command-enabled singleplayer world, resized each menu and verified the resulting time, rain and difficulty. Physical input and multiplayer were not tested.

AI tools assisted with porting, testing and documentation.
