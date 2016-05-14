Read-only binding that configures a data source for a table view.

## Binding Source

The primary expression for a data source binding is an array of section specifications and attributes optionally providing a default cell mapping and animation settings.

The section specification's primary expression is expected to be a key path evaluating to an instance of NSArray or NSFetchedResultsController. The binding will update the table view automatically if the row source changes by installing the binding as delegate for fetched results controllers or by analyzing changes between updated array items.

This is probably the most complex binding type, please see the examples for typical use cases:

* [Example: One Section, One Prototype Cell](#example-one-section-one-prototype-cell)
* [Example: One Section, One Custom Cell](#example-one-section-one-custom-cell)
* [Example: One Section, Multiple Prototype Cells](#example-one-section-multiple-prototype-cells)
* [Example: Multiple Sections, Shared Cell Mapping](#example-multiple-sections-shared-cell-mapping)
* [Example: Use your own cell factory](#example-use-your-own-cell-factory)
* [Example: Dynamic Sections, Multiple Prototype Cells](#example-dynamic-sections-multiple-prototype-cells)

## Binding Target

A table view configured for dynamic prototypes.

## Binding Attributes

| Attribute             | Description
|-----------------------|--------------------
| defaultCellMapping    | See above
| insertRowAnimation    | `.None`, `.Automatic`, `.Top`, `.Left`, `.Bottom`, `.Right`, `.Fade`, `.Middle`
| deleteRowAnimation    | `.None`, `.Automatic`, `.Top`, `.Left`, `.Bottom`, `.Right`, `.Fade`, `.Middle`
| dynamic               | See [[TableViewSectionDataSourceInfoPropertyBinding]]

## Examples

### Example: One Section, One Prototype Cell

Let's start with a simple use case, a table with a single section using one prototype cell to display rows. The prototype cell is using the identifier "DemoCell".

We assume that the view model provides a property `items` which is expected to be an instance of NSArray or NSFetchedResultsController. 

The binding expression used to configure the data source binding for this use case is:

```
[ items {  cellMapping: "DemoCell" } ] 
```

or

```
[ items {  cellMapping: { cellIdentifier: "DemoCell" } } ] 
```

which is has the same effect (the binding interprets strings as cell identifiers, classes as cell types and enumeration values as cell style).

This is an array of section specifications containing a binding expression for one section.

The primary expression of the section specification determines the row source, in this example "items".

The section also specifies a cell mapping, which has only one entry specifying that all rows use a prototype cell with the identifier "DemoCell".

### Example: One Section, One Custom Cell

Instead of using prototype cells with an identifier, you can also reference your custom table view cells by specifying a class name (and optionally style) like so:
```
[
  items { 
    cellMapping: { cellType: <MyTableViewCell>, cellStyle: $enum.Default }
  }
] 
```

Cells specified by cell type will be created like this:

```
[[MyTableViewCell alloc] initWithStyle:cellStyle]
```

If you do not specify a cell style, `UITableViewCellStyleDefault` will be used.

If you, in addition to a cellType, also specify a cellIdentifier, the data source binding will first attempt to dequeue cells with this identifier and if none are found create a new cell explicitly. If in this case the storyboard has a cell with a matching identifier it will use this in favor to the configured cellType, so you can use the cellType as a fallback mechanism. If you don't want that, just make sure that the cell identifiers do not match exiting prototype cells in your table view. 

### Example: One Section, Multiple Prototype Cells

To extend the previous example, if you want to use different prototype cells depending on the type of row source data, let's say you have three model types, you can specify the data source like this:

```
[
  items { 
    cellMapping:
      $when(<ModelDataTypeOne>) "OneCell"
      $when(<ModelDataTypeTwo>) "AnotherCell"
      $else                     "DefaultCell"
    ]
  }
] 
```

The cell mapping is now defined as conditional binding expression that will be evaluated based on the cell's data context.
One way to specify a predicate in conditional expressions by class name. So here we use prototype cells with the identifier "OneCell", if the source data item is a kind of class "ModelDataTypeOne", "AnotherCell" if it's a kind of class "ModelDataTypeTwo" and otherwise "DefaultCell".

Please note that the order of cell mappings is relevant. If for example ModelDataTypeTwo is a sub class of ModelDataTypeOne, then instances of ModelDataTypeTwo will be using "OneCell", because they are also instances of ModelDataTypeOne.

The `$when` clause also supports NSPredicate features. You can specify a key path to an instance of an NSPredicate (`cellMapping: $when(myPredicateInstance) ...`) or use predicate formats like:

```
$when("SELF isKindOfClass:$someType AND SELF.someThing = $someValue" { someType: <MyClass>, someValue: 1.23 }) ...
```

The string is interpreted as predicate format and the attributes (someType and someValue) are used as substitution values when the predicate is evaluated.

Please also note that while this is a very powerful feature, it's generally better not to use too much logic inside binding expressions. It's probably going to save you from some serious headaches to stick to simple mappings using types only.

### Example: Multiple Sections, Shared Cell Mapping

In this example, we are going to use multiple sections which use a common cell mapping.

```
[
  items { 
    headerTitle: "First Section",
    cellMapping: $when(<ModelDataTypeOne>) "AlternativeOneCell"
  },
  moreItems {
    headerTitle: "Second Section",
    footerTitle": "End of second Section"
  }
] {
    defaultCellMapping:
      $when(<ModelDataTypeOne>)
          "OneCell"
      $when(<ModelDataTypeTwo>)
          "AnotherCell"
      $else
          "DefaultCell"
    ]
}
```

This table view will have two sections. The first section uses `items` as row source and has a header with the specified title. The second section uses `moreItems` as data source and has both a header and footer with the respective titles.

Both sections use the same cell mapping, which is now specified as `defaultCellMapping` in the top level binding expression's attributes. However, the cell mapping of the first section overrides the default specification for `<ModelDatatypeOne>`: If both a section specific and a default mapping are specified, both are tried in this order and the first match wins.

### Example: Use your own cell factory

```
[ items ]
```

```
- (UITableViewCell*)                              tableView:(UITableView*)tableView
                                      cellForRowAtIndexPath:(NSIndexPath*)indexPath
{
    UITableViewCell* result = ...;
    ...
    return result;
}

- (void)                                          tableView:(UITableView*)tableView
                                            willDisplayCell:(UITableViewCell*)cell
                                          forRowAtIndexPath:(NSIndexPath*)indexPath
{
    id data = self.items[indexPath.row]; // Assuming there is one section
    [cell renderWithData:data]; // Assuming there is some such method 
}
```

If you need to bypass the binding's data source implementation of `tableView:cellForRowAtIndexPath`, you can safely do so. 

The binding saves a reference to configured UITableViewDataSource and UITableViewDelegate settings and proxies calls. That also works if you specify a partial cell mapping, such that your data source method would be called for source rows which cannot be mapped to a cell. The demo application contains an example for this case.

If you need to setup your cells (for example if they do not use bindings), you can do that in the delegate method `tableView:willDisplayCell:forRowAtIndexPath`.

Similarly, you can override delegate methods like `tableView:viewForHeaderInSection` to provide your own header or footer views and these views can also use bindings (bindings are automatically detected and activated as needed). However, if you do that, the `headerTitle` and `footerTitle` settings of the binding specification would be ineffective and you would need to provide header and footer views instead. 

To do that, just connect your data source and/or delegate to the table view in interface builder or code. If you do it in code, just make sure that you do it before bindings are activated (start observing changes), for example in your controllers `viewDidLoad` method.

### Example: Dynamic Sections, Multiple Prototype Cells

As of version 0.2.1, the data source binding supports a dynamic section specification, so that the number of sections and its contents are data driven.

In this example we use a property `sectionSpecs`. Each element of this array will be represented as a table view section serves as data context for the section info binding. We used a literal array of dictionaries, but you can of course use any kind of structure that provides the necessary information. If you items are mutable, changes will be accounted for and the table view will be updated as needed:

```
@property(nonatomic) NSArray* sectionSpecs;
```

```
- (void)viewDidLoad {
  ...
  self.sectionSpecs = @[
    @{ @"title": @"Section One", rows: @[ @1, @2, @3, @"Four" ] },
    @{ @"title": @"Section Two", rows: @[ @"One", @2 ] }
  ];
}
```

The following binding expression references the `sectionSpecs` property and also specified a binding expression for section items as attribute `dynamic`. 

```
sectionSpecs {
  dynamic: rows { headerTitle: title },
  defaultCellMapping: $when(<NSNumber> "NumberCell" $when(<NSString>) "StringCell"
}
```

Note that in this example we did not specify an array constant for sections (`[ ... ]`) but a key path to the sectionSpecs array. The data source binding now expects a `dynamic` attribute which provides the information for the section configuration.

In our case, `rows` is evaluated relative to array items in sectionSpecs and references the section's row source. The headerTitle is found at `title`, also in array items in sectionSpecs and the cell mapping works the same as before, however since all sections use the same cell mapping, it's more consistent to use the top-level defaultCellMapping.