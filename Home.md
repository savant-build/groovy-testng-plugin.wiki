The Groovy TestNG plugins allows you to execute TestNG tests in a Groovy project.

**LATEST VERSION: 0.1.2**


# Loading the Plugin

Here is how you load this plugin:

```groovy
groovyTestNG = loadPlugin(id: "org.savantbuild.plugin:groovy-testng:0.1.2")
```


# Settings

The Groovy TestNG plugin requires a couple of configuration settings including the Groovy version and the Java version to execute the tests with. The settings for the plugin are configured via the **GroovyTestNGSettings** class. The **GroovyTestNGPlugin** class has a field named **settings** that is the main instance of this class. Here is an example of configuring the plugin:

```groovy
groovyTestNG.settings.groovyVersion = "2.2"
groovyTestNG.settings.javaVersion = "1.7"
```

These two properties specify the versions to use, but you must also configure the location of these GDK and JDK on your computer. These locations are configure in two configuration files in your home directory. These files are:

* ~/.savant/plugins/org.savantbuild.plugin.java.properties
* ~/.savant/plugins/org.savantbuild.plugin.groovy.properties

The first file is used to define the location of the JDKs on your computer. Here's an example of the **~/.savant/plugins/org.savantbuild.plugin.java.properties** file for a Mac:

```
1.6=/Library/Java/JavaVirtualMachines/1.6.0_65-b14-462.jdk/Contents/Home
1.7=/Library/Java/JavaVirtualMachines/jdk1.7.0_10.jdk/Contents/Home
1.8=/Library/Java/JavaVirtualMachines/jdk1.8.0.jdk/Contents/Home
```

Here's an example of the **~/.savant/plugins/org.savantbuild.plugin.groovy.properties** file for a Mac:

```
2.1=/Library/Groovy/Versions/2.1/Home
2.2=/Library/Groovy/Versions/2.2/Home
```

This class has additional fields that allow you to configure the command-line arguments passed to the Java when it is run, the verbosity of the TestNG output, and the location of the test reports. You can refer to the JavaDoc for that class for more information.


# Executing Tests

This plugin provides a single method to run the tests. Here is an example of calling this method:

```groovy
groovyTestNG.test()
```