* [Callback in Dart](https://medium.com/@codinghive.dev/how-to-implement-call-back-function-in-dart-66bdf8c8ca3c)

A `Future `represents a computation that doesn’t complete immediately. Where a normal function returns the result, an asynchronous function returns a `Future`, which will eventually contain the result. The future will tell you when the result is ready.

`Future` - is like callback given to you by the execution of the async method. 

For example in `flutter_blue.dart` (library to work with BLE with GATT protocol).  
We invoke some native asynchronous method which returns a value. So we get a callback with result type and error.
```dart
  /// Checks if Bluetooth functionality is turned on
  Future<bool> get isOn => _channel.invokeMethod('isOn').then<bool>((d) => d);
```
A future can be in one of two states: uncompleted or completed.

IMPORTANT: despite that returning type is declared as Future, we don't return a Future in 
the method. We return result value. But from outside function actually returns `Future`.  

It's like we pass a callback object to an asynchronous method. 
But here async method returns callback object itself at once and then executes code inside its body, 
and the body returns a value that callback expects, passing it to the callback. 

 the async function executes only until it encounters its first await expression (details). Then it returns a Future object, resuming execution only after the await expression completes.
  
```dart
//Future instance it's aka operation instance, with returned type. 
//and function body it's aka execution code of operation itself
//not straight forward from old Java world, but I guess very handy once you get used to it
Future<String> reportUserRole() async {
  var username = await fetchRole();
  return 'User role: $username';
}

Future<String> reportLogins() async {
  var logins = await fetchLoginAmount();
  return 'Total number of logins: $logins';
}
```

* `Future.delayed( ...`  похоже что усыпляет текущий поток, хотя это не точно. Точнее видимо усыпляет поток побочный на длительность delayed, а текущий поток просто ведет себя словно там стоит await , и возвращат Future в текущей функции. Как можно было сделать такой крайне неочевидный язык ? 