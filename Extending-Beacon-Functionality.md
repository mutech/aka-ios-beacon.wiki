# Creating new binding types

The most common way to extend beacon is to create a new binding for a view or control.

## UISlider value binding walk-through

> **Note: Defining new binding types has been simplified, we're updating the Wiki when the first release is out; check the sources if you are in a hurry.**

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

## Implementing the Binding Provider

The next step is to implement the binding provider for your binding. The job of a binding provider is to provide bindings and to mediate between binding targets (e.g. views) providing binding expression texts, compiled binding expressions (providing semantic validation info to them) and bindings (providers create and configure binding instances).

Let's see: 

```Objective-C
@interface AKABindingProvider_UISlider_valueBinding : AKABindingProvider
@end
```

Nothing much to do in the interface, just inherit for a binding provider class.

Implementation, first the initialization:

```Objective-C
@implementation AKABindingProvider_UISlider_valueBinding

#pragma mark - Initialization

+ (instancetype)    sharedInstance
{
    static AKABindingProvider_UISlider_valueBinding* instance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        instance = [AKABindingProvider_UISlider_valueBinding new];
    });
    return instance;
}
```

Binding providers are (semantically) stateless singletons (they might cache binding expressions they manage, but that would be transparent). Implementations have to provide a `+sharedInstance` method and should implement it using the dispatch_once pattern.

The next thing you should add is a specification of the supported binding expressions:

```Objective-C
#pragma mark - Binding Expression Validation

- (AKABindingSpecification *)specification
{
    static AKABindingSpecification* result = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        NSDictionary* spec =
        @{ @"bindingType":              [AKABinding_UISlider_valueBinding class],
           @"bindingProviderType":      [AKABindingProvider_UISlider_valueBinding class],
           @"targetType":               [UISlider class],
           @"expressionType":           @(AKABindingExpressionTypeNumber),
           @"attributes":
               @{ @"minimumValue":
                      @{ @"expressionType":  @(AKABindingExpressionTypeNumber),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         @"bindingProperty": @"minimumValue"
                         },
                  @"maximumValue":
                      @{ @"expressionType":  @(AKABindingExpressionTypeNumber),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         @"bindingProperty": @"maximumValue"
                         },
                  },
           };
        result = [[AKABindingSpecification alloc] initWithDictionary:spec basedOn:[super specification]];
    });
    return result;
}

@end
```
AKABindingSpecification supports a JSON'ish syntax to make the specs in code more readable.

The interesting parts here are `expressionTypes` and `attributes`.

`expressionType: @(...Number) specifies that the user can pass number constants or key path expressions as primary binding expression.

`attributes` specifies that the user can provide the attributes minimumValue and maximumValue, that their primary type is number too, they don't have attributes themselves and the provider will assign the value to which minimumValue and maximumValue will evaluate to (at the time when the binding is created) to the properties "minimumValue" and "maximumValue" of the binding instance.

We're nearly done.

## Implementing the binding

The interface looks like this:

```Objective-C
@interface AKABinding_UISlider_valueBinding : AKAControlViewBinding

@property(nonatomic) NSNumber* minimumValue;
@property(nonatomic) NSNumber* maximumValue;

// Convenience:
@property(nonatomic) double numberValue;
@property(nonatomic, readonly) UISlider* uiSlider;

@end
```

The binding declares the properties which will hold the attribute values. They will be automatically set up by the binding provider according to the attribute specifications we saw above.

```Objective-C
@interface AKABinding_UISlider_valueBinding()

@property(nonatomic) float originalValue;
@property(nonatomic) float originalMinimumValue;
@property(nonatomic) float originalMaximumValue;

@property(nonatomic) float previousValue;

@end

@implementation AKABinding_UISlider_valueBinding

#pragma mark - Initialization

- (void)validateTargetView:(req_UIView)targetView
{
    (void)targetView;
    NSParameterAssert([targetView isKindOfClass:[UISlider class]]);
}
```
You should implement validateTargetView: for the sake of robustness. This ensures that your binding is not used on a type of view that it doesn't support. 
```Objective-C

#pragma mark - Binding Target

- (req_AKAProperty)createBindingTargetPropertyForView:(req_UIView)view
{
    NSParameterAssert(view == nil || [view isKindOfClass:[UISlider class]]);

    UISlider* slider = (UISlider*)view;
    self.originalValue = self.previousValue = slider.value;
    self.originalMinimumValue = slider.minimumValue;
    self.originalMaximumValue = slider.maximumValue;

    return [AKAProperty propertyOfWeakTarget:self
                                      getter:
            ^id (id target)
            {
                AKABinding_UISlider_valueBinding* binding = target;
                return @(binding.uiSlider.value);
            }
                                      setter:
            ^(id target, id value)
            {
                AKABinding_UISlider_valueBinding* binding = target;
                if ([value isKindOfClass:[NSNumber class]])
                {
                    binding.uiSlider.value = ((NSNumber*)value).floatValue;
                }
            }
                          observationStarter:
            ^BOOL (id target)
            {
                AKABinding_UISlider_valueBinding* binding = target;
                BOOL result = binding.uiSlider != nil;
                if (result)
                {
                    [binding.uiSlider addTarget:binding
                                         action:@selector(targetValueDidChangeSender:)
                               forControlEvents:UIControlEventValueChanged];
                }
                return result;
            }
                          observationStopper:
            ^BOOL (id target)
            {
                AKABinding_UISlider_valueBinding* binding = target;
                BOOL result = binding.uiSlider != nil;
                if (result)
                {
                    [binding.uiSlider removeTarget:binding
                                            action:@selector(targetValueDidChangeSender:)
                                  forControlEvents:UIControlEventValueChanged];
                    binding.uiSlider.value = self.originalValue;
                    binding.uiSlider.minimumValue = self.originalMinimumValue;
                    binding.uiSlider.maximumValue = self.originalMaximumValue;
                }
                return result;
            }];
}
```
`createBindingTargetPropertyForView:` is the heart of any binding implementation. This will represent the view as an AKAProperty and allows the framework to easily access the 'value' of the view in a uniform fashion (no matter whether you are dealing with a text view, a switch, a slider or whatever, every control binding represents their internal value (-state) as property.

Getter and setter forward to the UISlider's value, observation starter and stopper register and deregister for control change events. Please note that the stopper also restores the original state of the UISlider, which is generally good practice.

```Objective-C
#pragma mark - Properties

- (UISlider *)uiSlider
{
    UIView* result = self.view;
    NSParameterAssert(result == nil || [result isKindOfClass:[UISlider class]]);

    return (UISlider*)result;
}
```
`uiSlider` is just a convenience property. The AKAControlViewBindingProvider has a view property delivering the target view. This property takes care of casting it to the right type while ensuring that it actually has the right type (You become paranoid with the years passing ;-).

```Objective-C

#pragma mark - Change Observation

- (void)                        targetValueDidChangeSender:(id)sender
{
    (void)sender; // Not used

    NSNumber* newValue = @(self.uiSlider.value);
    NSNumber* oldValue = @(self.previousValue);
    self.previousValue = newValue.floatValue;

    // Process change
    [self targetValueDidChangeFromOldValue:oldValue
                                toNewValue:newValue];

    // Trigger change notifications for bindingTarget property (for the case that someone
    // created a depedendant property based on the binding target).
    newValue = @(self.uiSlider.value);
    if (newValue != oldValue)
    {
        [self.bindingTarget notifyPropertyValueDidChangeFrom:oldValue to:newValue];
    }
}
@end
```

And finally `targetValueDidChangeSender:` is the event listener that is registered with the UISliderViews change events. It will call targetValueDidChangeFromOldValue:toNewValue: provided by the base class to trigger the process of validating and converting the target (view-) value into a source (model-) value and update the model.