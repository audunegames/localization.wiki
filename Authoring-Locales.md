A **Locale Asset** is the base of the localization process and contains metadata and a table of localized strings. A locale asset can be created in one of the following ways:

- Creating a text asset with the `.locale` extension. The scripted importer of the package will import this as a locale asset using the parser specified in the `Locale Filer Format` field. Currently only locales in the TOML format are supported.
- Creating a Locale asset using the **Assets > Create > Audune > Localization > Locale** menu.

The text asset approach is recommended, because editing the asset this way is more extensible and efficient than editing the scriptable object.

> Example of a locale text asset defined in the TOML format
```toml
# The code of the locale, specified as an IETF language tag
code = "nl"

# The names of the locale
english_name = "Dutch"
native_name = "Nederlands"

# Alternative codes that are accessible via scripting
alt_codes = {steam = "dutch"}

# Formats for formatting messages, specified as C# number formats
number_format = {decimal = '0.##', percent = '0.##%', currency = 'c'}
date_format = {short = 'd', long = 'D'}
time_format = {short = 't', long = 'T'}

# Example of a string table
[strings.ui.main_menu]
play = "Game spelen"
options = "Opties"
quit = "Game afsluiten"
```

## Strings and arguments

The main part of a locale asset is its strings table. To add new strings to a locale asset, open the asset in your favorite text editor, and add the desired strings in a new `[strings.<name>]` table.

You can add arguments to any string to set while formatting the string. These are defined using an extended version of the [ICU message format](https://lokalise.com/blog/complete-guide-to-icu-message-format/) developed by the Unicode consortium. Arguments are defined by putting the argument name between curly brackets in the string, i.e. `{argument}`. 

The following sections describe the types of arguments are supported. By default the localization system uses a default format for the type of the argument if you don't specify a specific format:

- `int`,  `float`: Will be formatted as if the format were `{argument, number, decimal}`.
- `DateTime`: Will be formatted as if the format were `{argument, date, short}`.
- `ILocalizedString`: Will be formatted as if the format were `{=argument}`.
- Any other object will be converted to a string using its `ToString()` method.

### Numbers

To format a number argument, use the `{argument, number}` format. The supported styles for a number format are:

- `{argument, number, decimal}`: Formats the number as a decimal number, e.g. *1.23*. This is the default format if just `{argument, number}` is defined.
- `{argument, number, percent}`: Formats the number as a percent number, e.g. *123%*.
- `{argument, number, currency}`: Formats that number as a currency, e.g. *$1.23*.

### Dates and times

The format a date or a time argument, use the `[argument, date}` or `[argument, time}` format. The supported styles for a date or time format are:

- `{argument, date, short}`: Formats the date component as a short date, e.g. *9/8/2024*. This is the default format if just `{argument, date}` is defined.
- `{argument, date, long}`: Formats the date component as a long date, e.g. *Sunday, September 8, 2024*.
- `{argument, time, short}`: Formats the time component as a short time, e.g. *2:18 PM*. This is the default format if just `{argument, time}` is defined.
- `{argument, time, long}`: Formats the time component as a long time, e.g. *2:18:58 PM*.

### Plurals and ordinals

The `{argument, plural, ...}` and `[argument, selectOrdinal, ...}` formats are used to pluralize a localized string based on the amount of the number argument. Each language has its own plural rules, which are embedded in the localization package, and are defined by the [CLDR](https://www.unicode.org/cldr/charts/43/supplemental/language_plural_rules.html) developed by the Unicode consortium.

Both formats use the style `{argument, plural/selectOrdinal, <quantifier> {<text>}}`, where `quantifier` can be one of `zero`, `one`, `two`, `few`, `many`, or `other`, dependent on the target language. The CLDR specifies which quantifiers can be used for each language, e.g. English only uses `one` and `other`.

In the `<text>` string the `#` character can be used to print the actual amount of the argument.

> Example of plural and ordinal formats in English
```
{amount, plural, one {There is one apple on the table.} other {There are # apples on the table.}}

{rank, selectOrdinal, one {You entered first place, you won!} other {You entered # place, better luck next time!}}
```

### Selectors

The `{argument, select, ...}` format is used to select different text based on the contents of a string argument.

The format uses the style `{argument, select, <value> {<text>}}` format, where `value` is a string value made up of lowercase letters.

> Example of select format in English
```
{pronoun, select, he {He invited you to his party.} she {She invited you to her party.} they {They invited you to their party.}}
```
### References to other strings

To reference another string, use the `{=path}` format, where `path` is the path of the string. This will format the referenced string inline, inheriting the arguments from the current string.

### Functions

To format the result of executing a function of the localization function, use the `{$function: argument}` format, where `function` is the name of the function and `argument` is an optional argument to the function. If a function does not take an argument, you can use the shorthand `{$function}` format.

The following functions are predefined in the localization system:

- `{$asset: path}`: Prints the contents of a text asset located in a *Resources* folder at the path specified by `path`. This is equivalent to executing the `FormatAsset(string)` function of the localization system.

- `{$productName}`: Prints the value of `[Application.productName](https://docs.unity3d.com/ScriptReference/Application-productName.html)` as set in the Player Settings.
- `{$companyName}`: Prints the value of `[Application.companyName](https://docs.unity3d.com/ScriptReference/Application-companyName.html)` as set in the Player Settings.
- `{$version}`: Prints the value of `[Application.version](https://docs.unity3d.com/ScriptReference/Application-version.html)` as set in the Player Settings.
- `{$unityVersion}`: Prints the value of `[Application.unityVersion](https://docs.unity3d.com/ScriptReference/Application-unityVersion.html)` as set in the Player Settings.

To add a custom function to the localization function, use the `RegisterFunction(string, MessageFunction)` method of the localization system.

> Example of adding custom functions
```cs
void AddCustomFunction()
{
	// Add an "upper" function that converts the whole string to upper case
	LocalizationSystem.current.RegisterFunction("upper",
		text => text.ToUpperCase());

	// Add a "desert" function that fancifies the text
	LocalizationSystem.current.RegisterFunction("desert",
		text => $"ⲯ﹍︿﹍︿﹍ {text} ﹍ⲯ﹍ⲯ﹍︿﹍☼");

	// Add a "shrug" function that prints the shrug kaomoji
	LocalizationSystem.current.RegisterFunction("shrug",
		text => "¯\\_(ツ)_/¯");
}
```

## Locale explorer

The localization package comes with a locale explorer that can be opened from the **Tools > Audune Localization > Locale Explorer** menu or the `Ctrl+Shift+Alt+L` keyboard shortcut. From here you can navigate to and open the defined locale assets.

If you double click on a string or use the **Find References** context menu option, the localized string explorer will open and show where the particular string is used in the Unity project.