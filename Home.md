# Welcome to the Westward Wiki!
## About
Westward is a reimplementation of the original Oregon Trail game released in 1971 by Don Rawitsch, Bill Heinemann, and Paul Dillenberger. This version attempts to keep similar aesthetics and content as the original while being more customizable and user-friendly. Almost every aspect of the game is controllable with user-editable JSON files located in the `gameData` folder after launching the game. Westward's artwork encapsulates the pixilated feel of the original game. One of the largest goals of Westward is to encapsulate many unique perspectives along the trail that weren't present in the original game. Some of these perspectives include women's roles while travelling and Native Americans relations with pioneers. 

## Installation
An installation guide can be found on the [Installation Guide](https://github.com/d-catte/Westward-Wiki/wiki/Installation) page.
This guide shows how to run Westward on every supported operation and list the minimum requirements to play Westward.

## Technical Details
Westward is an interactive GUI-based game written in Java and C++. The rendering frontend using [Dear ImGUI](https://github.com/ocornut/imgui) with an LWJGL/GLFW3 backend. [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/) was used to create performant binaries for individual operating systems and processor architectures.

## Contributors
- Dylan Catte: Lead Java programmer
- Ben Westover: Java programmer; Researcher
- Noah Sumerauer: Java programmer
- Micah Lee: Artist