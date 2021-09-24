# Installation
Copy the files in the `src` folder and compile them directly into your project just like any other file you have written yourself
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
# General and File log
## Initializing a log file
You can create a log file by calling the `setLogFileLocation` function. This function can also be used to change the file you are logging to
```cpp
logger.setLogFileLocation("Hello.txt");
```
## General logging
General logging logs to the console and to a file. It works similarly to console logging but a file to log to needs to be initialized before you start to log
```cpp
logger.generalLog("I am a warning", UVK_LOG_TYPE_WARNING, 10, " , ", 5.5f, true, '&');
```
## File logging
File logging exclusively logs to files. A log file needs to be initialized before you start to log. 
```cpp
logger.fileLog("I am a warning", UVK_LOG_TYPE_WARNING, 10, " , ", 5.5f, true, '&');
```