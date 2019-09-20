## Modules

The app is divided into **modules**, each of which has its own folder and is responsible for a part of the app (for example, there's a `news` module and a `dashboard` module).

Inside each module, there are four parts:

- The `data.dart` file defines the module's entities. Entities are classes that represent something in the domain, for example `Homework`, `NewsArticle` etc. All entities implement `Entity` and have an `Id<YourEntityType>` that can uniquely identify them among other entities of the same type. Also, because we use [hive](https://pub.dev/packages/hive) for data persistence, you may see entities marked with a `@HiveType` annotation.
- The `bloc.dart` file contains the business logic component (short BLoC) which contains the actual domain-specific logic being executed. This often involves downloading and parsing data from the Schul-Cloud server, or saving data into repositories.
[repository](https://pub.dev/packages/repository) is a package that allows for simple compositional data management. You can get familiar with the concept on the [package's pub site](https://pub.dev/packages/repository).
- The `widgets` folder contains the widgets that this module displays or offers to other parts of the app.
- The `<module name>.dart` file simply exports all the classes that can be used by other modules.

## A word about `app`

The `app` module takes care of stuff that's used throughout the app.

The BLoCs defined here are called **services** to distinguish them from other BLoCs used only in one module internally.
For example, there's an `UserService` and a `NetworkService`.

The `app` module also provides common widgets that are used across multiple modules.
