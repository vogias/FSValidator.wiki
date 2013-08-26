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

Edit the following attribute in the configure.properties file:

`validation.folder.source="the input source folder path"`\n
`validation.folder.destination="the output folder path"`\n
`validation.xsd.url=url to xsd`\n
`validation.report.mode=true|false`\n