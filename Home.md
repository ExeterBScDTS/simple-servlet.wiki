# Tutorials

  * http://2min2code.com/articles/java_servlets/overview

  * https://docs.oracle.com/javaee/6/tutorial/doc/bnafe.html

# Notes

To deploy your servlet you will need a Java web server.  The most well known is Tomcat, but this is quite a sophisticated application so for now we will use the much simpler Jetty Servlet Engine. 

Download the Jetty Servlet Engine here https://www.eclipse.org/jetty/

See https://www.eclipse.org/jetty/documentation/current/architecture.html for an overview of the architecture.

See https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html for more information on the Jetty plugin.
 
To run a servlet in Jetty from the command line use

```java -jar jetty-runner.jar application.war```

## Issues

I got an error with the VS Code Jetty extension

```java.lang.IllegalStateException: Config does not exist: file:///C:/Users/ms843/AppData/Local/Programs/Microsoft%20VS%20Code/etc/realm.properties```

Easily resolved by holding CRTL and clicking on the link to open the file then accepting the dialog to create the missing file.
