# Table of contents
1. [Continuous deployment setup](#continuous-deployment-setup)
2. [Buildmanagement diagram](#buildmanagement-diagram)

# Continuous deployment setup
1. File -> Settings -> Languages & Frameworks -> Play2 -> Use Play 2 compiler for this project
2. Create .gitlab-ci.yml file in root folder of the project
3. Add the following lines to the build.sbt file:

```
libraryDependencies ++= Seq(
  jdbc,
  cache,
  ws,
  specs2 % Test)

resolvers += "scalaz-bintray" at "http://dl.bintray.com/scalaz/releases"
```

# Buildmanagement diagram
![Technology_dt](/uploads/b738e9ca08bd3cd634e37df9033f5801/Technology_dt.jpg)


***
# Author
Peer David @csar8228  
