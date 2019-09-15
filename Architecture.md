## Modules

The app is divided into **modules**, each of which has its own folder and is responsible for a part of the app (for example, there's a `news` module and a `dashboard` module).

Inside each module, there are four parts:

- The `data.dart` file defines the module's entities.
- The `bloc.dart` file contains the business logic of the module.
- The `widgets` folder contains the widgets that this module displays or offers to other parts of the app.
- The `<module name>.dart` file simply exports all the classes that can be used by other modules.

Now, let's have a more detailed look at each of these parts:

### `data.dart`

This file contains the module's entities.
Entities are classes that represent something in the domain, for example `Homework`, `NewsArticle` etc.

All entities extend `Entity` and have an `Id<YourEntityType>` that can uniquely identify them among other entities of the same type.

Also, because we use [hive](https://pub.dev/packages/hive) for data persistence, entities are marked with a `@HiveType` annotation and the fields with `@HiveField`.

### `bloc.dart`

Each module has a business logic component (short BLoC) that contains the actual logic being executed.
This often involves downloading data from the Schul-Cloud server, or saving data into repositories.

[repository](https://pub.dev/packages/repository) is a package that allows for simple compositional data management. You can get familiar with the concept on the [package's pub site](https://pub.dev/packages/repository).

## `widgets`

Here are all the widgets that are used to render stuff for this module as well as widgets that are offered to other modules—that includes everything from a small helper widget up to whole screens.

## A word about `app`

The `app` module takes care of stuff that's used throughout the app.

The BLoCs defined here are called **services** to distinguish them from other BLoCs used only in one module internally.
For example, there's an `UserService` and a `NetworkService`.

The `app` module also provides common widgets that are used across multiple modules.
