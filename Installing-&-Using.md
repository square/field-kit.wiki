> [Wiki](Home) ▸ **Installing & Using**

## Installing

You can [download the latest version](https://github.com/square/field-kit/releases) and include the js file.

```html
<html>
  <head>
    <script src="field-kit.min.js"></script>
  </head>
  <body>
    <input id="ssn" />

    <script>
      var field = new FieldKit.TextField(document.getElementById('ssn'));
      field.setValue('123-45-6789');
    </script>
  </body>
</html>
```

You can use also [npm](https://www.npmjs.com/) to install Field-Kit for use in your project.

`$ npm i field-kit --save`

## Usage

Once you have the `Field-Kit` instance available on your page, the simplest usage is:

```html
<input type="text" id="text-field-example" />

<script>
  var field = new FieldKit.TextField(document.getElementById('text-field-example'));
  field.setFocusedPlaceholder('YT-1300');
  field.setUnfocusedPlaceholder('Ship Name');
</script>
```