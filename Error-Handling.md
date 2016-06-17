## General
Exceptions will be handled in a seperate security facade. So we can throw exceptions everywhere
and have never to think about error handling. This is completele seperate step and responsibility.
<br>
## User Errors
For errors, which should be displayed to the user:
```java
throw UserException("messages.text")
```
--> All those exceptions will be translated, so don't forget to add messages.text to the messages file
<br>
<br>