> [Wiki](Home) ▸ **Fields**


**FieldKit** builds all its more complex fields with `FieldKit.TextField` as the base class. Using TextField is very easy.

```html
<input type="text" id="text-field-example" />

<script>
  var field = new FieldKit.TextField(document.getElementById('sw-ship-registry'));
  field.setFocusedPlaceholder('YT-1300');
  field.setUnfocusedPlaceholder('Ship Name');
</script>
```

All FieldKit Fields enable you to listen on some basic events over the lifetime of an input.

## Delegates (Events)

### Events
#### <a name="textDidChange" href="FieldKit-Fields#textDidChange">#</a> `textDidChange`
> Called when the user has changed the text of the field.

#### <a name="textFieldDidEndEditing" href="FieldKit-Fields#textFieldDidEndEditing">#</a> `textFieldDidEndEditing`
> Called when the user has in some way declared that they are done editing, such as leaving the field or perhaps pressing enter.

#### <a name="textFieldDidBeginEditing" href="FieldKit-Fields#textFieldDidBeginEditing">#</a> `textFieldDidBeginEditing`
> Called when the user has in some way started editing


### Usage
You can as many, or none of the event delegates you'd like.

```js
var field = new FieldKit.TextField(document.getElementById('spy-on-user'));
field.setDelegate({
  textFieldDidBeginEditing: function(field) {
    console.log(field.value());
  },
  textFieldDidEndEditing: function(field) {
    console.log(field.value());
  },
  textDidChange: function(field) {
    console.log(field.value());
  }
});
```


