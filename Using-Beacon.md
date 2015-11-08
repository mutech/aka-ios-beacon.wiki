## Getting started

See project README or in short add `pod AKABeacon, :head` to your Podfile to integrate Beacons and take a look at the examples or watch the introduction video.

## Binding expressions explained

Binding expressions consist of a *primary expression* which defines the binding source (where the data is coming from) and *attributes* which provide additional information which is either required by the binding or which customizes the behavior of the binding. Both the primary expression and attributes are optional.

```
<bindingExpression> ::= <primaryExpression>? ( '{' <attributeList>? '}' )?

<attributeList> ::= <attribute> | <attributeList> ',' <attribute>

<attribute> ::= <identifier> | <identifier> ':' <bindingExpression>
```

As you can see, attribute values are also binding expressions, so they can have their own attributes.

Some primary types need support from the attribute specification, see below. For these types, attribute values can be specified in addition to parameters, for example: `$CGPoint { x:0, y:0, someAttribute:"value" }`, where `x` and `y` actually define the point coordinates.

### Primary expression types

There are two categories of primary expressions, constant expressions and key path expressions which need a context to provide their value (arrays may be one or the other, depending on their content).

Key path expressions use a slightly extended syntax, you can prefix them with nothing, "$data." or "$root.". $data is the current data context, "$root" is the top-level (form-) data context. See the section about "Data contexts"

Beacon currently supports the following types

 Beacon type  | Examples                                    | Objective-C type     
--------------|---------------------------------------------|----------------------
 KeyPath      | name, model.value, $data.name, $root.top    | id (any type)
 Boolean      | $true, $false                               | NSNumber (BOOL)      
 Integer      | 123, -4                                     | NSNumber (long long) 
 Double       | .0, 1., .3e-5                               | NSNumber (double)    
 String       | "a\nb\tc"                                   | NSString             
 Class        | &lt;NSNumberFormatter&gt;                   | Class
 Enum         | $enum.Value, $enum.Type.Value               | id (any type)
 Options      | $options{Value1,V2,V3} $options.Type{Value} | NSNumber (long long)
 Array        | [ v1{ A1:4 }, v2, $true, "Hey!" ]           | NSArray<AKABindingExpression> 
 CGPoint      | $CGPoint { x:1, y:2 }                       | NSValue (CGPoint)
 CGSize       | $CGSize { w:10, h:20 }, $CGSize{width:1,h2} | NSValue (CGSize)
 CGRect       | $CGRect { x:1, y:2, w:3, h:4 }              | NSValue (CGRect)
 CGColor      | $CGColor { r:255, g:255, b:255, a:255 }     | CGColor
 UIColor      | $UIColor { r:255, g:255, b:255, a:255 }     | UIColor
 UIFont       | $UIFont { name:"Courier new", size:15.0 }   | UIFont
 

## Supported control and view bindings

...

# Binding Contexts, Data Contexts

Binding contexts are used to evaluate key path expressions to their referenced values. Anything that implements the protocol AKABindingContext can be used as binding context. A binding context references a data context which is used as target for key path evaluation. A binding context references a data context, provides methods to evaluate key paths and to ascend the context hierarchy. A data context is the data (your model data or view model).

If you are using AKAFormViewController's, bindings will be set up by default to use the view controller as root data context, in MVVM terms, the view controller would serve as view model.

The data context is by default inherited by views and their bindings. If you use a collection binding, for example in a dynamic placeholder table view cell, the data context for bindings inside that cell will change to the collection item that is displayed.