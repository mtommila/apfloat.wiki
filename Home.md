# Deployment notes

## To build download zip packages

* Push release commits
* Reset to previous commit (the release)
```
call mvn -DskipTests=true clean package source:test-jar source:aggregate javadoc:aggregate
call mvn -N antrun:run@release
```