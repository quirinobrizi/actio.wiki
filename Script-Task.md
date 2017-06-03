A script task allows to execute a script defined for the activity. The script format can be specified using the `scriptFormat` attribute, the script to execute can be provided using one of the following methods:

* Providing the script as part of the BPMN, i.e.
```xml
<scriptTask id="theScriptTask" name="Execute script" scriptFormat="groovy">
  <script>
    sum = 0
    for ( i in inputArray ) {
      sum += i
    }
  </script>
</scriptTask>

<scriptTask scriptFormat="groovy">
  <script>${sourceCode}</script>
</scriptTask>
```

* Providing the script as a external resource, i.e.
```xml
<scriptTask scriptFormat="groovy" actio:resource="http://myhost/myscript.groovy?authType=Basic&authToken=Xdf1256OO=="/>
```
On the above example the script is downloaded from the specified host using the provided authorization type and token. The authorization information are provided using the standard HTTP Authorization header.

### Variables
All process variables that are accessible through the execution that arrives in the Script Task can be used within the script. In the example below, the script variable inputArray is in fact a process variable (an array of integers).

```xml
<script>
    sum = 0
    for ( i in inputArray ) {
      sum += i
    }
</script>
```
It’s also possible to set process variables in a script. Variables can be set by using the setVariable(...) methods provided by the VariableScope interface:

```xml
<script>
    sum = 0
    for ( i in inputArray ) {
      sum += i
    }
    execution.setVariable("sum", sum);
</script>
```
### Script Result
The return value of a Script Task can be assigned to a previously existing or to a new process variable by specifying the process variable name as a literal value for the camunda:resultVariable attribute of a Script Task definition. Any existing value for a specific process variable will be overwritten by the result value of the script execution. When a result variable name is not specified, the script result value gets ignored.

```xml
<scriptTask id="theScriptTask" name="Execute script" scriptFormat="juel" camunda:resultVariable="myVar">
  <script>#{echo}</script>
</scriptTask>
```
In the above example, the result of the script execution (the value of the resolved expression #{echo}) is set to the process variable named myVar after the script completes.
  