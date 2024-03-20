# Configuration overview

## How to configure PenKaTur
There are basically two different ways to configure PenKaTur:
1. setting up environment variables
2. by means of the file `application.properties`


#### Environment variables
To override a value using an environment variable, simply set an environment variable with the same name as the attribute you want to override.

For example, if you want to modify the database address, create an environment variable with the code `spring.datasource.url` and the desired value.

#### Application properties
You can create an application.properties file and place it in the same directory where the application is deployed. In it, you can override the attributes you wish to customize.

> [!TIP]
> When storing passwords and sensitive data, it is recommended not to store them in any physical file and instead opt for environment variables.


You can find the complete configuration in the internal `application.properties` file of the project.