## What is Tangu?
It's a client-side JavaScript framework for building Single Page Applications written in NIM.
It tries to be progressive web app ready and mobile first.

## Getting started
A bare minimum example.
Tangu is not aiming to be the smallest or simple spa framework and that shows in this example.
But it does scale very well when your app grows. Create the following file `hello.nim`:
```nim
import tengu, jsffi

let tng = newTangu(
  @[tngRouter(), tngBind(), tngClick()],
  @[newController(
    "index",
    """
    <h1 tng-bind="hello"></h1>
    <button tng-click="clickme">click me</button>
    """,
    proc(scope: Tscope, lifecycle: Tlifecycle) =
      scope.model.hello = "..... world"
      scope.model.clickme = bindMethod proc(that: JsObject, scope: Tscope) = scope.model.hello = "hello world!"
    )],
  @[newRoute("/", "index")]
)
tng.bootstrap()
```
To try the example just run `nim js hello.nim` and open `index.html`:
```html
<html><head></head><body>
<div tng-router="/"></div>
<script type="text/javascript" src="hello.js"></script>
</body></html>
```
in your favorite browser.