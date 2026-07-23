# Flutter Offline Nutrition App — Technical Implementation Guide

## 1. Local Database Choice: `drift`, not `sqflite` directly

For a data-heavy app like this (multiple related tables, daily aggregations, reactive UI), use **`drift`** rather than raw `sqflite`. Reasoning, not just preference:

- `drift` gives you compile-time type safety on queries — with raw `sqflite` you write SQL strings and only find mistakes at runtime, which is a real cost on a schema with 6+ related tables.
- `drift` supports **reactive streams** (`Stream<List<Food>>`) — your dashboard/progress charts can auto-update when the DB changes, without you manually re-fetching. Raw `sqflite` requires you to build that yourself.
- `drift` handles schema migrations with versioned migration functions — important since you have no backend to fix data issues remotely; a bad manual migration in raw SQL is a common source of "app broke after update" bugs.

Trade-off to be honest about: `drift` has more setup/boilerplate (build_runner code generation) than `sqflite`. If this is a very small solo-dev MVP and you want the fastest possible path with a simple schema, `sqflite` is defensible. For the 6+ table schema in your feature list, `drift` pays for itself within a few weeks.

---

## 2. Dependencies (`pubspec.yaml`)

```yaml
dependencies:
  flutter:
    sdk: flutter
  drift: ^2.20.0
  sqlite3_flutter_libs: ^0.5.24
  path_provider: ^2.1.4
  path: ^1.9.0
  flutter_riverpod: ^2.5.1 # state management
  fl_chart: ^0.68.0 # local charts, no network needed
  flutter_local_notifications: ^17.2.2
  intl: ^0.19.0
  uuid: ^4.4.2

dev_dependencies:
  build_runner: ^2.4.11
  drift_dev: ^2.20.0
```

**Riverpod** is recommended over Provider/GetX/Bloc here specifically because your app is DB-stream-driven — Riverpod's `StreamProvider` maps cleanly onto drift's reactive streams with minimal glue code.

---

## 3. Project Structure

```
lib/
├── main.dart
├── database/
│   ├── database.dart          # drift database class
│   ├── tables/
│   │   ├── foods_table.dart
│   │   ├── meals_table.dart
│   │   ├── meal_entries_table.dart
│   │   ├── user_profiles_table.dart
│   │   ├── daily_logs_table.dart
│   │   └── weight_history_table.dart
│   └── daos/
│       ├── food_dao.dart
│       ├── meal_dao.dart
│       └── profile_dao.dart
├── models/                    # plain calculation-result classes (non-DB)
├── logic/
│   ├── bmr_calculator.dart
│   ├── tdee_calculator.dart
│   ├── bmi_calculator.dart
│   └── macro_calculator.dart
├── providers/                 # Riverpod providers wiring DB streams to UI
├── screens/
│   ├── dashboard/
│   ├── food_log/
│   ├── food_search/
│   ├── recipes/
│   ├── calculators/
│   ├── progress/
│   └── settings/
├── widgets/                   # shared UI components
└── assets/
    └── seed_data/
        └── food_database.json # bundled seed dataset, imported on first launch
```

This separation matters for one reason specific to your constraints: since all business logic (BMR, TDEE, macros) is rule-based with **no AI/backend**, keeping `logic/` as pure Dart functions with zero Flutter/DB imports makes them trivially unit-testable — you can test the actual math in isolation, which is exactly where nutrition apps tend to have silent, embarrassing bugs (wrong formula constants, wrong rounding).

---

## 4. Schema Definition (drift)

```dart
// database/tables/foods_table.dart
import 'package:drift/drift.dart';

class Foods extends Table {
  TextColumn get id => text()();
  TextColumn get name => text()();
  RealColumn get caloriesPer100g => real()();
  RealColumn get proteinPer100g => real()();
  RealColumn get carbsPer100g => real()();
  RealColumn get fatPer100g => real()();
  TextColumn get category => text().nullable()();
  BoolColumn get isCustom => boolean().withDefault(const Constant(false))();

  @override
  Set<Column> get primaryKey => {id};
}
```

```dart
// database/tables/meal_entries_table.dart
import 'package:drift/drift.dart';

class MealEntries extends Table {
  TextColumn get id => text()();
  TextColumn get foodId => text()();
  TextColumn get profileId => text()();
  DateTimeColumn get loggedAt => dateTime()();
  RealColumn get quantityGrams => real()();
  TextColumn get mealType => text()(); // breakfast/lunch/dinner/snack

  @override
  Set<Column> get primaryKey => {id};
}
```

Repeat this pattern for `UserProfiles`, `DailyLogs`, `WeightHistory`, `CustomRecipes`, `Reminders`. Keep every numeric nutrition value stored **per 100g** as the canonical unit, and compute the logged quantity's actual values at query/display time — this avoids unit-conversion bugs that are otherwise very easy to introduce when mixing "per serving" and "per 100g" values across tables.

```dart
// database/database.dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;
import 'tables/foods_table.dart';
import 'tables/meal_entries_table.dart';
// ...other table imports

part 'database.g.dart';

@DriftDatabase(tables: [Foods, MealEntries /*, ...other tables */])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  // Migration strategy — critical since there's no backend to patch data
  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (m) => m.createAll(),
    onUpgrade: (m, from, to) async {
      // add versioned migration steps here as schemaVersion increases
    },
  );
}

LazyDatabase _openConnection() {
  return LazyDatabase(() async {
    final dbFolder = await getApplicationDocumentsDirectory();
    final file = File(p.join(dbFolder.path, 'nutrition_app.sqlite'));
    return NativeDatabase.createInBackground(file);
  });
}
```

Run `flutter pub run build_runner build --delete-conflicting-outputs` after defining tables to generate `database.g.dart`.

---

## 5. Seeding the Offline Food Database on First Launch

Since there's no backend, your food dataset ships as a bundled asset and gets imported into the local DB once:

```dart
// database/daos/food_dao.dart (seed import logic)
Future<void> seedFoodDatabaseIfNeeded(AppDatabase db, SharedPrefsLike prefs) async {
  final alreadySeeded = prefs.getBool('food_db_seeded') ?? false;
  if (alreadySeeded) return;

  final jsonString = await rootBundle.loadString('assets/seed_data/food_database.json');
  final List<dynamic> foodList = jsonDecode(jsonString);

  await db.batch((batch) {
    batch.insertAll(
      db.foods,
      foodList.map((f) => FoodsCompanion.insert(
        id: f['id'],
        name: f['name'],
        caloriesPer100g: f['calories_per_100g'].toDouble(),
        proteinPer100g: f['protein_per_100g'].toDouble(),
        carbsPer100g: f['carbs_per_100g'].toDouble(),
        fatPer100g: f['fat_per_100g'].toDouble(),
      )),
    );
  });

  await prefs.setBool('food_db_seeded', true);
}
```

Call this once in `main()` before `runApp()`. As noted earlier, you still need to source this JSON dataset — USDA FoodData Central or IFCT (Indian Food Composition Tables) are the realistic options; this is a licensing/data question, not a code question, and it's still unresolved from your side.

---

## 6. Pure Calculation Logic (testable, no AI, deterministic)

```dart
// logic/bmr_calculator.dart
enum Gender { male, female }

double calculateBMR({
  required double weightKg,
  required double heightCm,
  required int age,
  required Gender gender,
}) {
  // Mifflin-St Jeor Equation
  final base = (10 * weightKg) + (6.25 * heightCm) - (5 * age);
  return gender == Gender.male ? base + 5 : base - 161;
}
```

```dart
// logic/tdee_calculator.dart
enum ActivityLevel { sedentary, light, moderate, active, veryActive }

const _activityMultipliers = {
  ActivityLevel.sedentary: 1.2,
  ActivityLevel.light: 1.375,
  ActivityLevel.moderate: 1.55,
  ActivityLevel.active: 1.725,
  ActivityLevel.veryActive: 1.9,
};

double calculateTDEE(double bmr, ActivityLevel level) {
  return bmr * _activityMultipliers[level]!;
}
```

Write unit tests against known reference values for these — e.g., a 30-year-old male, 70kg, 175cm should produce a BMR you can verify against a published Mifflin-St Jeor calculator, so you're testing against ground truth, not just "the function runs."

---

## 7. Local Notifications (reminders, no backend needed)

```dart
final notificationsPlugin = FlutterLocalNotificationsPlugin();

Future<void> scheduleMealReminder(TimeOfDay time, String label) async {
  await notificationsPlugin.zonedSchedule(
    label.hashCode,
    'Meal Reminder',
    "Time to log your $label",
    _nextInstanceOfTime(time),
    const NotificationDetails(
      android: AndroidNotificationDetails('meal_reminders', 'Meal Reminders'),
    ),
    androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle,
    matchDateTimeComponents: DateTimeComponents.time,
  );
}
```

This works fully offline since `flutter_local_notifications` schedules on-device, no server dependency.

---

## 8. State Management Wiring (Riverpod + drift streams)

```dart
final databaseProvider = Provider<AppDatabase>((ref) => AppDatabase());

final todayMealEntriesProvider = StreamProvider<List<MealEntry>>((ref) {
  final db = ref.watch(databaseProvider);
  final today = DateTime.now();
  return db.mealDao.watchEntriesForDate(today); // reactive — auto-updates UI
});
```

Your dashboard screen just watches `todayMealEntriesProvider` and rebuilds automatically when a meal is logged — no manual refresh logic needed, which is the actual payoff of choosing drift over raw sqflite.

---

## 9. Testing Setup Specific to Flutter/drift

```dart
// test/logic/bmr_calculator_test.dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('BMR calculation matches known reference value', () {
    final result = calculateBMR(
      weightKg: 70, heightCm: 175, age: 30, gender: Gender.male,
    );
    expect(result, closeTo(1673.75, 0.5)); // verified against Mifflin-St Jeor reference
  });
}
```

For DB tests, use drift's in-memory test database (`NativeDatabase.memory()`) so tests don't touch the real file-based DB — this is drift-specific and one more reason to prefer it over sqflite, where in-memory test isolation requires more manual setup.

---

## 10. Build & Release Notes Specific to This Architecture

- App size will be larger than a typical Flutter app because of the bundled food dataset — check the compiled JSON/asset size before release; consider a compressed format (e.g., a compact binary format via `msgpack` or gzip'd JSON decompressed on first launch) if the dataset exceeds a few MB.
- Test the `schemaVersion` migration path explicitly before every release that changes table structure — this is the step most likely to be skipped under deadline pressure, and it's the one that breaks existing users' data silently since there's no backend to detect or fix it after the fact.
- Run the app in airplane mode from a clean install as a release-gate test, not just a dev-time sanity check — confirms the "fully offline" claim holds in the actual shipped build, not just your local debug environment.

---

## Open Decision You Still Need to Make

The seed food dataset source (Phase 3 from the earlier plan) directly affects the code above — the JSON import logic assumes a specific field structure (`calories_per_100g`, etc.) that will need to match whatever dataset you actually choose (USDA FoodData Central vs IFCT vs manually curated). Pick that before writing the real import code, since USDA and IFCT have different field naming and units conventions and you don't want to be reshaping the schema mid-development.
