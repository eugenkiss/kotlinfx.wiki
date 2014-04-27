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