Welcome to the FSValidator wiki!
***
## What FSValidator is?
FSValidator is a simple java implemented cmd based utility used for validating large numbers of XML files against a specific xsd schema.Those files should be located in local filesystem.
***
## How it works
First you should download it from [here](https://pithos.okeanos.grnet.gr/public/3z8xBkwvFTvzG2ACMIcaR4).Unrar it to a convenient place in your system.The unrared package should contain the following files:

1. FSValidator.jar executable
2. FSValidator_lib folder
3. configure.properties file

Edit the configure.properties file:

`validation.folder.source=C:\\Users\\vogias\\Desktop\\ODS_DATA\\data\\mdstore\\p1\\`

`validation.folder.destination=C:\\Users\\vogias\\Desktop\\Destination\\`

`validation.xsd.url=http://83.212.101.124/odsAP/lomODS.xsd`

`#true or false`

`validation.report.mode=true`