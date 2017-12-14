This page is deprecated. Use https://stackoverflow.com/tags/binding.scala/info instead.

### I get the error `each instructions must be inside a SDE block`, how can I fix this? ([Moved to Stack Overflow](https://stackoverflow.com/questions/42498968/when-i-use-binding-scala-i-got-the-error-each-instructions-must-be-inside-a-sd/42498969#42498969))

The code that causes this error is that your `bind` expression must not be outside of the scope of the `@dom` macro. This can happen when creating a closure (for example `someCollection.map { item => <div>{item.bind}</div> }`) and can be resolved by:
 * Refactoring the code in the closure into its own `@dom` annotated method.
 * Converting `someCollection` to a `BindingSeq`, for example:
   
   ``` scala
   Constants(someCollection: _*).map { item => <div>{item.bind}</div> }
   ```
 * Provide a `scalaz.Traverse` type class for the collection ([Run this example on ScalaFiddle](https://scalafiddle.io/sf/EHdex4U/2))
   
   ``` scala
   @dom def renderList(data: List[Binding[String]]) = <ol>{
     import scalaz.std.list._ // Type classes for List
     for (b <- data) yield {
       <li>{b.bind}</li>
     }
   }</ol>
   ```

### How do I create a Binding of HTML node with empty HTML content? ([Moved to StackOverflow](https://stackoverflow.com/questions/42660538/how-do-i-create-a-binding-of-html-node-conditionally/42660539))
Wrap an HTML comment:
``` scala
@dom def maybeEmpty: Binding[Node] = {
  if (math.random > 0.5) {
    <div>non-empty content</div>
  } else {
    <!-- empty content -->
  }
}
```

### My input html forms misses focus/empties when a `Var` changes ([Moved to Stack Overflow](https://stackoverflow.com/questions/42908918/my-input-html-forms-misses-focus-empties-when-a-var-changes/42908919))

Maybe you defined the `<input ...>` and `.bind` in the same `@dom` method and the `<input ...>` is after `.bind`. Try to refactor the `.bind` and `<input ...>` into separate `@dom` methods or let the `.bind` expression nested in another DOM.

For example:
``` scala
@dom def render(data: Binding[Int]) = {
  val className: String = s"class-name-for-div-${data.bind}"

  // <div> and <input> will be recreated once data changes.
  <div class={className}>
    <input type="text"/>
  </div>
}
```

``` scala
@dom def render(data: Binding[Int]) = {
  val myInput = <input type="text"/>
 
  val className: String = s"class-name-for-div-${data.bind}"

  // <div> will be recreated once data changes.
  // <input> will not be recreated.
  <div class={className}>
    {myInput}
  </div>
}
```

``` scala
@dom def render(data: Binding[Int]) = {
  // <div> and <input> will not be recreated when data changes.
  // Only the class attribute will be changed.
  <div class={s"class-name-for-div-${data.bind}"}>
    <input type="text"/>
  </div>
}
```

``` scala
@dom def render(data: Binding[Int]) = {
  @dom val className: Binding[String] = s"class-name-for-div-${data.bind}"

  // <div> and <input> will not be recreated when dataValue changes,
  // only the class attribute will be changed.
  <div class={className.bind}>
    <input type="text"/>
  </div>
}
```

### I am getting Stack Overflow when compiling. ([See Stack Overflow](https://stackoverflow.com/questions/34318705/stackoverflowerror-in-sbt-during-compile))

For complex web views, stack size is not enough. You need to increase it for the compiler. For sbt you can do it adding a `.sbtopts` in the root of your project with the line:

```
-J-Xss5m
```

### Intellij complains that I should have `Binding[Node]` instead of `Elem` ([Moved to Stack Overflow](https://stackoverflow.com/questions/42617401/how-to-suppress-intellij-idea-error-in-editor-when-using-binding-scala-macro-ann))


Intellij doesn't support macro annotation. To make it happy, bring the following implicit into the scope
```scala
implicit def makeIntellijHappy(x: scala.xml.Node): Binding[org.scalajs.dom.raw.Node] = ???
```

This code is never actually executed.

### How do I declare embedded css? ([Moved to Stack Overflow](https://stackoverflow.com/questions/42909432/how-do-i-declare-embedded-css-with-binding-scala/42909433))
Use a `CDATA` section in the `style` element.

``` scala
@dom def css = <style>
  <![CDATA[
    body {
      background-color: lightblue;
    }
  ]]>
</style>
```