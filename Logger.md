# LOGGING
Default logger config file is config.xml. You can change it by setting LoggerManager.Config.ConfigFilePath **before** first use of LoggerManager class. You can specify logger by config file using LoggerManager.Default property.
# Available loggers
## Console logger (Logging.ConsoleLogger)
Logs file to standard output. <br/>
Parameter specify messages color. Parameter format:
* color - sets the same color for all types of message
* color1;color2 - color1 for Information and Warning,color2 for Error and Cricital
* color1;color2;color3 - color1 for Information, color2 for Warning, color3 for Error and Cricital
* color1;color2;color3;color4 - color1 for Information, color2 for Warning, color3 for Error, color4 for Critical

Colors are defined by ConsoleColor enum. <br/>
If colors are not specify, color is not changed.
## File logger (Logging.FileLogger)
Logs file to file <br/>
Parameter specify logs filename. Default filename is logs.txt
## Null Logger (Logging.NullLogger)
Ignores all messages. <br/>
Parameter does not matter.

# Filter types
* Information
* Warning
* Error
* Critical

# Config file sytax
```
<logger>
	<type>Logger full name (with namespace), name</type>
	<parmeter>Logger parameter</parmeter>
	<filter>Filter</filter>
</logger>
```
Fields parameter and filters are optional. Default Filter is Information. Config file must contains custom root (see [Configuration](Configuration)).