# Logging to a file
Now that we know how to use the console we may need to log to a file for a couple of reasons, most notably readability and permanent storage. To achieve this functionality we use the create file function like this:
```cpp
logger.CreateFile("Hello.log");
```
Then to write to a file we use the log function like this:
```cpp
logger.FileLog("Hello", ERROR);
```
which  will produce the following message in our Hello.log file:
```
Error:  Sun Dec 13 18:56:31 2020
Hello
```
then to stop writing to the file we use the close function:
```cpp
logger.CloseFile();
```
## Logging complex data 
Here as well as with the console logging we can also handle complex data using the same principles as before but applied to a file. You use the fileLogComplex function and you specify a type for the initializer list, as well as argument for the initializer so this code:
```cpp
logger.FileLogComplex<int>("A =", WARNING, { 15 });
```
will produce this output to the file
```
Warning:  Sun Dec 13 19:09:14 2020
A = 15
```