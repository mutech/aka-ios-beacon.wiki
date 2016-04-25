Two-way binding connecting the selected segment of the segmented control with the data source.

This binding type is useful if you want to use a segmented control as a single choice control (much like you would use a picker). It might also be interesting to note that the set of choices an dynamically change. The demo application has an example for this setup.

## Binding Source

Any object. If the source value is not contained in the choices collection (see attributes), it is interpreted as "other value".

## Binding Target

A picker view configured with the choices specified in the corresponding binding attributed. The source value is connected to the selected choice.

## Binding Attributes

| Attribute             | Description
|-----------------------|-------------------------------------------
| choices (required)    | (KeyPath) A key path expected to evaluate to an array or set of objects
| title                 | (KeyPath) that references, relative to the current choice, the source value to be used as choice title. You can define the attributes documented for [[UILabel_textBinding]] to define formatters or other customizations.
| titleForUndefinedValue | (KeyPath or String) the text to use for choices with an undefined (NSNull) choice value
| titleForOtherValue    | (KeyPath or String) the text to use for other values (a value that is not contained in the choices set).
