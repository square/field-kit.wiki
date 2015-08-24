> [Wiki](Home) ▸ **Formatters**

**FieldKit** [Fields](https://github.com/square/fieldkit/wiki/FieldKit-Fields) call out to formatters for information on how the text should be formatted, if the text is valid, and how to parse formatted text.

## Implementing a Formatter
Formatters should implement the following methods:

### <a name="format" href="Formatters#format">#</a> format
> @param {string} text - raw unformatted text  
> @returns {string} - formatted text
>
> This method is called when a Field sets value.

### <a name="parse" href="Formatters#parse">#</a> parse
> @param {string} text - formatted text  
> @returns {string} - parsed text
>
> This is the text that is returned when you ask a field for the value. e.g. `field.value()`.

### <a name="isChangeValid" href="Formatters#isChangeValid">#</a> isChangeValid
> @param {TextFieldStateChange} change  
> @returns {boolean}
>
> Determines whether the given change (`TextFieldStateChange`) should be allowed and, if so, whether it should be altered.

## Provided Formatters

### Delimited Text Formatter
A generic delimited formatter. This is used as a base class for `DefaultCardFormatter`, `AmexCardFormatter`, `AdaptiveCardFormatter`, `ExpiryDateFormatter`, `PhoneFormatter`, and `SocialSecurityNumberFormatter`.

#### Methods

##### <a name="delimiterAt" href="Formatters#delimiterAt">#</a> delimiterAt([_index_])
> @param {number} index  
> @returns {?string}
>
> Determines the delimiter character at the given index.

##### <a name="isDelimiter" href="Formatters#isDelimiter">#</a> isDelimiter()
> @param {string} chr  
> @returns {boolean}
>
> Determines whether the given character is a delimiter.

### Credit Card Formatters
We have three types of credit card formatters that all subclass <a name="DelimitedTextFormatter" href="Formatters#delimited-text-formatter">DelimitedTextFormatter</a>. `DefaultCardFormatter`, `AmexCardFormatter`, and `AdaptiveCardFormatter`. None of these subclasses expose any extra methods or properties on top of those that `DelimitedTextFormatter` exposes.

#### <a name="AmexCardFormatter" href="Formatters#AmexCardFormatter">#</a> AmexCardFormatter
Amex Card Formatter is a credit card formatter that is specific to the American Express format. For example American Express card numbers are 15 characters long and generally separated into three groups, `3725 123456 78910`.

#### <a name="DefaultCardFormatter" href="Formatters#DefaultCardFormatter">#</a> DefaultCardFormatter
Default Card Formatter is a credit card formatter that is in a general format. Default card numbers are 16 characters long and generally separated into four groups, `4111 1111 1111 1111`.

#### <a name="AdaptiveCardFormatter" href="Formatters#AdaptiveCardFormatter">#</a> AdaptiveCardFormatter
Adaptive Card Formatter is a cool formatter that tries to make an intelligent decision on which formatter to use. The formatter will examine the PAN and decide if it is an Amex card number.

### Expiry Date Formatter
Expiry Date Formatter is a subclass of <a name="DelimitedTextFormatter" href="Formatters#delimited-text-formatter">DelimitedTextFormatter</a>. This formatter has a few helpers built into it. If you type a number greater than 1 as the first digit of the month it will insert a zero before the digit `4| -> 04|`. It will not allow the month `00` or months greater than 12. Parse will return an Object and do the hard work of turning a two digit year into a fully qualified year.

### Number Formatter
Formats and parses numbers. There are many configuration options for how to format numbers as strings, but for many users simply adjusting the {@link NumberFormatter#numberStyle}, {@link NumberFormatter#locale}, {@link NumberFormatter#currencyCode}, and {@link NumberFormatter#countryCode} values will be sufficient. NumberFormatter natively understands how to format numbers, currencies, and percentages for a variety of locales.

#### Example Usage
```js
// Configure a NumberFormatter to display currencies.
var f = new FieldKit.NumberFormatter();
f.setNumberStyle(FieldKit.NumberFormatter.Style.CURRENCY);

// Configure the current locale info.
f.setLocale('en-US');
f.setCountryCode('US');
f.setCurrencyCode('USD');

// Showing USD in US uses abbreviated currency.
f.format(6.17);  // '$6.17'

// Showing CAD in US uses fully-qualified currency.
f.setCurrencyCode('CAD');
f.format(6.17);  // 'CA$6.17'

// Showing CAD in CA again uses abbreviated currency.
f.setLocale('en-CA');
f.setCountryCode('CA');
f.format(6.17);  // '$6.17'

// Showing CAD in CA to a French speaker uses correct formatting.
f.setLocale('fr-CA');
f.format(6.17);  // '6,17 $'

// You may customize the behavior of NumberFormatter to achieve whatever
// number formatting you need using the setter methods for the various
// settings, or you can use the {@link NumberFormatter#positiveFormat} and
// {@link NumberFormatter#negativeFormat} shorthand templates.

var f = new FieldKit.NumberFormatter();

// Using this template string…
f.setPositiveFormat('¤#0.00');

// …is equivalent to this:
f.setPositivePrefix('¤');
f.setPositiveSuffix('');
f.setMinimumIntegerDigits(1);
f.setMinimumFractionDigits(2);
f.setMaximumFractionDigits(2);

// And you can determine what the template string is for however you've
// configured the NumberFormatter:
f.setUsesGroupingSeparator(true);
f.setGroupingSize(2);
f.positiveFormat(); // '¤#,#0.00'
```