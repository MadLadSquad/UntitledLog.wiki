# Installation
Copy the files in the `src` folder and compile them directly into your project just like any other file you have written yourself

There are currently 2 branches, `master` and `noimgui`. The master branch contains everything discussed here while the `noimgui` branch doesn't include the dear imgui widget. Both branches are synchronized!

# Log Types
There are 5 log types in the LogType enum
```cpp
enum LogType
{
    UVK_LOG_TYPE_WARNING,
    UVK_LOG_TYPE_ERROR,
    UVK_LOG_TYPE_NOTE,
    UVK_LOG_TYPE_SUCCESS,
    UVK_LOG_TYPE_MESSAGE
};
```
- A warning will print to the console in yellow
- An error will print to the console in red
- A note will print to the console in blue
- A success will print to the console in green
- A message will print to the console in white

# Console Logging
To log to the console call the console log function with a string of message, a log type and optional arguments of any type that can be added to an `std::ostream`
```cpp
logger.consoleLog("I am a warning", UVK_LOG_TYPE_WARNING, 10, " , ", 5.5f, true, '&');
```

# File log
## Initializing a log file
You can create a log file by calling the `setLogFileLocation` function. This function can also be used to change the file you are logging to
```cpp
logger.setLogFileLocation("Hello.txt");
```

## File logging
File logging exclusively logs to files. A log file needs to be initialized before you start to log. 
```cpp
logger.fileLog("I am a warning", UVK_LOG_TYPE_WARNING, 10, " , ", 5.5f, true, '&');
```

# Error crashing
If you want to crash your program when you call a log function with the error type, all you need to do is call
```cpp
logger.setCrashOnError(true);
```
This can also disable error crashing when set to false

Additionally there is a macro that you can use to wait for input before crashing. Define `NO_INSTANT_CRASH` to enable it!

# ImGui widget
To use the ImGui widget call this
```cpp
#define UVK_LOG_IMGUI
```
before you include it as `UVKLogImGui.h`

Before you are ready you have to make sure you have a ready Dear ImGui context and that you can include the following ImGui headers
```cpp
#include "imgui.h"
#include "cpp/imgui_stdlib.h"
```
If it causes a compilation error change your include paths accordingly

## Instantiating and running the widget
Create an instance of the `UVKLogImGui` class. In the init function for your ImGui context you can change the colours for the different message types by calling the `setLogColour` with the colour represented as 4D vector(x = R, y = G, z = B, w = Alpha)

When you are done with the initialization you can add the draw function. If you want to incorporate the widget into your own window use the `display` function which will only draw the widget's contents

If you just want the widget and won't make any modifications you can call `displayFull` with an argument being a reference to a bool. This function will display a new Dear ImGui window containing only the widget. The boolean you pass is used for checking weather the window is open or not 

## Adding commands
By default the console widget ships with only 2 commmands
- help
- clear

You can add more commands using the `addCommand` function. It takes a struct of type `CommandType`. This struct contains the following variables
```cpp
struct CommandType
{
    std::string cmd; // the name of the command;
    std::string cmdHint; // shown in the help message
    std::function<void(void)> func; // executes the command instructions
};
```

## Printing stuff to the console
Anything you print using the `UVKLog` class is printed in the console. You can also print text without the formatting using
```cpp
static void addToMessageLog(const std::string& msg, LogType type);
```
inside of the `UVKLogImGui` class. This function takes a string and a `LogType`. The `type` parameter here just determines the colour and doesn't add any formatting