### Quickstart

1. Get yourself JDK (1.6+) and Maven3

2. Execute 
```
mvn archetype:generate \
 -DarchetypeRepository=http://repository.jetbrains.com/all \
 -DarchetypeArtifactId=teamcity-plugin \
 -DarchetypeGroupId=org.jetbrains.teamcity.archetypes \
 -DarchetypeVersion=8.1.4
```

 and enter your GroupId (will be used as package prefix), ArtifactId (will be used as plugin name), Version 

3. In root pom.xml

    3.1. Check (and update if required) TeamCity version
    ```xml
  <properties>
      <teamcity-version>8.1.4</teamcity-version>
  </properties>
    ```

    3.2. Add plugin repository
    ```xml
  <pluginRepositories>
    <pluginRepository>
        <id>JetBrains</id>
        <url>http://repository.jetbrains.com/all</url>
    </pluginRepository>
  </pluginRepositories>
    ```

    3.3. Add the plugin itself

    Path to TeamCity is optional. Plugin can download TeamCity for you, but it will take time.
    ```xml
 <build>
      <plugins>
              <plugin>
                    <groupId>org.jetbrains.teamcity</groupId>
                    <artifactId>teamcity-sdk-maven-plugin</artifactId>
                    <version>0.1</version>
                    <inherited>false</inherited>
                    <configuration>
                        <teamcityDir>/path/to/Teamcity_8.1.4</teamcityDir>
                    </configuration>
              </plugin>
      </plugins>
 </build>
    ```

4. Run
``` mvn package teamcity-sdk:start ```
5. Now you have TeamCity server and agent with your plugin running.

   Open browser and go to [http://localhost:8111](http://localhost:8111)

   Debug ports: **10111** for server and **10112** for agent

**P.S.**
Run ```mvn teamcity-sdk:stop``` to shut down server and agent.