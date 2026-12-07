# 02 · Dart Essentials

> **Valderas_Nhica_PKS / 01-programming-fundamentals**  
> Dart language fundamentals with practical Flutter context — from core syntax to async programming.

---

## Table of Contents

1. [Dart Core — Variables & Type System](#1-dart-core--variables--type-system)
2. [Collections — List, Map, Set](#2-collections--list-map-set)
3. [Object-Oriented Programming in Dart](#3-object-oriented-programming-in-dart)
4. [Null Safety](#4-null-safety)
5. [Async Programming — Futures & Streams](#5-async-programming--futures--streams)
6. [Flutter Context Examples](#6-flutter-context-examples)
7. [External References](#external-references)

---

## 1. Dart Core — Variables & Type System

### 1.1 Variable Declaration Keywords

| Keyword  | Mutability | Type Inference | Notes                                         |
|----------|------------|----------------|-----------------------------------------------|
| `var`    | Mutable    | ✅ Inferred    | Type locked after first assignment            |
| `dynamic`| Mutable    | ❌ No type     | Like JS `any` — use sparingly                 |
| `final`  | Immutable  | ✅ Inferred    | Set once at runtime                           |
| `const`  | Immutable  | ✅ Inferred    | Compile-time constant — deeply immutable      |
| `late`   | Mutable    | Explicit       | Deferred initialisation, non-nullable         |

```dart
// var — inferred as String, cannot later reassign to int
var name = "Alice";
// name = 42;  // Compile error

// dynamic — opt out of static typing
dynamic anything = "hello";
anything = 42;     // ok
anything = true;   // ok

// final — single assignment, runtime value ok
final DateTime now = DateTime.now();

// const — must be compile-time constant
const double pi = 3.14159;
const List<int> primes = [2, 3, 5, 7, 11];

// late — declare now, initialise later (non-null guaranteed)
late String config;
void init() { config = loadFromFile(); }
```

### 1.2 Built-in Types

```dart
// Numbers
int    age     = 30;
double height  = 1.75;
num    generic = 3;    // supertype of int and double

// Strings
String greeting = "Hello, $name!";          // interpolation
String multiLine = """
  This is a
  multi-line string.
""";

// Booleans
bool isLoggedIn = false;

// Records (Dart 3.0+) — anonymous immutable value types
(String, int) pair = ("Alice", 30);
var (:name, :age) = (name: "Bob", age: 25);  // named record, destructuring
```

### 1.3 Type Inference vs Explicit Typing

```dart
// Idiomatic Dart — use explicit types for public APIs, var for locals
int add(int a, int b) => a + b;

// Type aliases (typedef)
typedef JsonMap = Map<String, dynamic>;
JsonMap parseJson(String raw) => json.decode(raw);
```

---

## 2. Collections — List, Map, Set

### 2.1 List (ordered, indexed)

```dart
// Fixed vs growable
var fixed    = List<int>.filled(3, 0);    // [0, 0, 0]
var growable = <int>[];

// Literal syntax
List<String> fruits = ["apple", "banana", "cherry"];

// Common operations
fruits.add("date");
fruits.addAll(["elderberry", "fig"]);
fruits.remove("banana");
fruits.insert(1, "avocado");

print(fruits.length);              // 5
print(fruits.contains("apple"));   // true
print(fruits.reversed.toList());   // reversed copy

// Iteration
for (final f in fruits) print(f);
fruits.forEach((f) => print(f));

// Functional methods
var lengths  = fruits.map((f) => f.length).toList();
var longOnes = fruits.where((f) => f.length > 5).toList();
var total    = [1, 2, 3, 4].reduce((a, b) => a + b);  // 10

// Spread & collection-if / collection-for (Dart 2.3+)
bool showExtra = true;
var combined = [
  ...fruits,
  if (showExtra) "guava",
  for (int i = 0; i < 3; i++) "item_$i",
];
```

### 2.2 Map (key-value pairs)

```dart
// Literal
Map<String, int> scores = {
  "Alice": 95,
  "Bob":   87,
  "Carol": 92,
};

// Operations
scores["Dave"] = 78;           // add
scores.remove("Bob");          // remove
scores.update("Alice", (v) => v + 5);  // update

// Lookup — safe access
int? score = scores["Alice"];  // null if missing
int  safe  = scores["Zara"] ?? 0;  // fallback

// Iteration
scores.forEach((name, pts) => print("$name: $pts"));
var names = scores.keys.toList();
var vals  = scores.values.toList();

// Transformation
var graded = scores.map(
  (name, pts) => MapEntry(name, pts >= 90 ? "A" : "B"),
);
```

### 2.3 Set (unique, unordered)

```dart
Set<String> tags = {"flutter", "dart", "mobile"};

tags.add("web");
tags.add("dart");   // duplicate — ignored

// Set operations
var a = {1, 2, 3, 4};
var b = {3, 4, 5, 6};

print(a.union(b));        // {1, 2, 3, 4, 5, 6}
print(a.intersection(b)); // {3, 4}
print(a.difference(b));   // {1, 2}
```

### 2.4 Collection Comparison

```
┌──────────┬──────────────┬──────────┬──────────────────────────────┐
│ Type     │ Ordered      │ Unique   │ Access                       │
├──────────┼──────────────┼──────────┼──────────────────────────────┤
│ List     │ ✅ Yes       │ ❌ No    │ By index: list[0]            │
│ Map      │ Insertion    │ Keys only│ By key: map["key"]           │
│ Set      │ ❌ No        │ ✅ Yes   │ Contains check; no index     │
└──────────┴──────────────┴──────────┴──────────────────────────────┘
```

---

## 3. Object-Oriented Programming in Dart

### 3.1 Classes & Constructors

```dart
class Person {
  // Instance fields
  final String name;
  int age;

  // Generative constructor with initialiser list
  Person(this.name, this.age);

  // Named constructor
  Person.guest() : name = "Guest", age = 0;

  // Factory constructor — can return existing instance or subtype
  factory Person.fromJson(Map<String, dynamic> json) {
    return Person(json["name"] as String, json["age"] as int);
  }

  // Instance method
  String greet() => "Hi, I'm $name ($age)";

  // Override toString
  @override
  String toString() => "Person($name, $age)";
}

// Usage
final alice = Person("Alice", 30);
final guest = Person.guest();
final bob   = Person.fromJson({"name": "Bob", "age": 25});
```

### 3.2 Inheritance & Mixins

```dart
// Inheritance
class Employee extends Person {
  final String role;

  Employee(String name, int age, this.role) : super(name, age);

  @override
  String greet() => "${super.greet()} — $role";
}

// Abstract classes (define interface)
abstract class Shape {
  double area();
  double perimeter();
}

class Circle extends Shape {
  final double radius;
  Circle(this.radius);

  @override double area()      => 3.14159 * radius * radius;
  @override double perimeter() => 2 * 3.14159 * radius;
}

// Mixins — reusable behaviour without inheritance chain
mixin Flyable {
  String fly() => "$runtimeType is flying!";
  int get altitude => 1000;
}

mixin Swimmable {
  String swim() => "$runtimeType is swimming!";
}

class Duck extends Animal with Flyable, Swimmable {
  Duck() : super("Duck", "Quack");
}
```

### 3.3 Getters, Setters & Operator Overloading

```dart
class Temperature {
  double _celsius;

  Temperature(this._celsius);

  double get celsius    => _celsius;
  double get fahrenheit => _celsius * 9 / 5 + 32;

  set celsius(double value) {
    if (value < -273.15) throw ArgumentError("Below absolute zero");
    _celsius = value;
  }

  // Operator overloading
  Temperature operator +(Temperature other) =>
      Temperature(_celsius + other._celsius);

  @override
  String toString() => "${_celsius.toStringAsFixed(1)}°C";
}
```

### 3.4 Extensions (Dart 2.7+)

```dart
extension StringExtensions on String {
  String get capitalized =>
      isEmpty ? this : "${this[0].toUpperCase()}${substring(1)}";

  bool get isEmail => contains("@") && contains(".");
}

// Usage
"hello".capitalized;  // "Hello"
"test@example.com".isEmail;  // true
```

---

## 4. Null Safety

Dart's **sound null safety** (Dart 2.12+) means variables are non-nullable by default.

### 4.1 Nullable Types with `?`

```dart
// Non-nullable (default) — cannot be null
String name = "Alice";
// name = null;  // Compile error!

// Nullable — append ?
String? nickname = null;   // ok
int?    age;               // null by default

// Checking before use
if (nickname != null) {
  print(nickname.length);  // safe — Dart knows it's non-null here
}
```

### 4.2 Null-Aware Operators

| Operator | Name                     | Behaviour                                           |
|----------|--------------------------|-----------------------------------------------------|
| `??`     | If-null (null coalescing)| Returns right side if left is null                  |
| `??=`    | Null-aware assignment    | Assigns only if variable is null                    |
| `?.`     | Null-aware access        | Short-circuits to null if receiver is null          |
| `!`      | Null assertion           | Assert non-null; throws if null (use sparingly)     |
| `...?`   | Null-aware spread        | Spread only if collection is non-null               |

```dart
String? city;

// ?? — fallback value
String display = city ?? "Unknown";

// ??= — assign if null
city ??= "Nairobi";

// ?. — safe navigation (avoids null dereference)
int? len = city?.length;   // null if city is null

// ! — force unwrap (use only when you're certain)
int confirmed = city!.length;  // throws StateError if null

// Chaining
String? user;
int? nameLen = user?.trim()?.length;

// Null-aware spread
List<String>? extras;
var all = ["base", ...?extras];  // ["base"] if extras is null
```

### 4.3 `late` Keyword

```dart
// late — defers initialisation, removes null check burden
class AppConfig {
  late String apiKey;    // non-nullable, set before first read
  late final String env; // final + late: set once, lazily

  void load() {
    apiKey = const String.fromEnvironment("API_KEY");
    env    = "production";
  }
}

// late with lazy initialisation (computed on first access)
late final List<int> primes = _computePrimes();

List<int> _computePrimes() {
  // expensive computation — only runs once, on first access
  return [2, 3, 5, 7, 11];
}
```

### 4.4 Null Safety Flow

```
   Variable declared
         │
    Is it nullable (?)
    ┌────┴────┐
   Yes        No
    │          │
  String?    String ─── always safe to use directly
    │
  Check before use?
  ┌──────┴──────┐
 Yes            No
  │              │
 Safe         Use ?., ??, or !
 access       operators
```

---

## 5. Async Programming — Futures & Streams

### 5.1 Future — Single Async Value

A `Future<T>` represents a value that will be available at some point in the future.

```dart
// Creating a Future
Future<String> fetchUser(int id) async {
  await Future.delayed(Duration(seconds: 1));  // simulate network
  return "User_$id";
}

// Consuming with async/await
Future<void> main() async {
  print("Fetching...");
  final user = await fetchUser(42);
  print("Got: $user");  // Got: User_42
}

// then / catchError / whenComplete (callback style)
fetchUser(42)
  .then((user) => print("Got: $user"))
  .catchError((e)  => print("Error: $e"))
  .whenComplete(() => print("Done"));

// Future.wait — run multiple futures concurrently
final results = await Future.wait([
  fetchUser(1),
  fetchUser(2),
  fetchUser(3),
]);
print(results);  // [User_1, User_2, User_3]
```

### 5.2 Error Handling in Async Code

```dart
Future<void> riskyOperation() async {
  try {
    final data = await fetchFromNetwork();
    process(data);
  } on NetworkException catch (e) {
    print("Network error: ${e.message}");
  } on FormatException catch (e) {
    print("Format error: $e");
  } catch (e, stackTrace) {
    print("Unknown error: $e");
    print(stackTrace);
  } finally {
    cleanup();
  }
}
```

### 5.3 Streams — Multiple Async Values

A `Stream<T>` is like a `Future` but for a sequence of values over time.

```dart
// Creating a stream
Stream<int> countUp(int max) async* {
  for (int i = 0; i <= max; i++) {
    await Future.delayed(Duration(milliseconds: 500));
    yield i;  // emit value
  }
}

// Consuming a stream
Future<void> listenToStream() async {
  await for (final value in countUp(5)) {
    print(value);  // 0, 1, 2, 3, 4, 5 (with delays)
  }
}

// StreamController — manually controlled stream
final controller = StreamController<String>();

controller.stream.listen(
  (data)  => print("Data: $data"),
  onError: (e) => print("Error: $e"),
  onDone:  ()  => print("Stream closed"),
);

controller.sink.add("Hello");
controller.sink.add("World");
await controller.close();
```

### 5.4 Stream Transformations

```dart
final stream = Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

stream
  .where((n)   => n.isEven)            // filter
  .map((n)     => n * n)               // transform
  .take(3)                             // limit
  .listen((n)  => print(n));           // 4, 16, 36
```

### 5.5 Async Concepts Summary

```
┌─────────────────┬────────────────────────┬───────────────────────────────┐
│ Concept         │ Use Case               │ Returns                       │
├─────────────────┼────────────────────────┼───────────────────────────────┤
│ Future<T>       │ Single async result    │ One value or error            │
│ Stream<T>       │ Series of async values │ Multiple values over time     │
│ async/await     │ Readable async code    │ Syntactic sugar for Futures   │
│ async*/ yield   │ Generate stream vals   │ Stream<T>                     │
│ StreamController│ Manual stream control  │ Sink (input) + Stream (out)   │
└─────────────────┴────────────────────────┴───────────────────────────────┘
```

---

## 6. Flutter Context Examples

### 6.1 State Management with `setState`

```dart
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;

  void _increment() {
    setState(() {           // triggers rebuild
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text("Count: $_count"),
        ElevatedButton(
          onPressed: _increment,
          child: const Text("Increment"),
        ),
      ],
    );
  }
}
```

### 6.2 Async Data Loading with `FutureBuilder`

```dart
class UserProfile extends StatelessWidget {
  final int userId;
  const UserProfile({super.key, required this.userId});

  Future<Map<String, dynamic>> _fetchUser() async {
    final response = await http.get(
      Uri.parse("https://api.example.com/users/$userId"),
    );
    return json.decode(response.body) as Map<String, dynamic>;
  }

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<Map<String, dynamic>>(
      future: _fetchUser(),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const CircularProgressIndicator();
        }
        if (snapshot.hasError) {
          return Text("Error: ${snapshot.error}");
        }
        final user = snapshot.data!;
        return Text("Hello, ${user["name"]}!");
      },
    );
  }
}
```

### 6.3 Real-time Data with `StreamBuilder`

```dart
class LiveScore extends StatelessWidget {
  const LiveScore({super.key});

  Stream<int> get _scoreStream =>
      Stream.periodic(Duration(seconds: 1), (i) => i * 3).take(10);

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<int>(
      stream: _scoreStream,
      initialData: 0,
      builder: (context, snapshot) {
        return Text(
          "Score: ${snapshot.data}",
          style: Theme.of(context).textTheme.headlineMedium,
        );
      },
    );
  }
}
```

### 6.4 Null Safety in Flutter Widgets

```dart
class ProfileCard extends StatelessWidget {
  final String name;
  final String? bio;           // optional
  final String? avatarUrl;

  const ProfileCard({
    super.key,
    required this.name,        // non-nullable — must provide
    this.bio,                  // nullable — optional
    this.avatarUrl,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          // Null-aware conditional rendering
          if (avatarUrl != null)
            Image.network(avatarUrl!),

          Text(name),

          // ?? provides fallback
          Text(bio ?? "No bio provided"),
        ],
      ),
    );
  }
}
```

---

## External References

- [Dart Language Tour — dart.dev](https://dart.dev/language)
- [Flutter Official Documentation](https://docs.flutter.dev/)
- [Dart Null Safety — Sound Null Safety](https://dart.dev/null-safety)

---

← [Back to README](../README.md) · [← 01 — Syntax & Structures](./01-syntax-and-structures.md) · Next: [03 — Scripting Languages](./03-scripting-languages.md) →
