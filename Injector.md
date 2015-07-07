# Injector
Injector is a special extension that provides way to inject single elements to specified class. 

> :red_circle: Notice injector is only available for JavaScript-target

```kotlin
import kotlinx.html.injector.*
```

If there is a class with field

```kotlin
class ExampleBean {
    var myDiv: HTMLDivElement by Delegates.notNull()
    var myP: HTMLParagraphElement by Delegates.notNull()
}
```

we can inject it by class name or by tag name
```kotlin
val bean = ExampleBean()

document.create.inject(bean, listOf(
        InjectByClassName("my-class") to ExampleBean::myDiv,
        InjectByTagName("p") to ExampleBean::myP
)).div {
    div("my-class") {
        p {
            +"test"
        }
    }
}
```


