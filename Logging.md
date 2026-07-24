## C++ API
To do a log, simply call the `ULog::Logger::log` function, which looks like this:
```cpp
template<typename... args>
static void log(const char* message, LogType type, args&&... argv) noexcept
```
It takes a message as a string, a `LogType` enum that specifies the type of the message and a list of variadic arguments which can contain any `std::ostream`-compatible types.

The `LogType` enum looks like this:
```cpp
enum LogType
{
    ULOG_LOG_TYPE_SUCCESS = 0,
    ULOG_LOG_TYPE_WARNING = 1,
    ULOG_LOG_TYPE_ERROR = 2,
    ULOG_LOG_TYPE_MESSAGE = 3,
    ULOG_LOG_TYPE_NOTE = 4
};
```
Different log types are prepended with different text and are displayed with different colours when logging to the terminal or imgui console widget.

### Configuring the logger
To configure the logger, you can use the following functions:

1. `setCrashOnError` - if set to `true`, the application will terminate when an error is encountered
1. `setCurrentLogFile` - sets the current log file to the provided string location. This resets the file stream if one was previously open and opens a new file stream
1. `setEnableLogging` - if set to `false`, calling any log function will not produce any output
1. `setLogOperation` - changes the log operation
1. `setMaxLogMessages` - sets the maximum number of messages kept in the in-memory log used by the imgui console widget. Once the log grows past this limit, the oldest messages are dropped. Passing `0` disables the limit. Defaults to `1000`

There are 3 types of log operations, which are represented by the `LogOperations` enum:
```cpp
enum LogOperations
{
    ULOG_LOG_OPERATION_TERMINAL,
    ULOG_LOG_OPERATION_FILE,
    ULOG_LOG_OPERATION_FILE_AND_TERMINAL,
};
```
`ULOG_LOG_OPERATION_TERMINAL` is the default operation. When `ULOG_LOG_OPERATION_FILE_AND_TERMINAL` is used, the message is formatted once and written to both streams, so the file and terminal lines always share a single timestamp.

## C API
The C API is really similar to the C++ API and looks like this:
```cpp
void ULog_Logger_setCrashOnError(bool bError);
void ULog_Logger_setEnableLogging(bool bEnable);
void ULog_Logger_setCurrentLogFile(const char* file);
void ULog_Logger_setLogOperations(ULog_LogOperations op);
void ULog_Logger_setMaxLogMessages(size_t max);
void ULog_Logger_log(ULog_LogType type, const char* fmt, ...);
void ULog_Logger_logV(ULog_LogType type, const char* fmt, va_list va_list);
```
The main differences are that namespaces and class names are separated with `_` due to the lack of support for namespaces and classes in C, and that there are 2 different versions of the `ULog_Logger_log` function.

In the C API, the `ULog_Logger_log` function uses a format string and a variadic arguments list. You can also use `ULog_Logger_logV`, which takes a `va_list` instead of an ellipsis expression. More info on how the formatting string should be structured can be found [here](https://en.cppreference.com/w/c/io/fprintf).