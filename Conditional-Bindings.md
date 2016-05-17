Conditional binding expressions have been introduced in version 0.3. You can use conditional bindings in all binding expressions except for two-way bindings to views (still disabled because this functionality is not yet tested).

Conditionals look like this:

```
$when(P1) E1
$whenNot(P2) E2
$when(P3) E3
$else E4
```

`Pn` are predicate binding expressions (see [[Predicate Bindings]]).

The result expressions `En` have to conform to the specification of the outer binding type, for example, if you use a conditional binding expression for a UILabel text binding, then all result expressions have to be valid according to the UILabel text binding specification.

You cannot nest conditional expressions (intentionally).