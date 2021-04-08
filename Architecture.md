## Modules

> ⚠ **Warning:** These infos are soon deprecated and have to be updated when the refactorings proposed in [Home](/hpi-schul-cloud/schulcloud-flutter/wiki) are completed.

The app is divided into **modules**, each of which has its own folder (inside `app/lib/`) and is responsible for a part of the app (for example, there's a `news` module and a `dashboard` module).

Inside each module, there are four parts:

1. The `data.dart` file defines the module's entities. Entities are classes that represent something in the domain, for example `Homework`, `NewsArticle`, etc. All entities implement `Entity` and have an `Id<YourEntityType>` that can uniquely identify them among other entities of the same type. Also, because we use [<kbd>hive</kbd>](https://pub.dev/packages/hive) for data persistence, you may see entities marked with a `@HiveType(typeId: TypeId.yourEntityType)` annotation. (You need to declare `TypeId.yourEntityType` first inside `lib/app/hive.dart` — just choose the biggest number you find there + 1).
2. The `routes.dart` file contains a public `<module name>Routes` declaration containing all routes this module can handle. Think of routes like URLs in the browser — in fact, these are the same as those of the HPI Schul-Cloud [<kbd>Web-Client</kbd>](https://github.com/schul-cloud/schulcloud-client) so users can open webpages in the app. The `<module name>Routes` is then registered in `lib/app/routing.dart`.
3. The `widgets` folder contains the widgets that this module displays or offers to other parts of the app.
4. The `<module name>.dart` file simply exports all the classes that are used by other modules.

## A word about `app`

The `app` module takes care of stuff that's used throughout the app.

This e.g. includes `Service`s — classes that handle some logic — like `UserService` and `ApiNetworkService`.

The `app` module also provides common widgets that are used across multiple modules.

## 📦 Packages

Packages are great! Whenever we see some piece of code that can be reused by other projects, we try to create a package for it.

Here are the most important packages we use:

* 💾 Data layer:
  * [<kbd>hive</kbd>](https://pub.dev/packages/hive): The database we use for persisting `Entity`s.
  * [<kbd>hive_cache</kbd>](https://pub.dev/packages/hive_cache): A thin wrapper around <kbd>hive</kbd> offering references to other `Entity`s.
* 🖼 UI layer:
  * [<kbd>black_hole_flutter</kbd>](https://pub.dev/packages/black_hole_flutter): A collection of frequently used widgets and extension methods.
  * [<kbd>flutter_cached</kbd>](https://pub.dev/packages/flutter_cached): Builds on <kbd>hive_cache</kbd> and offers widgets that handle loading & error states.
  * [<kbd>flutter_deep_linking</kbd>](https://pub.dev/packages/flutter_deep_linking): Allows us to declare routes
* General:
  * [<kbd>logger</kbd>](https://pub.dev/packages/logger): When logging stuff, use `logger.i()` (for infos, or `.v()` (verbose), `.e()` (error), etc.) instead of `print` for prettier output!
  * [<kbd>time_machine</kbd>](https://pub.dev/packages/time_machine): When doing anything related to date & time, use this package. It takes care of time zones, formatting, etc.
