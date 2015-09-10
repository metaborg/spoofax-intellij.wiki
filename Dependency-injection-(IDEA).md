The IDEA plugin uses two dependency injection mechanisms:

* _[IntelliJ Plugin extensions](<https://confluence.jetbrains.com/display/IDEADEV/IntelliJ+IDEA+Plugin+Structure#IntelliJIDEAPluginStructure-PluginExtensions>)_ - Used by IntelliJ to find services.
* _[Guice](https://github.com/google/guice/wiki)_ - Used by Metaborg Core to find services.

The implementation tries to use Guice where possible. 

## Bindings
The Guice bindings can be found in the [`SpoofaxIdeaDependencyModule`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/idea/SpoofaxIdeaDependencyModule.java>) class.

The IntelliJ plugin extensions can be found in the [`src/main/resources/META-INF/plugin.xml`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/resources/META-INF/plugin.xml>) file.


## Class instantiated by Guice
A class that's instantiated by Guice has its dependencies marked `private final` and injected through a `private` constructor that's marked `@Inject`. If the class is intended to be used as a singleton class, the class is marked `@Singleton`. Finally, the class is registered in the Guice module.


## Class _not_ instantiated by Guice
Some classes are instantiated through the _IntelliJ plugin system_, so we can't use Guice constructor injection to get our dependencies. In that case, abuse Guice to inject the dependencies through the `IdeaPlugin.injector().injectMembers(this)` method.

> **Note**: Only the `org.metaborg.spoofax.intellij.idea` namespace may contain classes that use the `injectMembers()` method.
