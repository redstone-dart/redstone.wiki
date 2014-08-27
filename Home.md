###Introduction
Redstone.dart is a server-side, metadata driven microframework for [Dart](https://www.dartlang.org/). 

####How does it work?
Redstone.dart allows you to easily publish your functions and classes through a web interface, by just adding some annotations to them. 

```dart

import 'package:redstone/server.dart' as app;

@app.Route("/")
helloWorld() => "Hello, World!";

main() {
  app.setupConsoleLog();
  app.start();
}
``` 
Does this example look familiar? Redstone.dart took a lot of ideas and concepts from the Python's [Flask](http://flask.pocoo.org/) microframework.

###Quick Start Guide
* [[Installation]]
* [[Feature tour]]

###Reference
* [[Routes]]
* [[Interceptors]]
* [[Error handlers]]
* [[Groups]]
* [[Dependency Injection]]
* [[Importing libraries]]
* [[Plugin API]]
* [[Shelf Middlewares]]
* [[Unit test]]
* [[Server Configuration]]
* [[Deploy]]

###Plugins
* [[redstone_mapper]]
* [[redstone_mapper_mongo]]
* [[redstone_mapper_pg]]
* [[redstone_web_socket]]

###Improve this wiki
Found a problem? Feel free to improve this wiki :)