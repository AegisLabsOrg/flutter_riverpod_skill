---
name: "flutter-riverpod"
description: "Write idiomatic Flutter + Riverpod 3 code using code generation, Notifier/AsyncNotifier, and best practices. Use when the user asks to add state management, create providers, or work with Riverpod in a Flutter project."
---

# flutter-riverpod

## Goal

Implement Flutter state management using **Riverpod 3** with code generation (`@riverpod`). Produce idiomatic, compile-safe, lint-clean code following the official Riverpod 3 best practices. Choose the correct provider type, widget type, and `ref` method for every situation.

---

## 1. Setup

### pubspec.yaml

```yaml
dependencies:
  flutter_riverpod: ^3.0.0
  riverpod_annotation: ^3.0.0

dev_dependencies:
  build_runner: ^2.4.0
  riverpod_generator: ^3.0.0
  riverpod_lint: ^3.0.0
  custom_lint: ^0.7.0
```

### analysis_options.yaml

```yaml
analyzer:
  plugins:
    - custom_lint
```

### Generate code

```bash
# One-shot
dart run build_runner build --delete-conflicting-outputs

# Watch mode during development
dart run build_runner watch --delete-conflicting-outputs
```

### App entry point

```dart
void main() {
  runApp(
    const ProviderScope(   // Required — wraps the entire app
      child: MyApp(),
    ),
  );
}
```

---

## 2. Provider Type Decision Tree

```
Do you need to mutate state from the UI?
├── NO  → Functional provider (read-only)
│         Is the value async?
│         ├── NO  → @riverpod T myProvider(Ref ref)
│         ├── YES (Future) → @riverpod Future<T> myProvider(Ref ref) async
│         └── YES (Stream) → @riverpod Stream<T> myProvider(Ref ref)
│
└── YES → Class-based Notifier (mutable)
          Is build() async?
          ├── NO  → class MyNotifier extends _$MyNotifier { T build() }
          └── YES → class MyNotifier extends _$MyNotifier { Future<T> build() async }
```

**Rule of thumb:**
- Simple computed/fetched data with no mutations → functional `@riverpod`
- Anything with public methods that mutate state → `Notifier` / `AsyncNotifier`

---

## 3. Functional Providers (Read-only)

### Synchronous

```dart
// counter.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
part 'counter.g.dart';

@riverpod
String greeting(Ref ref) => 'Hello, Riverpod 3!';
```

### Async (replaces FutureProvider)

```dart
// user_provider.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
part 'user_provider.g.dart';

@riverpod
Future<User> user(Ref ref, {required String userId}) async {
  final repo = ref.watch(userRepositoryProvider);
  return repo.fetchUser(userId);
}
```

### Stream

```dart
@riverpod
Stream<List<Message>> messages(Ref ref, String chatId) {
  return ref.watch(chatRepositoryProvider).messagesStream(chatId);
}
```

### Family (parameterized) — just use function parameters

```dart
// With code generation, family = extra function parameters. No .family modifier needed.
@riverpod
Future<List<Product>> products(Ref ref, {required int page, int limit = 20}) async {
  return ref.watch(productRepositoryProvider).fetch(page: page, limit: limit);
}

// Usage:
ref.watch(productsProvider(page: 1));
ref.watch(productsProvider(page: 2, limit: 50));
```

---

## 4. Notifier (Mutable Synchronous State)

```dart
// todos_notifier.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
part 'todos_notifier.g.dart';

@riverpod
class Todos extends _$Todos {
  @override
  List<Todo> build() => [];   // Initial state — called once on first use

  void add(Todo todo) {
    state = [...state, todo];  // State is immutable — always reassign
  }

  void remove(String id) {
    state = state.where((t) => t.id != id).toList();
  }

  void toggle(String id) {
    state = [
      for (final t in state)
        if (t.id == id) t.copyWith(completed: !t.completed) else t,
    ];
  }
}
```

---

## 5. AsyncNotifier (Mutable Async State)

```dart
// auth_notifier.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
part 'auth_notifier.g.dart';

@riverpod
class Auth extends _$Auth {
  @override
  Future<User?> build() async {
    // Called once. Use ref.watch here for reactive dependencies.
    return ref.watch(authRepositoryProvider).currentUser();
  }

  Future<void> signIn(String email, String password) async {
    // Set loading before the call
    state = const AsyncLoading();
    // AsyncValue.guard converts exceptions → AsyncError automatically
    state = await AsyncValue.guard(
      () => ref.read(authRepositoryProvider).signIn(email, password),
    );
  }

  Future<void> signOut() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(authRepositoryProvider).signOut(),
    );
  }
}
```

### AsyncNotifier with keepAlive (persists across navigations)

```dart
@Riverpod(keepAlive: true)
class UserProfile extends _$UserProfile {
  @override
  Future<Profile> build() async {
    return ref.watch(profileRepositoryProvider).load();
  }
}
```

---

## 6. Widget Types

### ConsumerWidget (stateless, most common)

```dart
class UserCard extends ConsumerWidget {
  const UserCard({super.key, required this.userId});
  final String userId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userAsync = ref.watch(userProvider(userId: userId));

    return userAsync.when(
      data: (user) => Text(user.name),
      loading: () => const CircularProgressIndicator(),
      error: (e, st) => Text('Error: $e'),
    );
  }
}
```

### ConsumerStatefulWidget (when you need StatefulWidget lifecycle)

```dart
class SearchPage extends ConsumerStatefulWidget {
  const SearchPage({super.key});

  @override
  ConsumerState<SearchPage> createState() => _SearchPageState();
}

class _SearchPageState extends ConsumerState<SearchPage> {
  late final TextEditingController _controller;

  @override
  void initState() {
    super.initState();
    _controller = TextEditingController();
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final results = ref.watch(searchResultsProvider(_controller.text));
    // ...
  }
}
```

### Consumer (inline, for targeted rebuilds)

```dart
// Only rebuild the subtitle, not the whole card
ListTile(
  title: const Text('Count'),
  subtitle: Consumer(
    builder: (context, ref, _) {
      final count = ref.watch(counterProvider);
      return Text('$count');
    },
  ),
);
```

---

## 7. ref Rules — Critical

| Location | Method | Reason |
|---|---|---|
| Inside `build()` | `ref.watch()` | Reactive — rebuilds when value changes |
| Inside `build()` of a Notifier | `ref.watch()` | Same: creates reactive dependency |
| Event handler / callback | `ref.read()` | One-shot read, no subscription |
| Inside Notifier method | `ref.read()` | Methods are not reactive contexts |
| Side effect on state change | `ref.listen()` | Callback fires on every change |

```dart
// ✅ CORRECT
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);          // ✅ reactive in build
    return ElevatedButton(
      onPressed: () => ref.read(counterProvider.notifier).increment(), // ✅ read in callback
      child: Text('$count'),
    );
  }
}

// ❌ WRONG
ElevatedButton(
  onPressed: () {
    final count = ref.watch(counterProvider); // ❌ watch in callback — lint error
  },
)
```

### ref.listen — for side effects (SnackBar, navigation, etc.)

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  ref.listen<AsyncValue<void>>(authProvider, (prev, next) {
    next.whenOrNull(
      error: (e, _) => ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text(e.toString()))),
    );
  });
  // ...
}
```

---

## 8. AsyncValue — Handling in UI

### .when() — exhaustive handling

```dart
ref.watch(userProvider(userId: id)).when(
  data: (user) => UserCard(user: user),
  loading: () => const CircularProgressIndicator(),
  error: (e, st) => ErrorWidget(e.toString()),
);
```

### switch (Riverpod 3 sealed class pattern matching)

```dart
switch (ref.watch(userProvider(userId: id))) {
  case AsyncData(:final value) => UserCard(user: value),
  case AsyncError(:final error) => Text('Error: $error'),
  case AsyncLoading() => const CircularProgressIndicator(),
}
```

### .value — access data without caring about loading/error

```dart
// Returns null if loading or error (Riverpod 3: valueOrNull renamed to value)
final user = ref.watch(userProvider(userId: id)).value;
```

### AsyncValue.guard() — in Notifier methods

```dart
// Replaces try/catch boilerplate:
Future<void> refresh() async {
  state = const AsyncLoading();
  state = await AsyncValue.guard(() => repository.fetch());
}
```

---

## 9. Combining Providers

Providers can depend on other providers. Always use `ref.watch` inside `build()` for reactive dependencies.

```dart
@riverpod
Future<List<Todo>> filteredTodos(Ref ref) async {
  final todos = await ref.watch(todosProvider.future);   // watch async as .future
  final filter = ref.watch(filterProvider);              // watch sync provider
  return switch (filter) {
    Filter.all => todos,
    Filter.active => todos.where((t) => !t.completed).toList(),
    Filter.completed => todos.where((t) => t.completed).toList(),
  };
}
```

---

## 10. Repository Pattern (Recommended Architecture)

```
UI (ConsumerWidget)
  ↕ ref.watch / ref.read
Provider (@riverpod / Notifier)
  ↕ ref.watch / ref.read
Repository Provider
  ↕
Data Source (HTTP, DB, etc.)
```

```dart
// repository_provider.dart
@Riverpod(keepAlive: true)
UserRepository userRepository(Ref ref) {
  return UserRepository(dio: ref.watch(dioProvider));
}

// notifier uses repository
@riverpod
class UserList extends _$UserList {
  @override
  Future<List<User>> build() async {
    return ref.watch(userRepositoryProvider).fetchAll();
  }

  Future<void> delete(String id) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(userRepositoryProvider).delete(id),
    );
  }
}
```

---

## 11. DO / DON'T

### ✅ DO

```dart
// Declare providers at top level
@riverpod
String myValue(Ref ref) => 'hello';

// Use ref.watch in build for reactive state
final value = ref.watch(myProvider);

// Use ref.read in callbacks/event handlers
onPressed: () => ref.read(myProvider.notifier).doSomething(),

// Use AsyncValue.guard instead of try/catch in notifiers
state = await AsyncValue.guard(() => repo.fetch());

// Use ConsumerWidget over StatelessWidget when watching providers
class MyWidget extends ConsumerWidget { ... }

// Invalidate provider to force refresh
ref.invalidate(myProvider);
```

### ❌ DON'T

```dart
// ❌ DON'T declare providers inside classes
class MyClass {
  final myProvider = Provider((ref) => 'bad'); // memory leak risk
}

// ❌ DON'T use ref.watch outside build
void onTap() {
  final value = ref.watch(myProvider); // lint error
}

// ❌ DON'T use ref.read in build for reactive UI
final value = ref.read(myProvider); // won't rebuild

// ❌ DON'T use legacy APIs (Riverpod 3)
final p = StateProvider((ref) => 0);        // legacy
final p = StateNotifierProvider(...);       // legacy
final p = ChangeNotifierProvider(...);      // legacy
// Use Notifier / AsyncNotifier instead

// ❌ DON'T mutate state directly
state.add(item);   // WRONG — state is immutable
state = [...state, item]; // ✅ correct
```

---

## 12. Testing

```dart
// Unit test — no Flutter needed
test('counter increments', () {
  final container = ProviderContainer();
  addTearDown(container.dispose);

  expect(container.read(counterProvider), 0);
  container.read(counterProvider.notifier).increment();
  expect(container.read(counterProvider), 1);
});

// Override dependencies in tests
test('user loads correctly', () async {
  final container = ProviderContainer(
    overrides: [
      userRepositoryProvider.overrideWithValue(FakeUserRepository()),
    ],
  );
  addTearDown(container.dispose);

  final user = await container.read(userProvider(userId: '1').future);
  expect(user.name, 'Test User');
});

// Widget test
testWidgets('shows user name', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        userRepositoryProvider.overrideWithValue(FakeUserRepository()),
      ],
      child: const MaterialApp(home: UserPage()),
    ),
  );
  await tester.pump();
  expect(find.text('Test User'), findsOneWidget);
});
```

---

## 13. Migration from Legacy APIs

| Legacy (Riverpod 2 / old) | Riverpod 3 (current) |
|---|---|
| `StateProvider` | `@riverpod class X extends _$X { T build() }` |
| `StateNotifierProvider` | `@riverpod class X extends _$X { T build() }` with methods |
| `FutureProvider` | `@riverpod Future<T> x(Ref ref) async {}` |
| `StreamProvider` | `@riverpod Stream<T> x(Ref ref) {}` |
| `ChangeNotifierProvider` | `@riverpod class X extends _$X` |
| `AutoDisposeNotifier` | `Notifier` (unified in Riverpod 3) |
| `FamilyNotifier` | `Notifier` with constructor params (unified) |
| `provider.family((ref, arg) => ...)` | Function parameters on `@riverpod` function |
| `AsyncValue.valueOrNull` | `AsyncValue.value` (renamed in Riverpod 3) |
| `import 'package:riverpod/riverpod.dart'` for legacy | `import 'package:riverpod/legacy.dart'` |

---

## Constraints

- **Always use code generation** (`@riverpod`) — never write manual `Provider(...)` declarations for new code.
- **Never use `ref.watch` outside of `build()`** — use `ref.read` in callbacks, methods, and event handlers.
- **Never mutate state in-place** — always create a new value and assign to `state`.
- **Never declare providers inside a class** — always top-level.
- **Never use `StateProvider`, `StateNotifierProvider`, `ChangeNotifierProvider`** — these are legacy. Use `Notifier` / `AsyncNotifier`.
- **Always call `part 'filename.g.dart';`** and run `build_runner` after creating/modifying providers.
- **Ephemeral UI state** (animation controllers, focus nodes, scroll controllers) belongs in `StatefulWidget` / `ConsumerStatefulWidget`, NOT in providers.
