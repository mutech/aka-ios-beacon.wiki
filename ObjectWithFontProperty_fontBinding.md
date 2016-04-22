Customization binding that customizes the UIFont of the target object's font property.

The main feature for font bindings is that they support automatic resizing of dynamic type fonts. If a font binding uses a text style, the binding will be notified (by the view controllers binding behavior) when the user changes the content size category and in response will update the target font property.

Font bindings can also, to some extend, be used to customize dynamic type fonts. You can for example use the italic version of a text style using a binding expression `{ textStyle: Body, traits: $options{TraitItalic}}`.

## Binding Source

You can specify a key path referencing an NSDictionary, UIFont or UIFontDescriptor object or leave the primary binding expression empty.

If you specify a source value, it will be converted to a UIFontDescriptor that can be customized with attributes as specified below. If you do not specify a source value, customization applies to the UIFont object of the binding target property (the value of the binding target before the binding starts observing changes.

## Binding Target

The `font` property of the target object. Please note that other than in most binding types, the font binding uses the initial binding target value as basis for font customizations (unless you specified a binding source).

## Binding Attributes

### Inherited Attributes

| Attribute                               | Description
|-----------------------------------------|-------------------------------------------
| family                                  | (String) font family
| name                                    | (String) font name
| face                                    | (String) font face
| visibleName                             | (String)
| size                                    | (CGFloat) the font's point size
| fixedAdvance                            | (CGFloat) fixed advance
| textStyle                               | $enum.Headline, Subheadline, Body, Footnote, Caption1, Caption2, Callout, Title1, Title2, Title3
| traits                                  | $enum.TraitItalic, TraitBold, TraitExpanded, TraitCondensed, TraitMonoSpace, TraitVertical, TraitUIOptimized, TraitTightLeading, TraitLooseLeading, ClassUnkown, ClassOldStyleSerifs, ClassTransitionalSerifs, ClassMordernSerifs, ClassClarendonSerifs, ClassSlabSerifs, ClassFreeformSerifs, ClassSansSerif, ClassOrnamentals, ClassScripts, ClassSymbolic
| weight                                  | (CGFloat) or $enum.UltraLight, Thin, Light, Regular, Medium, Semibold, Bold, Heavy, Black 
| width                                   | (CGFloat)
| slant                                   | (CGFloat)