# Logging to the console
Let's start logging to the console! First create an instance of the log class by typing `UVKLog logger;` and use this instance to call the console log function
```cpp
logger.ConsoleLog(message, messageType);`
```
where message is your string and message type is the type of the message(Explained in a separate paragraph)
## Console Log complex
```cpp
logger.ConsoleLogComplex<int>("Hello world", SUCCESS, { 5, 16 });
```
This is a template function that takes 1 template argument which determines the additional information you may be passing when logging, as an argument is takes a message which is a `const char*`, a messageType which is an enum and and initializer list which is used for additional information such as numbers, strings, characters and more. This is possible due to the initializer list and the template argument. Passing in a type in the template will define what type the initializer list uses so for example passing in an int type will allow you to output integers, passing in a string strings and so on.
## Logging different messages
There are 5 different message types which also bind to different colours listed below:
- SUCCESS - Green
- WARNING - Yellow
- ERROR - Red
- MESSAGE - White
- NOTE - Blue

So for example this function call
```cpp
logger.ConsoleLogComplex<int>("Hello world", SUCCESS, { 5, 16 });
```
will print out 

![](https://cdn.discordapp.com/attachments/747210943188041861/787691184171646976/unknown.png)

Now that you know how to print to the console you can now move on to [printing to a file]()!