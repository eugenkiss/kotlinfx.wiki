# KotlinFX

KotlinFX is a layer on top of [JavaFX 8] in the same vein as [ScalaFX] and [GroovyFX] are.

  [JavaFX 8]: http://www.oracle.com/technetwork/java/javase/overview/javafx-overview-2158620.html
  [ScalaFX]: https://code.google.com/p/scalafx/
  [GroovyFX]: http://groovyfx.org/

The main benefits that KotlinFX provides over pure Kotlin for JavaFX 8 are UI
builders, extension properties and bindings. The builders allow you to define
the UI layout in a tree-like manner. The builders also have some common properties 
exposed as named parameters with default values so that even using the builders as 
mere constructors without nesting is beneficial. Extension properties make Java's 
setters and getters transparent and KotlinFX's bindings are a more succinct,
native-looking and natural way (i.e. using operators where possible) to define JavaFX 
bindings between JavaFX properties.

[JavaFX’s hello world example](http://docs.oracle.com/javafx/2/get_started/hello_world.htm)
in KotlinFX looks as follows:

```kotlin
import javafx.application.Application
import javafx.stage.Stage
import kotlinfx.builders.*
import kotlinfx.properties.*

fun main(args: Array<String>) {
    Application.launch(javaClass<HelloWorld>())
}

class HelloWorld : Application() {
    override fun start(stage: Stage?) {
        Stage(stage, title="Hello World!") {
            scene = Scene(width=300.0, height=250.0) {
                root = StackPane {
                    + Button("Say 'Hello World'") {
                        setOnAction { println("Hello World!") }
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