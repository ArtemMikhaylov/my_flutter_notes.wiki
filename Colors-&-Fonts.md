# Colors

For MaterialApp Flutter provides a set of material colors, you can see all of them in docs:  https://api.flutter.dev/flutter/material/Colors-class.html  
It seems like the set of colors is the same as in [the color system of material design](https://material.io/design/color/the-color-system.html#)

You can use them like this: 
```dart
backgroundColor: Colors.blueGrey.shade200
```
or, which is equivalent, like this: 
```dart
backgroundColor: Colors.blueGrey[200]
```
### custom color
See [Color class docs](https://api.flutter.dev/flutter/dart-ui/Color-class.html)

You can't create an integer color from hex string (#F4F3FD) like in Java Android (`Color.parse("#F4F3FD")`), but it is not a problem unless you need to use hex string colors dynamically (for example you receive them from a REST API). 

This is how you can create your own color. 
```dart
class MyColors {
  static const Color bkgr_main = const Color(0xFFF4F3FD);
}
```
```dart
backgroundColor: MyColors.bkgr_main,
```


# Fonts
You can download a custom font from [fonts.google.com](https://fonts.google.com/)

Then you need to create a folder in the Flutter project directory and move `.ttf` file in this folder. Add custom font in `pubspec.yaml` like this. (NOTE! Indents are matter in `pubspec.yaml` !) 

![img](https://i.ibb.co/349R3gB/custom-font.png[)

Then you can use the font like this 
```dart
Text(
  'Singed in as ' + userName,
  style: TextStyle(
    fontFamily: 'IndieFlower',
  ),
),
```
