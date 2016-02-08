With just two files, we can showcase CDI and JSF.

index.xhtml (src/main/webapp)

```xml
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html
  xmlns="http://www.w3.org/1999/xhtml"
  xmlns:h="http://xmlns.jcp.org/jsf/html"
  >
  <h:head>
    <title>Facelet Title</title>
  </h:head>
  <h:body>
    Hello from ${me.name}
  </h:body>
</html>
```

Me.java (src/main/java)

```java
import java.io.Serializable;
import javax.annotation.PostConstruct;
import javax.enterprise.context.RequestScoped;
import javax.inject.Named;
 
@Named
@RequestScoped
public class Me implements Serializable {
  private String name;
 
  public String getName() {
    return name;
  }
 
  public void setName(String name) {
    this.name = name;
  }
 
  @PostConstruct
  public void init() {
    name = "Jo Desmet";
  }
}
```
