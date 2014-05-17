On this page I give an overview on the architecture of KotlinFX, decisions that may need additional context to be understandable and remarks on current shortcomings so that potential contributers have it easier to dive into the code.

## UI Builders

  [builder-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/builders
  [kotlin-html-builder]: http://confluence.jetbrains.com/display/Kotlin/Type-safe+Groovy-style+builders

[Builders][builder-code] are modeled after [Kotlin's HTML Builder example](kotlin-html-builder). For illustration, a builder for a `Button` looks something like the following.

```kotlin
public fun Button(
text: String = "", 
f: javafx.scene.control.Button.() -> Unit = {}): javafx.scene.control.Button 
{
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
val insets = pane.paddingp.v
```


## Bindings

  [bindings-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/bindings

[KotlinFX bindings][bindings-code] provide a more natural syntax for describing bindings between JavaFX properties by using [Kotlin's operator overloading](http://confluence.jetbrains.com/display/Kotlin/Operator+overloading). For illustration, overloading the addition operator for `NumberExpression` as follows:

```kotlin
fun javafx.beans.binding.NumberExpression.plus(other: Int): javafx.beans.binding.NumberBinding =
    this.add(other)!!
```

allows defining a binding the following way:

```kotlin
val num1 = SimpleIntegerProperty(1)
val num2 = SimpleIntegerProperty(2)
val sum = num1 + num2
```

As Kotlin's operator overloading is kind of limited it is not possible to provide overridden equality or comparison operators. Also, due to [KT-1686](http://youtrack.jetbrains.com/issue/KT-1686) it is currently not possible to have a complete alternative to ternary When binding expressions.


## Kalium

  [kalium-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/kalium

Inspired by [Scala.Rx](https://github.com/lihaoyi/scala.rx) and some [very](http://www.stg.tu-darmstadt.de/media/st/research/rescala_folder/REScala-Bridging-The-Gap-Between-Object-Oriented-And-Functional-Style-In-Reactive-Applications.pdf) [interesting](http://infoscience.epfl.ch/record/176887/files/DeprecatingObservers2012.pdf) [papers](ftp://progftp.vub.ac.be/tech_report/2012/vub-soft-tr-12-13.pdf) [Kalium][kalium-code] came into existence to improve the way functional dependencies can be expressed in KotlinFX. Kalium is still experimental but from a purely semantic point of view it should work alright. The [current implementation][kalium-code], however, is naive and not very efficient — it uses [on-demand recomputation](http://www.guidosalvaneschi.com/attachments/papers/2014_Towards-Reactive-Programming-for-Object-Oriented-Applications_pdf.pdf). 

There is a usability deficit due to the [inability to have different getter and setter types for Kotlin properties](http://youtrack.jetbrains.com/issue/KT-4970). It is very easy to forget to use `()` and then not having the reactive expression automatically update because e.g. `flightType.value` and `flightType.value()` return the same type. If `flightType.value` returned a JavaFX property instead (like it's done in ScalaFX) in most cases the compiler would complain if you forgot the `()`. A clear usability advantage. I tried making `flightType.value` return the corresponding JavaFX property but then you lose convenience on other ends as setting a value must be done with a setter which leads to, for example, ugly builder code.

TODO: Explain implementation.


## Code Generation

  [gen-code]: https://github.com/eugenkiss/kotlinfx/tree/master/src/main/kotlin

Kalium extensions for JavaFX properties, KotlinFX Extension Properties and abbreviations are generated using a reflection-based approach by the [following scripts](https://github.com/eugenkiss/kotlinfx/tree/master/src/main/kotlin). 

A minor problem with the reflection-based approach is that the (generic) types one gets are sometimes wrong or mangled so one needs to have some special case conditions in the code generation script. Fortunately, these cases are few and often a wrong pattern is consistently wrong so that onw essentially only needs one special condition to cover many wrong cases.

## Demos

  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin

For the [kotlinfx-demos] subproject I don't want to have *too* many examples. 
I want to keep the subproject clear and succinct. As KotlinFX is a layer on top of JavaFX that
is not too alien from JavaFX it is often obious how a particular JavaFX example would
look in KotlinFX so it does not make sense to have a lot of examples just because. 
A good example shows particular benefits of KotlinFX over pure Kotlin and JavaFX or it is a 
reimplementation of a widespread or good tutorial resp. example, e.g. a tutorial from JavaFX's docs or an interesting example from ScalaFX/GroovyFX.

Of course, I'm more than happy to see a lot of examples outside of the [kotlinfx-demos]
subproject in separate repositories like it is done for ScalaFX with [ProScalaFX](https://github.com/jpsacha/ProScalaFX) or [ScalaFX Ensemble](https://github.com/scalafx/scalafx-ensemble). 
If you do this then please add a link to the wiki! See also [KotlinFX Ensemble](https://github.com/eugenkiss/kotlinfx-ensemble).
 