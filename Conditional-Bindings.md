Conditional binding expressions have been introduced in version 0.3. You can use conditional bindings in all binding expressions except for two-way bindings to views (still disabled because this functionality is not yet tested).

Conditionals look like this:

```
$when(P1) E1
$whenNot(P2) E2
$when(P3) E3
$else E4
```

`Pn` are predicate binding expressions (see [[Predicate Bindings]]) (not yet written, see below for examples)

The result expressions `En` have to conform to the specification of the outer binding type, for example, if you use a conditional binding expression for a UILabel text binding, then all result expressions have to be valid according to the UILabel text binding specification.

You cannot nest conditional expressions (intentionally).

## Predicate Expressions

A predicate expression can be:
- a boolean constant (`$true` or `$false`) 
- a class constant (`<MyClass>`, evaluating to true if `$data` is a kind of `MyClass`)
- a key path evaluating to an instance of `NSNumber` which is interpreted as boolean value or to an instance of `NSPredicate`. 
- a string which is used as format to construct an instance of NSPredicate.
- an enumeration constant evaluating to any of the above (`$MyAppsPredefinedPredicates.SomePredicate`)

### Examples

```
$when("active = 1 AND status = $SomeStatus.Running") $UIColor{r:0, g:1.0, b:0}
$else $UIColor{r:0, g:0, b:0}
```

This would result in a conditional expression which evaluates to green if `$data.active` is true and `status` is `Running` and otherwise to black.

Please note that changes to active and status are observed.

Predicates can also be defined in code, for example:

```
self.myPredicate = [NSPredicate predicateWithFormat:@"$currentStatus = %@", Running];
```

```
$when(myPredicate { currentStatus: currentJob.status }) "Running" $else "Idle"
```

This predicate uses a substitution variable `$currentStatus` which is provided by the predicate binding's attribute of the same name and references the key path `currentJob.status`. 

Please note that the following expressions are semantically equivalent:

```
$when("$kp_1 = 1" { kp_1: keyPathToBool }
```

```
$when("keyPathToBool = 1")
```

Predicates referencing key paths are rewritten to use substitution values provided by the predicate binding which will observe changes and re-evaluate the predicate if necessary. This even works if the predicate changes (f.e. if the predicate was referenced by key path).
