Read-only binding that configures a data source for a table view.

## Binding Source

This is probably the most complex binding type, so we use an iterative approach.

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

## Binding Target

The `text` or `attributedText` property of the bound label.

## Binding Attributes

### Formatters

Formatter binding attributes are used to convert the source value into a text. Please not that you can only define one of the formatter attributes **formatter**, **numberFormatter** or **dateFormatter**. Please check the documentation of the corresponding formatter bindings.

| Attribute             | Description
|-----------------------|-------------------------------------------
| formatter             | [[Formatter binding|FormatterBinding]]
| numberFormatter       | [[Number formatter binding| NumberFormatterBinding]]
| dateFormatter         | [[Date formatter binding| DateFormatterBinding]]

### Replacements

| Attribute             | Description
|-----------------------|-------------------------------------------
| textForUndefinedValue | Text used if the source value is **nil**
| textForNo             | Text used if the source value is a number and that number is 0
| textForYes            | Text used if the source value is a number different from 0