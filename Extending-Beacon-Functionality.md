# Creating new binding types

The most common way to extend beacon is to create a new binding for a view or control.

## UISlider value binding walk-through

The easiest way to get started is by looking at existing code, so let's start with an easy example, UISlider support:

### Declaring the binding property

UISlider+AKAIBBindingProperties.h:

```Objective-C
@interface UISlider (AKAIBBindingProperties)
@property(nonatomic) IBInspectable NSString* valueBinding_aka;
@end
```

This category adds the `valueBinding_aka` property to UISlider. Whenever Beacon extends standard classes with categories, it uses the 'aka_' prefix. For binding properties, the suffix '_aka' is used, because space in the Xcode IB inspector is very limited and you don't want to waste it for a prefix.

Please note that the property has to be declared using the `IBInspectable` marker to be visible for interface builder.

### Implementing the binding property

```Objective-C
@implementation UISlider (AKAIBBindingProperties)

- (NSString*)              valueBinding_aka
{
    AKABindingProvider_UISlider_valueBinding* provider =
        [AKABindingProvider_UISlider_valueBinding sharedInstance];

    return [provider bindingExpressionTextForSelector:@selector(valueBinding_aka)
                                               inView:self];
}

- (void)                 setValueBinding_aka:(opt_NSString)valueBinding
{
    AKABindingProvider_UISlider_valueBinding* provider =
        [AKABindingProvider_UISlider_valueBinding sharedInstance];

    [provider setBindingExpressionText:valueBinding
                           forSelector:@selector(valueBinding_aka)
                                inView:self];
}
```

This is how binding properties are implemented: You get an instance of your binding provider and use it's getter and setter support methods to associate the binding expression with the view.

What happens behind the scenes is that the binding expression will be parsed and validated. If either fails, an exception is thrown (more flexible error handling is coming later). That parsed expression is then stored in the views associated storage. (Remark: if parsing and validation proves to be slow, we're planing to provide a caching mechanism).

If your binding is a two-binding, as is the case here, you also have to implement this:

```Objective-C
- (AKAMutableControlConfiguration*)aka_controlConfiguration
{
    NSString* key = NSStringFromSelector(@selector(aka_controlConfiguration));
    AKAMutableControlConfiguration* result = [self aka_associatedValueForKey:key];

    if (result == nil)
    {
        result = [AKAMutableControlConfiguration new];
        result[kAKAControlTypeKey] = [AKAScalarControl class];
        result[kAKAControlViewBinding] = NSStringFromSelector(@selector(valueBinding_aka));
        [self aka_setAssociatedValue:result forKey:key];
    }

    return result;
}

- (void)aka_setControlConfigurationValue:(id)value forKey:(NSString*)key
{
    AKAMutableControlConfiguration* mutableConfiguration = (AKAMutableControlConfiguration*)self.aka_controlConfiguration;

    if (value == nil)
    {
        [mutableConfiguration removeObjectForKey:key];
    }
    else
    {
        mutableConfiguration[key] = value;
    }
}
@end
```

This is a bit ugly and will probably be refactored. What it does is to provide a configuration for the AKAControl, which manages the state of both view and model and controls or channels the communication with the form to which your control view will belong.

What you are doing here is:
* Create a control configuration
* Specify which kind of AKAControl is managing the control view and its bindings (in most cases this will be a scalar control).
* Specify which of the views bindings is the control binding (the one that can change model values).
* Implement a setter for control configuration items.

Please note that any view can only have one control binding (in other words, one two-way binding). That's not a problem though, since there are composite controls, so you can create complex views consisting of any number of controls and two-way bindings.