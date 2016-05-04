Read-only binding that configures a data source for a table view.

Futre versions of the binding might support two-way bindings updating the source data for reordering, insertions or deletions of rows. If you are interested in this feature, let us know.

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
[
  items { 
    cellMapping: [
      { cellIdentifier: "DemoCell" }
    ]
  }
] 
```

This is an array of section specifications containing a binding expression for one section.

The primary expression of the section specification determines the row source, in this example "items".

The section also specifies a cell mapping, which has only one entry specifying that all rows use a prototype cell with the identifier "DemoCell".

### Example: One Section, One Custom Cell

Instead of using prototype cells with an identifier, you can also reference your custom table view cells by specifying a class name (and optionally style) like so:
```
[
  items { 
    cellMapping: [
      { cellType: <MyTableViewCell>, cellStyle: $enum.Default }
    ]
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
    cellMapping: [
      { predicate: <ModelDataTypeOne>, cellIdentifier: "OneCell" },
      { predicate: <ModelDataTypeTwo>, cellIdentifier: "AnotherCell" },
      {                                cellIdentifier: "DefaultCell" },
    ]
  }
] 
```

The cell mapping now contains multiple entries. The binding will iterate over all cell mappings and use the first specification that matches. One way to specify a predicate for cell mappings is by class name. So here we use prototype cells with the identifier "OneCell", if the source data item is a kind of class "ModelDataTypeOne", "AnotherCell" if it's a kind of class "ModelDataTypeTwo" and "DefaultCell" in all other cases.

Please note that the order of cell mappings is relevant. If for example ModelDataTypeTwo is a sub class of ModelDataTypeOne, then instances of ModelDataTypeTwo will be using "OneCell", because they are also instances of ModelDataTypeOne.

The *predicate* attributes of cell mappings also support NSPredicate features. You can specify a key path to an instance of an NSPredicate (`cellMapping: [ { predicate: myPredicateInstance, ...`) or use predicate formats like:

```
predicate: "SELF isKindOfClass:$someType AND SELF.someThing = $someValue" { someType: <MyClass>, someValue: 1.23 }
```

Note that you can reference the attributes in the predicate binding expression from inside of the predicate expression. Please see the documentation of NSPredicate for more details.

Please also note that while this is a very powerful feature, it's generally better not to use too much logic inside binding expressions. It's probably going to save you from some serious headaches to stick to simple mappings using types only.

### Example: Multiple Sections, Shared Cell Mapping

In this example, we are going to use multiple sections which use a common cell mapping.

```
[
  items { 
    headerTitle: "First Section",
    cellMapping: [ { predicate: <ModelDataTypeOne>, cellIdentifier: "AlternativeOneCell" } ]
  },
  moreItems {
    headerTitle: "Second Section",
    footerTitle": "End of second Section"
  }
] {
    defaultCellMapping: [
      { predicate: <ModelDataTypeOne>, cellIdentifier: "OneCell" },
      { predicate: <ModelDataTypeTwo>, cellIdentifier: "AnotherCell" },
      {                                cellIdentifier: "DefaultCell" },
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
  dynamic: rows {
    headerTitle: title,
    cellMapping: [
      @{ predicate: <NSNumber>, cellIdentifier: "NumberCell" },
      @{ predicate: <NSString>, cellIdentifier: "StringCell" }
    ]
  }
}
```

The format and semantics of the `dynamic` binding expression is the same as the one we used with static section specifications before with the sole difference that the latter use the array item from `sectionSpecs` as data context (while the former use the data context of the table view).
