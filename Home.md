**Spoofax IntelliJ** is an IntelliJ plugin for creating and building languages with the [Spoofax Language Workbench](http://www.spoofax.org). Spoofax is a platform for developing textual domain-specific languages, and its language workbench includes tools and meta languages for defining syntax, name bindings, types and tree transformations, among others.


## Resources

* [Introduction to Spoofax](http://metaborg.org/spoofax/tour/)
* [Release Notes](https://github.com/metaborg/spoofax-intellij/releases)
* [Spoofax on Stack Overflow](https://stackoverflow.com/questions/tagged/spoofax)
* [[Architectural Overview]]

## Installing
Download the latest release ZIP archive here:

> https://github.com/metaborg/spoofax-intellij/releases

Extract the ZIP archive in the `plugins` subdirectory of your IntelliJ IDEA installation. It should create a new subdirectory with the name of the plugin (`org.metaborg.spoofax.intellij`).

## Using
After installation, start your IntelliJ IDEA installation. Go to menu _File_ → _New Project..._. Select _Spoofax_ as the type of project. Proceed through the wizard to generate a minimal example Spoofax project that you can adjust to suit your needs.

To run your language in IntelliJ, click the _Run_ button. This will start a new instance of IntelliJ with your language loaded in it.

## Contributing
If you want to contribute to the development of this plugin, click the _Fork_ button in the top-right corner of this page, and then clone your fork locally. You can use this command line by replacing _<username>_ with your GitHub username:

```
git clone git@github.com:<username>/spoofax-intellij.git
```

You also need to build Spoofax locally. Clone the [`metaborg/spoofax-releng`](https://github.com/metaborg/spoofax-releng/tree/new-spoofax-plugin) repository locally, and invoke the build script.

```
git clone -b new-spoofax-plugin git@github.com:metaborg/spoofax-releng.git
cd spoofax-releng
./b build -sty all
```

Now you can open the Spoofax IntelliJ plugin project in your IntelliJ IDEA installation and start tinkering!