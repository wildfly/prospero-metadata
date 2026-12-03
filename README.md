## Prospero metadata

This project is part of [Prospero project](https://github.com/wildfly/prospero/) and provides the API to create the installation metadata used by Prospero to manager and update WildFly servers.

## Building

* JDK 17 or newer - check `java -version`
* Maven 3.6.2 or newer - check `mvn -v`

To build with your own Maven installation:

    mvn install

## Release

Releases are published directly to Maven Central. Before releasing, make sure that:

* the `org.wildfly.prospero` namespace has been verified in the [Central Portal](https://central.sonatype.com/);
* your Maven `settings.xml` has Central Portal user-token credentials under the `central` server ID; and
* your GPG key is available for signing the release artifacts.

From a clean checkout of `main`, prepare the release:

```
mvn release:prepare
```

Then perform it:

```
mvn release:perform
```

`release:perform` activates the `central-release` profile, signs the artifacts, and uploads them to Maven Central. Publication is requested automatically after the deployment has been validated. Monitor validation and publication on the [Central Portal deployments page](https://central.sonatype.com/publishing/deployments).

After publication succeeds, use the GitHub UI to create the release notes from the new tag at [the repository tags page](https://github.com/wildfly/prospero-metadata/tags).

## License

* [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)
