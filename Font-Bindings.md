# Font Bindings

_This feature is still experimental (as is this documentation ;-). Please note that automatic dynamic type does not work in the simulator, apparently due to a bug there)._

Font bindings are exposed for UILabel, UITextField and UITextView. Other views may be supported in future versions. The binding itself works with any view that has a "font" property of type UIFont.

## Use Cases

Font bindings have three main objectives.
* Support automatic resizing of fonts using text styles in response to content size change events
* Customize fonts defined using text styles (for example to make a body font bold or italic)
* well and of course support binding fonts generally.

### Automatic Dynamic Type

The AKABindingBehavior listens to content size change notifications and will notify all font bindings which will resize fonts accordingly.

This currently only works for fonts which use text styles (such as Body, Headline, Title1, ...).

To use automatic dynamic type, you have two choices:

* Specify the font using font bindings: `{ textStyle: $enum.Body }`.
* Setup the font using IB's font property and add an empty font binding expression `{}`

### Customizing fonts using text styles

To change the appearance of a **Body**, for example making it bold and italic, define a font binding like this:

```
{ traits: { $options{TraitBold, TraitItalic} } }
```

You can also specify the text style (overriding whatever font is defined in the font property):

```
{ textStyle: $enum.Title3, traits: $options{TraitBold, TraitItalic} }
```