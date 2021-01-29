### `tng-router="<path>"`
#### Example
```html
<div tng-router="/"></div>
```
```nim
@[newRoute("/", "foo")]
```
####
This is the starting-point of your spa, it needs to be in the first page where you load the `.js` compiled with nim.

### `tng-model="<model>"`
#### Example
```html
<input type="text" tng-model="foo">
```
```nim
let bar = scope.model.foo.to(string)
```
####
This will bind `input.onkeyup` elements to the `scope.model` in your `Tcontroller`.
Each change will update the model with the new value.

### `tng-bind="<model>"`
#### Example
```html
<span tng-bind="foo"></span>
```
```nim
scope.model.foo = "bar"
```
####
This will bind the `innerHTML` to the value available in the `scope.model`.
Each update to the model will update the binded element.

### `tng-repeat="<local> in <model>"`
#### Example
```html
<div tng-repeat="foo in foos">
  <p tng-bind="foo.bar"></p>
</div>
```
```nim
scope.model.foos = [JsObject{"bar": "123"}, JsObject{"bar": "456"}]
```
####
This will iterate through an `array []` set in the `scope.model`.
The part before the `in` will be the name in the scope of the object-data after `in`.

### `tng-click="<model>"`
#### Example
```html
<button tng-click="foo_button">click me</button>
```
```nim
scope.model.foo_button = bindMethod proc(that: JsObject) =
    echo "clicked me!"
```
####
This will bind a `proc` in `scope.methods` to the `onclick` event of a button or `onchange` other element that supports this like checkboxes.

### `tng-if="<model>"`
#### Example
```html
<div tng-if="show"><h1>hidden text</h1></div>
```
```nim
scope.model.show = false
```
This will remove the `node` from the dom when the `scope.model` value is `false` when made `true` it will be added again. 

### `tng-change="<model>"`
#### Example
```html
<input type="text" tng-change="change_detected">
```
```nim
scope.model.change_detected = bindMethod proc(that: JsObject, scope: Tscope, node: Node) =
    echo "detected a change: " & node.value
```
This will execute the function in the model when `onchange` is triggered on the element.

### `tng-attr="<attribute> is / where <model>"`
#### Example
```html
<select tng-model="selected">
    <option tng-repeat="o in options" tng-attr="selected when o.selected" tng-bind="o.text"></option>
</select>
```
```nim
scope.model.selected = ""
scope.model.options = [JsObject{"text": "abc", "selected": true}]
```
This will add the `selected` option to the repeted item that has `true` with the `is` keyword you can set the actual value, with `where` it sets the value from the model in the attribute.
