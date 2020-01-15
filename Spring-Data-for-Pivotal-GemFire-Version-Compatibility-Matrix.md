Many people constantly ask...

> "_What version of Pivotal GemFire does _Spring Data for Pivotal GemFire_ depend on, pull in and support?_"

In the past, _Spring Data for Pivotal GemFire_ (SDG) 1.4 & earlier tried to maintain backwards compatibility with multiple, simultaneous Pivotal GemFire versions (e.g. 6.5.x, 6.6.x, 7.x, etc).  However, this quickly became unmanageable as Pivotal GemFire introduced many interface breaking changes, particularly between 6.x and 7.0, again between 7.0 and 8, and even between 8.0 and 8.1.  At last, Pivotal GemFire significantly changed again between GemFire 8.x and 9.0, where Pivotal GemFire was rebased on an open source core with Apache Geode. In 9.0, the package namespace changed from `com.gemstone.gemfire` to `org.apache.geode` and the JGroups membership protocol had to change in order to incorporate a JGroups compatible license with Apache for Apache Geode to graduate as a TLP.  All of this brings with it many challenges.

Therefore, to avoid introducing smelly, complex code (e.g. Reflection) in SDG just to maintain backwards compatibility for several Pivotal GemFire versions simultaneously, SDG now fixes its version of the Pivotal GemFire driver on a single version.  This is consistent with how all SD modules (e.g. SD MongoDB) currently work in the [Spring Data project portfolio](http://projects.spring.io/spring-data/).

Generally, a developer can determine what version of Pivotal GemFire that SDG depends on simply by looking at the [Maven pom.xml](https://github.com/spring-projects/spring-data-gemfire/blob/1.9.3.RELEASE/pom.xml#L18-L27) file in the [source code repository](https://github.com/spring-projects/spring-data-gemfire) for a particular version/release of SDG (e.g. [1.9.3.RELEASE](https://github.com/spring-projects/spring-data-gemfire/blob/1.9.3.RELEASE/pom.xml#L22)).

For convenience, I have listed the _Spring Data for Pivotal GemFire_ to _Pivotal GemFire_ versions supported here...

| Spring Data GemFire | Latest        | SD Release Train | Spring Framework | Pivotal GemFire |
|---------------------|---------------|------------------|------------------|-----------------|
| 1.0.x               | 1.0.1.RELEASE | NA               | 3.0.x.RELEASE    | [6.5.1.4](https://github.com/spring-projects/spring-data-gemfire/blob/1.0.x/pom.xml#L118) |
| 1.1.x               | 1.1.2.RELEASE | NA               | 3.1.x.RELEASE    | [6.6.3](https://github.com/spring-projects/spring-data-gemfire/blob/1.1.x/gradle.properties#L9) |
| 1.2.x               | 1.2.2.RELEASE | NA               | 3.1.x.RELEASE    | [7.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.2.x/gradle.properties#L3) |
| 1.3.x               | 1.3.4.RELEASE | NA               | 3.2.x.RELEASE    | [7.0.1](https://github.com/spring-projects/spring-data-gemfire/blob/1.3.x/gradle.properties#L3) |
| 1.4.x               | 1.4.6.RELEASE | [Dijkstra](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Dijkstra) | 3.2.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.4.x/gradle.properties#L4) |
| 1.5.x               | 1.5.4.RELEASE | [Evans](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Evans) | 4.0.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.5.x/gradle.properties#L4) |
| 1.6.x               | 1.6.2.RELEASE    | [Fowler](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Fowler) | 4.0.x.RELEASE | [8.0.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.6.x/gradle.properties#L3) |
| 1.7.x           | 1.7.6.RELEASE | [Gosling](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Gosling) | 4.1.x.RELEASE | [8.1.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.7.x/gradle.properties#L4) |
| 1.8.x           | 1.8.11.RELEASE | [Hopper](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Hopper) | 4.2.x.RELEASE     | [8.2.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.8.11.RELEASE/pom.xml#L22) |
| 1.9.x           | 1.9.22.RELEASE | [Ingalls](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Ingalls) | 4.3.x.RELEASE     | [8.2.13](https://github.com/spring-projects/spring-data-gemfire/blob/1.9.22.RELEASE/pom.xml#L25) |
| 2.0.x           | 2.0.14.RELEASE | [Kay](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Kay) | 5.0.x.RELEASE     | [9.1.1](https://github.com/spring-projects/spring-data-gemfire/blob/2.0.14.RELEASE/pom.xml#L25) |
| **2.1.x**           | **2.1.15.RELEASE** | [Lovelace](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Lovelace) | 5.1.x.RELEASE     | [9.5.4](https://github.com/spring-projects/spring-data-gemfire/blob/2.1.15.RELEASE/pom.xml#L25) |
| **2.2.x**           | **2.2.4.RELEASE** | [Moore](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Moore) | 5.2.x.RELEASE | [9.8.4](https://github.com/spring-projects/spring-data-gemfire/blob/2.2.4.RELEASE/pom.xml#L25) |
| **2.3.x**           | **2.3.0.BUILD-SNAPSHOT** | [Neumann](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Neumann) | 5.2.x.RELEASE | [9.9.1](https://github.com/spring-projects/spring-data-geode/blob/master/spring-data-gemfire/pom.xml#L22) |


> NOTE: _Spring Data for Pivotal GemFire_ versions in **bold** are still maintained and supported; all other versions have reached their EOL.

> NOTE: _Spring Framework_ versions ending in 'x' (e.g. 4.2.x) indicate that any valid service release (e.g. 4.2.1, 4.2.2, ... 4.2.8) in that release series will work with _Spring Data GemFire_.

> TIP: For more details about _Spring Data_ (SD) Release Trains, see [here](https://github.com/spring-projects/spring-data-commons/wiki) (nav column to the right).

It should also be noted that SDG versions use the following versioning scheme: `major.minor.maint`, where `maint`, or "maintenance", refers to a "Service Release".  Service Releases (SR) only occur after a particular `major.minor` version has reached final GA (e.g. `1.9.0.RELEASE`).  A Service Release consists primarily of minor enhancements and bug fixes for that particular `major.minor` version (e.g. `1.9.8.RELEASE`).

In the beginning, a release series (i.e. a specific `major.minor` version) progresses from 1 or more Milestones (typically only 1) up through several Service Releases: `1.9.0.M1`, `1.9.0.RC1`, `1.9.0.RELEASE`, `1.9.1.RELEASE`, `1.9.2.RELEASE`, ..., `1.9.8.RELEASE`.

Finally, every `major.minor` version also corresponds to a _Spring Data_ (SD) Release Train.  SD Release Trains are named after [famous computer scientists](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=famous%20computer%20scientists).  This is particularly important to know for applications using more than 1 [Spring Data](http://projects.spring.io/spring-data/) module, since it is convenient to import the SD Release Train BOM based on that name.  For example, to import all compatible SD modules for a particular SD Release Train, a developer only need include the following Maven dependency...

```
<dependencyManagement>
  <dependency>
    <groupId>org.springframework.data</groupId>
    <artifactId>spring-data-releasetrain</artifactId>
    <version>Ingalls SR12</version>
    <scope>import</scope>
    <type>pom</type>
  </dependency>
</dependencyManagement>
```

Here is one example of this exact dependency management declaration in _Spring Boot_, version [here](https://github.com/spring-projects/spring-boot/blob/v1.5.8.RELEASE/spring-boot-dependencies/pom.xml#L158), dependency management declaration [here](https://github.com/spring-projects/spring-boot/blob/v1.5.8.RELEASE/spring-boot-dependencies/pom.xml#L2480-L2486), used by _Spring Boot_ `1.5.3.RELEASE`.

Then, it becomes a simple matter to define a SD module dependency...

```
<dependency>
  <groupId>org.springramework.data</groupId>
  <artifactId>spring-data-gemfire</artifactId>
</dependency>
```

No version required.

Thanks!
