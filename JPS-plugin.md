The **JPS plugin** provides the external build functionality using the JetBrains Project System (JPS).


## Initialization
When the plugin is loaded, the static members of the [`JpsPlugin`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/jps/JpsPlugin.java>) class are initialized. This loads the Guice dependency injector.


## Deserialization
The JPS plugin has an internal representation of the project, its modules, files, settings, facets, SDK, and so on, in the [`JpsModel`](<https://github.com/JetBrains/intellij-community/blob/a5cd6ac6102731ea9b557dcc1c684340f7d8432a/jps/model-api/src/org/jetbrains/jps/model/JpsModel.java>) class.

When the JPS plugin is run, IntelliJ creates a JPS model that reflects the IntelliJ project structure. However, IntelliJ has no knowledge of any special extensions and settings that we have applied to the IntelliJ project. We need to update the JPS model with our own information where needed. This is done through the deserializers returned from the [`JpsSpoofaxModelSerializerExtension`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/jps/JpsSpoofaxModelSerializerExtension.java>) class. They deserialize the information serialized by the IntelliJ plugin classes that implement [`PersistentStateComponent<T>`](<https://github.com/JetBrains/intellij-community/blob/a5cd6ac6102731ea9b557dcc1c684340f7d8432a/platform/core-api/src/com/intellij/openapi/components/PersistentStateComponent.java>) class.


## Gathering build targets
A _build target_ is a single compilation unit. JPS now gathers all build targets that can apply to the model, and orders them according to their dependencies.

The [`BuilderService`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/jps/SpoofaxBuilderService.java>) advertises which build target _types_ we have implemented. Each [`BuildTargetType<T>`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/SpoofaxTargetType.java>) implementation then decides which build targets we have. Usually every module that we can compile gets its own [`BuildTarget<T>`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/SpoofaxTarget.java>), as it's its own compilation unit.


## Building

Our `BuilderService` also advertised which _target builders_ we have. Every [`TargetBuilder<T, U>`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/jps/SpoofaxBuilder.java>) has a `build()` method that's executed for every appropriate build target.


## See also

* [[Dependency injection|Dependency injection (JPS)]]