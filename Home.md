# Welcome to the Westward Wiki!
## About
Westward is a reimplementation of the original Oregon Trail game released in 1971 by Don Rawitsch, Bill Heinemann, and Paul Dillenberger. This version attempts to keep similar aesthetics and content as the original while being more customizable and user-friendly. Almost every aspect of the game is controllable with user-editable JSON files located in the `gameData` folder after launching the game. Westward's artwork encapsulates the pixilated feel of the original game.

## Technical Details
Westward is an interactive GUI-based game written in Java and C++. The rendering frontend using [Dear ImGUI](https://github.com/ocornut/imgui) with an LWJGL/GLFW3 backend. This setup ensures a minimum requirement of at least 250MB of RAM and dedicated graphics are not required. Integrated graphics will run the game very well. The minimum required major JRE/JDK version is 21 (Jar File only).

## Startup (Jar File)
Download the game's jar file. Run the following command in the console/terminal: `java -Xmx250M -jar westward.jar`. Replace the jar file name (`westward.jar`) with the correct version that you have.

## Startup (Native File)
Download the correct version for your system:
- Windows (x86): `westward-windows-x86.app` and `Westward-Windows.bat`
- Windows **11** (arm): `westward-windows-x86.app` and `Westward-Windows.bat` via Prism Emulation
- Windows 10 and older (arm): Unsupported
- Linux (x86): `westward-linux-x86`
- Linux (arm): Unsupported
- MacOS (x86): `westward-macos-x86`
- MacOS (arm): `westward-macos-arm`

Running the program:
- Windows: Double-click `Westward-Windows.bat` to start the application. You can create a shortcut to this bat file to run the program from a remote location
- Linux: Users may need to run `chmod +x` on the application file to make it executable. Then simply double-click or execute it in terminal
- MacOS: Users should be able to double-click on the file. A popup may appear to allow the app to run