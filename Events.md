# Events

Many html elements have a set of events that could be handled. To handle an event you have to specify corresponding attribute value. In streaming mode you can specify only plain text on both JVM and browsers platforms. However in the DOM mode of browser target you also can specify a lambda to be executed as event handler if you import `kotlinx.html.js.*`

```kotlin
div {
    onclickFunction = { event ->
        window.alert("Kotlin!")
    }
}
```

> :red_circle: **Notice** In library for browser target it is possible import and use such kind handlers even in streaming mode but you shouldn't because it will not work: there is no way to dump lambdas to the text for now
