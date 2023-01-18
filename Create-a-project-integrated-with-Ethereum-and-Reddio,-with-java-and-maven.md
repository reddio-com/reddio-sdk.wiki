It requires Java and Maven to be installed.

## Step 1. Create a new maven project

A project `reddio-java-sdk-tutorial` will be created by this command:

```bash
mvn archetype:generate -DgroupId=com.example.app -DartifactId=reddio-java-sdk-tutorial -DarchetypeGroupId=com.github.ngeor.archetype-quickstart-jdk8 -DarchetypeArtifactId=archetype-quickstart-jdk8 -DinteractiveMode=false -DarchetypeVersion=2.8.1
```

## Step 2. Add Reddio Java SDK dependency

You can find the latest version of Reddio Java SDK on [maven central repository](https://central.sonatype.dev/artifact/com.reddio/reddio-api/0.0.24/versions).

For example, this tutorial uses `0.0.24` version of Reddio Java SDK.

```xml
<dependency>
    <groupId>com.reddio</groupId>
    <artifactId>reddio-api</artifactId>
    <version>0.0.24</version>
</dependency>
```
