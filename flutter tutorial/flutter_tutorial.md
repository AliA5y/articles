Building Interactive Onboarding Tutorials in Flutter with flutter_tutorial_overlay

Interactive tutorials are one of the best ways to guide users through your app, especially when introducing new features or onboarding users for the first time. In Flutter, the flutter_tutorial_overlay package makes it easy to create tutorials that highlight widgets, display tooltips, and guide users step-by-step.
In this article, we’ll explore two clean approaches for implementing tutorials in Flutter:

1. Using static/global keys and methods
2. Using an instance-based tutorial class stored in a state manager

Both approaches will demonstrate three tutorial steps and show how to optionally display a single dismissable step without buttons.

Setting Up

create a new flutter project named tutorial_demo

Open terminal in the root of your project and run thesse command

```shell
flutter pub add flutter_tutorial_overlay
flutter pub add provider
```

---

Approach 1: Static Keys and Static Method
This approach is suitable for small apps or quick demos. We define a tutorial class with static keys and a static show method.

Create a file home_tutorial.dart inside lib folder and add this code

```dart
import 'package:flutter/material.dart';
import 'package:flutter_tutorial_overlay/flutter_tutorial_overlay.dart';

class HomeTutorial {
  // Static keys for widgets
  static final GlobalKey actionButtonKey = GlobalKey();
  static final GlobalKey menuButtonKey = GlobalKey();
  static final GlobalKey searchButtonKey = GlobalKey();

  // Define all tutorial steps
  static final List<TutorialStep> steps = [
    TutorialStep(
      targetKey: actionButtonKey,
      title: "Action Button",
      description: "Tap here to perform the main action.",
      tag: "action",
    ),
    TutorialStep(
      targetKey: menuButtonKey,
      title: "Menu",
      description: "Open the navigation menu for more options.",
      tag: "menu",
    ),
    TutorialStep(
      targetKey: searchButtonKey,
      title: "Search",
      description: "Use this to search content in the app.",
      tag: "search",
    ),
  ];

  /// Show tutorial. If [tag] is provided, only show that step
  static void show(BuildContext context, {String? tag}) {
    TutorialStep? step;
    if (tag != null) {
      step = steps.where((s) => s.tag == tag).firstOrNull;
    }

    TutorialOverlay(
      context: context,
      steps: step != null ? [step] : steps,
      // if tag is not null (single step) make the overlay dismissable because the buttons will be hidden for a single step
      dismissable: tag != null,
      // if tage is null we should show the buttons and them in case of single step
      showButtons: tag == null,
      onComplete: () => debugPrint("Tutorial completed"),
    ).show();
  }

  /// Convenience method to show a single step
  static void showSingleStep(BuildContext context, String tag) {
    show(context, tag: tag);
  }
}
```

Using the Static Tutorial in a Widget:
Create a file home_page.dart inside lib folder and add this code

```dart
import 'package:flutter/material.dart';
import 'package:tutorial_demo/home_tutorial.dart';

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Home Tutorial"),
        actions: [
          IconButton(
            key: HomeTutorial.menuButtonKey,
            icon: const Icon(Icons.menu),
            onPressed: () {},
          ),
          IconButton(
            key: HomeTutorial.searchButtonKey,
            icon: const Icon(Icons.search),
            onPressed: () {},
          ),
        ],
      ),
      body: Center(
        child: ElevatedButton(
          key: HomeTutorial.actionButtonKey,
          onPressed: () {},
          child: const Text("Action"),
        ),
      ),
      floatingActionButton: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            heroTag: "all",
            onPressed: () => HomeTutorial.show(context),
            child: const Icon(Icons.play_arrow),
          ),
          const SizedBox(height: 12),
          FloatingActionButton(
            heroTag: "single",
            onPressed: () => HomeTutorial.showSingleStep(context, "menu"),
            child: const Icon(Icons.filter_1),
          ),
        ],
      ),
    );
  }
}
```

Now replace your main.dart code with this code and run the app

```dart
import 'package:flutter/material.dart';
import 'package:tutorial_demo/home_page.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Tutorial Overlay Example',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: HomePage(),
    );
  }
}
```

✅ Pros: Quick setup, minimal boilerplate
❌ Cons: Keys live globally, less scalable, harder to test

---

Approach 2: Instance-Based Tutorial with State Manager
For production-ready apps, encapsulating the tutorial in a class and managing it via a state manager is a clean and scalable solution.
Step 1: Tutorial Class

Replace the code in home_tutorial.dart with the following

```dart
import 'package:flutter/material.dart';
import 'package:flutter_tutorial_overlay/flutter_tutorial_overlay.dart';

class HomeTutorial {
  final GlobalKey actionButtonKey = GlobalKey();
  final GlobalKey menuButtonKey = GlobalKey();
  final GlobalKey searchButtonKey = GlobalKey();

  late final List<TutorialStep> steps = [
    TutorialStep(
      targetKey: actionButtonKey,
      title: "Action Button",
      description: "Tap here to perform the main action.",
      tag: "action",
    ),
    TutorialStep(
      targetKey: menuButtonKey,
      title: "Menu",
      description: "Open the navigation menu for more options.",
      tag: "menu",
    ),
    TutorialStep(
      targetKey: searchButtonKey,
      title: "Search",
      description: "Use this to search content in the app.",
      tag: "search",
    ),
  ];

  /// Show tutorial. If [tag] is provided, only show that step
  void show(BuildContext context, {String? tag}) {
    TutorialStep? step;
    if (tag != null) {
      step = steps.where((s) => s.tag == tag).firstOrNull;
    }

    TutorialOverlay(
      context: context,
      steps: step != null ? [step] : steps,
      // if tag is not null (single step) make the overlay dismissable because the buttons will be hidden for a single step
      dismissable: tag != null,
      // if tage is null we should show the buttons and them in case of single step
      showButtons: tag == null,
      onComplete: () => debugPrint("Tutorial completed"),
    ).show();
  }

  /// Convenience method to show a single step
  void showSingleStep(BuildContext context, String tag) {
    show(context, tag: tag);
  }
}
```

---

Step 2: Create the file home_provider.dart home a Provider for the Tutorial

```dart
import 'package:flutter/material.dart';
import 'package:tutorial_demo/home_tutorial.dart';

class HomeProvider with ChangeNotifier {
  final HomeTutorial tutorial = HomeTutorial();
}

```

Step 3: Consume in a Widget

Replace the code in home_page.dart with the following

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:tutorial_demo/home_provider.dart';

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    final tutorialProvider = Provider.of<HomeProvider>(context, listen: false);
    final tutorial = tutorialProvider.tutorial;

    return Scaffold(
      appBar: AppBar(
        title: const Text("Home Tutorial"),
        actions: [
          IconButton(
            key: tutorial.menuButtonKey,
            icon: const Icon(Icons.menu),
            onPressed: () {},
          ),
          IconButton(
            key: tutorial.searchButtonKey,
            icon: const Icon(Icons.search),
            onPressed: () {},
          ),
        ],
      ),
      body: Center(
        child: ElevatedButton(
          key: tutorial.actionButtonKey,
          onPressed: () {},
          child: const Text("Action"),
        ),
      ),
      floatingActionButton: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            heroTag: "all",
            onPressed: () => tutorial.show(context),
            child: const Icon(Icons.play_arrow),
          ),
          const SizedBox(height: 12),
          FloatingActionButton(
            heroTag: "single",
            onPressed: () => tutorial.showSingleStep(context, "menu"),
            child: const Icon(Icons.filter_1),
          ),
        ],
      ),
    );
  }
}

```

Now replace your main.dart code with this code and run the app

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:tutorial_demo/home_provider.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Tutorial Overlay Example',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: ChangeNotifierProvider<HomeProvider>(
        create: (context) => HomeProvider(),
        child: HomePage(),
      ),
    );
  }
}

```

Showcase
Here’s how the tutorial looks in action (single-step dismissable overlay):

<p align="center"> <img src="https://raw.githubusercontent.com/AliA5y/flutter_tutorial_overlay/main/assets/tutorial_overlay.gif" alt="Flutter Tutorial Overlay Demo" width="400"/> </p> 
•	Top FAB: shows all three tutorial steps.
•	Bottom FAB: shows only the “menu” step, dismissable by tapping anywhere.
________________________________________
✅ Pros
•	Encapsulated keys and steps
•	Lifecycle-aware via Provider
•	Scalable for multiple tutorials and screens
•	Testable and maintainable
❌ Slightly more setup but ideal for production apps
________________________________________
This modification keeps the tutorial modular and professional, separating the UI, tutorial logic, and state management cleanly.

Summary and Best Practices

| **Feature**              | **Static / Global Approach** | **Instance + State Manager**         |
| ------------------------ | ---------------------------- | ------------------------------------ |
| **Setup**                | Minimal                      | Slightly more boilerplate            |
| **Scalability**          | Low                          | High                                 |
| **Testability**          | Low                          | High                                 |
| **Lifecycle management** | Keys always in memory        | Managed by Provider / ChangeNotifier |
| **Code organization**    | Flat / quick                 | Clean and modular                    |

Key points for both approaches:
• Use dismissable: true to allow tap outside to dismiss.
• Use showButtons: false to make single-step, lightweight tutorials.
• Use the tag parameter to show a specific step when needed.

---

Conclusion
flutter_tutorial_overlay is a simple yet powerful package to create interactive tutorials and guided onboarding in Flutter.
For small apps or demos, static/global keys work fine. For professional apps, instance-based tutorials stored in a state manager are cleaner, scalable, and maintainable.
By following the approaches above, you can implement single-step tutorials, full walkthroughs, or anything in between — all while keeping your code organized and modular.
Try it now: pub.dev/packages/flutter_tutorial_overlay
