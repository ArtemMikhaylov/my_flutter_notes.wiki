To show an image from network
```dart
Image(
  image: NetworkImage('https://images.unsplash.com/photo-1579225056425'),
),
```
or shorter
```dart
Image.network('https://images.unsplash.com/photo-1579225056425'),
```

# Icons
Flutter has the set of material icons that you can use
```dart
Icon(
  Icons.account_balance_wallet,
  color: Colors.lightBlue,
  size: 36.0,
)
```

# Buttons
Button with text
```dart
FlatButton(
  onPressed: () {},
  child: Text('Tadaaam!'),
  color: Colors.purple,
),
```
Button with icon and text
```dart
RaisedButton.icon(
  onPressed: (){},
  icon: Icon(
    Icons.mail,
  ),
  label: Text('sent email'),
  color: Colors.amber,
)
```
IconButton aka Android ImageButton
```dart
IconButton(
  onPressed: () {},
  icon: Icon(
    Icons.access_time,
  ),
  color: Colors.pink,
  iconSize: 48.0,
)
```