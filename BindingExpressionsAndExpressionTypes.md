# Binding Expression Syntax and Expression Types

## Examples

All bindings use a DSL (domain specific language). This is the most ambivalent feature of Beacon, because it's a rather powerful mechanism but also rather difficult to use, because there is no auto completion in Xcode and binding expressions can become somewhat complex (f.e. the data source binding for table views).

Don't be scared however, for most use cases, binding expressions are not too complex. Here three example upfront:

### Example: Key Path Binding Expression

```
person.name
```
This just references the value at the key path. You could have specified `$data.person.name` too, which is the same thing if the current data context is the top level context or `$root.person.name` to get a key path relative to the top level view model.

### Example: Formatted Text

In addition to the source data, binding expressions can specify binding attributes to provide additional information or to customize the behavior of a binding. Attributes are nested binding expressions

Labels support formatters, here an example where a label uses a shared formatter that is provided by the view model:

```
account.balance { numberFormatter: $root.pathToSharedFormatters.currencyFormatter }
```

You can also create a custom formatter on the fly by just providing its configuration:

```
account.balance { numberFormatter: { numberStyle: .CurrencyStyle } }
```

## Binding Expression Syntax

Binding expressions consist of a **primary expression** which defines the **binding source** (where the data is coming from) and **attributes** which provide additional information which is either required by the binding or which customizes the behavior of the binding.

Both are optional, if neither is specified (empty binding expression) no binding will be created.

Here is a grammar fragment:

```
<bindingExpression> ::= <primaryExpression>? ( '{' <attributeList>? '}' )?

<attributeList> ::= <attribute> | <attributeList> ',' <attribute>

<attribute> ::= <identifier> | <identifier> ':' <bindingExpression> | <optionsValue>

<optionsValue> ::= '.' <identifier>
```

As you can see, attribute values are also binding expressions, so they can have their own attributes.

For some primary types (structures) the constant values are specified as parameters in the attribute part of the expression. For these types, attribute values can be specified in addition to parameters, for example: `$CGPoint { x:0, y:0, someAttribute:"value" }`, where `x` and `y` are parameters for the CGPoint and "someAttribute" is an attribute. 

### Primary expression types

There are two categories of primary expressions, constant expressions and key path expressions. Key path expressions need a binding context to provide their value (arrays may be constant or not, depending on their content).

Key path expressions use a slightly extended syntax, you can prefix them with "$data." or "$root.". $data is the current data context, "$root" is the top-level (form-) data context. See the section about "Data contexts". These are called scopes. If no scope is specified, $data is assumed (unless otherwise specified). 

Beacon currently supports the following types:

#### Expression Types Overview

 Beacon type  | Examples                                    | Objective-C type     
--------------|---------------------------------------------|----------------------
 KeyPath      | name, model.value, $data.name, $root.top    | id (any type)
 Boolean      | $true, $false                               | NSNumber (BOOL)      
 Integer      | 123, -4                                     | NSNumber (long long) 
 Double       | .0, 1., .3e-5                               | NSNumber (double)    
 String       | "a\nb\tc"                                   | NSString             
 Class        | &lt;NSNumberFormatter&gt;                   | Class
 Enum         | .Value, $Type.Value                         | id (any type)
 Options      | {.Value1, .Value2} $Type{.Value}            | NSNumber (long long)
 Array        | [ v1{ A1:4 }, v2, $true, "Hey!" ]           | NSArray<AKABindingExpression> 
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
$control     | `$control` represents the `AKAControl` instance that is managing the binding. You usually don't need this.

#### Enumeration and Options Expressions

...

Please note that the old syntax for enumeration (`$enum.Type.Value`) and options (`$options.Type {Value}`) types is still working but will probably be removed in some future version.