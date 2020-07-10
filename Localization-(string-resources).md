
So far the best step by step tutorial I found [Localizely: Flutter localization workflow streamlined](https://localizely.com/flutter-localization-workflow/) - with intl pacakge, intl plugging. Also they offer some service for translating resources that worth to check out. One more good article [How to Internationalize a Flutter App Using intl and intl_translation](https://phrase.com/blog/posts/how-to-internationalize-a-flutter-app/)

If `S.of(context)` returns null, make sure you have no a `MaterialApp` widget inside other one `MaterialApp`. Also there's a problem when you try to use `S.of(context)` in `MaterialApp` widget itself, where you set up localizations.

# IOS
For ios there's some additional actions required using xcode:

https://flutter.dev/docs/development/accessibility-and-localization/internationalization#appendix-updating-the-ios-app-bundle


# From flutter documentation

* [Flutter docs: Internationalizing Flutter apps](https://flutter.dev/docs/development/accessibility-and-localization/internationalization)

* [Docs: Where do I store strings? How do I handle localization?](https://flutter.dev/docs/get-started/flutter-for/android-devs#where-do-i-store-strings-how-do-i-handle-localization)

Flutter has basic support for accessibility on Android, though this feature is a work in progress.

Flutter developers are encouraged to use the [intl package](https://pub.dev/packages/intl) for internationalization and localization.


