### `tng-router="<path>"`
#### Example
```html
<div tng-router="/"></div>
```
```nim
@[(path: "/", controller: "foo")]
```
####
This is the starting-point of your spa, it needs to be in the first page where you load the `.js` compiled with nim.

### `tng-model`
#### Example
```html
<input type="text" tng-model="foo">
```
```nim
let bar = scope.model{"foo"}.str
```
####
This will bind `input` elements to the `scope.model` in your `Tcontroller`.
Each change will update the model with the new value.

### `tng-bind`
#### Example
```html
<span tng-bind="foo"></span>
```
```nim
scope.model{"foo"} = %*"bar"
```
####
This will bind the `innerHTML` to the value available in the `scope.model`.
Each update to the model will update the binded element.

### `tng-repeat`
#### Example
```html
<div tng-repeat="foo in foos">
  <p tng-bind="foo.bar"></p>
</div>
```
```nim
scope.model{"foos"} = %*[{"bar": "123"}, {"bar": "456"}]
```
####
This will iterate through a `JArray` set in the `scope.model`.
The part before the `in` will be the name in the scope of the object-data after `in`.


### `tng-click`
### `tng-change`
### `tng-if`

