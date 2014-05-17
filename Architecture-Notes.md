On this page I give an overview on the architecture of KotlinFX, decisions that may need additional context to be understandable and remarks on current shortcomings so that potential contributers have it easier to dive into the code.

## UI Builders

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

TODO: say Kotlin operator kinda limited that's why not possible to use == >= etc. If you want you need Kalium

TODO: Due to http://youtrack.jetbrains.com/issue/KT-1686 when (if_) expression kinda limited. Use Kalium.

[KotlinFX bindings][bindings-code] provide a more natural syntax for describing bindings between JavaFX properties. For illustration, “overloading” the division operator on `DoubleExpression` as follows

```kotlin
fun DoubleExpression.div(other: ObservableNumberValue): DoubleBinding =
    this.divide(other)!!
```

allows defining a binding the following way.

```kotlin
progressBar.progressP bind (elapsed / slider.valueP)
```

The example above used Kotlin's feature of omitting the dot and parantheses on a binary function call. The reason why the parantheses are not actually omitted in the example above is that otherwise the definition would be parsed incorrectly, namely as `progressBar.progressP.bind(elapsed) / slider.valueP` which clearly makes no sense. It would be cool if when using this feature the binding power of the called function would be lower so that it would be possible to simply write `progressBar.progressP bind elapsed / slider.valueP`. It works this way in ScalaFX with the `<==` operator. There are other limitations of KotlinFX bindings compared to ScalaFX bindings but KotlinFX bindings are still better than the verbose and non-native way of describing bindings in pure JavaFX.


## Kalium

  [kalium-code]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-core/src/main/kotlin/kotlinfx/kalium

TODO: Kalium is experimental. Uses the naive approach of on-demand recomputation (link Towards paper), but okay as initial aim us usability experimentation (also no obs construct yet). Explain the implementation. Also V and K. See [[Kalium TODO|TODO#kalium-improvements]] for further improvements to be done.

[Kalium][kalium-code] is a reactive way to define functional dependencies in KotlinFX.

To understand the motivation let's consider the following [Flight Booker GUI example](https://github.com/eugenkiss/7guis/wiki#flight-booker).
In Swing all you had were callbacks which are an unsatisfying solution to encode functional dependencies between components due to their inversion of control and verbosity. See for yourself with [the solution to the Flight Booker task in Java7/Swing](https://github.com/eugenkiss/7guis/blob/master/Java7-Swing/src/sevenguis/flightbooker/FlightBooker.java).
It turns out that data-binding is a good idea to solve these kinds of issues. Not for nothing did JavaFX introduce this feature. The solution can be found [here](https://github.com/eugenkiss/7guis/blob/master/Java8-JavaFX/src/sevenguis/flightbooker/FlightBooker.java). For illustration, here's an excerpt of the relevant part:

```java
returnDate.disableProperty().bind(flightType.valueProperty().isEqualTo("one-way flight"));
startDate.textProperty().addListener((v, o, n) ->
        startDate.setStyle(isDateString(n) ? "" : "-fx-background-color: lightcoral"));
returnDate.textProperty().addListener((v, o, n) ->
        returnDate.setStyle(isDateString(n) ? "" : "-fx-background-color: lightcoral"));
ChangeListener bookEnabledAction = (v, o, n) -> {
    switch (flightType.getValue()) {
    case "one-way flight": book.setDisable(!isDateString(startDate.getText()));
    case "return flight":  book.setDisable(
            !isDateString(startDate.getText()) ||
            !isDateString(returnDate.getText()) ||
            stringToDate(startDate.getText()).compareTo(stringToDate(returnDate.getText())) > 0);
    }
};
flightType.valueProperty().addListener(bookEnabledAction);
startDate.textProperty().addListener(bookEnabledAction);
returnDate.textProperty().addListener(bookEnabledAction);
flightType.setValue("one-way flight");
```

The first line is great. This is what we want albeit there's a need for a non-native “sublanguage” for bindings. However, the standard bindings support does not bring us very far as the rest of the lines still use callbacks. We could in principle create new custom properties and bindings for this task but that would involve a lot of (boilerplate) code. The [KotlinFX version before Kalium](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/flightbooker/FlightBooker.kt) is essentially the same .

Having been inspired by [Scala.Rx](https://github.com/lihaoyi/scala.rx) — you should check it out it's very good — and some [very](http://www.stg.tu-darmstadt.de/media/st/research/rescala_folder/REScala-Bridging-The-Gap-Between-Object-Oriented-And-Functional-Style-In-Reactive-Applications.pdf) [interesting](http://infoscience.epfl.ch/record/176887/files/DeprecatingObservers2012.pdf) [papers](ftp://progftp.vub.ac.be/tech_report/2012/vub-soft-tr-12-13.pdf) I set out to improve the way functional dependencies can be expressed in KotlinFX. So with Kalium [this is what we achieve now](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/flightbooker/FlightBookerKalium.kt):

```kotlin
returnDate.disable { flightType.value() == "one-way flight" }
startDate.style  { if (startDate.text().isDate)  "" else "-fx-background-color: lightcoral" }
returnDate.style { if (returnDate.text().isDate) "" else "-fx-background-color: lightcoral" }
book.disable {
    when (flightType.value()) {
        "one-way flight" -> !startDate.text().isDate
        else             -> !startDate.text().isDate || !returnDate.text().isDate
                            || startDate.text().asDate.compareTo(returnDate.text().asDate) > 0
    }
}
```

Notice the non-inverted and native-looking way these functional dependencies are expressed. You don't have to use a sublanguage. You use all the familiar control structures and it still magically works. The only thing you have to be aware of is using `()` for properties you want to have a dependency on.

Another example is the [Timer task](https://github.com/eugenkiss/7guis/wiki#timer) where the [relevant part goes from](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/timer/Timer.kt)

```kotlin
val elapsed = SimpleDoubleProperty(0.0)
progress.progressP bind (elapsed / slider.valueP)
elapsed.addListener { (v,o,n) ->
    numericProgress.text = formatElapsed(n!!.toInt()) }
reset.setOnAction { elapsed.v = 0.0 }
```

[to](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/timer/TimerKalium.kt)

```kotlin
val elapsed = V(0.0)
progress.progress { elapsed() / slider.value() }
numericProgress.text { formatElapsed(elapsed()) }
reset.setOnAction { elapsed u 0.0 }
```

It would be really really great if I could write `elapsed() = 0.0` like in Scala.Rx instead of `elapsed u 0.0` (which of course means `elapsed.updateTo(0.0)`).

Yet another example is the [Temperature Converter task](https://github.com/eugenkiss/7guis/wiki#temperature-converter) where the [relevant part goes from](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/temperature/Temperature.kt)

```kotlin
celsius.textP.bindBidirectional(fahrenheit.textP, object : StringConverter<String>() {
    override fun fromString(c: String?): String? =
        if (isNumeric(c!!)) cToF(c) else fahrenheit.text
    override fun toString(f: String?): String? =
        if (isNumeric(f!!)) fToC(f) else celsius.text
})
```

[to](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/temperature/TemperatureKalium.kt)

```kotlin
celsius.text { if (isNumeric(fahrenheit.text())) fToC(fahrenheit.text()) else celsius.text }
fahrenheit.text { if (isNumeric(celsius.text())) cToF(celsius.text()) else fahrenheit.text }
```

We see that JavaFX has a special case binding construct for bidirectional dataflow whereas in Kalium it just works™.

The [current implementation][kalium-code] is naive and can surely be improved drastically — suggestions are welcome. It's also incomplete, that is I again only implemented as much as is needed to make the few examples look good. That said, I'm foremost interested in the usability aspects of such a reactive API and how to integrate it well with existing toolkits like for instance JavaFX via KotlinFX — suggestions are welcome as well. There are *a lot* more things to work on. E.g., making a reusable library out of Kalium with combinators and stuff in the same vein as Scala.Rx (hard), creating more examples to discover the limitations and further potential improvements of the current API, incorporating the many more ideas from the aforementioned papers, increasing efficiency and so on.

I have to nag at the [getter-setter-type-properties issue](http://youtrack.jetbrains.com/issue/KT-4970) again :). It is very easy to forget to use `()` and then not having the reactive expression automatically update because e.g. `flightType.value` and `flightType.value()` return the same type. If `flightType.value` returned a JavaFX property instead (like it's done in ScalaFX) in most cases the compiler would complain if you forgot the `()`. A clear usability advantage. I tried making `flightType.value` return the corresponding JavaFX property but then you lose convenience on other ends as setting a value must be done with a setter which leads to, for example, ugly builder code.


## Code Generation

TODO


## Demos

  [kotlinfx-demos]: https://github.com/eugenkiss/kotlinfx/tree/master/kotlinfx-demos/src/main/kotlin

For the [kotlinfx-demos] subproject I don't want to have too many examples. 
I want to keep the subproject clear and succinct. As KotlinFX is a layer on top of JavaFX that
is not too alien from JavaFX it is often obious how a particular JavaFX example would
look in KotlinFX so it does not make sense to have a lot of examples just because. 
A good example shows particular benefits of KotlinFX over pure Kotlin and JavaFX or it is a 
reimplementation of a widespread or good tutorial resp. example, e.g. a tutorial from JavaFX's docs or an interesting example from ScalaFX/GroovyFX.

Of course, I'm more than happy to see a lot of examples outside of the [kotlinfx-demos]
subproject in separate repositories like it is done for ScalaFX with [ProScalaFX](https://github.com/jpsacha/ProScalaFX) or [ScalaFX Ensemble](https://github.com/scalafx/scalafx-ensemble). 
If you do this then please add a link to the wiki! See also [KotlinFX Ensemble](https://github.com/eugenkiss/kotlinfx-ensemble).
 