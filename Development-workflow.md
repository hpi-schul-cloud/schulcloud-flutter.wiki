> **Note:** If you're an external contributor, you can't directly push your code to our repository. Don't worry though, you can simply create a fork ([What is a fork?](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)) using the <kbd>Fork</kbd>-button in the top right corner or just [<kbd>Click here to fork!</kbd>](https://github.com/hpi-schul-cloud/schulcloud-flutter/fork).

## Selecting an issue

Visit the [issues](https://github.com/hpi-schul-cloud/schulcloud-flutter/issues) and look for an interesting problem you want to solve.

* If you're new to this project, we recommend issues tagged with [<kbd>good first issue</kbd>](https://github.com/hpi-schul-cloud/schulcloud-flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22+no%3Aassignee).
* We used GitHub projects to plan our next steps and set priorities: [schulcloud-flutter/projects](https://github.com/hpi-schul-cloud/schulcloud-flutter/projects).

Once you have selected an issue to work on, assign yourself to that issue so we don't end up with two people doing the same thing^^

## Local setup

1. Clone the repo.
2. Create a new branch `issue/<id>-<lowercase-issue-title-with-dashes>` (e.g., `issue/103-use-filebrowserpageroute-globally`) and switch to that branch.
3. Open the cloned project in (preferably) [Visual Studio Code](https://code.visualstudio.com/). You should see a notification with recommended extensions.
4. Run our code generators:
    1. Run `flutter pub get` (if Flutter's VS Code plugin hasn't done so already)
    2. Run `flutter pub run build_runner build`
    3. Run `flutter pub run intl_utils:generate` (or use the [Flutter Intl][flutter-intl] extension in VS Code)

## Working on stuff

Work on your code. Repeat:

* Implement your changes. Make sure your code adheres to the [code style guidelines](Code-style.md).
* Run the app: Choose the predefined <kbd>SC</kbd>-launch-config in VS Code or run `flutter run --flavor=sc` on your command line.
* Commit your changes.
* Push to the repo (or your fork).

## It's working!

When you're done, file a pull request. We will take a look at your code and once all checks pass, your code can get merged 🏖

---

**Next read**: [Getting to know the HPI Schul-Cloud app architecture](Architecture)

[flutter-intl]: https://marketplace.visualstudio.com/items?itemName=localizely.flutter-intl
