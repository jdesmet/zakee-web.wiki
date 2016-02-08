Choose Jersey as the cleanest, and maybe arguable the most common used
JAX-RS implementation.

Specification:

```xml
    <dependency>
      <groupId>javax.ws.rs</groupId>
      <artifactId>javax.ws.rs-api</artifactId>
      <version>2.0.1</version>
    </dependency>
```

Note that there is a bug or a conflict in the Specification dependencies for Jersey, which basically
doesnt allow me to import it using the `provided` scope. We have to leave it `default` (unspecified), or
`compile`.

Implementation:

```xml
    <dependency>
      <groupId>org.glassfish.jersey.containers</groupId>
      <artifactId>jersey-container-servlet</artifactId>
      <version>2.22.1</version>
    </dependency>
```

This hsould be provided as `compile`, but again I left it as unspecified (`default`). It should work either way, but I let the user take the decission and testing repsonsibility.

Binding:

```xml
    <!-- Required to bind Weld and Jersey -->
    <!-- https://jersey.java.net/documentation/latest/cdi.support.html -->
    <!-- Causes CdI @Inject to work, but Jersey @Context injection to fail -->
    <!--dependency>
      <groupId>org.glassfish.jersey.ext.cdi</groupId>
      <artifactId>jersey-cdi1x</artifactId>
      <version>${jersey.version}</version>
    </dependency-->
```

Note that everything is commented out, and thus disabled. As of current, I could not CDI to 
integrate with Jersey. Enabling would leave the JAX-RS Resource annotations broken.
