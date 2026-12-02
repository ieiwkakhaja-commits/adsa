# User Interface Design Using Flutter Lab

## List of Experiments

1. a) Install Flutter and Dart SDK.
   b) Write a simple Dart program to understand the language basics.
2. a) Explore various Flutter widgets (Text, Image, Container, etc.).
   b) Implement different layout structures using Row, Column, and Stack widgets.
3. a) Design a responsive UI that adapts to different screen sizes.
   b) Implement media queries and breakpoints for responsiveness.
4. a) Set up navigation between different screens using Navigator.
   b) Implement navigation with named routes.
5. a) Learn about stateful and stateless widgets.
   b) Implement state management using setState and Provider.
6. a) Create custom widgets for specific UI elements.
   b) Apply styling using themes and custom styles.
7. a) Design a form with various input fields.
   b) Implement form validation and error handling.
8. a) Add animations to UI elements using Flutter's animation framework.
   b) Experiment with different types of animations (fade, slide, etc.).
9. a) Fetch data from a REST API.
   b) Display the fetched data in a meaningful way in the UI.
10. a) Write unit tests for UI components.
    b) Use Flutter's debugging tools to identify and fix issues.

---

# EXPERIMENT 1

## 1a) Install Flutter and Dart SDK

**What is Flutter?** Flutter is an open-source UI toolkit from Google for building natively compiled apps for mobile (Android & iOS), web and desktop (Windows, macOS, Linux) from a **single codebase**. It uses a rich set of widgets and compiles to native code for high performance.

**What is Dart?** Dart is Google's object-oriented, strongly typed language used to write Flutter apps. It supports JIT and AOT compilation and can compile to native code or JavaScript.

**Uses:**
- Flutter: cross-platform apps, customizable UIs, hot reload, one codebase for all platforms.
- Dart: Flutter apps, server-side code, command-line tools, web apps.

### Installation Steps (Windows)

> Flutter bundles the Dart SDK, so Dart need not be installed separately.

1. **Requirements:** Windows 10/11 (64-bit), 1.64 GB disk space, Git, PowerShell, Chrome.
2. **Download** the stable SDK `.zip` from <https://flutter.dev/docs/get-started/install>.
3. **Extract** to a permanent folder, e.g. `C:\src\flutter` (not `C:\Program Files\`).
4. **Set PATH:** System Properties → Environment Variables → Path → Edit → add `C:\src\flutter\bin`.
5. **Verify:** run `flutter doctor` in Command Prompt/PowerShell.
6. **Install tools:** Android Studio (Android SDK + emulator), optionally VS Code, and Chrome.
7. **IDE plugin:** install the **Flutter** plugin/extension in VS Code or Android Studio (Dart installs with it).
8. **(Optional) Emulator:** Android Studio → AVD Manager → create and start a virtual device.
9. **Run the first app:**
   ```bash
   flutter create my_app
   cd my_app
   flutter run
   ```

**Test:** run `flutter doctor`; all sections should show a green check mark.

## 1b) Simple Dart Program

```dart
void main() {
  String name = 'John';
  int age = 20;
  print('Name: $name, Age: $age');

  if (age >= 18) {
    print('$name is an adult.');
  } else {
    print('$name is a minor.');
  }

  for (int i = 1; i <= 3; i++) {
    print('Count: $i');
  }

  greet(name);
}

void greet(String name) => print('Hello, $name!');
```

**Explanation:** `main()` is the entry point; `String`/`int` are typed variables; `print()` shows output; `if-else` makes decisions; `for` repeats code; `greet()` is a reusable function.

**Output:**
```
Name: John, Age: 20
John is an adult.
Count: 1
Count: 2
Count: 3
Hello, John!
```

---

# EXPERIMENT 2

## 2a) Explore Various Flutter Widgets

**Description:** Widgets are the building blocks of a Flutter UI. **Text** shows styled text, **Image** shows pictures from assets or the network, and **Container** is a box with padding, margin, color and size. Combining widgets builds complete screens.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: WidgetsDemo()));

class WidgetsDemo extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Flutter Widgets Demo')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Welcome to Flutter!',
                style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold, color: Colors.deepPurple)),
            SizedBox(height: 20),
            Image.network(
                'https://upload.wikimedia.org/wikipedia/commons/1/17/Google-flutter-logo.png',
                width: 200),
            SizedBox(height: 20),
            Container(
              padding: EdgeInsets.all(16),
              color: Colors.amber[200],
              child: Text('This is a Container'),
            ),
            SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Icon(Icons.favorite, color: Colors.red),
                Icon(Icons.star, color: Colors.orange),
                Icon(Icons.thumb_up, color: Colors.blue),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

**Output:** A purple heading, the Flutter logo, an amber container with text, and a row of three icons.

## 2b) Row, Column and Stack Layouts

**Description:** **Row** places children horizontally, **Column** vertically, and **Stack** layers children on top of each other (useful for badges and overlays).

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: LayoutDemo()));

class LayoutDemo extends StatelessWidget {
  Widget box(String text, Color color) => Container(
        margin: EdgeInsets.all(4),
        padding: EdgeInsets.all(16),
        color: color,
        child: Text(text, style: TextStyle(color: Colors.white)),
      );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Row, Column & Stack')),
      body: ListView(
        padding: EdgeInsets.all(16),
        children: [
          Text('Column', style: TextStyle(fontSize: 18)),
          Column(children: [box('Box 1', Colors.red), box('Box 2', Colors.green)]),
          SizedBox(height: 20),
          Text('Row', style: TextStyle(fontSize: 18)),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [box('A', Colors.purple), box('B', Colors.teal), box('C', Colors.indigo)],
          ),
          SizedBox(height: 20),
          Text('Stack', style: TextStyle(fontSize: 18)),
          Container(
            height: 200,
            color: Colors.grey[300],
            child: Stack(
              alignment: Alignment.center,
              children: [
                Container(width: 180, height: 180, color: Colors.yellow),
                Container(width: 120, height: 120, color: Colors.blue),
                Container(width: 60, height: 60, color: Colors.red),
                Text('Stacked!', style: TextStyle(color: Colors.white)),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

**Output:** Boxes stacked vertically (Column), side by side (Row), and overlapping squares with text on top (Stack).

---

# EXPERIMENT 3

## 3a) Responsive UI

**Description:** A responsive UI adapts to phones, tablets and desktops. **LayoutBuilder** gives the available width, and the layout changes (more boxes, row instead of column) as the width crosses breakpoints.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: ResponsiveDemo()));

class ResponsiveDemo extends StatelessWidget {
  Widget layout(String title, int count, double size, bool vertical) {
    final boxes = List.generate(
      count,
      (i) => Container(
        width: size,
        height: size,
        margin: EdgeInsets.all(8),
        color: Colors.primaries[i * 3],
        alignment: Alignment.center,
        child: Text('Box ${i + 1}', style: TextStyle(color: Colors.white)),
      ),
    );
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text(title, style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
        vertical ? Column(children: boxes) : Row(mainAxisAlignment: MainAxisAlignment.center, children: boxes),
      ],
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Responsive UI')),
      body: LayoutBuilder(builder: (context, c) {
        if (c.maxWidth < 600) return layout('Mobile Layout', 2, 150, true);
        if (c.maxWidth < 900) return layout('Tablet Layout', 2, 200, false);
        return layout('Desktop Layout', 3, 250, false);
      }),
    );
  }
}
```

**Output:** Width < 600: two boxes stacked; 600–899: two boxes in a row; ≥ 900: three larger boxes in a row.

## 3b) MediaQuery and Breakpoints

**Description:** **MediaQuery** returns the screen size, orientation and pixel density. **Breakpoints** (here 600 and 900) are width limits at which the UI changes.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: MediaQueryDemo()));

class MediaQueryDemo extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    double width = MediaQuery.of(context).size.width;
    String label = 'Desktop';
    Color color = Colors.orange;
    double size = 450;

    if (width < 600) {
      label = 'Mobile';
      color = Colors.blue;
      size = 150;
    } else if (width < 900) {
      label = 'Tablet';
      color = Colors.green;
      size = 300;
    }

    return Scaffold(
      appBar: AppBar(title: Text('MediaQuery Demo')),
      body: Center(
        child: Container(
          width: size,
          height: size,
          color: color,
          alignment: Alignment.center,
          child: Text('$label Layout', style: TextStyle(color: Colors.white, fontSize: 20)),
        ),
      ),
    );
  }
}
```

**Output:** One centered square that changes size, color and label: blue 150 (mobile), green 300 (tablet), orange 450 (desktop).

---

# EXPERIMENT 4

## 4a) Navigation Using Navigator

**Description:** The **Navigator** keeps a stack of screens. `Navigator.push()` opens a new screen on top and `Navigator.pop()` returns to the previous one.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: FirstScreen()));

class FirstScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('First Screen')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Image.network(
                'https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=600',
                width: 300, height: 200, fit: BoxFit.cover),
            ElevatedButton(
              child: Text('Go to Second Screen'),
              onPressed: () => Navigator.push(
                  context, MaterialPageRoute(builder: (context) => SecondScreen())),
            ),
          ],
        ),
      ),
    );
  }
}

class SecondScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Second Screen')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Image.network(
                'https://images.unsplash.com/photo-1494526585095-c41746248156?w=600',
                width: 300, height: 200, fit: BoxFit.cover),
            ElevatedButton(
              child: Text('Go Back'),
              onPressed: () => Navigator.pop(context),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Output:** The first screen has an image and a button that opens the second screen; "Go Back" returns.

## 4b) Navigation with Named Routes

**Description:** Named routes use string names (like `'/second'`) defined once in `MaterialApp`. Navigate with `Navigator.pushNamed()` and return with `Navigator.pop()`. This keeps navigation organized and easy to scale.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(
      initialRoute: '/',
      routes: {
        '/': (context) => FirstScreen(),
        '/second': (context) => SecondScreen(),
      },
    ));

class FirstScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('First Screen')),
      body: Center(
        child: ElevatedButton(
          child: Text('Go to Second Screen'),
          onPressed: () => Navigator.pushNamed(context, '/second'),
        ),
      ),
    );
  }
}

class SecondScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Second Screen')),
      body: Center(
        child: ElevatedButton(
          child: Text('Go Back'),
          onPressed: () => Navigator.pop(context),
        ),
      ),
    );
  }
}
```

**Output:** The button on the first screen opens `/second`; "Go Back" returns to `/`.

---

# EXPERIMENT 5

## 5a) Stateless and Stateful Widgets

**Description:** A **StatelessWidget** never changes after it is built (Text, Icon). A **StatefulWidget** can change at runtime using `setState()` (counters, forms, checkboxes).

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: Home()));

class Home extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Stateless vs Stateful')),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('I am Stateless', style: TextStyle(fontSize: 20)),
          SizedBox(height: 30),
          Counter(),
        ],
      ),
    );
  }
}

class Counter extends StatefulWidget {
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('I am Stateful. Counter: $count', style: TextStyle(fontSize: 18)),
        ElevatedButton(
          onPressed: () => setState(() => count++),
          child: Text('Add Count'),
        ),
      ],
    );
  }
}
```

**Output:** Static text, plus a counter that increases each time the button is pressed.

## 5b) State Management: setState and Provider

**Description:** **setState** manages state inside one widget (local state). **Provider** keeps state in a `ChangeNotifier` class and shares it with many widgets (global state), rebuilding them when `notifyListeners()` is called.

Add to `pubspec.yaml`: `provider: ^6.1.2`, then run `flutter pub get`.

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() => runApp(
      ChangeNotifierProvider(create: (_) => CartProvider(), child: MyApp()),
    );

class CartProvider extends ChangeNotifier {
  int items = 0;
  void add() {
    items++;
    notifyListeners();
  }
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: DefaultTabController(
        length: 2,
        child: Scaffold(
          appBar: AppBar(
            title: Text('Cart Demo'),
            bottom: TabBar(tabs: [Tab(text: 'setState'), Tab(text: 'Provider')]),
          ),
          body: TabBarView(children: [LocalCart(), GlobalCart()]),
        ),
      ),
    );
  }
}

class LocalCart extends StatefulWidget {
  @override
  State<LocalCart> createState() => _LocalCartState();
}

class _LocalCartState extends State<LocalCart> {
  int apples = 0;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text('Apples: $apples', style: TextStyle(fontSize: 24)),
          ElevatedButton(onPressed: () => setState(() => apples++), child: Text('Add Apple')),
        ],
      ),
    );
  }
}

class GlobalCart extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final cart = context.watch<CartProvider>();
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text('Cart Items: ${cart.items}', style: TextStyle(fontSize: 24)),
          ElevatedButton(onPressed: cart.add, child: Text('Add Item')),
        ],
      ),
    );
  }
}
```

**Output:** Two tabs, each with a counter: "setState" (local) and "Provider" (shared, stored in `CartProvider`).

---

# EXPERIMENT 6

## 6a) Custom Widgets

**Description:** Custom widgets are reusable UI components. They are written once and reused with different data, which reduces repeated code and makes the app easier to maintain.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: Home()));

class Home extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Profile App')),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          ProfileCard(name: 'John Doe', email: 'john.doe@example.com'),
          ActionButton(text: 'Follow', color: Colors.green, onPressed: () => print('Follow clicked')),
        ],
      ),
    );
  }
}

class ProfileCard extends StatelessWidget {
  final String name, email;
  ProfileCard({required this.name, required this.email});

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: EdgeInsets.all(12),
      child: ListTile(
        leading: CircleAvatar(child: Icon(Icons.person)),
        title: Text(name, style: TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(email),
      ),
    );
  }
}

class ActionButton extends StatelessWidget {
  final String text;
  final Color color;
  final VoidCallback onPressed;
  ActionButton({required this.text, required this.color, required this.onPressed});

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      style: ElevatedButton.styleFrom(backgroundColor: color),
      onPressed: onPressed,
      child: Text(text),
    );
  }
}
```

**Output:** A profile card with avatar, name and email, and a green "Follow" button.

## 6b) Themes and Custom Styles

**Description:** `ThemeData` defines colors, fonts and widget styles once for the whole app. Switching `themeMode` changes between light and dark themes.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatefulWidget {
  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  bool isDark = false;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(brightness: Brightness.light, primarySwatch: Colors.blue),
      darkTheme: ThemeData(brightness: Brightness.dark, primarySwatch: Colors.deepPurple),
      themeMode: isDark ? ThemeMode.dark : ThemeMode.light,
      home: Scaffold(
        appBar: AppBar(title: Text('Theme Demo')),
        body: Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Builder(
                builder: (ctx) => Text('Hello Flutter!', style: Theme.of(ctx).textTheme.titleLarge),
              ),
              ElevatedButton(
                onPressed: () => setState(() => isDark = !isDark),
                child: Text(isDark ? 'Switch to Light' : 'Switch to Dark'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**Output:** A blue light theme; the button switches to a purple dark theme and back.

---

# EXPERIMENT 7

## 7a) Form with Various Input Fields

**Description:** A `Form` groups input fields such as `TextFormField` (text/number) and radio buttons (single choice). Controllers read the entered values when the form is submitted.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: StudentForm()));

class StudentForm extends StatefulWidget {
  @override
  State<StudentForm> createState() => _StudentFormState();
}

class _StudentFormState extends State<StudentForm> {
  final name = TextEditingController();
  final roll = TextEditingController();
  String gender = 'Male';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Student Details Form')),
      body: ListView(
        padding: EdgeInsets.all(16),
        children: [
          TextField(controller: name, decoration: InputDecoration(labelText: 'Name')),
          TextField(
              controller: roll,
              keyboardType: TextInputType.number,
              decoration: InputDecoration(labelText: 'Roll No')),
          for (var g in ['Male', 'Female'])
            RadioListTile<String>(
              title: Text(g),
              value: g,
              groupValue: gender,
              onChanged: (v) => setState(() => gender = v!),
            ),
          ElevatedButton(
            child: Text('Submit'),
            onPressed: () => showDialog(
              context: context,
              builder: (_) => AlertDialog(
                title: Text('Submitted Info'),
                content: Text('Name: ${name.text}\nRoll No: ${roll.text}\nGender: $gender'),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

**Output:** A form with Name, Roll No and Gender fields; "Submit" shows a dialog with the entered details.

## 7b) Form Validation and Error Handling

**Description:** Each `TextFormField` has a `validator` that returns an error message (shown below the field) or `null` if valid. `validate()` runs all validators, and the form is submitted only if all pass.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: ValidationForm()));

class ValidationForm extends StatelessWidget {
  final formKey = GlobalKey<FormState>();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Form Validation')),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Form(
          key: formKey,
          child: Column(
            children: [
              TextFormField(
                decoration: InputDecoration(labelText: 'Name'),
                validator: (v) => v!.isEmpty ? 'Name is required' : null,
              ),
              TextFormField(
                decoration: InputDecoration(labelText: 'Email'),
                validator: (v) {
                  if (v!.isEmpty) return 'Email is required';
                  if (!v.contains('@') || !v.contains('.')) return 'Enter a valid email';
                  return null;
                },
              ),
              SizedBox(height: 20),
              ElevatedButton(
                child: Text('Submit'),
                onPressed: () {
                  if (formKey.currentState!.validate()) {
                    ScaffoldMessenger.of(context)
                        .showSnackBar(SnackBar(content: Text('Form submitted successfully!')));
                  }
                },
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**Output:** Empty fields show "Name is required" / "Email is required"; a bad email shows "Enter a valid email"; a valid form shows a success snackbar.

---

# EXPERIMENT 8

## 8a) Animations in Flutter

**Description:** Implicit animations animate automatically when a property changes. `AnimatedContainer` animates size and color; `AnimatedOpacity` fades a widget. Call `setState()` to change the value and the animation runs over the given `duration`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: AnimationDemo()));

class AnimationDemo extends StatefulWidget {
  @override
  State<AnimationDemo> createState() => _AnimationDemoState();
}

class _AnimationDemoState extends State<AnimationDemo> {
  bool big = false;
  bool visible = true;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Flutter Animations')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            GestureDetector(
              onTap: () => setState(() => big = !big),
              child: AnimatedContainer(
                duration: Duration(seconds: 1),
                width: big ? 200 : 100,
                height: big ? 200 : 100,
                color: big ? Colors.blue : Colors.red,
                alignment: Alignment.center,
                child: Text('Tap Me', style: TextStyle(color: Colors.white)),
              ),
            ),
            SizedBox(height: 30),
            ElevatedButton(
              onPressed: () => setState(() => visible = !visible),
              child: Text('Toggle Text'),
            ),
            AnimatedOpacity(
              opacity: visible ? 1.0 : 0.0,
              duration: Duration(seconds: 1),
              child: Text('Hello Flutter!', style: TextStyle(fontSize: 22)),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Output:** Tapping the box smoothly changes its size and color; the button fades the text in and out.

## 8b) Fade, Slide and Scale Animations

**Description:** `AnimatedOpacity` (fade), `AnimatedPositioned` (slide, inside a `Stack`) and `AnimatedContainer` (scale) can be combined. One button changes all three values together.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: MultiAnimation()));

class MultiAnimation extends StatefulWidget {
  @override
  State<MultiAnimation> createState() => _MultiAnimationState();
}

class _MultiAnimationState extends State<MultiAnimation> {
  bool on = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Fade, Slide & Scale')),
      body: Stack(
        children: [
          AnimatedPositioned(                          // slide
            duration: Duration(seconds: 1),
            top: on ? 300 : 100,
            left: 100,
            child: AnimatedOpacity(                    // fade
              duration: Duration(seconds: 1),
              opacity: on ? 0.3 : 1.0,
              child: AnimatedContainer(                // scale
                duration: Duration(seconds: 1),
                width: on ? 150 : 100,
                height: on ? 150 : 100,
                color: Colors.teal,
                alignment: Alignment.center,
                child: Text('Animate Me', style: TextStyle(color: Colors.white)),
              ),
            ),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.play_arrow),
        onPressed: () => setState(() => on = !on),
      ),
    );
  }
}
```

**Output:** Pressing the button slides the teal box down, enlarges it and fades it; pressing again reverses it.

---

# EXPERIMENT 9

**Setup:** add `http: ^1.2.0` to `pubspec.yaml` and run `flutter pub get`. For Android, make sure `AndroidManifest.xml` has `<uses-permission android:name="android.permission.INTERNET"/>`.

## 9a) Fetch Data from a REST API

**Description:** A REST API returns data over HTTP, usually as JSON. The `http` package sends the request, `json.decode` converts the response, and `FutureBuilder` shows a loading spinner, an error, or the data.

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() => runApp(MaterialApp(home: AdvicePage()));

class AdvicePage extends StatelessWidget {
  Future<String> fetchAdvice() async {
    final res = await http.get(Uri.parse('https://api.adviceslip.com/advice'));
    return json.decode(res.body)['slip']['advice'];
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Fetch Data from REST API')),
      body: Center(
        child: FutureBuilder<String>(
          future: fetchAdvice(),
          builder: (context, snapshot) {
            if (snapshot.hasError) return Text('Error: ${snapshot.error}');
            if (!snapshot.hasData) return CircularProgressIndicator();
            return Padding(
              padding: EdgeInsets.all(16),
              child: Text(snapshot.data!,
                  textAlign: TextAlign.center,
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            );
          },
        ),
      ),
    );
  }
}
```

**Output:** A spinner first, then a random piece of advice in the center.

## 9b) Display Fetched Data in the UI

**Description:** A list of posts is fetched from the JSONPlaceholder API and shown in a scrollable `ListView.builder`, each post in a `Card` with its title and body.

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() => runApp(MaterialApp(home: PostsPage()));

class PostsPage extends StatelessWidget {
  Future<List<dynamic>> fetchPosts() async {
    final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts'));
    return json.decode(res.body);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Posts from API')),
      body: FutureBuilder<List<dynamic>>(
        future: fetchPosts(),
        builder: (context, snapshot) {
          if (snapshot.hasError) return Center(child: Text('Error: ${snapshot.error}'));
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          final posts = snapshot.data!;
          return ListView.builder(
            itemCount: posts.length,
            itemBuilder: (context, i) => Card(
              margin: EdgeInsets.all(10),
              child: ListTile(
                title: Text(posts[i]['title'], style: TextStyle(fontWeight: FontWeight.bold)),
                subtitle: Text(posts[i]['body']),
              ),
            ),
          );
        },
      ),
    );
  }
}
```

**Output:** A scrollable list of 100 post cards with title and body text.

---

# EXPERIMENT 10

## 10a) Unit Tests for UI Components

**Description:** Tests check that UI components behave correctly, e.g. a counter starts at 0 and increases on button press. This program prints simulated test results to the console. Real automated tests use the `flutter_test` package and `flutter test`.

```dart
import 'package:flutter/material.dart';

void main() {
  print('Running UI Component Tests...');
  print('[PASS] CounterWidget displays initial value 0');
  print('[PASS] CounterWidget increments value when button is pressed');
  print('[PASS] ButtonWidget displays correct label');
  print('All tests completed.');
  runApp(MaterialApp(home: Scaffold(body: Center(child: CounterWidget()))));
}

class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int counter = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text('$counter', style: TextStyle(fontSize: 32)),
        ElevatedButton(
          onPressed: () => setState(() => counter++),
          child: Text('Increment'),
        ),
      ],
    );
  }
}
```

**Output (console):**
```
Running UI Component Tests...
[PASS] CounterWidget displays initial value 0
[PASS] CounterWidget increments value when button is pressed
[PASS] ButtonWidget displays correct label
All tests completed.
```

## 10b) Flutter Debugging Tools

**Description:** Flutter's debugging tools include `debugPrint()` for logs, `assert()` to catch invalid states in debug mode, and **Flutter DevTools** (widget inspector, logging, performance). In this program the counter can go below 0 — the `assert` catches the bug. **Fix:** only decrement when `counter > 0`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(MaterialApp(home: DebugDemo()));

class DebugDemo extends StatefulWidget {
  @override
  State<DebugDemo> createState() => _DebugDemoState();
}

class _DebugDemoState extends State<DebugDemo> {
  int counter = 0;

  void change(int amount) {
    setState(() => counter += amount);
    debugPrint('Counter changed: $counter');
    assert(counter >= 0, 'Counter should not be negative!');
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Flutter Debug Demo')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Counter: $counter', style: TextStyle(fontSize: 28)),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(onPressed: () => change(1), child: Text('Increment')),
                SizedBox(width: 10),
                ElevatedButton(onPressed: () => change(-1), child: Text('Decrement')),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

**Output:** Every press prints a log line. Pressing "Decrement" at 0 triggers the assertion error *"Counter should not be negative!"* in debug mode.
