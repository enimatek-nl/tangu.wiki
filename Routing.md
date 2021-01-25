## Concept
Tangu uses `#!` (hashbangs) at the end of the `window.location.url` to navigate through the spa. When the spa is initially loaded it searches for the `tng-router` tag. This tag will have a starting `path` set which is bound to a `Tcontroller` that will be loaded first.

## Setup
```nim
let tng = newTangu(
  @[tngRouter(), ...],
  @[loginController, indexController],
  @[newRoute("/", "index", auth),
    newRoute("/login", "login")]
)
```
In the above example the `path` `/` will be bound to the `Tcontroller.name` `index` and the `path` `/login` is bound to the `Tcontroller.name` `login`.
You can add as many paths as needed.

## Navigation
Using the example above; within the spa you can change the `window.location.hash` and set it to `#!/login` to navigate to the `Tcontroller.name` `login` aka `loginController`. It's also possible to simply add a 
```html
<a href="#!/">Home</a>
```
to your `html` to quickly navigate to a different `Tcontroller`.

## Guards
Using the example above; within the `router` configuration you can also add a `Tguard` to the `newRoute()` `proc`. Here is basic example `Tguard`:
```nim
let auth = newGuard(proc (self: Tguard, cname: string, scope: Tscope): bool =
    if scope.isNil or scope.root().model["authenticated"].isNil or not scope.root().model["authenticated"].to(bool):
        self.hash = "#!/login"
        return false
    else:
        return true
)
```
The above guard will look for `authenticated` in the `scope.root().model` when it's not set or `true` it will navigate to the `/login` path. In the `Tcontroller.work` you can setup an authentication meganism and go back into the spa after updating the `authenticated` in the model.
### Usecase
It's easy to write a single guard and place it at each route that will need an api key which is bound to a user account. The guard can check if this key is available else redirect the use to the place in the spa to obtain it.