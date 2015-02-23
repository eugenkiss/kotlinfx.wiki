**Status Update**: [I](https://github.com/eugenkiss) do not currently intend to develop KotlinFX further myself. As it stands, it is a working Proof-of-Concept and can be refined with a little more work to become fully operational. I'm open to pull requests, of course.

# KotlinFX

  [JavaFX 8]: http://www.oracle.com/technetwork/java/javase/overview/javafx-overview-2158620.html
  [ScalaFX]: https://code.google.com/p/scalafx/
  [GroovyFX]: http://groovyfx.org/
  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin

KotlinFX is a layer on top of [JavaFX 8] in the same vein as [ScalaFX] and [GroovyFX] are.
The main benefits of KotlinFX over pure Kotlin for JavaFX 8 are UI Builders, Extension Properties for getters and setters, more natural JavaFX Binding Expressions and alternative reactive expressions. 

* [[UI Builders|Why-KotlinFX#ui-builders]] allow you to define the layout of your GUI in a hierarchical manner.
* [[Extension Properties|Why-KotlinFX#extension-properties]] make it possible to use JavaFX's setters and getters as if they were fields.
* [[KotlinFX Binding Expressions|Why-KotlinFX#kotlinfx-binding-expressions]] are a more natural way to define JavaFX's binding expressions. 
* **[[Kalium|Why-KotlinFX#kalium]]** is a reactive, more powerful and very convenient way to express functional dependencies between components as an alternative to binding expressions.

To give you a taste, here is [ScalaFX’s frontpage example](https://code.google.com/p/scalafx/#A_Programmer-Friendly_Object-Literal-Like_Syntax) in KotlinFX:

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

The result looks as follows:

[[scalafx.png]]

The [kotlinfx-demos] subproject has many more examples.

Still not convinced? Then you should read [[Why KotlinFX]]! You want to kontribute? That's great! The [[Architecture Notes]] and [[TODO]] page should help you get started. In any case, feel free to contact me.


## Usage Instructions

Snapshots of the library are irregularly published to the following Maven repository: <http://eugenkiss.github.io/kotlinfx/repository/>. That means, you can add the following to the `build.gradle` of your Gradle based Kotlin project to use KotlinFX:

```groovy
repositories {
    maven {
        url 'http://eugenkiss.github.io/kotlinfx/repository'
    }
}
dependencies {
    compile "com.eugenkiss:kotlinfx:0.2-SNAPSHOT"
}
```

The instructions for Maven are similar. You can also simply download the jar file from the URL above and use it the classical way.  