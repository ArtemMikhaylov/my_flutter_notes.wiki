# Firestore

* If you type a string with `new line` symbols `\n` into Firestore field, then in Flutter you'll receive `\\n`. To present string correctly in UI you can rechange all `\\n` with `\n`: `info = info.replaceAll('\\n', '\n');`