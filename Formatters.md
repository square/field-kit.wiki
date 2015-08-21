> [Wiki](Home) ▸ **Formatters**

**FieldKit** [Fields](https://github.com/square/fieldkit/wiki/FieldKit-Fields) call out to formatters for information on how the text should be formatted, if the text is valid, and how to parse formatted text.

## Implementing a Formatter
Formatters should implement the following methods:

### <a name="format" href="Formatters#format">#</a> format
> @param {string} text - raw unformatted text
>
> @returns {string} - formatted text
>
> This method is called when a Field sets value.

### <a name="parse" href="Formatters#parse">#</a> parse
> @param {string} text - formatted text
>
> @returns {string} - parsed text
>
> This is the text that is returned when you ask a field for the value. e.g. `field.value()`.

### <a name="isChangeValid" href="Formatters#isChangeValid">#</a> isChangeValid
> @param {TextFieldStateChange} change
>
> @returns {boolean}
>
> Determines whether the given change (`TextFieldStateChange`) should be allowed and, if so, whether it should be altered.

## Provided Formatters

### Delimited Text Formatter
A generic delimited formatter. This is used as a base class for `DefaultCardFormatter`, `AmexCardFormatter`, `AdaptiveCardFormatter`, `ExpiryDateFormatter`, `PhoneFormatter`, and `SocialSecurityNumberFormatter`.

#### Methods

##### <a name="delimiterAt" href="Formatters#delimiterAt">#</a> delimiterAt([_index_])
> @param {number} index
>
> @returns {?string}
>
> Determines the delimiter character at the given index.

##### <a name="isDelimiter" href="Formatters#isDelimiter">#</a> isDelimiter()
> @param {string} chr
>
> @returns {boolean}
>
> Determines whether the given character is a delimiter.
