The JPS plugin uses two dependency injection mechanisms:

* _[Service Loader](https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html)_ - Used by JPS to find services.
* _[Guice](https://github.com/google/guice/wiki)_ - Used by Metaborg Core to find services.

The implementation tries to use Guice where possible. 

## Bindings
The Guice bindings can be found in the [`SpoofaxJpsDependencyModule`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/jps/SpoofaxJpsDependencyModule.java>) class.

The Service Loader bindings can be found in the [`src/main/resources/META-INF/services`](<https://github.com/metaborg/spoofax-intellij/tree/develop/src/main/resources/META-INF/services>) folder of the module.


## Class instantiated by Guice
A class that's instantiated by Guice has its dependencies marked `private final` and injected through a `private` constructor that's marked `@Inject`. If the class is intended to be used as a singleton class, the class is marked `@Singleton`. Finally, the class is registered in the Guice module.



## Class _not_ instantiated by Guice
Some classes are instantiated through the _service loader_, so we can't use Guice constructor injection to get our dependencies. In that case, abuse Guice to inject the dependencies through the `JpsPlugin.injector().injectMembers(this)` method.

> **Note**: Only the `org.metaborg.spoofax.intellij.jps` namespace may contain classes that use the `injectMembers()` method.
