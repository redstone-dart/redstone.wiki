If you invoke the `start()` method with no arguments, the server will be configured with default values:

Argument       | Default Value
---------------|---------------
host           | "0.0.0.0"
port           | 8080
staticDir      | "../web"
indexFiles     | ["index.html"]
followLinks    | false
jailRoot       | true

During development, you will probably need to set `followLinks = true` and `jailRoot = false`, since Dartium will request for .dart files that are not in web folder. Although, doing so in production environment can lead to security issues.

## Logging

Redstone.dart provides a helper method to set a simple log handler, that outputs the messages to the console:

```Dart
app.setupConsoleLog();
```

By default, the log level is setted to INFO, which logs the startup process and errors. If you want to see all the log messages, you can set the level to ALL:

```Dart
import 'package:logging/logging.dart';


main() {
  app.setupConsoleLog(Level.ALL);
  ...
}
```

If you want to output the messages to a different place (for example, a file), you can define your own log handler:

```Dart
Logger.root.level = Level.ALL;
Logger.root.onRecord.listen((LogRecord rec) {
  ...
});
```