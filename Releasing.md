Diirt uses the [maven release plugin](https://maven.apache.org/maven-release/maven-release-plugin/) to perform a release.

* `mvn-release:prepare -DautoVersionSubmodules=true` - this asks you for the new version number that will be added to the poms, then commits the appropriate updates
* `mvn release:perform` - definitely doesn't succeed