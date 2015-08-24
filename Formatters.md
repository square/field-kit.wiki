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

#### Methods

##### <a name="allowsFloats" href="Formatters#allowsFloats">#</a> allowsFloats()
> @returns {boolean}
>
> Gets whether this formatter will parse float number values. This value does not apply to formatting. To prevent formatting floats, set maximumFractionDigits to 0.

##### <a name="setAllowsFloats" href="Formatters#setAllowsFloats">#</a> setAllowsFloats([_allowsFloats_])
> @param {boolean} allowsFloats  
> @returns {NumberFormatter}  
>
> Sets whether this formatter will parse float number values.

##### <a name="alwaysShowsDecimalSeparator" href="Formatters#alwaysShowsDecimalSeparator">#</a> alwaysShowsDecimalSeparator()
> @returns {boolean}
>
> Gets whether this formatter should show the decimal separator.

##### <a name="setAlwaysShowsDecimalSeparator" href="Formatters#setAlwaysShowsDecimalSeparator">#</a> setAlwaysShowsDecimalSeparator([_bool_])
> @param {boolean} alwaysShowsDecimalSeparator  
> @returns {NumberFormatter} 
>
> Sets whether this formatter will show the decimal separator.

##### <a name="countryCode" href="Formatters#countryCode">#</a> countryCode()
> @returns {string}
>
> Gets the country code for formatter.

##### <a name="setCountryCode" href="Formatters#setCountryCode">#</a> setCountryCode([_countryCode_])
> @param {string} countryCode  
> @returns {NumberFormatter}
>
> Sets the country code for formatter.

##### <a name="currencyCode" href="Formatters#currencyCode">#</a> currencyCode()
> @returns {string}
>
> Gets the currency code for formatter.

##### <a name="setCurrencyCode" href="Formatters#setCurrencyCode">#</a> setCurrencyCode([_currencyCode_])
> @param {string} currencyCode  
> @returns {NumberFormatter}
>
> Sets the currency code for formatter.

##### <a name="currencySymbol" href="Formatters#currencySymbol">#</a> currencySymbol()
> @returns {string}
>
> Gets the currency symbol for formatter.

##### <a name="setCurrencySymbol" href="Formatters#setCurrencySymbol">#</a> setCurrencySymbol([currencySymbol])
> @param {string} currencySymbol  
> @returns {NumberFormatter}
>
> Sets the currency symbol for formatter.






##### <a name="decimalSeparator" href="Formatters#decimalSeparator">#</a> decimalSeparator()
> @returns {string}
>
> Gets the decimal separator for formatter.

##### <a name="setDecimalSeparator" href="Formatters#setDecimalSeparator">#</a> setDecimalSeparator([_decimalSeparator_])
> @param {string} decimalSeparator  
> @returns {NumberFormatter}
>
> Sets the decimal separator for formatter.

##### <a name="exponent" href="Formatters#exponent">#</a> exponent()
> @returns {string}
>
> Gets the number of decimal places to shift numbers before formatting.

##### <a name="setExponent" href="Formatters#setExponent">#</a> setExponent([_exponent_])
> @param exponent  
> @returns {NumberFormatter}
>
> Sets the number of decimal places to shift numbers before formatting.

##### <a name="groupingSeparator" href="Formatters#groupingSeparator">#</a> groupingSeparator()
> @returns {string}
>
> Gets the grouping separator for formatter.

##### <a name="setGroupingSeparator" href="Formatters#setGroupingSeparator">#</a> setGroupingSeparator([_groupingSeparator_])
> @param {string} groupingSeparator  
> @returns {NumberFormatter}
>
> Sets the grouping separator for formatter.

##### <a name="groupingSize" href="Formatters#groupingSize">#</a> groupingSize()
> @returns {number}
>
> Gets the grouping size for formatter.
 
##### <a name="setGroupingSize" href="Formatters#setGroupingSize">#</a> setGroupingSize([_groupingSize_])
> @param {number} groupingSize  
> @returns {NumberFormatter}
>
> Sets the grouping size for formatter.
 
##### <a name="internationalCurrencySymbol" href="Formatters#internationalCurrencySymbol">#</a> internationalCurrencySymbol()
> @returns {string}
>
> Gets the international Currency Symbol for formatter.

##### <a name="setInternationalCurrencySymbol" href="Formatters#setInternationalCurrencySymbol">#</a> setInternationalCurrencySymbol([_internationalCurrencySymbol_])
> @param {string} internationalCurrencySymbol  
> @returns {NumberFormatter}
>
> Sets the international Currency Symbol for formatter.

##### <a name="isLenient" href="Formatters#isLenient">#</a> isLenient()
> @returns {boolean}
>
> Gets if the formatter is lenient.

##### <a name="setLenient" href="Formatters#setLenient">#</a> setLenient([_lenient_])
> @param {boolean} lenient  
> @returns {NumberFormatter}
>
> Sets if the formatter is lenient.

##### <a name="locale" href="Formatters#locale">#</a> locale()
> @returns {string}
>
> Gets the locale identifier for which this formatter is currently configured to format strings. This setting controls default settings such as the grouping separator character, decimal separator character, placement of currency and percent symbols, etc.

##### <a name="setLocale" href="Formatters#setLocale">#</a> setLocale([_locale_])
> @param {string} locale  
> @returns {NumberFormatter}
>
> Sets the locale identifier for which this formatter is currently configured to format strings. This setting controls default settings such as the grouping separator character, decimal separator character, placement of currency and percent symbols, etc.
 
##### <a name="maximum" href="Formatters#maximum">#</a> maximum()
> @returns {number}
>
> Gets the maximum of the formatter.

##### <a name="setMaximum" href="Formatters#setMaximum">#</a> setMaximum([_max_])
> @param {number} max  
> @returns {NumberFormatter}
>
> Sets the maximum of the formatter.
  
##### <a name="minimum" href="Formatters#minimum">#</a> minimum()
> @returns {number}
>
> Gets the minimum of the formatter.

##### <a name="setMinimum" href="Formatters#setMinimum">#</a> setMinimum([min])
> @param {number} min  
> @returns {NumberFormatter}
>
> Sets the minimum of the formatter.

##### <a name="maximumFractionDigits" href="Formatters#maximumFractionDigits">#</a> maximumFractionDigits()
> @returns {number}
>
> Gets the maximum Fraction Digits of the formatter.

##### <a name="setMaximumFractionDigits" href="Formatters#setMaximumFractionDigits">#</a> setMaximumFractionDigits([maximumFractionDigits])
> @param {number} maximumFractionDigits  
> @returns {NumberFormatter}
>
> Sets the maximum Fraction Digits of the formatter.

##### <a name="minimumFractionDigits" href="Formatters#minimumFractionDigits">#</a> minimumFractionDigits()
> @returns {number}
>
> Gets the minimum Fraction Digits of the formatter.

##### <a name="setMinimumFractionDigits" href="Formatters#setMinimumFractionDigits">#</a> setMinimumFractionDigits([minimumFractionDigits])
> @param {number} minimumFractionDigits  
> @returns {NumberFormatter}
>
> Sets the minimum Fraction Digits of the formatter.
 
##### <a name="maximumIntegerDigits" href="Formatters#maximumIntegerDigits">#</a> maximumIntegerDigits()
> @returns {number}
>
> Gets the maximum Integer Digits of the formatter.

##### <a name="setMaximumIntegerDigits" href="Formatters#setMaximumIntegerDigits">#</a> setMaximumIntegerDigits([maximumIntegerDigits])
> @param {number} maximumIntegerDigits  
> @returns {NumberFormatter}
>
> Sets the maximum Integer Digits of the formatter.
 
##### <a name="minimumIntegerDigits" href="Formatters#minimumIntegerDigits">#</a> minimumIntegerDigits()
> @returns {number}
>
> Gets the minimum Integer Digits of the formatter.

##### <a name="minimumIntegerDigits" href="Formatters#minimumIntegerDigits">#</a> minimumIntegerDigits([minimumIntegerDigits])
> @param {number} minimumIntegerDigits  
> @returns {NumberFormatter}
>
> Sets the minimum Integer Digits of the formatter.
 
##### <a name="minusSign" href="Formatters#minusSign">#</a> minusSign()
> @returns {?string}
>
> Gets the minus sign used for negative numbers in some locales.

##### <a name="setMinusSign" href="Formatters#setMinusSign">#</a> setMinusSign([minusSign])
> @param {?string} minusSign  
> @returns {NumberFormatter}
>
> Sets the minus sign used for negative numbers in some locales.
  
##### <a name="negativeFormat" href="Formatters#negativeFormat">#</a> negativeFormat()
> @returns {string}
>
> Gets the negative number format string for the current settings. For example, changing `minimumFractionDigits` from 0 to 3 would change this value from "-#" to "-#.000".

##### <a name="setNegativeFormat" href="Formatters#setNegativeFormat">#</a> setNegativeFormat([negativeFormat])
> @param {string} negativeFormat  
> @returns null
>
> Configures this number formatter according to the given format string. For most usages you should simply use {@link NumberFormatter#setPositiveFormat} and configure the negative prefix and suffix separately.

##### <a name="negativeInfinitySymbol" href="Formatters#negativeInfinitySymbol">#</a> negativeInfinitySymbol()
> @returns {string}

##### <a name="setNegativeInfinitySymbol" href="Formatters#setNegativeInfinitySymbol">#</a> setNegativeInfinitySymbol(negativeInfinitySymbol)
> @param {string} negativeInfinitySymbol  
> @returns {NumberFormatter}

##### <a name="negativePrefix" href="Formatters#negativePrefix">#</a> negativePrefix()
> @returns {string}

##### <a name="setNegativePrefix" href="Formatters#setNegativePrefix">#</a> setNegativePrefix(prefix)
> @param {string} prefix  
> @returns {NumberFormatter}

##### <a name="negativeSuffix" href="Formatters#negativeSuffix">#</a> negativeSuffix()
> @returns {string}

##### <a name="setNegativeSuffix" href="Formatters#setNegativeSuffix">#</a> setNegativeSuffix(prefix)
> @param {string} prefix  
> @returns {NumberFormatter}

##### <a name="notANumberSymbol" href="Formatters#notANumberSymbol">#</a> notANumberSymbol()
> @returns {string}

##### <a name="setNotANumberSymbol" href="Formatters#setNotANumberSymbol">#</a> setNotANumberSymbol(notANumberSymbol)
> @param {string} notANumberSymbol  
> @returns {NumberFormatter}

##### <a name="nullSymbol" href="Formatters#nullSymbol">#</a> nullSymbol()
> @returns {string}

##### <a name="setNullSymbol" href="Formatters#setNullSymbol">#</a> setNullSymbol(nullSymbol)
> @param {string} nullSymbol  
> @returns {NumberFormatter}

##### <a name="numberStyle" href="Formatters#numberStyle">#</a> numberStyle()
> @returns {NumberFormatter.Style}
>
> Gets the number style used to configure various default setting values.

##### <a name="setNumberStyle" href="Formatters#setNumberStyle">#</a> setNumberStyle(numberStyle)
> @param {string} numberStyle  
> @returns {NumberFormatter}
>
> Sets the number style used to configure various default setting values.

##### <a name="percentSymbol" href="Formatters#percentSymbol">#</a> percentSymbol()
> @returns {string}

##### <a name="setPercentSymbol" href="Formatters#setPercentSymbol">#</a> setPercentSymbol(percentSymbol)
> @param {string} percentSymbol  
> @returns {NumberFormatter}

##### <a name="plusSign" href="Formatters#plusSign">#</a> plusSign()
> @returns {string}
>
> Gets the plus sign used in positive numbers in some locales.

##### <a name="setPlusSign" href="Formatters#setPlusSign">#</a> setPlusSign(plusSign)
> @param {?string} plusSign  
> @returns {NumberFormatter}
>
> Sets the plus sign used in positive numbers in some locales.

##### <a name="positiveFormat" href="Formatters#positiveFormat">#</a> positiveFormat()
> @return {string}
>
> Gets the positive number format string for the current settings. For
> example, changing `minimumFractionDigits` from 0 to 3 would change this
> value from "#" to "#.000".

##### <a name="setPositiveFormat" href="Formatters#setPositiveFormat">#</a> setPositiveFormat('00.000')
> @param positiveFormat
>
> Configures this number formatter according to the given format string.

##### <a name="positiveInfinitySymbol" href="Formatters#positiveInfinitySymbol">#</a> positiveInfinitySymbol()
> @returns {string}

##### <a name="setPositiveInfinitySymbol" href="Formatters#setPositiveInfinitySymbol">#</a> setPositiveInfinitySymbol(positiveInfinitySymbol)
> @param {string} positiveInfinitySymbol  
> @returns {NumberFormatter}

##### <a name="positivePrefix" href="Formatters#positivePrefix">#</a> positivePrefix()
> @returns {string}

##### <a name="setPositivePrefix" href="Formatters#setPositivePrefix">#</a> setPositivePrefix(prefix)
> @param {string} prefix  
> @returns {NumberFormatter}

##### <a name="positiveSuffix" href="Formatters#positiveSuffix">#</a> positiveSuffix()
> @returns {string}

##### <a name="setPositiveSuffix" href="Formatters#setPositiveSuffix">#</a> setPositiveSuffix(prefix)
> @param {string} prefix  
> @returns {NumberFormatter}

##### <a name="roundingMode" href="Formatters#roundingMode">#</a> roundingMode()
> @returns {Function}

##### <a name="setRoundingMode" href="Formatters#setRoundingMode">#</a> setRoundingMode(roundingMode)
> @param {Function} roundingMode  
> @returns {NumberFormatter}

##### <a name="usesGroupingSeparator" href="Formatters#usesGroupingSeparator">#</a> usesGroupingSeparator()
> @returns {boolean}

##### <a name="setUsesGroupingSeparator" href="Formatters#setUsesGroupingSeparator">#</a> setUsesGroupingSeparator(usesGroupingSeparator)
> @param {boolean} usesGroupingSeparator  
> @returns {NumberFormatter}

##### <a name="zeroSymbol" href="Formatters#zeroSymbol">#</a> zeroSymbol()
> @returns {string}

##### <a name="setZeroSymbol" href="Formatters#setZeroSymbol">#</a> setZeroSymbol(zeroSymbol)
> @param {string} zeroSymbol  
> @returns {NumberFormatter}