The JPS plugin uses two dependency injection mechanisms:

* _[Service Loader](https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html)_ - Used by JPS to find services.
* _[Guice](https://github.com/google/guice/wiki)_ - Used by Metaborg Core to find services.

The implementation tries to use Guice where possible. 

## Bindings
The Guice bindings can be found in the `SpoofaxJpsDependencyModule` class.

The Service Loader bindings can be found in the `src/main/resources/META-INF/services` folder of the module.


## Class instantiated by Guice
A class that's instantiated by Guice has its dependencies marked `private final` and injected through a `private` constructor that's marked `@Inject`. If the class is intended to be used as a singleton class, the class is marked `@Singleton`. Finally, the class is registered in the Guice module.

> Here's an example singleton class:
> ```
> @Singleton
> public final class MySingleton {
>     private final SomeObject someObject;
>     private final SomeDependency someDependency;
> 
>     @Inject
>     private MySingleton(SomeObject someObject, SomeDependency someDependency) {
>         this.someObject = someObject;
>         this.someDependency = someDependency;
>     }
> }
> ```
> 
> And to register it (in the dependency module class):
> 
> ```
> bind(MySingleton .class).in(Singleton.class);
> ```


## Class _not_ instantiated by Guice
Some classes are instantiated through the _service loader_, so we can't use Guice constructor injection to get our dependencies. In that case, abuse Guice to inject the dependencies through the `JpsPlugin.injector().injectMembers(this)` method.

> Here's an example singleton class that's not instantiated through Guice.
> 
> ```
> @Singleton
> public final class MySingleton {
>     private SomeObject someObject;
>     private SomeDependency someDependency;
> 
>     /**
>      * This instance is created by JPS plugin system.
>      * Do not call this method manually.
>      */
>     public MySingleton() {
>         JpsPlugin.injector().injectMembers(this);
>     }
>     
>     @Inject
>     @SuppressWarnings("unused")
>     private void inject(SomeObject someObject, SomeDependency someDependency) {
>         this.someObject = someObject;
>         this.someDependency = someDependency;
>     }
> }
> ```
