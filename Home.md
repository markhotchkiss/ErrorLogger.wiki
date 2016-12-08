#Error Logger
This is an Error Logger for C# Applications.  It uses a standard class library to allow you to easily log all errors to a single Text File.  You can pass in parameters to allow the text file to be created in a specific location with any given name.

Check the [Usage](https://github.com/markhotchkiss/ErrorLogger/wiki#usage) section below for more info...

##Setup

Either clone this repository using your local tools, or download from NuGet.

PM> Install-Package MJH.ErrorLogger
-----------------------------------

##Usage

1. Create a new Class to instantiate the logger.

```javascript
    public static class InternalLogger
    {
        public static Logger Create()
        {
            return new Logger
            {
                LoggingLevel = "DEBUG",
                LogOutputFileLocation = "C:\\Error Logging",
                LogOutputFileName = "Activity.log"
            };
        }
    }
```

2. Call the Static Class where required and pass the arguments.

```javascript  
   try
   {
       Process();
   }
   catch (Exception exception)
   {
       InternalLogger.Create().LogError(LogCategory.File, exception);
   }
```