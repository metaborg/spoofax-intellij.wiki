The **IDEA plugin** provides the editor functionality (e.g. syntax highlighting), dialogs and wizards (e.g. New Project dialog) using the IntelliJ IDEA OpenAPI.


## Initialization
When the plugin is loaded, a singleton instance of the [`IdeaPlugin`](<https://github.com/metaborg/spoofax-intellij/blob/develop/src/main/java/org/metaborg/spoofax/intellij/idea/IdeaPlugin.java>) application component is created by IntelliJ. This loads the Guice dependency injector.


## See also

* [[Dependency injection|Dependency injection (IDEA)]]