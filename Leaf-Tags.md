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

![text group](https://user-images.githubusercontent.com/1977704/28882143-a8696fe6-77aa-11e7-8714-1e10f143c383.png)

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:emailgroup(fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates an email type form input group.

![email group](https://user-images.githubusercontent.com/1977704/28882123-94bd224e-77aa-11e7-9e16-7b97ce3b36d7.png)

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:passwordgroup(fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates a password type form input group.
<hr>

![password group](https://user-images.githubusercontent.com/1977704/28882067-6754d04a-77aa-11e7-9d2b-9eb4c6740a63.png)

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.
<hr>

### `form:selectgroup(options, fieldsetNode, value, additionalClasses?, additionalAttribs?)`
Creates a select type form input group.

![select group](https://user-images.githubusercontent.com/1977704/28882091-7f6c327c-77aa-11e7-818a-7301208b361f.png)

#### Parameters
- `options`: an _array_ of options for the select element.
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
- `additionalClasses`<sup>optional</sup>: a list of classes to append to the input's `class.`
- `additionalAttribs`<sup>optional</sup>: a _comma-separated_ list of attributes to append to the input element.

### `form:checkboxgroup(fieldsetNode, value)`
Creates a checkbox type form input group.

![checkbox group](https://user-images.githubusercontent.com/1977704/28882040-4b7aea08-77aa-11e7-9723-02dbe59aac79.png)

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:dategroup(fieldsetNode, value)`
Creates a date-picker form input group.

![date group](https://user-images.githubusercontent.com/1977704/28882222-e91be6e0-77aa-11e7-9a3a-f654c6ca1ffe.png)

<img width="320" alt="date group open" src="https://user-images.githubusercontent.com/1977704/28882376-5816d6fe-77ab-11e7-8570-bb46822b8bdf.png">

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:colorgroup(fieldsetNode, value)`
Creates a color-picker form input group.

<img width="320" alt="color group" src="https://user-images.githubusercontent.com/1977704/28882556-db927b1e-77ab-11e7-8550-b6aef1019e18.png">

<img width="320" alt="color group open" src="https://user-images.githubusercontent.com/1977704/28882580-ef19ae50-77ab-11e7-85a7-666c259cae53.png">

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

### `form:wysiwyg(fieldsetNode, value)`
Creates a [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG) textarea form input group.

![WYSIWYG](https://user-images.githubusercontent.com/1977704/28879802-60370f8c-77a3-11e7-9b8b-24cf049b9bd5.png)

#### Parameters
- `fieldsetNode`: the fieldset object that contains the label, value and errors.
- `value`: the value to default to if `fieldsetNode.value` is _nil_.
<hr>

## AdminLTE Components

### `box(title, boxColor)`
Creates a container.

![box](https://user-images.githubusercontent.com/1977704/28879465-854a67f2-77a2-11e7-8885-ea6a5561b478.png)


### `solidbox(title, boxColor)`
Creates a solid container.

![solid box](https://user-images.githubusercontent.com/1977704/28879676-0f92ccba-77a3-11e7-87af-03033574f3fc.png)

### `infobox(title, number, color?, icon?)`
Creates an information box.

![info box](https://user-images.githubusercontent.com/1977704/28879248-f674cf36-77a1-11e7-9c44-00af0ca943dd.png)

### `box:open(title, boxType?, boxColor?)`

### `box:close()`

### `box:body() { <body> }`

### `box:footer() { <body> }`

![box footer](https://user-images.githubusercontent.com/1977704/28881996-2c41e948-77aa-11e7-87a4-9efacafa5741.png)

### `menu:toggle`

### `menu:footer`

## Extensions

### `allow(requiredRole, role)`

### `ifNotEmpty(collection)`