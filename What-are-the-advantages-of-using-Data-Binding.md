## Less Code

### How so?

*TODO: Write a comparison between traditional glue code and a data binding solution*

### And then?

View controllers have the tendency to become fat. It's hard to identify at first sight what responsibility a code fragment in view controllers is implementing. There are best practices to solve this, which basically consists in implementing delegate methods in separate classes, or to move visual customization and view initialization code to custom views. But while these techniques help to reduce the amount of code found in view controllers, they also distribute logic and design/layout to several different places and this doesn't make it so much easier to understand what's going on.

With data binding:

#### A lot of code simply vanishes:

* Formatters can be specified in bindings or shared binding libraries (depending on whether their configuration is subject of reuse).
* You rarely need setup and customization code like delegate implementations, in most cases bindings do the job just fine.

#### Responsibilities are Leaner

A view controller now primarily has the obligation to:

* Configure and initialize the view
  * Enable binding support (one-liner)
  * Initialize model data
* Manage the view life cycle
  * Control transitions to other view(-controller)s

*TODO: elaborate*

## More Flexibility

See [[About View Models]]