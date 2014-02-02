### Differences Between Scaffolding & Bootstrap

Scaffolding uses an almost identical grid to Bootstrap 3, with one exception: **Scaffolding is designed to support IE7+, while Bootstrap 3 is really targeted at IE9+ (with some support for IE8).** In order to keep native support for IE7 & IE8 just a little bit longer, we've made the following changes:
* `box-sizing: border-box;` is not used in Scaffolding since it is not supported on IE7.
* IE8 supports `box-sizing: border-box;`, but not when used with `max-width`, which we need to keep our grid responsive. Bootstrap 3 handles this by making specific grid breakpoints with a fixed-width container. We'd prefer to keep our grid truly responsive, so for now we've left `box-sizing: border-box;` out.