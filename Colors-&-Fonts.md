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
# Fonts
You can download custom font from [fonts.google.com](https://fonts.google.com/)

Then you need to create a folder in the Flutter project directory and move `.ttf` file in this folder. Add custom font in `pubspec.yaml` like this. (NOTE! Indents are matter in `pubspec.yaml` !) 

![img](https://i.ibb.co/349R3gB/custom-font.png[)

Then you can use the font like this 
```dart
       Container(
          child: Text(
              'Singed in as ' + userName,
              style: TextStyle(
                fontSize: 20.0,
                fontWeight: FontWeight.bold,
                letterSpacing: 2.0,
                color: Colors.red.shade700,
                fontFamily: 'IndieFlower',
              ),
          ),
         ...
        ),
```
