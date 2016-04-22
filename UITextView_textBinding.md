Two-way binding that connects a source object with the text property of a text view.

## Binding Source

You can specify a key path to a string property to reference source values.

## Binding Target

The binding targets the `text` property of the bound UITextView and also acts as `delegate` for the text field. You can still attach a UITextViewDelegate to the text view. The binding will act as delegate proxy and forward delegate method calls to your delegate.

## Binding Attributes

Please note that (currently) the text view binding does not support formatter or replacement attributes. The reason is that this functionality does not seem to make a lot of sense for formatted text. If you need that functionality, you can use a formatter in your view models getter and setter method that implements the binding source (or file an issue describing your use case).

### Inherited Attributes

| Attribute                               | Description
|-----------------------------------------|-------------------------------------------
| liveModelUpdates                        | (Boolean) Determines whether the model value should be updated while editing, whenever the input text can be converted into a valid source value. 
| autoActivate                            | (Boolean) Determines whether this text field can be automatically activated if the container control is activated.
| KBActivationSequence                    | (Boolean) Determines whether this text field participates in the keyboard activation sequence. If so, an input accessory view providing buttons to navigate to the previous or next control as well as a close button is displayed.