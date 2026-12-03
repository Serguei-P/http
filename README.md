Simple HTTP client and a simple HTTP server. Easy to use and small.

Demonstrates that if one needs to write an application communicating via HTTP one does not need any large libraries or frameworks.

This only uses what is included in Java JDK. The only external dependency - JUnit (testing only).
Java 21 is used for development, also tested on Java 8.

To include the latest stable version from Maven Repository add the following to your pom.xml:

```xml
<!-- https://mvnrepository.com/artifact/com.github.serguei-p/http -->
<dependency>
    <groupId>com.github.serguei-p</groupId>
    <artifactId>http</artifactId>
    <version>1.0.52</version>
</dependency>
```

