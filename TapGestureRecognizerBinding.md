Write-only binding that creates and configures a tap gesture recognizer.

Currently, the style binding only supports setting the background color of a view. Future implementations will support most properties of views and layers.

## Binding Source

None. 

## Binding Target

The `text` or `attributedText` property of the bound label.
## Binding Attributes

| Attribute             | Description
|-----------------------|-------------------------------------------
| target                | Key path (optional). If not defined, the binding's **root** data context is used as action target. 
| action (required)     | Selector name referring to the method handling tap actions.
| enabled               | (Boolean) connected to the tap gesture recognizers enabled property
| cancelsTouchesInView  | (Boolean) connected to the tap gesture recognizers cancelsTouchesInView property
| delaysTouchesBegan    | (Boolean) connected to the tap gesture recognizers delaysTouchesBegan property
| delaysTouchesEnded    | (Boolean) connected to the tap gesture recognizers delaysTouchesEnded property
| delegate              | (Boolean) connected to the tap gesture recognizers delegate property
