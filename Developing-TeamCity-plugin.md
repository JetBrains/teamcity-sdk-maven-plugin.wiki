# Quickstart

1. Get yourself JDK (1.6+) and Maven3

2. Execute 
```mvn archetype:generate -DarchetypeRepository=http://repository.jetbrains.com/all -DarchetypeArtifactId=teamcity-plugin -DarchetypeGroupId=org.jetbrains.teamcity.archetypes -DarchetypeVersion=8.0```

 and enter your GroupId, ArtifactId, Version

3 In root pom.xml
 3.1
 3.2 Add plugin repository
```xml
  <pluginRepositories>
    <pluginRepository>
        <id>JetBrains</id>
        <url>http://repository.jetbrains.com/all</url>
    </pluginRepository>
  </pluginRepositories>
```
 3.3 Add the plugin itself
```xml
 <build>
      <plugins>
              <plugin>
                    <groupId>org.jetbrains.teamcity</groupId>
                    <artifactId>teamcity-sdk-maven-plugin</artifactId>
                    <version>0.1-SNAPSHOT</version>
                    <inherited>false</inherited>
              </plugin>
      </plugins>
 </build>
```