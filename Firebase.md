**Page navigation**
* [Firestore](#firestore)
* [Firebase storage](#firebase-storage)

# Firestore

* [Why I Switched Away From Google Firestore. Medium. aug 2020.](https://medium.com/swlh/why-i-switched-away-from-google-firestore-and-will-never-go-back-e34cafb733b), look up answers too.
* If you type a string with `new line` symbols `\n` into Firestore field using Firebase consol, then in Flutter you'll receive `\\n`. To present string correctly in UI you can rechange all `\\n` with `\n`: `info = info.replaceAll('\\n', '\n');`

## Listen to changes of document

```dart
    Firestore db = Firestore.instance;

    db.collection('someCollection').document('someDocument').snapshots()
        .listen((DocumentSnapshot snapshot) {
        
    });

    //example with users collection base on firebase auth 
    db.collection('users').document(firebaseUser.uid).snapshots()
        .listen((DocumentSnapshot snapshot) {
        
    });
```

### Localization
* https://stackoverflow.com/questions/54090699/how-to-properly-structure-localized-content-in-cloud-firestore
* https://stackoverflow.com/questions/23802834/multilingual-data-modeling-on-mongodb
* https://stackoverflow.com/questions/15729830/how-to-achieve-localisation-with-nosql

# Firebase Storage

* Listening to changes on file or directory isn't possible.
* It is not possible to construct url to file, you have to request it asynchronously using `reference.getDownloadURL()` [Stackoverflow answer](https://stackoverflow.com/a/38793227/3165400) (probably method performs network request to firebase server). For native android though there's some integration with Glide library (google for `Firebase UI`) which probably include this logic. 

* `listFiles` [function](https://firebase.google.com/docs/storage/android/list-files), которая выводит список файлов дирректории - не реализована во Flutter плагине. Issue открыты уже год. [раз](https://github.com/FirebaseExtended/flutterfire/issues/83), [два](https://github.com/FirebaseExtended/flutterfire/pull/232)