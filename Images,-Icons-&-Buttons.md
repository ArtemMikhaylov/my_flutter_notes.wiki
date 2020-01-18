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