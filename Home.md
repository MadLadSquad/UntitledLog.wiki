# Standard Logging
There is a single class you can use for all your logging needs, this class is the `Logger` class, part of the `UVKLog`
namespace in the `UVKLog.h` header. The `Logger` class contains the following static functions that you can use for
logging:

1. `void setCrashOnError(bool bError)` - If set to true, every time you call the log function with an error as the type it will terminate the application
1. `void setCurrentLogFile(const char* file)` - Changes the current file we're logging to and or creates a new file
1. `void setLogOperation(LogOperations op)` - Sets the current log operation
1. `void log(const char* message, LogType type, args&&... argv)` - Logs a message. Given a message, a log type and an optional list of templated variadic arguments, will log a message using the current log operation

## Log Operations
Log operations are set using the `void setLogOperation(LogOperations op)` static member function of the `Logger` class.
To change the log operation, pass this function an argument of type `LogOperations`. This type is the following enum:
```cpp
enum LogOperations
{   
    // This is the default operation
    UVK_LOG_OPERATION_TERMINAL,
    UVK_LOG_OPERATION_FILE,
    UVK_LOG_OPERATION_FILE_AND_TERMINAL,
};
```
as you can see, we have 3 log operations:

1. `TERMINAL` - default operation
1. `FILE`
1. `FILE_AND_TERMINAL`.

> [!NOTE]
> Using the `setCurrentLogFile` function while in the `TERMINAL` operation will not change the operation to `FILE` or `FILE_AND_TERMINAL`.
You're responsible for changing your operation type!

## Log Types
There are currently 6 types of log messages that you can pass to the log function. They're stored in the `LogType` enum,
which looks like this:
```cpp
enum LogType
{
    UVK_LOG_TYPE_WARNING = 1,
    UVK_LOG_TYPE_ERROR = 2,
    UVK_LOG_TYPE_NOTE = 4, 
    UVK_LOG_TYPE_SUCCESS = 0,
    UVK_LOG_TYPE_MESSAGE = 3
};
```
The types other than `ERROR` don't have any functionality, other than being displayed with a different title and colour
in the terminal/GUI console.

By default, the `ERROR` type also works like the others, but you can enable termination on errors, which will terminate your process when an error is logged.

The different log types are represented with different colours in the terminal/GUI console. Here is a cheat sheet:

1. SUCCESS - Green
1. NOTE - Blue
1. MESSAGE - White/Grey
1. WARNING - Yellow/Orange
1. ERROR - Red

## Logging
To log a message simply use the `Logger::log` function by passing a message, a `LogType`, and an optional
list of templated variadic arguments.

For example, here is how you can print `Hello, World!` as a success:
```cpp
UVKLog::Logger::log("Hello, World!", UVK_LOG_TYPE_SUCCESS);
```
Additionally, you can provide a list of optional templated variadic arguments.

Printing a mix of strings and numbers:
```cpp
UVKLog::Logger::log("Hello, World!", UVK_LOG_TYPE_SUCCESS, " Here we have a regular integer: ", 5, "; And here we have a float: ", 10.5f);
```

> [!NOTE]
> Any type that supports outputting to `std::ostream` can be used with the logger.