`Future` - is like callback given to you by the execution of the async method. 

For example in `flutter_blue.dart` (library to work with BLE with GATT protocol).  
We invoke some native asynchronous method which returns a value. So we get a callback with result type and error.
```dart
  /// Checks if Bluetooth functionality is turned on
  Future<bool> get isOn => _channel.invokeMethod('isOn').then<bool>((d) => d);
```
A future can be in one of two states: uncompleted or completed.