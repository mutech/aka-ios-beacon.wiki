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

* Control the interaction between the presented view and the rest of the application
  * Manage the view life cycle
  * *Optional: Manage transitions (f.e. segues) if applicable*
  * *Optional: Fix iOS glitches and do other stuff that can't be done elsewhere, if it can't be helped*
* Control the user interaction process implemented by the view/view model
  * Provide the view model (f.e. acquire model data)
  * *Optional: Implement actions controlling the user interaction like f.e. commit/cancel changes*

What you save is:
* No or little glue code to connect data to views
* No code to start and stop observing change notifications for standard functionality
* No scrollview massages to respond to keyboards and orientation changes
* No or little need to define and setup outlets

## More Flexibility

See [[About View Models]]