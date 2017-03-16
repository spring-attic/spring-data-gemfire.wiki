Many people ask...

> "What version of GemFire does _Spring Data GemFire_ depend on or pull in?"

In the past, _Spring Data GemFire_ (SDG) 1.4 & earlier tried to maintain backwards compatibility with multiple, simultaneous GemFire versions (e.g. 6.5.x, 6.6.x, 7.x, etc).  However, this quickly became unmanageable as GemFire introduced many interface breaking changes, particularly between 6.x and 7.0, again between 7.0 and 8, and even between 8.0 and 8.1.

So, to avoid introducing smelly, complex code (e.g. Reflection) in SDG to maintain backwards compatibility between several simultaneous GemFire versions, SDG now fixes it's version of the GemFire driver on a single version.  This is consistent with how all SD modules (e.g. SD MongoDB) currently work in the [Spring Data project portfolio](http://projects.spring.io/spring-data/).

Generally, a person can determine the version of GemFire on which SDG depends simply by looking at the [gradle.properties](https://github.com/spring-projects/spring-data-gemfire/blob/master/gradle.properties#L5) file in the [source repository](https://github.com/spring-projects/spring-data-gemfire) for a particular version of SDG (e.g. [1.8.4.RELEASE](https://github.com/spring-projects/spring-data-gemfire/blob/1.8.4.RELEASE/gradle.properties#L4)).

However, for convenience, I have listed the SDG to _GemFire_ versions here...

| Spring Data GemFire | Latest        | SD Release Train | Spring Framework | GemFire |
|---------------------|---------------|------------------|------------------|---------|
| 1.0.x               | 1.0.1.RELEASE | NA               | 3.0.x.RELEASE    | [6.5.1.4](https://github.com/spring-projects/spring-data-gemfire/blob/1.0.x/pom.xml#L118) |
| 1.1.x               | 1.1.2.RELEASE | NA               | 3.1.x.RELEASE    | [6.6.3](https://github.com/spring-projects/spring-data-gemfire/blob/1.1.x/gradle.properties#L9) |
| 1.2.x               | 1.2.2.RELEASE | NA               | 3.1.x.RELEASE    | [7.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.2.x/gradle.properties#L3) |
| 1.3.x               | 1.3.4.RELEASE | NA               | 3.2.x.RELEASE    | [7.0.1](https://github.com/spring-projects/spring-data-gemfire/blob/1.3.x/gradle.properties#L3) |
| 1.4.x               | 1.4.6.RELEASE | [Dijkstra](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Dijkstra) | 3.2.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.4.x/gradle.properties#L4) |
| 1.5.x               | 1.5.4.RELEASE | [Evans](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Evans) | 4.0.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.5.x/gradle.properties#L4) |
| 1.6.x               | 1.6.2.RELEASE    | [Fowler](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Fowler) | 4.0.x.RELEASE | [8.0.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.6.x/gradle.properties#L3) |
| 1.7.x           | 1.7.6.RELEASE | [Gosling](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Gosling) | 4.1.x.RELEASE | [8.1.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.7.x/gradle.properties#L4) |
| **1.8.x**           | **1.8.7.RELEASE** | [Hopper](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Hopper) | 4.2.x.RELEASE     | [8.2.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.8.7.RELEASE/gradle.properties#L5) |
| **1.9.x**           | **1.9.1.RELEASE** | [Ingalls](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Ingalls) | 4.3.x.RELEASE     | [8.2.3](https://github.com/spring-projects/spring-data-gemfire/blob/1.9.1.RELEASE/gradle.properties#L5) |
| **2.0.x**           | **2.0.0.M1** | [Kay](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Kay) | 5.0.x.RELEASE     | [9.0.0-beta.1](https://github.com/spring-projects/spring-data-gemfire/blob/2.0.0.M1/gradle.properties#L5) |


> SDG versions in **bold** are still supported and maintained; all other versions have reached their EOL.

> For more details about SD Release Trains, see [here](https://github.com/spring-projects/spring-data-commons/wiki) (nav column to the right).

> _Spring Framework_ versions ending in 'x' (e.g. 4.2.x) indicate that any valid service release (e.g. 4.2.1, 4.2.2, ... 4.2.8) in that series will work with SDG.

It should also be noted that SDG versions use the following pattern: `major.minor.maint` where `maint`, or "maintenance", refers to a "Service Release".  Service Releases (SR) only occur after a particular version reaches final GA (e.g. `1.8.0.RELEASE`).  A SR consists primarily of minor enhancements and bug fixes for that particular release version (e.g. `1.8.1.RELEASE`).  A series of release versions progress from 1 or more milestones (usually only 1) through several Service Releases: `1.7.0.M1`, `1.7.0.RC1`, `1.7.0.RELEASE`, `1.7.1.RELEASE`, `1.7.2.RELEASE`, ..., `1.7.6.RELEASE`.

Finally, every `major.minor` version also corresponds to a `Spring Data` (SD) Release Train.  The SD Release Trains are named after [famous computer scientists](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=famous%20computer%20scientists).  This is particularly important to know for applications that use more than 1 [Spring Data](http://projects.spring.io/spring-data/) module, since it is convenient to import the SD Release Train BOM based on that name.  For example, to import all compatible SD modules for a particular SD Release Train, a developer only need include the following Maven dependency...

```
<dependencyManagement>
  <dependency>
    <groupId>org.springframework.data</groupId>
    <artifactId>spring-data-releasetrain</artifactId>
    <version>Hopper SR4</version>
    <scope>import</scope>
    <type>pom</type>
  </dependency>
</dependencyManagement>
```

Here is an example of this exact dependency management declaration in _Spring Boot_, version [here](https://github.com/spring-projects/spring-boot/blob/v1.4.1.RELEASE/spring-boot-dependencies/pom.xml#L151), dependency management declaration [here](https://github.com/spring-projects/spring-boot/blob/v1.4.1.RELEASE/spring-boot-dependencies/pom.xml#L2165-L2171), used by _Spring Boot_ `1.4.1.RELEASE`.

Then, it becomes a simple matter to define a SD module dependency...

```
<dependency>
  <groupId>org.springramework.data</groupId>
  <artifactId>spring-data-gemfire</artifactId>
</dependency>
```

No version required.

Thanks!
