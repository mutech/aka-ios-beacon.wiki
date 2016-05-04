The most important aspect is that Interface Builder does not support bindings on iOS and there is no way to provide similar binding editing features without extending Xcode.

As a consequence, Beacon uses a domain specific language to express complex bindings.

This determines a different architecture. Beacon does not use NSController's to support bindings on the model side and instead extends views to support binding values to arbitrary models. Functionality provided by controllers in OS X is implemented in view- or type specific bindings.

The downside of Beacon's approach is the lack of support for static validation of bindings, there is no auto completion and generally a bit less comfort and assistance when creating and editing binding expressions. On the other hand, view specific bindings typically solve problems going beyond pure binding issues and save you quite a lot of time on the coding side and also offer more flexibility there.

Both OS X and Beacon bindings are based on Key Value Coding and Observing techniques and the overall architecture is pretty much the same.