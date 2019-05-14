The app is divided into **modules**, each of which has its own folder.

Currently, there's only the `news` module, but that's about to change. Probably.

Every module has a similar structure:

- The `model.dart` file contains all the classes that make up the relevant data structures for that module.
- The `bloc.dart` file contains the BLoC (business logic component), a class that handles the business logic of the module. It provides convenient methods to the UI and uses `Future`s or `Stream`s for returning data where it's appropriate.
- The `widget` folder contains all the widgets that are used to render stuff from that module - that includes everything from a small helper widget up to the screens.
- The `<module name>.dart` file offers only the entry points of this module to be used by other parts of the app.

## Example

Let's take the `news` module as an example.

- The `model.dart` contains the `Article` class.
- The `bloc.dart` contains the logic for fetching articles from the server and storing them. It provides two methods to the UI:
  - `Future<Article> getArticleByIndex(int index)` for loading an article asynchronously.
  - `void refresh()` for refreshing the list of articles.
- The `widget` folder contains loads of widgets - if you have any questions, I encourage you to have a look at how they work. This topic will probably be explained in another wiki entry soon.
- The `news.dart` file publishes the `NewsScreen` widget to the rest of the app, as this is the only entry point to this module.