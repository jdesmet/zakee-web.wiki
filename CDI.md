## CDI

The latest specification is CDI 1.2 ([JSR-346](https://jcp.org/aboutJava/communityprocess/mrel/jsr346/index.html)). 
Because the Reference Implementation used is that of Weld, I thought it to be 
convenient to use Weld as well. A quick check in the [Weld Documentation](https://docs.jboss.org/weld/reference/latest/en-US/html/environments.html#_tomcat) confirms 
that there is support for Tomcat 7 and Tomcat 8.

To be able to compile against the specification, we only need to include a dependency for the API.

```xml
<dependency>
  <groupId>javax.enterprise</groupId>
  <artifactId>cdi-api</artifactId>
  <version>1.2</version>
  <scope>provided</scope>
</dependency>
```

Note that these libraries are just compile time libraries, and are supplied using more specific vendor implementations. Because these API’s will not be used at run-time, we supplied the “provided” scope. This will make it only available during compile phase,and will not be deployed as part of the war.

But now because we do not have any server side implementation chosen yet, we still need to somehow include the Weld libraries. These Weld libraries are just the implementation of the dependency container, and are not required for compilation.

```xml
<dependency>
  <!--
    JBoss/Weld Refrence Implementation for
    CDI on a Servlet Container
  -->
  <groupId>org.jboss.weld.servlet</groupId>
  <artifactId>weld-servlet</artifactId>
  <version>2.2.6.Final</version>
  <scope>runtime</scope>
</dependency>
```

Because we do not need it at the compile phase, as we compiled against the more lightweight API, we tag the scope as “runtime”, making it only included as part of the war deployment, but not as a compilation target. If it were a fully Java EE 7 compliant server, we would simply not have included this dependency.
