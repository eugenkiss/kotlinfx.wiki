WIP

Assuming you are already sold on Kotlin you are surely aware of its very good interoperability with Java. So why not just use pure Kotlin together with JavaFX instead of KotlinFX? The reason to prefer KotlinFX is the increased programming usability it provides. In the following, KotlinFX's primary four improvements are presented in detail.


## UI Builders

UI Builders make it possible to define the layout of your GUI application in a hierarchical manner thereby improving the closeness of mapping between the structure of the code and the structure of the resulting GUI application.

To give an example, let us say we want to specify the layout of the following GUI in code.

[[https://raw.githubusercontent.com/wiki/eugenkiss/7guis/images/crud.png]]

The relevant part of a solution in JavaFX would look something akin to:

```java
BorderPane root = new BorderPane();
root.setPrefSize(400, 400);
root.setPadding(new Insets(10));
HBox top = new HBox(10, new Label("Filter prefix: "), prefix);
top.setPadding(new Insets(0, 0, 10, 0));
top.setAlignment(Pos.BASELINE_LEFT);
root.setTop(top);
root.setCenter(entries);
GridPane right = new GridPane();
right.setHgap(10);
right.setVgap(10);
right.setPadding(new Insets(0, 0, 0, 10));
right.addRow(0, new Label("Name: "), name);
right.addRow(1, new Label("Surname: "), surname);
root.setRight(right);
HBox bottom = new HBox(10, create, update, delete);
bottom.setPadding(new Insets(10, 0, 0, 0));
root.setBottom(bottom);
```

Notice the linear structure of the code and the repetition of identifiers. Compare it with the result in KotlinFX

```kotlin
TODO
```

Clearly, ...

Also eingehen auf FXML/Scene Builder: http://devnet.jetbrains.com/message/5514691#5514691


## Extension Properties

Extension properties provide a field-like syntax for getters and setters of JavaFX classes. 

Also mention abbreviations.


## KotlinFX Binding Expressions

KotlinFX binding expressions provide a more natural syntax for describing bindings between JavaFX properties. 

Show some examples from 7GUIS


## Kalium

Kalium is a reactive way to define functional dependencies in KotlinFX.

To understand the motivation let's consider the following [Flight Booker GUI case study](https://github.com/eugenkiss/7guis/wiki#flight-booker).
In Swing all you had were callbacks which are an unsatisfying solution to encode functional dependencies between components due to their inversion of control and verbosity. See for yourself with [the solution to the Flight Booker case study in Java7/Swing](https://github.com/eugenkiss/7guis/blob/master/Java7-Swing/src/sevenguis/flightbooker/FlightBooker.java).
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

The first line is great. This is what we want albeit there's a need for a non-native “sublanguage” for bindings. However, the standard bindings support does not bring us very far as the rest of the lines still use callbacks. We could in principle create new custom properties and bindings for this task but that would involve a lot of extra (boilerplate) code. The [KotlinFX version without Kalium](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/flightbooker/FlightBooker.kt) is essentially the same .

Inspired by [Scala.Rx](https://github.com/lihaoyi/scala.rx) and some [very](http://www.stg.tu-darmstadt.de/media/st/research/rescala_folder/REScala-Bridging-The-Gap-Between-Object-Oriented-And-Functional-Style-In-Reactive-Applications.pdf) [interesting](http://infoscience.epfl.ch/record/176887/files/DeprecatingObservers2012.pdf) [papers](ftp://progftp.vub.ac.be/tech_report/2012/vub-soft-tr-12-13.pdf) Kalium came into existence to improve the way functional dependencies can be expressed in KotlinFX. So with Kalium [this is what can be achieved](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/flightbooker/FlightBookerKalium.kt):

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

Notice the non-inverted and native-looking way these functional dependencies are expressed. You don't have to use a sublanguage. You use all the familiar control structures and everything magically works. The only thing to be aware of is using `()` for properties that the expression should depend on.

Another example is the [Timer case study](https://github.com/eugenkiss/7guis/wiki#timer) where the [relevant part goes from](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/timer/Timer.kt)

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

Yet another example is the [Temperature Converter case study](https://github.com/eugenkiss/7guis/wiki#temperature-converter) where the [relevant part goes from](https://github.com/eugenkiss/kotlinfx/blob/master/kotlinfx-demos/src/main/kotlin/sevenguis/temperature/Temperature.kt)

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

We see that JavaFX has a special case binding construct for bidirectional dataflow whereas in Kalium it just works without special constructs.

Please note that Kalium is still experimental. Mainly, the current implementation is not efficient. However, for expressing functional dependencies like in the examples above Kalium is fast enough so in these cases you should use Kalium as an alternative for binding expressions simply because of Kalium's better abstraction capabilities and usability in terms of notational aspects.