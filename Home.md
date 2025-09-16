# Welcome to the Westward Wiki!
## About
Westward is a reimplementation of the original Oregon Trail game released in 1971 by Don Rawitsch, Bill Heinemann, and Paul Dillenberger. This version attempts to keep similar aesthetics and content as the original while being more customizable and user-friendly. Almost every aspect of the game is controllable with user-editable JSON files located in the `gameData` folder after launching the game. Westward's artwork encapsulates the pixilated feel of the original game.

## Technical Details
Westward is a text-based game written in Java and C++. The rendering frontend using [Dear ImGUI](https://github.com/ocornut/imgui) with an LWJGL/GLFW3 backend. This setup ensures a minimum requirement of at least 250MB of RAM and dedicated graphics are not required. Integrated graphics will run the game very well. The minimum required major JRE/JDK version is 21.

## Startup
Download the game's jar file. Run the following command in the console/terminal: `java -Xmx250M -jar westward.jar`. Replace the jar file name (`westward.jar`) with the correct version that you have.