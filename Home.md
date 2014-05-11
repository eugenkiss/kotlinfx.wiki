# KotlinFX

KotlinFX is a layer on top of [JavaFX 8] in the same vein as [ScalaFX] and [GroovyFX] are.

  [JavaFX 8]: http://www.oracle.com/technetwork/java/javase/overview/javafx-overview-2158620.html
  [ScalaFX]: https://code.google.com/p/scalafx/
  [GroovyFX]: http://groovyfx.org/

The main benefits of KotlinFX over pure Kotlin for JavaFX 8 are: UI builders, extension properties, bindings and reactive expressions. 

* UI builders allow you to define the UI layout in a hierarchical manner. The builders also have some common properties exposed as named parameters with default values so that even using the builders as mere constructors without nesting is beneficial. 
* Extension properties make it possible to forego JavaFX's setters and getters and use them as if they merely fields.
* KotlinFX's bindings are a more succinct and somewhat more natural way (i.e. using operators where possible) to define JavaFX bindings. 
* A special treat that KotlinFX provides is a reactive and *very* natural way to express functional dependencies via **[[Kalium|Architecture-Notes#kalium]]** as an alternative to bindings.

[ScalaFX’s frontpage example](https://code.google.com/p/scalafx/#A_Programmer-Friendly_Object-Literal-Like_Syntax) looks as follows in KotlinFX:

```kotlin
class HelloWorld : Application() {
    override fun start(stage: Stage?) {
        Stage(stage, title="Hello World") {
            scene = Scene(width=600.0, height=450.0) {
                fill = Color.LIGHTGREEN
                root = Pane {
                    + Rectangle {
                        x = 25.0
                        y = 40.0
                        width = 100.0
                        height = 100.0
                        fill { if (hover()) Color.GREEN else Color.RED }
                    }
                }
            }
        }.show()
    }
}
```

See the [kotlinfx-demos] subproject for more examples.

Please note that KotlinFX is currently in the very early **“proof-of-concept phase”**. 
That means that I only implemented as much of the library as is needed
to make the few examples in the [kotlinfx-demos] subproject look good. 
I think the basic structure of the library is sound — I'm very open to suggestions nonetheless —
so that implementing most of the rest of the library is primarily an
“endurance test”. However, I don't know if I'll have the required endurance
for the rest :(. At the very least there is now a proof of concept Kotlin
integration for JavaFX 8.

I would be glad to hear suggestions for improvements. Contributers are welcome!

See the [[Architecture Notes]] and [[TODO]] page for more information about this project.

  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin


## Usage Instructions

Snapshots of the library are irregularly published to the following Maven repository: <http://eugenkiss.github.io/kotlinfx/repository/>.

That means, you can add the following to the `build.gradle` of your Gradle based Kotlin project to use KotlinFX.

```groovy
repositories {
    // ... your other repositories ...
    maven {
        url 'http://eugenkiss.github.io/kotlinfx/repository'
    }
}
dependencies {
    // ... your other dependencies ...
    compile "com.eugenkiss:kotlinfx:0.1-SNAPSHOT"
}
```

The instructions for Maven are similar.

You can also simply download the jar file from the URL above and use it the classical way.  