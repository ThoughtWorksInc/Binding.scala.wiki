### I get the error `each instructions must be inside a SDE block`, how can I fix this?

The code that causes this error is that your `bind` expression must not be outside of the scope of the `@dom` macro. This can happen when creating a closure (for example `someCollection.map(<div>_.bind</div>)`) and can be resolved by:
 * Factoring the code into its own `@dom` annotated method.
 * Wrapping the code in a `Binding { }` block, for example:
   
   ``` scala
   someCollection.map(item => Binding { <div>item.bind</div> } )
   ```
 * Converting `someCollection` to a `BindingSeq`, for example:
   
   ``` scala
   Constants(someCollection: _*).map(<div>_.bind</div>)
   ```

### How do I create a Binding of HTML node with empty HTML content?
Wrap an HTML comment: `Binding { <!-- Render nothing because ... --> }`.

### My input html forms misses focus/empties when a `Var` changes

Maybe you defined the `<input ...>` and `Var.bind` in the same `@dom` method. Try to refactor the `Var.bind` and `<input ...>` into separate `@dom` methods.
