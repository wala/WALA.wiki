An `AnalysisScope` specifies the application and library code to be
analyzed.
[`AnalysisScopeReader.makeJavaBinaryAnalysisScope()`](https://wala.github.io/javadoc/com/ibm/wala/core/util/config/AnalysisScopeReader.html#makeJavaBinaryAnalysisScope-java.lang.String-java.io.File-)
constructs an `AnalysisScope` given a Java classpath String and an
exclusions file (discussed further below). For more control, use the
[`AnalysisScopeReader.readJavaScope()`](https://wala.github.io/javadoc/com/ibm/wala/core/util/config/AnalysisScopeReader.html#readJavaScope-java.lang.String-java.io.File-java.lang.ClassLoader-)
method, whose first parameter is the name of a text _scope file_
specifying the analysis scope. A scope file has lines of the following
format:

    Classloader,Language,Type,Location

For Java, _Classloader_ is one of `Primordial`, `Extension`, or
`Application` (see [[Naming Java Entities]]). `Primordial` is
reserved for the Java standard libraries.  If you want to use the same standard
library as the JVM WALA is running on for analysis, the following two
lines for `Primordial` should do the right thing:

    Primordial,Java,stdlib,none
    Primordial,Java,jarFile,primordial.jar.model

If you would like to analyze some other version of the Java standard library, remove the
`Primordial,Java,stdlib,none` line, and instead add lines of the form
`Primordial,Java,stdlib,/path/to/lib.jar` for each standard library jar file
you would like to analyze (e.g., an `rt.jar` file).  Retain the `Primordial,Java,jarFile,primordial.jar.model`
line so that appropriate library models are used.

`Extension` entries should be used for other libraries used by the
application, while `Application` entries should be used for the
application code itself. Some valid values of _Type_ are:

-   `classFile` for a single `.class` file
-   `binaryDir` for a directory containing class files (with the
    standard package-to-sub-directory correspondence)
-   `jarFile` for a `.jar` file
-   `sourceFile` and `sourceDir` for source files (for use with a Java
    source frontend)

_Location_ should give the appropriate filesystem path. Here's a
full example:
```
Primordial,Java,stdlib,none
Primordial,Java,jarFile,primordial.jar.model
Extension,Java,jarFile,/workspace/myapp/lib/someLib.jar
Application,Java,binaryDir,/workspace/myApp/bin
```