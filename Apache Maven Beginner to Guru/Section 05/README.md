# Section 05: Maven Basics. ✅

Maven Basics.

# What I Learned.

# Introduction. ✅

- There will be a lot of power points and less practical work at work!  

# Maven Coordinates. ✅

<img 
src="mavenCoordinates.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

<img 
src="mavenCoordinatesPresentation.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. **Maven coordinates** are used to **identify artifact** and can be used to **identify position** in **maven repository**.
    - When we build **JAR** or **WAR** its **organized** into repository using the **maven coordinates**!
2. `artifactId` We want some **unique descriptor** for **artifact**!
3.  `groupId` and `version` **can be** inherited from **parent POM**!
    - **Most of the time**, there will be **version** inherited!

<img 
src="mavenVersion.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. First number, will be **major version**!
2. Second number, will be **minor version**!
3. Most of the time there will be `major.minor.inceremntal` → `3.2.1`!

<img 
src="snapshotVersioning.JPG" 
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. `SNAPSHOT` tells this is **development version**.
    - It tells that, **maven** should be checking **newer versions** as configured(**once per day**).

# Maven Repositories. ✅

<img 
src="mavenRepositories.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. These **repositories** are for the **artifacts**, where they are stored!
2. There are different types:
    - **Local** – Repository on **local file system** – `<user home>/.m2/`
    - **Central** – **Public repository** hosted by Maven community, where the public ones are stored – `https://repo1.maven.org/maven2`
        - This one of the main place where artifacts are stored for **Maven** and **Java**. 
    - **Remote** – Other locations which can be public or private.
        - Big companies have this "other place to look", called **remote**.
            - Example. **JBoss**, **Oracle**, **Atlassian**, **Google Android**.
        - Private – hosted by companies for internal artifacts.
3. These **Remote** and **Private** can be used inside company, for sharing internal artifacts inside company.

<img 
src="mavenRepositoriesDiagram.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Artifacts are checked inside first `.m2`.
2. Then inside the `central` or if as per configuration.

> **RELEASE artifacts** in Maven are cached in the local repository `(~/.m2)` once, and never downloaded again, unless manually deleted.

> **SNAPSHOT artifacts**
Maven checks **remote repositories** for **newer versions** of snapshots, even if one already exists in your local `.m2`.
They are **not** cached permanently like releases

<img 
src="lsTheRepository.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. We can see that **artifact** has different versions, in the local repository.

<img 
src="differentFilesOfTheRepositoryRelease.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. At **local repository**. There is not only `POM` and `.jar` file inside included dependency. **Most** often, there is only `POM` and `.jar`.
    - That dependency can have dependencies, that's why it has **POM**.

- In **POM**:
  ```Xml
          <dependency>
              <!-- https://mvnrepository.com/artifact/org.apache.commons/commons-lang3 -->
                  <groupId>org.apache.commons</groupId>
                  <artifactId>commons-lang3</artifactId>
                  <version>3.8.1</version>
          </dependency>
  ```

<img 
src="depenciesPackagesPlayingOut.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. You can see **Maven coordinates** playing out, **as defined**!

- You can see, that there is much more **files** in the **central repository** for given dependency `https://repo1.maven.org/maven2/org/apache/commons/commons-lang3/3.8/`.
    - This also uses the **Maven coordinates** for navigating!

# Maven Wagon. ✅

<img 
src="MavenWagon.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. **Maven Wagon** is for uploading and downloading **artifacts** from maven repository.

- These are not been problem lately!
    - Network engineer usually have taken care of this. In practice just use **Maven Wagon**.

<img 
src="mavenWagonProviders.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

<img 
src="mavenWagonDiagram.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. **Maven** team has implemented **common API** to communicate.
    - Maven has a lot of tool implemented already.
        - Such as, if one needs proxy, this can be found already inside **Maven**.

# Maven Project Object Model. ✅

<img 
src="mavenPom.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. **POM** is standing for the **P**roject **O**bject **M**odel.
    - POM is used to describe build process!

2. The `maven-4.0.0.xsd` **schema** defines what can be inside **POM**.
    - This is **pretty** huge file!
3. In **spring** projects, some are inheriting from the parent project.

- **Effective POM** is the **POM** that gets used when there is compilation.
    - In **IntelliJ** its, when click the `show effective POM`. 
    - In **Maven** this can be called with: `mvn help:effective-pom`.

# Maven Dependencies. ✅

<img 
src="mavenDependencies.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. **Transitive Dependency** is called, if you have dependency and that dependency has dependency!
2. **Maven Management** feature of **Maven**, allows authors to specify certain of dependency to use!

<img 
src="mavenDependencies2.JPG"  
alt="Apache maven: beginner to guru course!" 
width="400"
/>

1. When there is multiple version of same **dependency**, which one gets applied?
    - In Maven terms: `Nearest Defination` in dependency tree is used!

2. We can **Exclude Dependencies**!
3. We can make **Optional Dependencies**, for example if we use build multiple **JAR** files. Furthermore, we can optionally exclude this from the other **JAR**.

> In **Java** and **Maven context**, there is **Three** main class paths.
>
> **Run Class Path**:
> Tells Java Virtual Machine (JVM) where to find your **compiled classes** and **libraries**.
>
> **Compile Class Path**:
> Tells where to find **compiled classes** and **libraries** for the **Java compiler**!
>
> **Test Class Path**:
> For the test runners. This is for **compile** and **run tests**.

<img 
src="dependencyScope.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. These **keywords** define the **scopes** for the **dependencies**!
2. **Compile** is the default scope. This projected into to the inherited **dependencies**!
3. **Provided** is expecting to provide dependencies, by the **JDK** or the **container** at runtime!
4. **Runtime** the dependency is **not needed at compile** time, but in the **Runtime**. For example:
> JDBC Drivers, logging backends, or other libraries that are only called > via reflection or injected at **runtime**.
5. **Test** makes only available in **Test Classpath**.
    - One **common mistake**, is that the is being omitted from the test decencies. This will be **prograded** into the child dependencies, which is not wanted.
> **Test Dependencies**. Be included in the test classpath (for compiling 
and running tests).
6. **System** is similar to the **Provided**, but `.jar` is added to the system **explicitly** (**file path**).

> [!WARNING]
> **Scope** is mostly discouraged. It's inflexible, doesn't work well across teams or CI environments, and has better alternatives.

7. **Import** Used to import **version number management** inside `<dependencyManagement>`.
    - It lets you import a **BOM** (Bill of Materials), which is a Maven feature that **manages dependency versions** in one place.
    - It does **not add** any actual dependencies to your project — it only brings in version information and centralizes dependency management.

<img 
src="dependencyPlugIn.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

- **Dependency Plugins**.

1. **Shows** dependency tree. **Command:** `mvn dependency:tree`. This will be useful when **resolving conflict**! You can see the versions and where it's coming from. Example of the output:
  ```Xml
  [INFO] com.example:my-app:jar:1.0
  [INFO] +- org.springframework:spring-context:jar:5.3.27:compile
  [INFO] |  +- org.springframework:spring-core:jar:5.3.27:compile
  [INFO] |  \- org.springframework:spring-beans:jar:5.3.27:compile
  [INFO] +- junit:junit:jar:4.13.2:test
  [INFO] \- com.fasterxml.jackson.core:jackson-databind:jar:2.15.2:compile
  ```
2. **Preloads** all projects decencies **into the local** repository. **Command:** `mvn dependency:go-offline`.
    - Useful for the **CircleCI** build to cache your dependencies. 
3. **Clears** the artifacts form local repository. **Command:** `mvn dependency:purge-local-repository`.
    - Useful if there are some dependencies **corrupted**.
4. **Source file** are being downloaded. This especially the case, when **open-source** project are published into **maven central**.  **Command:** `mvn dependency:sources`.

<img 
src="usingTheDependencyTree.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. The **project**.
2. The **coordinates**.
3. The **version**.
4. The **scope**.

# Maven Standard Directory Layout. ✅

- In **beginning** there was **no** common `Java standard directory layout`!
    - Apache maven set the standard as **defacto**.
    
<img 
src="standardLayout.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. `Main` for the for files. 
2. `Test` for test related things.
3. Under `Main` is **usually** categorized with **Language**.

- You can check the latest standard from here: [Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html).

- If you **need** to override the standard layout, you **should** ask why? 

# Maven Build Lifecycles. ✅

<img 
src="mavenLifeSycles.JPG" 
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Mavens building block is **build lifecycle**.
2. **Lifecycle** is pre-defined group of the **steps** called **phases**.
3. These **phases** can bound to one or more **plugin goals**!
4. Work is done by **Maven plugins**!

<img 
src="mavenBuildSycles.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Maven has **three** pre-defined **lifecycles**.
    - **Clean build cycle** will clean the artifacts. By **default**, will be defined by the plugins.
    - **Default build life cycle** does build and deployment of the project.
    - Bindings are defined by the packaging type in **POM**.
        - This will change `.jar`, `.war` depending on the packaging type.

<img 
src="siteBuildCycle.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. It creates **website** for your project!
    - Not so used!

<img 
src="cleanLifecycle.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. **Clean Lifecycle has three Phases**, these are:
    - Phase: pre-clean ❌
    - Phase: clean ✅ (Plugin Binding)
    - Phase: post-clean ❌
2. These are not configured as **default**. So there no **Plugin Binding** by default!
3. **Clean** has Plugin Bindings to **Plugin Goal: clean** goal.

<img 
src="defaultLifeCycle.JPG"  
alt="Apache maven: beginner to guru course!" width="600"
/>

1. `Validate`, we have project, we have project. Different steps to **check projects sanity**.
2. `Compile` Compiles source code for us.
3. `Test` Tests compiled source code.
4. `Package` Takes compiled code and makes them into package, which was defined in **POM**. 
5. `Verify` Runs integrations tests.
6. `Install` Install to local Maven Repository.
7. `Deploy` Deploy to shared Maven Repository.

<img 
src="allPhases.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. All different phases available.
    - We can hook into these!
        - When the project complexity grows, this grows also!

<img 
src="defaultLifeCycleJarPackaging.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Default Lifecycle for the **JAR** Packaging.

<img 
src="siteBuildLifeSycle.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Notice, **Phase:** Pre-site, does not have **Plugin goals**.

# Maven Wrapper. ✅

- There are many ways to ship the **maven**.
    - Good habit is to **ship** Maven with your project.
        - This is done with **Maven wrapper**.
            - Using of wrapper, that you need Maven to be installed on the specific machine!

- Running the maven wrapper goal `mvn -N io.takari:maven:wrapper`.
    - Generate Maven Wrapper.

<img 
src="differenceBetweenMavenVersions.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. You can see the **difference**, between maven version. There is specific to computer installation and the wrapper made one.

- The file tells the **Maven versions**. From the wrapper file `maven-wrapper.properties`.
  ```
  distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.6.3/apache-maven-3.6.3-bin.zip
  wrapperUrl=https://repo.maven.apache.org/maven2/io/takari/maven-wrapper/0.5.6/maven-wrapper-0.5.6.jar
  ```

- We can make the wrapper with specific maven version for the wrapper. `mvn -N io.takari:maven:wrapper -Dmaven=3.6.0`.

- The file tells the after specifying version. From the wrapper file `maven-wrapper.properties`.

```
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.6.0/apache-maven-3.6.0-bin.zip
wrapperUrl=https://repo.maven.apache.org/maven2/io/takari/maven-wrapper/0.5.6/maven-wrapper-0.5.6.jar
```

- We **verify** this from the command line.

<img 
src="versionAfterDownGradingTheWrapperVersion.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. The specified version is there from the **wrapper**. `3.6.0`.

# Maven Archetypes. ✅

<img 
src="mavenArhetypes.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. **Maven Archetypes** define project templates.
2. Some archetypes are getting **old!** Example **J2EE** is rather **old**. This is retired decade ago!
3. **Apache Maven** provides multiple different standard archetypes for starting up the project! 


- Here you can see different examples of **Maven Archetypes** [Archetypes examples](https://maven.apache.org/archetypes/index.html).

- We are interested in the simple case: `maven-archetype-simple` An archetype to generate a simple Maven project.
    - Simple [case](https://maven.apache.org/archetypes/maven-archetype-simple/).

<img 
src="SimpleGenerateArchetype.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

1. Name of the **plugin**.
2. Name of the **plugin goal**.

- We can generate our project structure. 
  ```Bash
  mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-simple -DarchetypeVersion=1.5
  ```

<img 
src="executingTheGenerateCommand.JPG"  
alt="Apache maven: beginner to guru course!" 
width="600"
/>

- Generated **POM** from the `archetype:generate`:
  ````Xml
  <?xml version="1.0" encoding="UTF-8"?>

  <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>guru.springframework</groupId>
    <artifactId>example-project</artifactId>
    <version>1.0-SNAPSHOT</version>

    <name>example-project</name>
    <description>A simple example-project.</description>
    <!-- FIXME change it to the project's website -->
    <url>http://www.example.com</url>

    <properties>
      <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
      <maven.compiler.source>8</maven.compiler.source>
      <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
      <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>3.8.1</version>
      </dependency>
    </dependencies>

    <build>
      <pluginManagement><!-- lock down plugins versions to avoid using Maven defaults (may be moved to parent pom) -->
        <plugins>
          <plugin>
            <artifactId>maven-clean-plugin</artifactId>
            <version>3.4.0</version>
          </plugin>
          <plugin>
            <artifactId>maven-site-plugin</artifactId>
            <version>3.12.1</version>
          </plugin>
          <plugin>
            <artifactId>maven-project-info-reports-plugin</artifactId>
            <version>3.6.1</version>
          </plugin>
          <!-- see http://maven.apache.org/ref/current/maven-core/default-bindings.html#Plugin_bindings_for_jar_packaging -->
          <plugin>
            <artifactId>maven-resources-plugin</artifactId>
            <version>3.3.1</version>
          </plugin>
          <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.13.0</version>
          </plugin>
          <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.3.0</version>
          </plugin>
          <plugin>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.4.2</version>
          </plugin>
          <plugin>
            <artifactId>maven-install-plugin</artifactId>
            <version>3.1.2</version>
          </plugin>
          <plugin>
            <artifactId>maven-deploy-plugin</artifactId>
            <version>3.1.2</version>
          </plugin>
        </plugins>
      </pluginManagement>
    </build>

    <reporting>
      <plugins>
        <plugin>
          <artifactId>maven-project-info-reports-plugin</artifactId>
        </plugin>
      </plugins>
    </reporting>
  </project>
  ````

- Different **Artifacts** has different **Templates**.
    - This is useful for example **Apache Camel**.

# Conclusion. ✅

- Check. ✅