# Dockerize Play Framework Applications
## build.sbt
Add following lines to `build.sbt`:
```sbt
// setting a maintainer which is used for all packaging types
maintainer := "Your Name"

// exposing the play ports
dockerExposedPorts in Docker := Seq(9000, 9443)
```
## Build it!
```
sbt docker:publishLocal
```
## Run it!
```
docker run -p 9000:9000 <name>:<version>
```