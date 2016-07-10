As of writing Tomcat 8 is out, and includes support for the Servlet API 3.1 
Specification ([JSR-340](https://jcp.org/aboutJava/communityprocess/final/jsr340/)). 
This is what I am going to employ as my servlet container. I could have chosen 
Jetty as well.

# Included Specifications

Base Tomcat basically is just a Servlet Container with support for Servlets and 
JSP. No included JEE Features like CDI, JSF. 

To understand what comes shipped with the base Tomcat installation, you can use
following table:

| JEE Spec | Tomcat 7.0.x | Tomcat 8.0.x | Tomcat 9.0.x |
|----------------|---------------|---------------|-----|
|Servlet | 3.0 ([JSR315](http://www.jcp.org/en/jsr/summary?id=315)) | 3.1 ([JSR340](http://www.jcp.org/en/jsr/detail?id=340))| 4.0 |
|JSP | 2.2 ([JSR245](http://www.jcp.org/en/jsr/summary?id=245)) | 2.3 | 2.4? |
|EL (Expression Language) | 2.2 ([JSR245](http://www.jcp.org/en/jsr/summary?id=245)) | 3.0 ([JSR341](http://www.jcp.org/en/jsr/summary?id=341)) | 3.1 ? |
|WebSocket | 1.1 ([JSR356](http://www.jcp.org/en/jsr/summary?id=356)) | 1.1 ([JSR346](http://www.jcp.org/en/jsr/summary?id=356)) | 1.2 ? |
|Common Annotations | 1.1 (jsr250-api) | 1.2 (annotation-api) |

More information can be found on

* [Tomcat Specifications](http://wiki.apache.org/tomcat/Specifications)
* [Tomcat Versions](http://wiki.apache.org/tomcat/TomcatVersions)
* [Maven Dependencies for JEE Specification](http://mvnrepository.com/open-source/java-specs)

As this sits on top Git, I will not attempt to create different setups depending on the Tomcat
version. You want an earlier version, we can go about using Git to pull and rebuild, but this document
as of current writing, will focus exclusively on Tomcat 8.

Below shows the Maven dependency you can use to be able to compile your code. We note 
that the actual implementation libraries come shipped with Tomcat, so we will tag this 
dependency with a “provided” scope. This will make sure that the libraries will not 
be packaged as part of the war, and allow us to use the server-side libraries.

```xml
<!-- do NOT use this -->
<dependency>
  <groupId>javax</groupId>
  <artifactId>javaee-web-api</artifactId>
  <version>7.0</version>
  <scope>provided</scope>
</dependency>
```

Note however that with this javaee-web-api inclusion, we included probably too much. 
To avoid errors after deploying, you might narrow down the compile time libraries a 
little better for the libraries that will be available server side. This is what follows.

# Tomcat 8.5.3 and NetBeans

Since Tomcat 8.5.3 is out, there is a known integration problem with NetBeans.

To solve, the `server.xml` will have to be modified by including in the Connector element for HTTP/1.1 the following attribute: `server=Apache-Coyote/1.1`. Below an example:

```xml
<Connector
  connectionTimeout="20000"
  port="8080"
  protocol="HTTP/1.1"
  redirectPort="8443"
  server="Apache-Coyote/1.1"
/>
```

To learn more about this issue, you can refer to [a posting made on StackOverflow](http://stackoverflow.com/a/38277506/744133).