Lots of times for troubleshooting the Logging level needs to be set to TRACE for the Developers to analyze the errors in the code.

The only way to get the application to START in TRACE logging is to modify the [Logback.xml][1]

Change this line `<root level="DEBUG">` to `<root level="TRACE">`

Then relaunch UMS and recreate the error for the Developers, capture the ZIP file package and upload it to the Forums or Issue tracker. 

[1]: https://github.com/UniversalMediaServer/UniversalMediaServer/blob/master/src/main/external-resources/logback.xml#L84