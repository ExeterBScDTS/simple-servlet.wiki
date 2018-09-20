To deploy your servlet you will need a Java web server.  The most well known is Tomcat, but this is quite a sophisticated application so for now we will use the much simpler Jetty Servlet Engine. 

Download the Jetty Servlet Engine here https://www.eclipse.org/jetty/

See https://www.eclipse.org/jetty/documentation/current/architecture.html for an overview of the architecture.

Or for quick testing add the plugin to your ```pom.xml```

```<build>
    <plugins>
        <plugin>
            <groupId>org.eclipse.jetty</groupId>
            <artifactId>jetty-maven-plugin</artifactId>
            <version>9.4.12-SNAPSHOT</version>
        </plugin>
    </plugins>
</build>```

See https://www.eclipse.org/jetty/documentation/9.4.x/jetty-maven-plugin.html for more information.
 

