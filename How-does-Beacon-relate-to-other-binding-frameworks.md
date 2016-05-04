## XAML

Beacon feels pretty similar to XAML in that you can provide more or less the same functionality in binding expressions.

One thing that feels a lot better with beacon is that you don't have to implement change events manually in Objective-C or Swift, because KVO does most of the work for you (you still have to publish change events or dependencies in some situations like for example for computed properties)

## Knockout

It's also not too different from Web-Binding frameworks like Knockout. *TODO: elaborate*

## Code based iOS binding frameworks

There are a couple of binding solutions for iOS which save you from having to implement KVO manually. That's already a huge improvement, but I feel like it falls short of what a binding framework should do: reduce glue code or better eliminate it altogether. I also think that semantically binding specifications belong to the presentation (views) and not into code, simply because that enables the code to be more agnostic about pure presentation (and thus more flexible and likely to result in reusable code that is easier to understand).