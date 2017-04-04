Make sure you read first the basic introduction : [[Writing a detector]].

## Anatomy of an "injection-based" detector

The detector must extends `ConfiguredBasicInjectionDetector` and load sinks from the constructor.

**com.h3xstream.findsecbugs.injection.command.CommandInjectionDetector**
```java
public class CommandInjectionDetector extends ConfiguredBasicInjectionDetector {

    public CommandInjectionDetector(BugReporter bugReporter) {
        super(bugReporter);
        loadConfiguredSinks("command.txt", "COMMAND_INJECTION");
        loadConfiguredSinks("command-scala.txt", "SCALA_COMMAND_INJECTION");
    }
}
```

Each sink file are mapped to bug pattern. For example, `command.txt` is mapped to "COMMAND_INJECTION".

**injection-sinks/command.txt**
```
java/lang/Runtime.exec(Ljava/lang/String;)Ljava/lang/Process;:0
java/lang/Runtime.exec([Ljava/lang/String;)Ljava/lang/Process;:0
java/lang/Runtime.exec(Ljava/lang/String;[Ljava/lang/String;)Ljava/lang/Process;:0,1
java/lang/Runtime.exec([Ljava/lang/String;[Ljava/lang/String;)Ljava/lang/Process;:0,1
java/lang/Runtime.exec(Ljava/lang/String;[Ljava/lang/String;Ljava/io/File;)Ljava/lang/Process;:1,2
java/lang/Runtime.exec([Ljava/lang/String;[Ljava/lang/String;Ljava/io/File;)Ljava/lang/Process;:1,2

java/lang/ProcessBuilder.<init>([Ljava/lang/String;)V:0
java/lang/ProcessBuilder.<init>(Ljava/util/List;)V:0
java/lang/ProcessBuilder.command([Ljava/lang/String;)Ljava/lang/ProcessBuilder;:0
java/lang/ProcessBuilder.command(Ljava/util/List;)Ljava/lang/ProcessBuilder;:0
```

## Sink file format

Sink file format is composed of those info separated by the character `:`
 - Method signature
 - Injectable parameter indexes **in the reverse order** (Order on the stack before the method call)

## Examples

The following examples are based on this method.

```java
                      3             2 & 1           0        <--
public void query(String type, long iteration, String query) {
    [...]
}
```


 1. selecting the parameter `query`
   
   ```
   example/ExampleApi.query(Ljava/lang/String;JLjava/lang/String;):0
   ```
   
 2. Selecting the parameter `type` .. this is a special case because long and double take _two_ slots.
   
   ```
   example/ExampleApi.query(Ljava/lang/String;JLjava/lang/String;):3
   ```
   
 3. Selecting the parameter `type` (3) and `query` (0)
   
   ```
   example/ExampleApi.query(Ljava/lang/String;JLjava/lang/String;):0,3
   ```
   
 4. Selecting the `iteration` parameter
   
   ```
   example/ExampleApi.query(Ljava/lang/String;JLjava/lang/String;):1,2
   ```

# Generator

If you are doing your first contribution or simply want to save some time, their is a generator available.
https://find-sec-bugs.github.io/signature-helper/

It will suggest parameter of the type string to be injectable. Make sure you keep only the methods that you want to target.


# Additional references

Here are additional articles related to the taint analysis in Find Security Bugs.

 - [Taint analysis added to FindBugs | YSofters](http://www.ysofters.com/2015/08/31/taint-analysis-added-to-findbugs/) by David Formanek