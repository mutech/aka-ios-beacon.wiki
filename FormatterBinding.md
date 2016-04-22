Property binding that specifies and optionally customizes a copy of an instance of NSFormatter.

## Binding Source

You can specify a class like `<MyCustomFormatter>` or a key path referencing an NSFormatter instance like `$root.myCustomFormatterInstance`.

If you specify the formatter using its class name, the corresponding formatter class has to be instantiatable using the `new` class method.

If you specify the formatter using a key path and also define attributes, the binding will create a copy of the formatter (to ensure that the original formatter is not modified by the binding).

## Binding Target

A property of type NSFormtter

## Binding Attributes

### Predefined Attributes

| Attribute             | Description
|-----------------------|-------------------------------------------
| formattingContext     | NSFormattingContext, f.e. $enum.ListItem or $enum.BeginningOfSentence

### Dynamic Attributes

The formatter binding supports dynamic attributes, which it will use by assigning attribute values to properties of formatter. For example, if the formatter has a property `myFancyStyle`, you can customize its value by specifying a binding attribute `myFancyStyle`.

If you need your own enumeration or option types to use dynamic attributes, you can register these enumeration types and use them like `$enum.MyEnumeration.MyValue`. You can register your type like so:

```
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        [AKABindingExpressionSpecification registerEnumerationType:@"MyEnumerationType"
                                                  withValuesByName:@{ @"Name1": @(Value1), ... }];
    });
```

## Related Bindings

[[NumberFormatterBinding]], [[DateFormatterBinding]], [[UILabel_textBinding]]