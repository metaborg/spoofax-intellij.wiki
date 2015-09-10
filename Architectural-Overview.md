The Spoofax IntelliJ plugin actually consists of two plugins:

* an [[IntelliJ IDEA plugin]] that provides the IDE features; and
* a [[JPS plugin]] that executes the actual build.

The two plugins share so much of their code that they've been combined into a single JAR, but they operate independently in different processes, with their own initialization and state.
