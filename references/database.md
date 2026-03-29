# Local Database Optimization Reference

## Table of Contents
1. Choosing the Right Database
2. drift (SQLite) Optimization
3. Hive Optimization
4. Isar Optimization
5. Indexing Strategy
6. Query Optimization
7. Migration Strategies
8. Cache Eviction Patterns
9. Database Security
10. Anti-Pattern Checklist

---

## 1. Choosing the Right Database

### Decision Matrix
| Requirement | drift (SQLite) | Hive | Isar | SharedPreferences |
|---|---|---|---|---|
| Complex queries (JOIN, GROUP BY) | Best | Poor | Good | None |
| Simple key-value storage | Overkill | Best | Good | Best |
| Large datasets (10K+ records) | Best | Poor | Best | Very poor |
| Type safety | Excellent (codegen) | Manual | Excellent (codegen) | Manual |
| Encryption | SQLCipher | AES boxes | Built-in | None (use secure_storage) |
| Reactive streams | Built-in | Built-in | Built-in | None |
| Web support | Yes (sql.js) | Yes | No (native only) | Yes |
| Raw SQL access | Yes | No | No (query builder) | No |
| Bundle size impact | ~1.5MB (SQLite) | ~200KB | ~1.5MB | Minimal |

### Quick Recommendations
- **Key-value / simple objects:** Hive (fast, lightweight, no native dependencies for simple use)
- **Relational data / complex queries:** drift (type-safe SQLite with migrations)
- **Large object collections with indexes:** Isar (fast writes, built-in full-text search)
- **Settings / flags / small config:** SharedPreferences (simplest, no setup)
- **Sensitive data:** flutter_secure_storage (see `security.md`) — not a database, but the right tool for tokens/keys

---

## 2. drift (SQLite) Optimization

### Efficient Table Design
```dart
// Use proper column types — SQLite is type-affine, but drift enforces types
class Products extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text().withLength(min: 1, max: 200)();
  RealColumn get price => real()();
  BoolColumn get isActive => boolean().withDefault(const Constant(true))();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
  IntColumn get categoryId => integer().references(Categories, #id)();
}

// Create indexes for common queries
@DriftDatabase(tables: [Products, Categories])
class AppDatabase extends _$AppDatabase {
  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (m) async {
      await m.createAll();
      // Create indexes after tables
      await customStatement(
        'CREATE INDEX idx_products_category_active ON products(category_id, is_active)',
      );
      await customStatement(
        'CREATE INDEX idx_products_name ON products(name COLLATE NOCASE)',
      );
    },
  );
}
```

### WAL Mode (Write-Ahead Logging)
```dart
// Enable WAL mode for better concurrent read/write performance
@DriftDatabase(tables: [Products, Categories])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  static LazyDatabase _openConnection() {
    return LazyDatabase(() async {
      final dbFolder = await getApplicationDocumentsDirectory();
      final file = File(p.join(dbFolder.path, 'app.db'));
      return NativeDatabase.createInBackground(
        file,
        setup: (db) {
          // WAL mode: readers don't block writers, writers don't block readers
          db.execute('PRAGMA journal_mode=WAL');
          // Increase cache size (default 2MB, increase for read-heavy apps)
          db.execute('PRAGMA cache_size=-8000'); // 8MB
          // Enable foreign keys
          db.execute('PRAGMA foreign_keys=ON');
        },
      );
    });
  }
}
```
- **WAL mode** allows concurrent reads during writes — huge performance win
- **`NativeDatabase.createInBackground`** runs database operations on a background isolate
- **Increase `cache_size`** for read-heavy apps — keeps more pages in memory

### Batch Operations
```dart
// BAD: Individual inserts — slow, many transactions
for (final product in products) {
  await into(productsTable).insert(product);
}

// GOOD: Batch insert in a single transaction
await batch((b) {
  b.insertAll(productsTable, products);
});

// GOOD: Bulk insert with conflict handling
await batch((b) {
  b.insertAll(
    productsTable,
    products,
    mode: InsertMode.insertOrReplace, // Upsert pattern
  );
});
```

### Reactive Queries (Streams)
```dart
// Efficient: Watch only what you need
Stream<List<Product>> watchActiveProducts(int categoryId) {
  return (select(products)
    ..where((p) => p.categoryId.equals(categoryId) & p.isActive.equals(true))
    ..orderBy([(p) => OrderingTerm.asc(p.name)])
    ..limit(50)
  ).watch();
}

// The stream only re-emits when the underlying data changes
// drift tracks table dependencies automatically
```

---

## 3. Hive Optimization

### Box Management
```dart
// Open boxes at app startup, not on-demand
Future<void> initHive() async {
  await Hive.initFlutter();

  // Register adapters before opening boxes
  Hive.registerAdapter(UserAdapter());
  Hive.registerAdapter(ProductAdapter());

  // Open all needed boxes upfront
  await Future.wait([
    Hive.openBox<User>('users'),
    Hive.openBox<Product>('products'),
    Hive.openBox('settings'), // Dynamic box for key-value pairs
  ]);
}

// Access boxes without async (already open)
final settingsBox = Hive.box('settings');
final isDarkMode = settingsBox.get('darkMode', defaultValue: false);
```

### Performance Best Practices
- **Open boxes at startup**, not lazily — `openBox()` reads the entire box into memory
- **Use typed boxes** (`Box<T>`) for type safety and better performance
- **Use `LazyBox`** for large datasets where you don't need all items in memory:
  ```dart
  final box = await Hive.openLazyBox<LargeObject>('largeObjects');
  final item = await box.get('key'); // Only loads this item
  ```
- **Use `put()` for updates**, not `add()` — `add()` auto-increments keys, `put()` uses your key
- **Batch writes** with `putAll()` instead of multiple `put()` calls:
  ```dart
  await box.putAll({'key1': value1, 'key2': value2, 'key3': value3});
  ```
- **Compact periodically** — Hive appends changes, so the file grows. Compact to reclaim space:
  ```dart
  if (box.length > 1000) {
    await box.compact(); // Rewrites the box file, removing deleted entries
  }
  ```

### Hive Limitations
- **No query support** — you must load all items and filter in Dart (fine for <1000 items)
- **Memory usage** — regular boxes load entirely into memory. Use LazyBox for large data.
- **No built-in migration** — schema changes require manual migration logic
- **No relations** — flat key-value store, not relational

---

## 4. Isar Optimization

### Efficient Schema Design
```dart
@collection
class Product {
  Id id = Isar.autoIncrement;

  @Index(type: IndexType.value)
  late String name;

  @Index(composite: [CompositeIndex('isActive')])
  late int categoryId;

  late double price;
  late bool isActive;

  @Index(type: IndexType.value, caseSensitive: false)
  late String? searchableText; // For full-text search
}
```

### Query Optimization
```dart
// Isar queries are compiled — very fast
final activeProducts = await isar.products
    .filter()
    .categoryIdEqualTo(categoryId)
    .isActiveEqualTo(true)
    .sortByName()
    .limit(50)
    .findAll();

// Use .watch() for reactive queries
final stream = isar.products
    .filter()
    .isActiveEqualTo(true)
    .watch(fireImmediately: true);
```

### Isar Best Practices
- **Use composite indexes** for multi-field queries
- **Use `writeTxn`** for write transactions — Isar requires explicit transactions for writes
- **Batch writes** in a single transaction:
  ```dart
  await isar.writeTxn(() async {
    await isar.products.putAll(products); // Single transaction for all
  });
  ```
- **Use `where` clauses on indexes** instead of `filter` — index queries are O(log n), filters are O(n)
- **Enable inspector** in debug mode for query analysis

---

## 5. Indexing Strategy

### When to Add Indexes
- Columns used in `WHERE` clauses frequently
- Columns used in `ORDER BY` clauses
- Foreign key columns used in JOINs
- Columns used in `GROUP BY` or aggregation queries

### When NOT to Add Indexes
- Tables with fewer than ~100 rows (full scan is fast enough)
- Columns with very low cardinality (e.g., boolean — only 2 values)
- Write-heavy tables where read performance isn't critical (indexes slow writes)
- Columns rarely used in queries

### Composite Index Ordering
```sql
-- The order of columns in composite indexes matters!
-- Put the most selective (highest cardinality) column first
-- Put equality conditions before range conditions

-- GOOD: category_id (equality) first, then price (range)
CREATE INDEX idx_cat_price ON products(category_id, price);
-- Supports: WHERE category_id = 5 AND price < 100

-- BAD: price (range) first — can't use category_id efficiently after range scan
CREATE INDEX idx_price_cat ON products(price, category_id);
```

### Index Monitoring (drift/SQLite)
```dart
// Check if queries use indexes (debug only)
if (kDebugMode) {
  final result = await customSelect('EXPLAIN QUERY PLAN SELECT * FROM products WHERE category_id = 1').get();
  for (final row in result) {
    debugPrint(row.data.toString());
    // Look for "USING INDEX" vs "SCAN TABLE" in output
  }
}
```

---

## 6. Query Optimization

### Common Patterns

#### Pagination (Cursor-Based)
```dart
// drift: Cursor-based pagination — stable under inserts/deletes
Future<List<Product>> getProductsPage({required int lastId, int limit = 20}) {
  return (select(products)
    ..where((p) => p.id.isBiggerThanValue(lastId))
    ..orderBy([(p) => OrderingTerm.asc(p.id)])
    ..limit(limit)
  ).get();
}
```

#### Projection (Select Only Needed Columns)
```dart
// BAD: Selecting all columns when you only need name and price
final allProducts = await select(products).get();

// GOOD: Select only what you need
final productNames = await (selectOnly(products)
  ..addColumns([products.id, products.name, products.price])
).map((row) => (
  id: row.read(products.id)!,
  name: row.read(products.name)!,
  price: row.read(products.price)!,
)).get();
```

#### Aggregation
```dart
// Count without loading all rows
final count = await (selectOnly(products)
  ..addColumns([products.id.count()])
).map((row) => row.read(products.id.count())).getSingle();

// Average price per category
final avgPrices = await (selectOnly(products)
  ..addColumns([products.categoryId, products.price.avg()])
  ..groupBy([products.categoryId])
).map((row) => (
  categoryId: row.read(products.categoryId)!,
  avgPrice: row.read(products.price.avg())!,
)).get();
```

### Performance Tips
- **Avoid `SELECT *`** — project only needed columns, especially for tables with large text/blob columns
- **Use `LIMIT`** — even if you think the result set is small
- **Avoid N+1 queries** — use JOINs or batch fetches instead of querying in a loop
- **Pre-compute** — denormalize or cache expensive aggregations
- **Use `EXPLAIN QUERY PLAN`** to verify index usage during development

---

## 7. Migration Strategies

### drift Migrations
```dart
@DriftDatabase(tables: [Products, Categories])
class AppDatabase extends _$AppDatabase {
  @override
  int get schemaVersion => 3;

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onUpgrade: (m, from, to) async {
      // Run migrations in sequence
      if (from < 2) {
        // v1 → v2: Add price column
        await m.addColumn(products, products.price);
      }
      if (from < 3) {
        // v2 → v3: Add index, new table
        await m.createTable(categories);
        await customStatement(
          'CREATE INDEX idx_products_category ON products(category_id)',
        );
      }
    },
    beforeOpen: (details) async {
      // Run after every open (good for PRAGMA settings)
      await customStatement('PRAGMA foreign_keys = ON');
    },
  );
}
```

### Migration Best Practices
- **Always increment `schemaVersion`** when changing the schema
- **Test migrations** — write tests that upgrade from every previous version
- **Never delete data without backup** — if removing a column, migrate data first
- **Use transactions** — migrations should be atomic (drift does this by default)
- **Keep a migration log** — document what changed in each version for future reference
- **Handle failed migrations** — catch errors and provide fallback (e.g., reset database with user warning)

### Hive Migration Pattern
```dart
// Hive doesn't have built-in migration — use a version key
const currentSchemaVersion = 3;

Future<void> migrateHive() async {
  final box = Hive.box('settings');
  final storedVersion = box.get('schemaVersion', defaultValue: 1);

  if (storedVersion < 2) {
    // Migration v1 → v2
    await _migrateV1ToV2();
  }
  if (storedVersion < 3) {
    // Migration v2 → v3
    await _migrateV2ToV3();
  }

  await box.put('schemaVersion', currentSchemaVersion);
}
```

---

## 8. Cache Eviction Patterns

### Time-Based Eviction (TTL)
```dart
class CachedItem<T> {
  final T data;
  final DateTime cachedAt;
  final Duration ttl;

  CachedItem({required this.data, required this.ttl})
      : cachedAt = DateTime.now();

  bool get isExpired => DateTime.now().isAfter(cachedAt.add(ttl));
}

// In your database cache layer
Future<List<Product>> getProducts() async {
  final cached = await _getCachedProducts();
  if (cached != null && !cached.isExpired) {
    return cached.data;
  }
  final fresh = await _api.fetchProducts();
  await _cacheProducts(fresh, ttl: const Duration(minutes: 15));
  return fresh;
}
```

### Size-Based Eviction (LRU)
```dart
// Track access time, evict least recently used when cache exceeds limit
Future<void> enforceCacheLimit({int maxItems = 1000}) async {
  final count = await _countCachedItems();
  if (count > maxItems) {
    final excess = count - maxItems;
    // Delete oldest accessed items
    await customStatement('''
      DELETE FROM cache WHERE id IN (
        SELECT id FROM cache ORDER BY last_accessed ASC LIMIT ?
      )
    ''', [excess]);
  }
}
```

### Database Size Management
```dart
// Monitor database file size
Future<int> getDatabaseSizeBytes() async {
  final dbFile = File(dbPath);
  return dbFile.existsSync() ? dbFile.lengthSync() : 0;
}

// Clean up old data periodically
Future<void> cleanupOldData() async {
  final cutoff = DateTime.now().subtract(const Duration(days: 30));
  await (delete(cachedItems)..where((c) => c.cachedAt.isSmallerThanValue(cutoff))).go();

  // Reclaim disk space (SQLite doesn't shrink automatically)
  await customStatement('VACUUM');
}
```

### Eviction Strategies by Data Type
| Data type | Strategy | TTL suggestion |
|---|---|---|
| User profile | TTL + event (invalidate on edit) | 15 min |
| Feed/timeline | TTL + size limit | 5 min, keep last 200 items |
| Search results | TTL only | 2 min |
| Static config | TTL only | 24 hours |
| Images/thumbnails | LRU + size limit | 7 days, max 100MB |
| Offline queue | Process and delete | N/A (delete after sync) |

---

## 9. Database Security

### Encryption
```dart
// drift with SQLCipher encryption
import 'package:drift/native.dart';
import 'package:sqlcipher_flutter_libs/sqlcipher_flutter_libs.dart';

LazyDatabase _openEncryptedConnection() {
  return LazyDatabase(() async {
    final dbFolder = await getApplicationDocumentsDirectory();
    final file = File(p.join(dbFolder.path, 'encrypted.db'));

    return NativeDatabase.createInBackground(
      file,
      setup: (db) {
        // Set encryption key — store this in flutter_secure_storage!
        db.execute("PRAGMA key = '\$encryptionKey'");
        db.execute('PRAGMA journal_mode=WAL');
      },
    );
  });
}
```

```dart
// Hive with encryption
final encryptionKey = await _getOrCreateEncryptionKey(); // From flutter_secure_storage
final box = await Hive.openBox<SensitiveData>(
  'sensitiveData',
  encryptionCipher: HiveAesCipher(encryptionKey),
);
```

### Security Best Practices
- **Encrypt databases containing PII** (user data, messages, health data)
- **Store encryption keys in flutter_secure_storage**, not in code or SharedPreferences
- **Don't encrypt everything** — encryption adds overhead. Encrypt sensitive data only.
- **Disable database backup** on Android to prevent unencrypted copies in Google Drive
- **Clear database on logout** if it contains user-specific sensitive data
- **Use parameterized queries** — never interpolate user input into SQL strings (prevents SQL injection)

---

## 10. Anti-Pattern Checklist

Scan the codebase for these common local database anti-patterns:

**Schema & Design:**
- [ ] No indexes on frequently queried columns
- [ ] Using Hive for complex relational data that needs JOINs
- [ ] Using drift/SQLite for simple key-value pairs (Hive or SharedPreferences is simpler)
- [ ] Storing large blobs (images, files) in the database instead of filesystem
- [ ] No foreign key constraints — orphaned data accumulates

**Queries:**
- [ ] `SELECT *` when only a few columns are needed
- [ ] N+1 queries — querying in a loop instead of using JOINs or batch fetch
- [ ] Missing `LIMIT` on queries that could return unbounded results
- [ ] Sorting/filtering large datasets in Dart instead of in the database query
- [ ] Not using `EXPLAIN QUERY PLAN` to verify index usage

**Performance:**
- [ ] Not using WAL mode for SQLite (default is rollback journal — slower for concurrent access)
- [ ] Individual inserts in a loop instead of batch insert in a transaction
- [ ] Opening Hive boxes on-demand in build methods instead of at app startup
- [ ] Not using `LazyBox` for large Hive datasets
- [ ] Database operations on the main isolate for large datasets
- [ ] Never compacting Hive boxes — file grows indefinitely

**Maintenance:**
- [ ] No migration strategy — schema changes cause crashes on existing installations
- [ ] No cache eviction — database grows indefinitely
- [ ] No database size monitoring — app's storage footprint unknown
- [ ] Storing sensitive data in unencrypted database
- [ ] Database encryption key hardcoded instead of stored in flutter_secure_storage
- [ ] Not running `VACUUM` periodically on SQLite databases with frequent deletes
