## Java
```java
import static com.qmetry.qaf.automation.step.WsStep.*;
```
Call step
```java
  userRequests("get.sample.call");
```
call step with map to provide parameter values in request call
```java
  userRequests("get.sample.call", data);
```
## BDD
   When user requests '${get.sample.call}'