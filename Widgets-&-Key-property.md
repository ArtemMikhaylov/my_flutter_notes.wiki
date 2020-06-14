[How Stateful Widgets Are Used Best - Flutter Widgets 101 Ep. 2](https://www.youtube.com/watch?v=AqCMFXEmf3w) Digest:

`Widgets` is a blueprint for `Elements`, if `State` of `StatefullWidget` changes (e.g. `setState` method was called), then it marks `Element` as dirty, and on the next frame of the Graphic interface, `StatefullWidget` rebuilds its children (e.g. `Widget build(BuildContext context)` method will be called). 

If a `Widget` in widgets tree is the same type as the old one, the Element (either Stateless or Stateful) stays right where it is, e.g. it is not recreating but just updates itself with new Widget.

If a `StatefullWidget` rebuilds itself (e.g. `setState` was called in `State` of some parent `StatefullWidget`), then if the widget is the same type in widgets tree, the `State` object won't be recreated too.

   There is `didUpdateWidget(MyHomePage oldWidget)` method in the `State` object, which you can override if you want to know if its Widget was recreated. 
   For example, as I understand, `AnimatedContainer` uses this method to animate itself from one config to another with animation (from old widget representation to new), without this element would update itself immediately from old values to new ones.



***


* [When to Use Keys - Flutter Widgets 101 Ep. 4](https://www.youtube.com/watch?v=kn0EOS-ZiIc)


* [AnimatedSwitcher (Flutter Widget of the Week)](https://www.youtube.com/watch?v=2W7POjFb88g&vl=en)

"If the new widget you switching in is the same type as the previous widget. Don't forget to set the 'key' property, to get that animation."


