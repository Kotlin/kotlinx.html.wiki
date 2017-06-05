# Style and script tags

As far as `<style>` and `<script>` tags require text content not escaped while `+` operator (`text()` function) does escape, you have to use `unsafe { }` block. However use have to use it with great care if you have non-constant content as you can get XSS if you have some dynamic parts in your script/style. Once you use `unsafe` you have to escape it on your own side accordingly. 

```kotlin
script(type = ScriptType.textJavaScript) {
    unsafe { 
        raw("""
            function my() { return 1; }
            """)
    }
}
```