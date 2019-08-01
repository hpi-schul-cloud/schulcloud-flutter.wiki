## Modules

The app is divided into **modules**, each of which has its own folder and is responsible for a part of the app (for example, there's a `news` module and a `dashboard` module).

Every module except the `core` module consists of three layers:

![the layer cake](Layer_cake.svg)

- The **data** layer cares about fetching, storing and organizing data.
- The **BLoC** layer (BLoC is short for "Business Logic Component") cares about actually working with the data. It depends on the data layer.
- The **widgets** layer cares about displaying stuff and depends on the BLoC layer.

Now, let's have a look at all of these layers in more detail:

## The data layer

**Repositories** can store objects. Objects which are stored in repositories are called **items**. Among all items in a repository, an item can be uniquely identified by its **ID**.

Repositories are quite interesting, so let's have a closer look at them:

* Every repository can `fetch` items, returning a *stream of items* to the caller.
* Some repositories are *finite*, so you can `fetchAll` the items.
* Some repositories are *mutable*, so you can `update` items.

There are already some repositories implemented.
Here's just a quick look at three very different ones:

* `SharedPreferences` is a mutable and finite repository of `String`s, allowing you to store them on the device.
* Or there's `JsonToStringTransformer` which stores JSON items by serializing them and saving them to a provided `Repository<String>`.
* The `CachedRepository` accepts a `source` and a `cache` repository. When fetching items, it first returns the item from the `cache` and returns the item from the `source` afterwards.

By now, you probably realized that all of these repositories only do very simple, deterministic tasks.
Because that makes repositories modular, they can be composed into more powerful, higher-level repositories that elegantly handle the complex organization of streams from a variety of sources.

### A word about entities

**Entities** are objects that save their own ID.

## BLoC layer

In contrast to both other layers, this layer is quite simple.
The BLoC's only job is to provide actions and data to the widgets layer, acting as a mediator between both other layers.

### Interacting with the data layer

The BLoC layer interacts with the data layer by using the repositories and entities offered by it to perform high-level data management.

<details>
<summary>Example of how repositories might be composed for fetching and caching news articles</summary>

![repository chains](Repository_chains.svg)

Here's the Dart code necessary to create such a structure:

```dart
CachedRepository<Article>(
  source: ArticleDownloader(),
  cache: ObjectToJsonTransformer(
    serializer: ArticleSerializer(),
    source: JsonToStringTransformer(
      source: SharedPreferencesStorage(keyPrefix: 'articles'),
    ),
  ),
)
```

If you're familiar with Flutter widgets, you'll immediately notice the style that favors composition over inheritance, allowing for incredibly flexible structures and abstractions.
</details>

### Interacting with the widget layer

The widget layer can access the BLoCs through providers (from the `provider` package), so the BLoC are like transient objects that can be accessed anywhere in its module.

All the actions and data providers offered to the widget layer should be asynchronous, returning either `Future`s or `Stream`s.

## Widgets layer

Here are all the widgets that are used to render stuff for that module—that includes everything from a small helper widget up to the whole screens.

## A word about `core` and `app`

Both the `core` and `app` module are unlike all the other ones, because they contain code that is re-used throughout the app.

### `core`: a meta module

The `core` module  includes code that defines the basic architecture of the app. For example, it defines what a `Repository` is.

### `app`: app-wide services and widgets

The `app` module includes app-specific code.

The BLoCs defined here are called **services** to distinguish them from other BLoCs used only in one module internally.
For example, there's an `ApiService` and a `NetworkService`.

Common widgets that are used across multiple modules and are not already (or yet) shipped with Flutter or packages are also provided by the `app` module.
