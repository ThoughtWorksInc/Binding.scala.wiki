### I get the error `each instructions must be inside a SDE block`, how can I fix this?

The code that causes this error is outside of the scope of the `@dom` macro. This can happen when creating a closure (for example `someCollection.map(<div>_.bind</div>)`) and can be resolved by:
 * Factoring the code into its own `@dom` annotated function.
 * Wrapping the code in a `Binding { }` block, for example `someCollection.map(item => Binding { <div>item.bind</div> } )`.

### How do I create a Binding of HTML node with empty HTML content?
Wrap an HTML comment: `Binding { <!-- Render nothing because ... --> }`.
