Diirt uses the [maven release plugin](https://maven.apache.org/maven-release/maven-release-plugin/) to perform a release.

* `mvn release:prepare -DautoVersionSubmodules=true` - this asks you for the new version number that will be added to the poms, then commits the appropriate updates
* `mvn release:perform` - definitely doesn't succeed

We still need some work on this, because the `release:perform` goal is aimed at pushing to a Maven repo and we no longer want to do this.

**Temporary** fix to release:perform

One of the primary goal for the release perform is to push the p2 repo to s3.  
`git checkout tags/diirt-all-<version>`  
`mvn clean verify -PuploadRepo`  