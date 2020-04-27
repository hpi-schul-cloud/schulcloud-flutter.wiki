When showing strings to the user, these should usually be translated into that user's language. (We currently support English and German.) To translate these strings, we store localized (≈ translated) variants of that as [.arb-files](https://github.com/google/app-resource-bundle/wiki/ApplicationResourceBundleSpecification) (based on JSON): `lib/l10n/l10n_<locale>.arb`. Those strings are then moved into a generated Dart class, which you can access as `context.s.my_string_key`.

We recommend using [L42n](https://github.com/JonasWanke/l42n) for editing these localization files (just open the `lib/l10n`-folder).

The naming should roughly follow existing keys: `<module>_<widget>_<customIdentifier>`.

When you're done editing an .arb-file, some Dart files need to be re-generated using [Flutter Intl][flutter-intl]. Sometimes that happens automatically, but if `context.s.my_string_key` is not available, try:
1. Opening the modified `lib/l10n/l10n_<locale>.arb`-file(s) and hitting save. This should trigger the generator (when using VS Code and the [Flutter Intl][flutter-intl]).
2. Opening `lib/generated/l10n.dart`. This file contains the generated strings and by opening it VS Code sees its updated contents.


[flutter-intl]: https://marketplace.visualstudio.com/items?itemName=localizely.flutter-intl
