### Quickstart

1. Get yourself JDK (1.6+) and Maven3

2. Execute 
```
mvn org.apache.maven.plugins:maven-archetype-plugin:2.4:generate \
  -DarchetypeRepository=http://download.jetbrains.com/teamcity-repository \
  -DarchetypeArtifactId=teamcity-server-plugin \
  -DarchetypeGroupId=org.jetbrains.teamcity.archetypes \
  -DarchetypeVersion=RELEASE -DteamcityVersion=10.0 \
```

 and enter your GroupId (will be used as package prefix), ArtifactId (will be used as the plugin name), Version 

3. In the root pom.xml

    3.1. Check (and update if required) the TeamCity version
    ```xml
  <properties>
      <teamcity-version>10.0</teamcity-version>
  </properties>
    ```
    3.3. Check (and update if required) the TeamCity directory. The plugin can download TeamCity for you, but it will take time.
    ```xml
 <build>
      <plugins>
              <plugin>
                    <groupId>org.jetbrains.teamcity</groupId>
                    <artifactId>teamcity-sdk-maven-plugin</artifactId>
                    <version>0.2</version>
                    <inherited>false</inherited>
                    <configuration>
                        <teamcityDir>/path/to/Teamcity_8.1.4</teamcityDir>
                    </configuration>
              </plugin>
      </plugins>
 </build>
    ```

4. Run
``` mvn package tc-sdk:start ```
5. Now you have the TeamCity server and agent with your plugin running.

   Open the browser and go to [http://localhost:8111](http://localhost:8111)

   Debug ports: **10111** for server and **10112** for agent

**P.S.**
Run ```mvn tc-sdk:stop``` to shut down the server and agent.