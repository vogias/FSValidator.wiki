Welcome to the FSValidator wiki!
***
## What FSValidator is?
FSValidator is a simple java implemented cmd based utility used for validating large numbers of XML files against a specific xsd schema.Those files should be located in local filesystem.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
***
## How it works
First you should download it from [here](https://pithos.okeanos.grnet.gr/public/Xzlk0pMboQT0Z7Kyj3kkf3).Unrar it to a convenient place in your system.The unrared package should contain the following files:

1. FSValidator.jar executable
2. FSValidator_lib folder
3. configure.properties file

Edit the following attribute in the configure.properties file:

`validation.folder.source="the input source folder path"`

`validation.folder.destination="the output folder path"`

`validation.xsd.url=url to xsd`

`validation.report.mode=true|false`

Depending on the operating system of your machine open cmd (for Windows) a bash command program(for linux),change to directory where FSValidator.jar is located and enter the following:

> java -jar FSValidator.jar

When the FSValidator completes its run in the destination folder path given in previous step will be created a folder named VALID and a folder named INVALID that contain the relative XML files.If you have chosen the FSValidator to create a report you can find it in the destination folder.

**_Tip:_**
For large numbers of XML files on the command above you should add the argument Xmx and define the maximum size of heap size that should be used by the java virtual machine like this:
> java -Xmx4096m -jar FSValidator.java

***
## Validation report
The validation report created as a result of FSValidator contains info only for the invalid files.At the tail of the report you can also see some general information like the following:

` Total parsed files:9169`

` Total time (ms):16475`

` Number of valid records:6056`

` Number of invalid records:3113`

## Log file structure

"%{DATA:date} %{DATA:repository} %{GREEDYDATA:schemaLocation} %{INT:records} %{INT:duration} %{INT:validFiles} %{INT:notValidFiles}"