# Configurability
## Intro:
The configuration Framework implemented in Play is from the [Typesafe config library](https://github.com/typesafehub/config).

It uses HOCON-files (short for Human Optimized Configuration Object Notation).

It basically has JSON-Syntax with further optimizations.

## HOCON-Syntax:
### Comments
in the config-file 
are made with # in front of the line
```
# This is a comment
```
### Objects
in the config-file 
can be defined by following schemata:
```
objectname{fieldname1=value1, ...... ,fieldnameX=valueX}
```
or
```
objectname.fieldname1=value1
```
for simple objects / single value objects

Example config file:
```
# filename: application.conf
# Simple config file
foo{a=73,b="hello config"}
```
HOCON also allows a much bigger functionality (for example substitutions).

For further information on these topics 
you can read the [play-documentation](https://www.playframework.com/documentation/2.4.x/Configuration) on configuration.

Now that we have a simple config file, we can try reading from it.

## Usage:

To read the values from the config file you need to initialize an Object

of type "Config" from the typesafe-library.
```java
import com.typesafe.config.*;
.
.
.
// Initialiazing Config-object
Config config = ConfigFactory.load();

```
Now we can use the Config-object to read out the desired values.

We can now use the methods:

- getBoolean(x) to get a boolean-value
- getInt(x) to get an int-value
- getLong(x) to get a long-value
- getFloat(x) to get a float-value
- getString(x) to get a String

where x is a string and the combination of objectname+fieldname from the config file

In our example:
```java
// Saves the value from the config file to prime
int prime = config.getInt("foo.a");

// Saves the string from the config file to msg
String msg = config.getString("foo.b");
```