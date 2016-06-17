# How To Setup IntelliJ

## Table of contents
1. [Installation](#installation)
2. [Setup IntelliJ](#setup-intellij)

## Installation
1. Register as student to get a free [product pack key](https://www.jetbrains.com/student/).

2. Go to [IntelliJ download page](https://www.jetbrains.com/idea/download/#section=linux) and download the ultimate version (community edition does not support play):

[[https://github.com/peerdavid/ComeAndGo/blob/master/documentation/IntelliJDownload.png|alt=IntelliJ Download]]

***
    
## Setup Intellij
## 1. Install Scala Plugin
In Intellij, go to *File*  -> *Settings*  -> *Plugins*  -> *Browse Repositories*  and search for `Scala` and install the plugin.
[[https://github.com/peerdavid/ComeAndGo/blob/master/documentation/install_scala_plugin.png]]
    
## 2. Install Checkstyle Plugin
The checkstyle plugin needs JDK 8, so we need to tell the IDE to run with JDK 8.
To switch the JDK for the IDE we must set the `IDEA_JDK` variable.
Add to `/etc/environment` this line: 
```
IDEA_JDK="/lib/jvm/java-8-openjdk"
```
Note: *change the path to your JDK 8 installation* -> this could be found by the following steps:
```bash
david@david-ubuntu:$ whereis java
java: /usr/bin/java /etc/java /usr/share/java
david@david-ubuntu:$ ls -al /usr/bin/java
lrwxrwxrwx 1 root root 22 Sep 28 22:59 /usr/bin/java -> /etc/alternatives/java
david@david-ubuntu:$ ls -al /etc/alternatives/java
lrwxrwxrwx 1 root root 39 Okt 25 08:36 /etc/alternatives/java -> /usr/lib/jvm/java-8-oracle/jre/bin/java
```
    
Once the IDE starts with JDK 8, you can install the CheckStyle-IDEA plugin.
In Intellij, go to *File*  -> *Settings*  -> *Plugins*  -> *Browse Repositories*  and search for `CheckStyle-IDEA` and install the plugin.
Restart the IDE and go to *File*  -> *Settings*  -> *Other Settings*  -> *Checkstyle*  and under *Configuration File*  press on the `+`-symbol on the right. 
As description fill in `Coding Conventions` and set the CodingConventions.xml file from our project folder: `YOUR_PROJECT_FOLDER/implementation/CodingConventions.xml`  
Mark the new configuration as active afterwards.

[[https://github.com/peerdavid/ComeAndGo/blob/master/documentation/checkstyle.png]]
     
## 3. Setup Code Style
go to *File*  -> *Settings*  -> *Editor*  -> *Code Style*  and click on `Manage...`.
Click on `Import` and choose from *CheckStyle Configuration*. Use the same .xml file as in [step 2](#install-checkstyle-plugin).

## 4. Deployment
The following settings are needed to deploy to development:
[[https://github.com/peerdavid/ComeAndGo/blob/master/documentation/PublishDevelopment.png]]

The following settings are needed to deploy to production:
[[https://github.com/peerdavid/ComeAndGo/blob/master/documentation/PublishProduction.png]]

***
# Author
Waldhart Sebastian @csar8386 <br>
Peer David @csar8228

