Many people ask...

> "What version of GemFire does _Spring Data GemFire_ depend on or pull in?"

In the past, _Spring Data GemFire_ (SDG) *1.4* & earlier tried to maintain backwards compatibility with multiple, simultaneous _GemFire_ versions (e.g. 6.5.x, 6.6.x, 7.x, etc).  However, this quickly became unmanageable as GemFire introduced many interface breaking changes, particularly between 6.x and 7.0, again between 7.0 and 8, and even between 8.0 and 8.1.

So, to avoid introducing smelly, complex code (e.g. Reflection, etc) in SDG to maintain backwards compatibility between several simultaneous GemFire versions, SDG now fixes it's version of the _GemFire_ driver on a single version.  This is consistent with how all SD modules (e.g. SD MongoDB) currently work in the [Spring Data project portfolio](http://projects.spring.io/spring-data/).

Generally, a person can determine the version of GemFire on which SDG depends simply by looking at the [gradle.properties](https://github.com/spring-projects/spring-data-gemfire/blob/master/gradle.properties#L4) file in the [source repository](https://github.com/spring-projects/spring-data-gemfire) for a particular version of SDG (e.g. [1.7.4.RELEASE](https://github.com/spring-projects/spring-data-gemfire/blob/1.7.4.RELEASE/gradle.properties#L4)).

However, for convenience, I have listed the SDG to _GemFire_ Versions here...

| Spring Data GemFire | Latest        | SD Release Train | Spring Framework | GemFire |
|---------------------|---------------|------------------|------------------|---------|
| 1.0.x               | 1.0.1.RELEASE | NA               | 3.0.x.RELEASE    | [6.5.1.4](https://github.com/spring-projects/spring-data-gemfire/blob/1.0.x/pom.xml#L118) |
| 1.1.x               | 1.1.2.RELEASE | NA               | 3.1.x.RELEASE    | [6.6.3](https://github.com/spring-projects/spring-data-gemfire/blob/1.1.x/gradle.properties#L9) |
| 1.2.x               | 1.2.2.RELEASE | NA               | 3.1.x.RELEASE    | [7.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.2.x/gradle.properties#L3) |
| 1.3.x               | 1.3.4.RELEASE | NA               | 3.2.x.RELEASE    | [7.0.1](https://github.com/spring-projects/spring-data-gemfire/blob/1.3.x/gradle.properties#L3) |
| 1.4.x               | 1.4.6.RELEASE | [Dijkstra](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Dijkstra) | 3.2.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.4.x/gradle.properties#L4) |
| 1.5.x               | 1.5.4.RELEASE | [Evans](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Evans) | 4.0.x.RELEASE    | [7.0.2](https://github.com/spring-projects/spring-data-gemfire/blob/1.5.x/gradle.properties#L4) |
| 1.6.x               | 1.6.2.RELEASE    | [Fowler](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Fowler) | 4.0.x.RELEASE | [8.0.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.6.x/gradle.properties#L3) |
| **1.7.x**           | **1.7.6.RELEASE** | [Gosling](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Gosling) | 4.1.x.RELEASE | [8.1.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.7.x/gradle.properties#L4) |
| **1.8.x**           | **1.8.4.RELEASE** | [Hopper](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Hopper) | 4.2.x.RELEASE     | [8.2.0](https://github.com/spring-projects/spring-data-gemfire/blob/1.8.0.RC1/gradle.properties#L4) |
| **1.9.x**           | **1.9.0.M1** | [Ingalls](https://github.com/spring-projects/spring-data-commons/wiki/Release-Train-Ingalls) | 4.3.x.RELEASE     | [8.2.1](https://github.com/spring-projects/spring-data-gemfire/blob/master/gradle.properties#L5) |

> SDG versions in **bold** are still supported and maintained; all other versions have reached their EOL.

> _Spring Framework_ versions ending in 'x' (e.g. 4.2.x) indicate that any valid service release (e.g. 4.2.1, 4.2.2, ... 4.2.8) in that series will work with SDG.

It should also be noted that the SDG versions use the following pattern: `major.minor.maint` where `maint`, or "maintenance", refers to a "service release".  A "service" release occurs only after a particular version reaches final GA (i.e./e.g. 1.7.0,.RELEASE) and consists primarily of minor enhancements and bug fixes for that particular release line/version (e.g. 1.7.x).  A version through the following milestones (e.g.): 1.7.0.M1, 1.7.0.RC1, 1.7.0.RELEASE, 1.7.1.RELEASE, 1.7.2.RELEASE, ...

Thanks!
