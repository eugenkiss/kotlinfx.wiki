# Builders

  [builder-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/builders
  [kotlin-html-builder]: http://confluence.jetbrains.com/display/Kotlin/Type-safe+Groovy-style+builders

[Builders][builder-code] are modeled after [Kotlin's HTML Builder example](kotlin-html-builder). For illustration, a builder for a `Button` looks something like the following:

```kotlin
public fun Button(
text: String = "", 
f: javafx.scene.control.Button.() -> Unit = {}): javafx.scene.control.Button {
    val button = javafx.scene.control.Button(text)
    button.f()
    return button
}
```

The `Button`-builder takes at first some commonly needed named parameters with default values. Here it is the button's text. The last parameter is always an anonymous extension function on a JavaFX class also with the default value of an no-op function so that a user doesn't have to provide it if there is no need to. The body of the `Button`-builder function should be self-explanatory. Let's see how this builder can be used:

```kotlin
val button1 = Button(text="Click me!")
val button2 = Button("I do something!") {
  setOnAction { println("something") }
}
```

The builders for panes are slightly more complicated. There is a trait `K` that extends the class `Pane` and defines some useful operators:

```kotlin
trait K : Pane {
    fun Node.plus(): Node {
        getChildren().add(this)
        return this
    }
    fun Node.plus(node: Node): Node {
        getChildren().add(node)
        return node
    }
}
```

And then a concrete builder is defined as follows:

```kotlin
public fun HBox(
spacing: Double = 0.0,
padding: JInsets = Insets(0.0),
f: HBoxK.() -> Unit): HBox {
    val hbox = HBoxK()
    hbox.spacing = spacing
    hbox.padding = padding
    hbox.f()
    return hbox
}
class HBoxK : HBox(), K
```

Which results in a usage like:

```kotlin
HBox(spacing=10.0, padding=Insets(10.0)) {
    + TextField() + Label("Celsius =") + TextField() + Label("Fahrenheit")
}
```

By using the trait `K` this way I only have to define the + operator once in the
trait instead of in each concrete `Pane` subclass like `HBoxK`.