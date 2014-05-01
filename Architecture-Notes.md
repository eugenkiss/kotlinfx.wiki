## Builders

  [builder-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/builders
  [kotlin-html-builder]: http://confluence.jetbrains.com/display/Kotlin/Type-safe+Groovy-style+builders

[Builders][builder-code] are modeled after [Kotlin's HTML Builder example](kotlin-html-builder). For illustration, a builder for a `Button` looks something like the following.

```kotlin
public fun Button(
text: String = "", 
f: javafx.scene.control.Button.() -> Unit = {}): javafx.scene.control.Button {
    val button = javafx.scene.control.Button(text)
    button.f()
    return button
}
```

The `Button`-builder takes at first some commonly needed named parameters with default values. Here it is the button's text. The last parameter is always an anonymous extension function on a JavaFX class also with the default value of an no-op function so that a user doesn't have to provide it if there is no need to. The body of the `Button`-builder function should be self-explanatory. Let's see how this builder can be used.

```kotlin
val button1 = Button(text="Click me!")
val button2 = Button("I do something!") {
  setOnAction { println("something") }
}
```

The builders for panes are slightly more complicated. There is a trait `K` that extends the class `Pane` and defines some useful operators.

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

And then a concrete builder is defined as follows.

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

Which results in the following usage. 

```kotlin
HBox(spacing=10.0, padding=Insets(10.0)) {
    + TextField() + Label("Celsius =") + TextField() + Label("Fahrenheit")
}
```

By using the trait `K` this way I only have to define the + operator once in the
trait instead of in each concrete `Pane` subclass like `HBoxK`.


## Extension Properties

  [properties-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/properties
  [property-issue]: http://youtrack.jetbrains.com/issue/KT-4970
  [property-issue2]: http://devnet.jetbrains.com/message/5514838#5514838

[Extension properties][properties-code] provide a field-like syntax for getters and setters of JavaFX classes. For illustration, defining an extension property `padding` on class `Pane` as follows

```kotlin
public var Pane.padding: Insets
    get() = getPadding()!!
    set(v) = setPadding(v)
```

allows setting the padding attribute of a pane the following way.

```kotlin
pane.padding = Insets(10)
```

In ScalaFX `pane.padding` is equivalent to `pane.paddingProperty()` and `pane.padding = Insets(10)` is equivalent to `pane.paddingProperty().set(Insets(10))`. That is, the getter returns the corresponding property and the setter does not expect a property but a (primitive) value for the property. This way expressions involving properties look very natural and getting the value behind the property is still easy (`pane.padding.get`). Therefore, I find ScalaFX's approach very good. Unfortunately, it is currently impossible to achieve the same effect in Kotlin as the setter parameter type must not differ from the getter type. I have filed [an issue][property-issue] to consider relaxing this constraint and [argued for its usefulness][property-issue2].

In the meantime, JavaFX properties in KotlinFX can be used as follows.

```kotlin
val insets = pane.paddingP.v
```


## Bindings

  [bindings-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/bindings

[KotlinFX bindings][bindings-code] provides a more natural syntax for describing bindings between JavaFX properties. For illustration, “overloading” the division operator on `DoubleExpression` as follows

```kotlin
fun DoubleExpression.div(other: ObservableNumberValue): DoubleBinding =
    this.divide(other)!!
```

allows defining a binding the following way.

```kotlin
progressBar.progressP bind (elapsed / slider.valueP)
```

The example above used Kotlin's feature of omitting the dot and parantheses on a binary function call. The reason why the parantheses are not actually omitted in the example above is that otherwise the definition would be parsed incorrectly, namely as `progressBar.progressP.bind(elapsed) / slider.valueP` which clearly makes no sense. It would be cool if when using this feature the binding power of the called function would be lower so that it would be possible to simply write `progressBar.progressP bind elapsed / slider.valueP`. It works this way in ScalaFX with the `<==` operator. There are other limitations of KotlinFX bindings compared to ScalaFX bindings but KotlinFX bindings are still better than the verbose and non-native way of describing bindings in pure JavaFX.


## Demos

  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin

For the [kotlinfx-demos] subproject I don't want to have too many examples. 
I want to keep the subproject clear and succinct. As KotlinFX is a layer on top of JavaFX that
is not too alien from JavaFX it is often obious how a particular JavaFX example would
look in KotlinFX so it does not make sense to have a lot of examples just because. 
A good example shows particular benefits of KotlinFX over pure Kotlin+JavaFX or it is a 
reimplementation of a (widespread) tutorial (e.g. from JavaFX docs or an interesting example from ScalaFX/GroovyFX) and it does not repeat essentially another example that already exists as a demo.  

Of course, I'm more than happy to see a lot of examples outside of the [kotlinfx-demos]
subproject in separate repositories like it is done for ScalaFX with [ProScalaFX](https://github.com/jpsacha/ProScalaFX) or [ScalaFX Ensemble](https://github.com/scalafx/scalafx-ensemble). 
If you do this then please add a link to the wiki! See also [KotlinFX Ensemble](https://github.com/eugenkiss/kotlinfx-ensemble).
 