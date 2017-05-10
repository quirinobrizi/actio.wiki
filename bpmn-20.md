This section provides an overview of the BPMN 2.0 constructs.

## Service Task
A service task allows to execute business logic. The executed business logic is part of services that are invoked or implemented via Java code.

A Service Task is instructed to executed the required business following one of the approaches described below:

* Providing an implementation JavaDelegate or ActivityBehavior, the fully qualified path is provided using the `actio:class` XML attribute.

```xml
<serviceTask id="myServiceTask" 
    name="My Java Service Task" 
        actio:class="org.my.app.MyJavaDelegate" />
```

* Providing an expression that resolves to a delegation object, the JavaDelegate implementation is provided using the `actio:delegateExpression` XML attribute.

```xml
<serviceTask id="myServiceTask" 
    name="My Java Service Task" 
        actio:delegateExpression="${myDelegateBean}" />
```

* Providing an expression that invokes a specified method on an object, the expression to evaluate is provided using the `actio:expression` attribute.

```xml
<serviceTask id="myServiceTask" 
    name="My Java Service Task" 
        actio:expression="#{printer.printMessage()}" />
```

* Providing an expression that resolves to a value, the expression to evaluate is provided using the `actio:expression` attribute.

```xml
<serviceTask id="myServiceTask" 
    name="My Java Service Task" 
        actio:expression="#{printer.status}" />
```

### Implementation of a JavaDelegate or ActivityBehaviour
In order to be used with `actio:class` or `actio:delegateExpression` XML attribute the provided class need to implement one of `org.activiti.engine.delegate.JavaDelegate` or `org.activiti.engine.impl.pvm.delegate.ActivityBehavior` interface and define the required logic as part of the execute method. 
The main difference between the to is that `org.activiti.engine.impl.pvm.delegate.ActivityBehavior` allows access to a more powerful `org.activiti.engine.impl.pvm.delegate.ActivityExecution`, usage of `org.activiti.engine.impl.pvm.delegate.ActivityBehavior` is advised only for advanced scenarios.

All service task will share the same JavaDelegate or ActivitiBehaviour instance, this require the implementation to be thread-safe.

Service Task allows to dynamically inject values into delegate implementation using method or as a fallback field injection. The value to inject is resolved using one of the following:

* Fixed string values
* Expressions

The type of the field to be injected should always be `org.activiti.engine.delegate.Expression`, this allows for dynamic resolution using the execution context provided to the delegate. Casting to the appropriate type is than left to the implementation.

#### Example

```xml
<serviceTask id="split" 
    name="Split Service Task" 
        actio:class="org.my.app.SplitStringDelegate">
    <extensionElements>
      <actio:field name="input" stringValue="Hello,World" />
  </extensionElements>
</serviceTask>
```

```java
public class SplitStringDelegate implements JavaDelegate {

  private Expression input;

  public void execute(DelegateExecution execution) {
    execution.setVariable("parts", ((String)input.getValue(execution)).split(","));
  }

}
```

The above example shows how a constant value is injected into the input field of the SplitStringDelegate, the `actio:string` XML element is also available.

```xml
<serviceTask id="split" 
    name="Split Service Task" 
        actio:class="org.my.app.SplitStringDelegate">
    <extensionElements>
      <actio:field name="input">
          <actio:string>
              This is the, long string that need to be split
          </actio:string>
      </actio:field>
  </extensionElements>
</serviceTask>
```

Injection fields can also be resolved a runtime using expressions, the expression uses process variables and/or beans defined on Actio context.

```xml
<serviceTask id="split" 
    name="Split Service Task" 
        actio:class="org.my.app.SplitStringDelegate">
    <extensionElements>
      <actio:field name="input" expression="${stringLoader.load()}" />
  </extensionElements>
</serviceTask>
```

Particular care should be taken when using dynamic variable resolution to thread-safety. Relevant cases are:
1. When using `actio:class` attribute, thread safety is guaranteed by the fact that a new instance of the delegate is created anytime a serviceTask is reached.
2. When using the `actio:delegateExpression` attribute, the thread-safety of the delegate instance will depend on how the expression is resolved. If the delegate expression is reused in various tasks and/or process definitions and the expression always returns the same instance, using field injection is not thread-safe.
3. When using the `actio:expression` attribute, using field injection is not possible. Parameters are passed via method calls and these are always thread-safe.

### Service Task Results
For a Service Task using `actio:expression` attribute, the return value of a service execution can be assigned to an already existing or to a new process variable by specifying the process variable name as a literal value for the `actio:resultVariable` attribute of a service task definition. Any existing value for a specific process variable will be overwritten by the result value of the service execution. When not specifying a result variable name, the service execution result value is ignored.

```xml
<serviceTask id="myMethodExpressionServiceTask"
           actio:expression="#{myService.doSomething()}"
           actio:resultVariable="myVar" />
```

In the example above, the result of the service execution (the return value of the doSomething() method invocation on object myService) is set to the process variable named myVar after the service execution completes.
