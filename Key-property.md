* [When to Use Keys - Flutter Widgets 101 Ep. 4](https://www.youtube.com/watch?v=kn0EOS-ZiIc)


* [AnimatedSwitcher (Flutter Widget of the Week)](https://www.youtube.com/watch?v=2W7POjFb88g&vl=en)

"If the new widget you switching in is the same type as previous widget. Don't forget to set the 'key' property, to get that animation."


`Widgets` it's blueprint for `Elements`, if `state` of `StatefullWidget` changes (e.g. `setState` method was called), then it marks `Element` as dirty, and on the next frame of the Graphic interface, `StatefullWidget` rebuilds its children (e.t. `Widget build(BuildContext context)` method will be called). 


If a `Widget` in widgets tree is the same