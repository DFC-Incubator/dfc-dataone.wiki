### technical discussions


Yesterday I added the new parent pom and it now builds with the latest version of DataONE.  I foresaw having a base library with 'plugins' for pid assignment and 'history'. Lisa's walkthru wih the DataONE folks may reveal other plugin needs.

A few other observations

We need to have a concept of immutability. Talking with Jason C, we thought that immutability and PID assignment would be done via AVU, so we propose adding rules to disallow operations on immutable collections.  I think it could be based on a zone, or it could be based on a configured top level directory if it's all on the same grid. 
So some sort of config object would be needed to direct the plugin to the 'DIP' area, and one would publish stuff outside of this plugin.

The history in the current plugin is done via ElasticSearch, based on DataBridge, so you guys could perhaps plug in your own stats keeping, which I think is based on elk?  Otherwise, we'll create a reference implementation that just keeps a database, and we'll have optional policies that can do access tracking, maybe based on the new audit plugin.

So the idea would be that a site could use something like spring xml config to wire in their PID and event and config things.  I know you guys may want to use Clojure, so I want to make sure anything we do is Clojure friendly, if you can give tips.


--------


have you guys ever played with Spring Boot?


https://spring.io/guides/gs/spring-boot/
Getting Started · Building an Application with Spring Boot
spring.io
This guide provides a sampling of how Spring Boot helps you accelerate and facilitate application development. As you read more Spring Getting Started guides, you ...


I am wondering about how we could dockerize this so that it would automatically boot up the connector by mounting plugin jars into the classpath as a volume.


So the container is truly dynamically configurable...just a thought. If an abstract class was in the library for handle and events plugins, can Clojure be used to implement?  Not quite good enough at it to understand how that would work.
