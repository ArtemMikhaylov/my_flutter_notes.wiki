`Future` - is like callback given to you by the execution of the async method. 

For example in `flutter_blue.dart` (library to work with BLE with GATT protocol).  
We invoke some native asynchronous method which returns a value. So we get a callback with result type and error.
```dart
  /// Checks if Bluetooth functionality is turned on
  Future<bool> get isOn => _channel.invokeMethod('isOn').then<bool>((d) => d);
```
A future can be in one of two states: uncompleted or completed.

IMPORTANT: despite that returning type is declared as Future, we don't return a Future in 
the method. We return value. But from outside function actually returns `Future`.  

It's like we pass a callback object to an asynchronous method. 
But here async method returns callback object itself at once and then executes code inside its body, 
and the body returns a value that callback expects, passing it to the callback. SO CRAZY!   
```dart
Future<String> reportUserRole() async {
  var username = await fetchRole();
  return 'User role: $username';
}

Future<String> reportLogins() async {
  var logins = await fetchLoginAmount();
  return 'Total number of logins: $logins';
}
```