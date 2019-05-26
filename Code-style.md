Basically, code as described in the [Effective Dart Style guide](https://www.dartlang.org/guides/language/effective-dart/style).

Here are some amendments specific to this project:

## Imports

There are basically 4 types of imports that should be organized into four distinct groups:

* Dart-Imports like `import 'dart:ui';`.
* Package imports like `import 'package:flutter/flutter.dart';` or `import 'package:provider/provider.dart';`.
* Imports of other modules of the app like `import 'package:schulcloud/dashboard/dashboard.dart';`.
* Imports of files in the same module. To make the code more succinct, these should be relative imports like `import '../bloc.dart';`

Put together, this is how the beginning of a file could look like:

```dart
import 'dart:math';

import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import 'package:schulcloud/utils/placeholder.dart';

import '../model.dart';
import 'article_image.dart';
import 'article_screen.dart';
import 'section.dart';
import 'theme.dart';
```