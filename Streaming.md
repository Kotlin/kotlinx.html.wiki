# Streaming and string builders

On server side it is common practice to generate pages to an output stream (to a socket through a buffered writer). Also you often actually don't need DOM tree but text representation only. In this case you need streaming. 

To start building HTML to any [Appendable](https://docs.oracle.com/javase/8/docs/api/java/lang/Appendable.html) you can use `appendHTML` function with the following look:

```kotlin
fun Appendable.appendHTML(prettyPrint: Boolean = true)
```

Notice optional argument `prettyPrint`: you can switch it to off to get pages smaller

There are many types of Appendable interface but the most popular are [StringBuilder](https://docs.oracle.com/javase/8/docs/api/java/lang/StringBuilder.html), [StringWriter](https://docs.oracle.com/javase/8/docs/api/java/io/StringWriter.html), [Writer](https://docs.oracle.com/javase/8/docs/api/java/io/Writer.html) and [PrintStream](https://docs.oracle.com/javase/8/docs/api/java/io/PrintStream.html)

See example how to generate HTML to stdout

```kotlin
System.out.appendHTML().div {
    h1 { +"Heading 1" }
}
```

If you just need a text you can use shortcut function `createHTML`
```kotlin
val text = createHTML().div {
    // content here
}
```
As `StringBuilder` is Appendable too you can use appendHTML inside StringBuilder lambda:

```kotlin
val text = buildString {
    appendLine("<!DOCTYPE html>")
    appendHTML().html {
        body {
            a("http://kotlinlang.org") { +"link" }
        }
    }
    appendLine()
}
```





