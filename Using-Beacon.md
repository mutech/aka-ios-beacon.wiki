## Bindings Catalog

### View Bindings

* **UIView**
  * [[styleBinding|UIView_textBinding]] - customize background color (later other properties)
  * [[gesturesBinding|UIView_gesturesBinding]] - create tap gesture recognizer
  * **UILabel**
    * [[textBinding|UILabel_textBinding]] - bind a source value to a label's text, configure formatters, etc.
    * [[fontBinding|ObjectWithFontProperty_fontBinding]] - dynamic type the easy way
  * **UIImageView**
    * [[imageBinding|UIImageView_imageBinding]]
  * **UITableView**
  * **UIControl**
    * [[enabledBinding|UIControl_enabledBinding]]
    * **UITextField**
      * [[textBinding|UITextField_textBinding]]
      * [[fontBinding|ObjectWithFontProperty_fontBinding]]
    * **UITextView**
      * [[textBinding|UITextView_textBinding]]
      * [[fontBinding|ObjectWithFontProperty_fontBinding]]
    * **UIPickerView**
      * [[valueBinding|UIPickerView_valueBinding]]
    * **UISwitch**
      * [[stateBinding|UISwitch_stateBinding]]
    * **UISlider**
      * [[valueBinding|UISlider_valueBinding]]
    * **UIStepper**
      * [[valueBinding|UIStepper_valueBinding]]
    * **UISegmentedControl**
      * [[valueBinding|UISegmentedControl_valueBinding]]

### Property Bindings

* [[FormatterBinding]]
  * [[NumberFormatterBinding]]
  * [[DateFormatterBinding]]

## Binding expressions explained

Binding expressions consist of a *primary expression* which defines the binding source (where the data is coming from) and *attributes* which provide additional information which is either required by the binding or which customizes the behavior of the binding. Both are optional, if neither is specified (empty binding expression) no binding will be created.

```
<bindingExpression> ::= <primaryExpression>? ( '{' <attributeList>? '}' )?

<attributeList> ::= <attribute> | <attributeList> ',' <attribute>

<attribute> ::= <identifier> | <identifier> ':' <bindingExpression>
```

As you can see, attribute values are also binding expressions, so they can have their own attributes.

For some primary types (enumerations, options and structures) the constant values are specified as parameters in the attribute part of the expression. For these types, attribute values can be specified in addition to parameters, for example: `$CGPoint { x:0, y:0, someAttribute:"value" }`, where `x` and `y` are parameters for the CGPoint and "someAttribute" is an attribute.

### Primary expression types

There are two categories of primary expressions, constant expressions and key path expressions. Key path expressions need a binding context to provide their value (arrays may be constant or not, depending on their content).

Key path expressions use a slightly extended syntax, you can prefix them with "$data." or "$root.". $data is the current data context, "$root" is the top-level (form-) data context. See the section about "Data contexts". These are called scopes. If no scope is specified, $data is assumed (unless otherwise specified). 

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

### Binding extensions for standard views

View type    | Binding property  | Expression type    | Attributes
-------------|-------------------|--------------------|---------------
UILabel      | textBinding_aka   | Any                | textForUndefinedValue, textForYes, textForNo, numberFormatter, dateFormatter, formatter
UITextField  | textBinding_aka   | KeyPath            | textForUndefinedValue, liveModelUpdates, autoActivate, KBActivationSequence
UITextView   | textBinding_aka   | KeyPath            | textForUndefinedValue, liveModelUpdates, autoActivate, KBActivationSequence
UISwitch     | stateBinding_aka  | Boolean, KeyPath   | -
UISlider     | valueBinding_aka  | Number, KeyPath    | minimumValue, maximumValue

This list is incomplete, until the documentation is done, please check the source. For standard views, you will find a quite readable specification of expression types and supported attributes in the class `AKABindingProvider_<ViewType>_<BindingProperty>.m`. For example, at the time of writing, the specification for UILabel's textBinding is defined in `AKABindingProvider_UILabel_textBinding.m` and looks like this:

```Objective-C
NSDictionary* spec =
@{ @"bindingType":          [AKABinding_UILabel_textBinding class],
   @"bindingProviderType":  [AKABindingProvider_UILabel_textBinding class],
   @"targetType":           [UILabel class],
   @"expressionType":       @(AKABindingExpressionTypeAny & ~AKABindingExpressionTypeArray),
   @"attributes":
       @{ @"numberFormatter":
              @{ @"bindingProviderType": [AKABindingProvider_AKABinding_numberFormatter class],
                 @"use":             @(AKABindingAttributeUseBindToBindingProperty),
                 @"bindingProperty": @"numberFormatter"
                 },
          @"dateFormatter":
              @{ @"bindingProviderType": [AKABindingProvider_AKABinding_dateFormatter class],
                 @"use":             @(AKABindingAttributeUseBindToBindingProperty),
                 @"bindingProperty": @"dateFormatter"
                 },
          @"formatter":
              @{ @"bindingProviderType": [AKABindingProvider_AKABinding_formatter class],
                 @"use":             @(AKABindingAttributeUseBindToBindingProperty),
                 @"bindingProperty": @"formatter"
                 },
          @"textForUndefinedValue":
              @{ @"expressionType":  @(AKABindingExpressionTypeString),
                 @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                 @"bindingProperty": @"textForUndefinedValue"
                 },
          @"textForYes":
              @{ @"expressionType":  @(AKABindingExpressionTypeString),
                 @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                 @"bindingProperty": @"textForYes"
                 },
          @"textForNo":
              @{ @"expressionType":  @(AKABindingExpressionTypeString),
                 @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                 @"bindingProperty": @"textForNo"
                 },
          },
   };
```

## Custom views supporting bindings

Beacon provides a couple of custom views which also support bindings.

### Custom keyboards

#### AKAPickerKeyboardTriggerView

This is a view which has no content of its own. You typically add a label (or whatever is suitable to display you data item) and bind it to some value.

The picker keyboard trigger view will react to taps and open a keyboard displaying a UIPickerView.

Typically you would bind the label (let's call it content view) to the same keyPath as the picker keyboard trigger and then the picker will update the label as expected.

A typical picker binding for an array of choices like this:
```
dataContext.choices = @[ @{ @"text": @"one", @"value", @1 }, @{ @"text": @"two", @2 }, ... ];
dataContext.selectedChoice = choices[3];
```
would be:
```
label.textBinding_aka = @"selectedChoice.text";
pickerTrigger.pickerBinding_aka = @"selectedChoice { choices: choices, title: text }";
```
Here is the specification for the pickerBinding:
```
        NSDictionary* spec =
        @{ @"bindingType":              [AKABinding_AKAPickerKeyboardTriggerView_pickerBinding class],
           @"bindingProviderType":      [AKABindingProvider_AKAPickerKeyboardTriggerView_pickerBinding class],
           @"targetType":               [AKAPickerKeyboardTriggerView class],
           @"expressionType":           @(AKABindingExpressionTypeAny & ~AKABindingExpressionTypeArray),
           @"attributes":
               @{ @"choices":
                      @{ @"required":        @YES,
                         @"expressionType":  @(labelTextBindingProvider.specification.bindingSourceSpecification.expressionType),
                         @"attributes":      labelTextBindingProvider.specification.bindingSourceSpecification.attributes ? labelTextBindingProvider.specification.bindingSourceSpecification.attributes : @{},
                         @"use":             @(AKABindingAttributeUseAssignExpressionToBindingProperty),
                         @"bindingProperty": @"choicesBindingExpression"
                         },
                  @"title":
                      @{ @"expressionType":  @(AKABindingExpressionTypeUnqualifiedKeyPath),
                         @"use":             @(AKABindingAttributeUseAssignExpressionToBindingProperty),
                         @"bindingProperty": @"titleBindingExpression",
                         },
                  @"titleForUndefinedValue":
                      @{ @"expressionType":  @(AKABindingExpressionTypeString),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         },
                  @"titleForOtherValue":
                      @{ @"expressionType":  @(AKABindingExpressionTypeString),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         },

                  @"liveModelUpdates":
                      @{ @"expressionType":  @(AKABindingExpressionTypeBoolean),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         },
                  @"autoActivate":
                      @{ @"expressionType":  @(AKABindingExpressionTypeBoolean),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         },
                  @"KBActivationSequence":
                      @{ @"expressionType":  @(AKABindingExpressionTypeBoolean),
                         @"use":             @(AKABindingAttributeUseAssignValueToBindingProperty),
                         @"bindingProperty": @"shouldParticipateInKeyboardActivationSequence"
                         }
                  }
           };
```


# Binding Contexts, Data Contexts

...