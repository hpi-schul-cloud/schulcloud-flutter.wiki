The app is divided into **modules**, each of which has its own folder.

Every module has three layers:

- The **data** layer cares about fetching and storing data.
- The **domain** layer cares about changing the data.
- The **widgets** layer cares about displaying stuff.

Now, let's have a look at all of these layers in more detail:

## The data layer

Data is organized into repositories (short "repos").
Every repository can `fetch` data, returning a stream of data to the caller.

Depending on the amount of data and the mutability of the data, there are different kinds of repositories:

data      | infinite amount     | finite amount
----------|---------------------|--------------------------
immutable | `Repository`        | `FiniteRepository`
mutable   | `MutableRepository` | `MutableFiniteRepository`

There are already some storages implemented as repositories.
For example, the `PermanentJsonStorage` is a `MutableFiniteRepository`, allowing you to store JSON in SharedPreferences.
Or there's `PermanentStorage` which serializes the items to JSON and uses the `PermanentJsonStorage` to store them.
You'll also find repositories that accept other repositories as a `source`: For example, the `CachedStorage` only fetches data from the underlying `source` if they're not cached yet.

Taking advantage of the modularity of repositories, streams of data from a variety of sources can be organized and offered to the other layers in a centralized way.
Here's an example of how the fetching of news articles may look like:

![repository chains](https://raw.githubusercontent.com/wiki/schul-cloud/schulcloud-flutter/Repository_chains.svg)

## Domain layer

- The `model.dart` file contains all the classes that make up the relevant data structures for that module.
- The `bloc.dart` file contains the BLoC (business logic component), a class that handles the business logic of the module. It provides convenient methods to the UI and uses `Future`s or `Stream`s for returning data where it's appropriate.

## Widgets layer

- Here are all the widgets that are used to render stuff from that module - that includes everything from a small helper widget up to the screens.

## Module-level files

- The `<module name>.dart` file offers only the entry points of this module to be used by other parts of the app.
