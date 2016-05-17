## Examples

All bindings use a DSL (domain specific language). This is the most ambivalent feature of Beacon, because it's a rather powerful mechanism but also rather difficult to use, because there is no static syntax checking or auto completion in Xcode and binding expressions can become somewhat complex.

However, fear them not, for most use cases, binding expressions are relatively intuitive and simple. Here three example upfront:

### Example: Key Path Binding Expression

```
person.name
```
This just references the value at the key path. You could have specified `$data.person.name` too, which is the same thing if the current data context is the top level context or `$root.person.name` to get a key path relative to the top level view model.

### Example: Formatted Text

In addition to the source data, binding expressions can specify binding attributes to provide additional information or to customize the behavior of a binding. Attributes are nested binding expressions

Labels support formatters, here an example where a label uses a shared formatter that is provided by the view model:

```
account.balance {
  numberFormatter: $root.pathToSharedFormatters.currencyFormatter
}
```

You can also create a custom formatter on the fly by just providing its configuration:

```
account.balance { numberFormatter: { numberStyle: .CurrencyStyle } }
```

### Example: Conditionals

In most situations you can use conditional binding expressions. For example if you want to set the text color of a label (via it's style binding) depending on whether it's positive or negative, you could do that:

```
{
  textColor: $when("$balance < 0" { balance: account.balance }) $MyColors.Red
             $else                                              $MyColors.Black
}
```

The expression inside `when(...)` is a predicate binding (using `[NSPredicate predicateWithFormat...]`) and `$balance` is a substitution value that is bound to `account.balance`.

As a result of such a setting, the text color will adapt to the state of the account's balance.

Please note that this is different from:

```
{ textColor: $when("account.balance < 0") $MyColor.Red $else $MyColors.Black
```

which would initially deliver the same result but the conditional expression would not be notified about changes of the `account.balance` key path.

## Binding Expression Syntax

Binding expressions consist of a **primary expression** which defines the **binding source** (where the data is coming from) and **attributes** which provide additional information which is either required by the binding or which customizes the behavior of the binding.

Both are optional, if neither is specified (empty binding expression) no binding will be created.

There are a few cases where you want to define a binding expression without attributes and primary expression, you can use `{}` to create such a binding. One such use case is to allow a font binding to automatically update the font size of a dynamic type font.

Here is a grammar fragment:

```
<bindingExpression> ::= <conditionalExpression> | <simpleBindingExpression>

<simpleBindingExpression> ::= <primaryExpression>? ( '{' <attributeList>? '}' )?

<conditionalExpression> ::= ( <whenClause> )+ ( <elseClause> )?

<whenClause> ::= ( '$when(' | '$whenNot(' ) <simpleBindingExpression> ')' <simpleBindingExpression>

<elseClause> ::= '$else' <simpleBindingExpression>

<attributeList> ::= <attribute> | <attributeList> ',' <attribute>

<attribute> ::= <identifier> | <identifier> ':' <bindingExpression> | <optionsValue>

<optionsValue> ::= '.' <identifier>
```

As you can see, attribute values are also binding expressions, so they can have their own attributes.

For some primary types (structures) the constant values are specified as parameters in the attribute part of the expression. For these types, attribute values can be specified in addition to parameters, for example: `$CGPoint { x:0, y:0, someAttribute:"value" }`, where `x` and `y` are parameters for the CGPoint and "someAttribute" is an attribute. 

#### '$' and Key Words

Please note that binding expressions use the '$' character to distinguish scopes, key words, enumeration and option constants and other constructs from key paths. 

### Primary expression types

The primary expression determines the source value of the binding. Beacon supports several different data types to represent constants as well as key paths and literal arrays.

Key path expressions use key-value-observation, so whenever the source value is modified, the binding will update the target. Two-way bindings will also (attempt to) update the source value whenever the target changes. 

Literal arrays itself are constants, but array items are binding expressions and if they in turn use key path expressions, these values might also use KVO and (in case of two-way item bindings) might update the source value. All this depends on the concrete binding type and how it uses array items.

Beacon currently supports the following expression types:

#### Expression Types Overview

 Beacon type                      | Examples                                    | Objective-C type     
----------------------------------|---------------------------------------------|----------------------
 [KeyPath](#key-path-expressions) | name, model.value, $data.name, $root.top    | id (any type, uses KVO)
 [Enum](#enumeration-constants)   | .Value, $Type.Value                         | id (any type)
 [Options](#options-constants)    | {.Value1, .Value2} $Type{.Value}            | NSNumber (long long)
 [Array](#array-expressions)      | [ v1{ A1:4 }, v2, $true, "Hey!" ]           | NSArray<AKABindingExpression> 
 [Boolean](#boolean-constants)    | $true, $false                               | NSNumber (BOOL)      
 [Integer](#integer-constants)    | 123, -4                                     | NSNumber (long long) 
 [Double](#double-constants)      | .0, 1., .3e-5                               | NSNumber (double)    
 [String](#string-constants)      | "a\nb\tc"                                   | NSString             
 [Class](#class-constants)        | &lt;NSNumberFormatter&gt;                   | Class
 CGPoint      | $CGPoint { x:1, y:2 }                       | NSValue (CGPoint)
 CGSize       | $CGSize { w:10, h:20 }, $CGSize{width:1,h2} | NSValue (CGSize)
 CGRect       | $CGRect { x:1, y:2, w:3, h:4 }              | NSValue (CGRect)
 CGColor      | $CGColor { r:255, g:255, b:255, a:255 }     | CGColor
 UIColor      | $UIColor { r:255, g:255, b:255, a:255 }     | UIColor
 UIFont       | $UIFont { name:"Courier new", size:15.0 }   | UIFont

#### Key Path Expressions

Please refer to the documentation of key paths in Apple's Key Value Coding documentation.

Beacon extends key paths by supporting additional scope prefixes:

Scope Prefix | Explanation
-------------|---------------
$data        | `$data` represents the binding expressions context. You need this prefix if the context itself is the data you want to use for bindings, for example if the context is a string and you want to display it in a label.
$root        | `$root` represents the top level binding context. This is for example different from `$data`, if the binding is located in a dynamic table view cell, for top level bindings, `$root` is the same as `$data`. 
$control     | Reserved
$view        | Reserved

**Please note:** You can also use enumeration types as prefix for key paths:

```
$MyEnumeration.Value.someArrayProperty.@avg
```

However, this kind of key path expressions will not be tracking changes (intentionally) and the type of such an expression is Enum and not a KeyPath.

#### Enumeration Constants

Enumerations are sets of values identified by a key (the symbolic value). Beacon has a number of predefined enumeration types corresponding to Cocoa or Foundation enumerations and uses the (shorter) Swift versions as symbolic names.

If a binding specifies the enumeration type of its primary expression or for an attribute, you can use the symbolic name prefixed with a '.' to specify a value like this:

```
.CurrencyStyle
```

In situations where bindings do not specify an enumeration type you have to specify the type explicitly like so:

```
$NSNumberFormatterStyle.CurrencyStyle
```

or more explicitly:

```
$enum.NSNumberFormatterStyle.CurrencyStyle
```

You can also add your own enumeration types like this:

```
@import AKABeacon;
...
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        [AKABindingExpressionSpecification registerEnumerationType:@"MyEnumeration"
                                                  withValuesByName:@{ @"Value1": value1, ... }];
    }
```

and then use it in expressions:

```
$MyEnumeration.Value1
```

Enumerated values can be of any type (id). You can use custom enumerations to provide your binding expressions with shared objects, for example to create a color scheme or shared formatters:

```
@import AKABeacon;
...
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        [AKABindingExpressionSpecification registerEnumerationType:@"AppColors"
                                                  withValuesByName:@{ @"headerColor": someColor, ... }];
        [AKABindingExpressionSpecification registerEnumerationType:@"Default"
                                                  withValuesByName:@{ @"currencyFormatter": someNumberFormatter, ... }];
    }
```

and then use them in binding expressions:

```
... { color: $AppColors.headerColor, numberFormatter: $Default.currencyFormatter, ... }
```

**Note:** You can use enumeration values to replace values of any other (non-array) type. The type validation system for binding expressions has been relaxed to support using custom enumerations to provide a set of globally accessible items such as formatters, fonts, colors. We will probably narrow down the type checking and require custom enumerations to specify which binding expression type their values conform to.

#### Options Constants

An options constant is semantically a set of flags.

The options type is very similar to the enumeration type, except that:

* Option values are restricted to integer numbers (internally using `long long` storage)
* Option values are interpreted as bit masks
* You can specify a union of option values

Please note that every option type also has a corresponding enumeration type with the same name (not vice versa).

If a binding specifies the options type of its primary expression or an attribute, you can specify a value like this:

```
{ .Bold, .Italic }
```

In situations where bindings do not specify an options type you have to specify the type explicitly like so:

```
$UIFontDescriptorSymbolicTraits { .Bold, .Italic }
```

or even more explicitly:

```
$options.UIFontDescriptorSymbolicTraits { .Bold, .Italic }
```

You can also add your own options types like this:

```
@import AKABeacon;
...
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        [AKABindingExpressionSpecification registerOptionsType:@"MyOptions"
                                              withValuesByName:@{ @"Value1": value1, ...}];
    }
```

and then use it in expressions:

```
$MyOptions { .Value1 }
```

and because options types always have a corresponding enumeration type, you can also use enumeration syntax to specify a single option value:

```
$MyOptions.Value1
```

#### Array Expressions

Array expressions are used to specify tuples of binding expressions, for example the sections specification or cell mappings of [[table view data source bindings|UITableView_dataSourceBinding]] use such arrays.

Arrays are specified as comma separated list of binding expressions enclosed in square brackets, for example:

```
[ 1, "two", $true, keyPathWithAttributes { a: "A", b: "B" }, [ nestedArray ], .Value ]
```

Bindings can restrict the set of possible array item types.

Array items can be complex binding expressions and, depending on how the binding uses an array, might be tracking changes for array items using key paths.

#### Boolean Constants

Boolean constants can have two possible values: `$true` and `$false`. Boolean values are internally represented as NSNumber instances.

#### Integer Constants

Integer constants can be specified using integer tokens matching `[+-][0-9]+`. Integer values are internally represented as NSNumber instances using `long long` storage.

#### Double Constants

Double constants can be specified using double tokens matching `[+-][0-9]*\.[0-9]*([eE][+-][0-9]+)?`. Double values are internally represented as NSNumber instances using `double` storage.

#### String Constants

String constants can be specified as text enclosed in double quotes.

The following C-escape sequences are supported:

Escape Sequence | Character Code
----------------|-----------------
\a              | 0x07
\b              | 0x08
\f              | 0x0C
\n              | 0x0A
\r              | 0x0D
\t              | 0x09
\v              | 0x0B
\\              | 0x5C
\'              | 0x27
\"              | 0x22
\?              | 0x3F

#### Class Constants

Class constants represent Objective-C classes and can be expressed using the class name enclosed in angle brackets, for example:

```
<NSNumberFormatter>
```