# Scopes
The `Tscope` contains the `scope.model` of the `Tcontroller` that is in view.
Each scope is a child of the root scope. You can access the `scope.root()` at all times.
# ![scope](https://user-images.githubusercontent.com/77200435/105827840-c34f9980-5fc2-11eb-9179-5bbe9651b8d3.png)
When you use `tng-repeat` each repeated block will contain a child of the `Tcontroller`s scope.
This scope is used when you for instance use the `tng-click` directive in the blocks.
It will give you access to the scoped values unique for the repeated block.

# Lifecycle
Each `Tcontroller` has a `Tlifecycle` `enum` in the `proc` call.
The `Tlifecycle` can be `created` or `resumed` based if it is the first time the `Tcontroller` is being initialized and the `Tscope` is still empty.
# ![lifecycle](https://user-images.githubusercontent.com/77200435/105827830-c054a900-5fc2-11eb-828b-b8322db6e2b2.png)
The scope of the `Tcontroller` is cached, so when navigated back to a previous controller the scope will still contain all the set values and methods.
