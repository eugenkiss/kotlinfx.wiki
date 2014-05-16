# KotlinFX

  [JavaFX 8]: http://www.oracle.com/technetwork/java/javase/overview/javafx-overview-2158620.html
  [ScalaFX]: https://code.google.com/p/scalafx/
  [GroovyFX]: http://groovyfx.org/
  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin

KotlinFX is a layer on top of [JavaFX 8] in the same vein as [ScalaFX] and [GroovyFX] are.
The main benefits of KotlinFX over pure Kotlin for JavaFX 8 are UI builders, extension properties for getters and setters, more natural JavaFX binding expressions and alternative reactive expressions. 

* [[UI builders|Why-KotlinFX#ui-builders]] allow you to define the UI layout in a hierarchical manner. The builders also have some common properties exposed as named parameters with default values so that even using the builders as mere constructors without nesting is beneficial. 
* [[Extension properties|Why-KotlinFX#extension-properties]] make it possible to use JavaFX's setters and getters as if they were fields.
* [[KotlinFX binding expressions|Why-KotlinFX#kotlinfx-binding-expressions]] are a more succinct and more natural way to define JavaFX binding expressions. 
* **[[Kalium|Why-KotlinFX#kalium]]** is a reactive and *very* convenient way to express functional dependencies between components as an alternative to binding expressions.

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

The [kotlinfx-demos] subproject has many more examples.

Still not convinced? Then you should read [[Why KotlinFX]]!

You want to kontribute? That's great! The [[Architecture Notes]] and [[TODO]] page should help you get started. In any case, feel free to contact me.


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