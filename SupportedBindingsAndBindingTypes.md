# Supported Bindings and Binding Types

Beacon provides bindings specific for the binding target, for example for the text of a label or text field. The most important categories of such specialized bindings are view bindings. Binding extensions for existing views are integrated as text properties defined in categories (named AKAIBBindingProperties). You use them typically by setting these properties in the properties inspector of Xcode's interface builder.

Beacon also provides some binding types which are specific to the bound value, such as formatter-, font- or predicate bindings. These bindings are typically property bindings. Property bindings are primarily used by view bindings to customize the binding configuration or the binding target. 

## View Bindings

* **UIView**
  * [[styleBinding|UIView_textBinding]] - customize background color (later other properties)
  * [[gesturesBinding|UIView_gesturesBinding]] - create tap gesture recognizer
  * **UILabel**
    * [[textBinding|UILabel_textBinding]] - bind a source value to a label's text, configure formatters, etc.
    * [[fontBinding|ObjectWithFontProperty_fontBinding]] - dynamic type the easy way
  * **UIImageView**
    * [[imageBinding|UIImageView_imageBinding]]
  * **UITableView**
    * [[dataSourceBinding|UITableView_dataSourceBinding]]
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

## Property Bindings

* [[FormatterBinding]]
  * [[NumberFormatterBinding]]
  * [[DateFormatterBinding]]
* ...
