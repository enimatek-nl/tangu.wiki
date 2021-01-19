## What is Tangu?
It's a client-side JavaScript framework for building Single Page Applications written in NIM trying.
It tries to be a progressive web apps and mobile first.

## Getting started
A bare minimum example.
Tangu is not aiming to be the smallest or simple spa framework and that shows in this example.
But it does scale very well when your app grows.

`hello.nim`
```nim
import tengu, json

let tng = newTangu(
  @[tngRouter(), tngBind()],
  @[Tcontroller(
    name: "hello",
    view: """<h1 tng-bind="hello"></h1>""",
    work: proc(scope: Tscope, lifecycle: Tlifecycle) =
      scope.model{"hello"} = %* "hi world!"
    )],
  @[(path: "/", controller: "hello")]
)
tng.bootstrap()
```

`index.html`
```html
<html><head></head><body>
<div tng-router="/"></div>
<script type="text/javascript" src="hello.js"></script>
</body></html>
```
