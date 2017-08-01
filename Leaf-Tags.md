## Contents
1. [Forms](#forms)
2. [AdminLTE Components](#adminlte-components)
3. [Extensions](#extensions)

## Forms

### `form:open(path, method, isFileUpload?)`
Opens a form element.
<hr>

### `form:close()`
Closes a form element.
<hr>

### `form:textgroup(fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates a text type form input group. 

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:emailgroup(fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates an email type form input group.

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:passwordgroup(fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates a password type form input group.
<hr>

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:selectgroup(options, fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates a select type form input group.

#### Parameters
- `options`: an _array_ of options for the select element.
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.

### `form:checkboxgroup(fieldsetNode, value)`
Creates a checkbox type form input group.

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:dategroup(fieldsetNode, value)`
Creates a date-picker form input group.

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:colorgroup(fieldsetNode, value)`
Creates a color-picker form input group.

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:wysiwyg(fieldsetNode, value)`
Creates a [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG) textarea form input group.

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

## AdminLTE Components

### `box(title, boxColor)`
Creates an AdminLTE box.

### `solidbox(title, boxColor)`

### `infobox(title, boxColor)`

### `box:open(title, boxType?, boxColor?)`

### `box:close()`

### `box:body() { <body> }`

### `box:footer() { <body> }`

### `menu:toggle`

### `menu:footer`

## Extensions

### `allow(requiredRole, role)`

### `ifNotEmpty(collection)`