# How "injection-based" detectors work

The "injection-based" detectors work by "[taint analysis](https://en.wikipedia.org/wiki/Taint_checking)", that is:

1. The system has a configurable list of inputs which it considers to produce "tainted" data. In this context, tainted means that it is untrusted, that an attacker might be able to control or influence the value. Tainted inputs include things like query-string parameters to web applications.

2. Any code which uses "tainted" input is considered to produce "tainted" output (except "safe encoders", see point 4 below), and the taint analysis follows this flow through the code.

3. Value coming from unknown API (call to external method or read from field) are considered "unknown". It will trigger in most case the same behavior as tainted value except that the priority will be lower (medium instead of high). Vulnerability is likely to be exploitable but we are not 100% sure.

4. The system has a configurable list of "sinks" which should not be allowed to receive any tainted data. This includes things like SQL queries or O/S commands (ie: `Runtime.exec(..)`). The theory is that if an attacker has a route to pass tainted data to a critical command like `exec`, that they can use that to do bad things to you.

5. The system has a configurable list of "safe encoder" functions which it considers to produce safe output when given tainted input. This includes things like `UrlEncoder.encode()` and other escape mechanisms. This is only an approximation: the taint analysis framework cannot easily check that you are using the escaping mechanism correctly.

## How to fix warnings from "injection-based" detector

The easiest fix is to escape the data. This will fix the bug, and should remove the warning as the data will no longer be tainted. Which escaping mechanism is applicable will vary according to the detector (see below).

Here is an example (from [the HttpParameterPollution detector's test](https://github.com/find-sec-bugs/find-sec-bugs/blob/e72c9a2fde79526be4cd0fa91f65e67b47d93940/plugin/src/test/java/testcode/HttpParameterPollution.java#L13)):

    public void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        String item = request.getParameter("item"); // "item" is considered Tainted here
          
        HttpGet httpget2 = new HttpGet("http://host.com?param=" + item); //BAD, "HttpGet" is a "sink"
    }

You can fix it using `URLEncoder`:

    public void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        String item = request.getParameter("item"); // "item" is considered Tainted here
          
        HttpGet httpget2 = new HttpGet("http://host.com?param=" + URLEncoder.encode(item)); //OK
    }

## How "injection-based" detectors are configured

(This config can be overridden using a system parameter, see ["Custom Signatures"](https://github.com/find-sec-bugs/find-sec-bugs/wiki/Custom-signatures), but none of the built-in injection detectors use this.)

### Tainted inputs:

All detectors share this config, from the files in [`src/main/resources/taint-config/`](https://github.com/find-sec-bugs/find-sec-bugs/tree/master/plugin/src/main/resources/taint-config).

For example, query string parameters are marked tainted with a line in "`java-ee.txt`":

    javax/servlet/ServletRequest.getParameter(Ljava/lang/String;)Ljava/lang/String;:TAINTED

### Sinks which must not receive tainted input:

Each detector has a separate list of which "sinks" will trigger its warning.
These are configured in files in the [`src/main/resources/injection-sinks`](https://github.com/find-sec-bugs/find-sec-bugs/tree/master/plugin/src/main/resources/injection-sinks) directory.

The sink files used by each detector are configured in its source code, but usually match the name of the detector, for example the `HttpParameterPollutionDetector` uses [`http-parameter-pollution.txt`](https://github.com/find-sec-bugs/find-sec-bugs/blob/master/plugin/src/main/resources/injection-sinks/http-parameter-pollution.txt), as you can see from [its source code](https://github.com/find-sec-bugs/find-sec-bugs/blob/98c23b6a6c6f29dc5c05ff205c7032151df76b47/plugin/src/main/java/com/h3xstream/findsecbugs/injection/http/HttpParameterPollutionDetector.java#L29).

### Safe encoder functions which can remove taint:

The sanitization functions known to the system are configured in the files in [`src/main/resources/safe-encoders/`](https://github.com/find-sec-bugs/find-sec-bugs/tree/master/plugin/src/main/resources/safe-encoders).

Each function is marked as adding or removing one or more "Tags" to the value. For example, [here is `URLEncoder.encode` in "`other.txt`"](https://github.com/find-sec-bugs/find-sec-bugs/blob/master/plugin/src/main/resources/safe-encoders/other.txt#L1):

    java/net/URLEncoder.encode(Ljava/lang/String;)Ljava/lang/String;:0|+URL_ENCODED,+XSS_SAFE

Each injection-based detector has a list of which Tags it requires to be added to tainted input before it is safe to use in a sink function. For example, the `HttpParameterPollutionDetector` requires the `URL_ENCODED` or `HTTP_POLLUTION_SAFE` tag, as you can see [in its source code](https://github.com/find-sec-bugs/find-sec-bugs/blob/98c23b6a6c6f29dc5c05ff205c7032151df76b47/plugin/src/main/java/com/h3xstream/findsecbugs/injection/http/HttpParameterPollutionDetector.java#L34).

# Writing an "injection-based" detector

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