It requires Java and Maven to be installed.

## Step 1. Create a new maven project

A project `reddio-java-sdk-tutorial` will be created by this command:

```bash
mvn archetype:generate -DgroupId=com.example.app \
  -DartifactId=reddio-java-sdk-tutorial \
  -DarchetypeGroupId=com.github.ngeor \
  -DarchetypeArtifactId=archetype-quickstart-jdk8 \
  -DinteractiveMode=false \
  -DarchetypeVersion=2.8.1
```

## Step 2. Add Reddio Java SDK dependency

You can find the latest version of Reddio Java SDK on [maven central repository](https://central.sonatype.dev/artifact/com.reddio/reddio-api/0.0.24/versions).

For example, this tutorial uses `0.0.26` version of Reddio Java SDK.

```xml
<dependency>
    <groupId>com.reddio</groupId>
    <artifactId>reddio-api</artifactId>
    <version>0.0.26</version>
</dependency>
```

**Please note the version of dependencies:** reddio SDK would use web3j 4.9.4, okhtttp 4.9.0, and kotlin-stdlib 1.4.10. Please keep the same version with your library.