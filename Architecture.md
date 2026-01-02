# Architecture

Ultimate Hub follows Clean Architecture principles with clear separation of concerns and testability at its core.

## Clean Architecture Layers

Each feature is organized into three distinct layers:

```
lib/features/<feature_name>/
├── data/
│   ├── models/          # Data transfer objects (DTOs)
│   ├── datasources/     # Local (Hive) and remote (Supabase) data sources
│   └── repositories/    # Repository implementations
├── domain/
│   ├── entities/        # Business objects (immutable with Freezed)
│   ├── repositories/    # Repository interfaces
│   └── usecases/        # Business logic (optional, for complex operations)
└── presentation/
    ├── providers/       # Riverpod state management
    ├── screens/         # Full-page views
    └── widgets/         # Reusable UI components
```

### Data Layer

**Responsibility**: Data retrieval and storage

- **Models**: JSON-serializable DTOs that map to API responses or database tables
- **Data Sources**: Abstract interfaces with concrete implementations
  - `LocalDataSource`: Hive boxes for offline storage
  - `RemoteDataSource`: Supabase queries and realtime subscriptions
- **Repositories**: Implement domain repository interfaces, coordinate between local and remote sources

**Key Principle**: Offline-first. Always write to local storage immediately, sync to remote asynchronously.

```dart
// Example repository implementation
class GameRepositoryImpl implements GameRepository {
  final LocalGameDataSource localDataSource;
  final RemoteGameDataSource remoteDataSource;

  @override
  Future<Game> saveGame(Game game) async {
    // 1. Save locally first (offline-first)
    await localDataSource.saveGame(game.toModel());

    // 2. Attempt remote sync (may fail, that's okay)
    try {
      await remoteDataSource.saveGame(game.toModel());
    } catch (e) {
      // Log for later sync, don't throw
    }

    return game;
  }
}
```

### Domain Layer

**Responsibility**: Business logic and rules

- **Entities**: Immutable business objects using Freezed
  - Pure Dart classes (no Flutter dependencies)
  - Contain business validation logic
  - Example: `Game`, `Player`, `Team`, `Play`
- **Repository Interfaces**: Define contracts for data operations
- **Use Cases**: Encapsulate complex business operations (optional for simple CRUD)

**Key Principle**: Framework-independent. Domain layer should never import Flutter or external packages (except freezed/json_serializable for code generation).

```dart
// Example entity
@freezed
class Game with _$Game {
  const factory Game({
    required String id,
    required Team homeTeam,
    required Team awayTeam,
    required int homeScore,
    required int awayScore,
    required GameStatus status,
    required List<Play> plays,
  }) = _Game;

  factory Game.fromJson(Map<String, dynamic> json) => _$GameFromJson(json);
}
```

### Presentation Layer

**Responsibility**: UI and state management

- **Providers**: Riverpod providers for state management
  - `StateNotifierProvider` for complex state
  - `FutureProvider` for async data loading
  - `StreamProvider` for realtime updates
- **Screens**: Full-page widgets (e.g., `LiveTrackingScreen`)
- **Widgets**: Reusable UI components (e.g., `ScoreBoard`, `FieldCanvas`)

**Key Principle**: Dumb UI. Screens and widgets should be as simple as possible, delegating all logic to providers.

```dart
// Example provider
@riverpod
class GameNotifier extends _$GameNotifier {
  @override
  Game? build() => null;

  void updateScore(int homeScore, int awayScore) {
    if (state == null) return;

    state = state!.copyWith(
      homeScore: homeScore,
      awayScore: awayScore,
    );

    // Persist to repository
    ref.read(gameRepositoryProvider).saveGame(state!);
  }
}
```

## Core Directory Structure

```
lib/
├── core/
│   ├── constants/          # Sport-specific constants
│   │   ├── field_dimensions.dart
│   │   ├── game_rules.dart
│   │   └── wind_conditions.dart
│   ├── enums/              # Shared enumerations
│   │   ├── game_status.dart
│   │   ├── play_type.dart
│   │   ├── line_type.dart
│   │   └── division.dart
│   ├── theme/              # Golden Hour theme
│   │   └── app_theme.dart
│   ├── domain/
│   │   └── entities/       # Shared entities
│   │       ├── team.dart
│   │       └── player.dart
│   └── widgets/            # Shared widgets
│       ├── loading_indicator.dart
│       └── error_display.dart
├── features/
│   ├── home/
│   ├── live_game/          # Phase 1 (current focus)
│   ├── team_management/    # Phase 2
│   └── tournament/         # Phase 3
├── router/
│   └── app_router.dart     # GoRouter configuration
└── main.dart
```

## State Management: Riverpod 2.0

We use Riverpod with code generation for type-safe, compile-time checked state management.

### Provider Types

```dart
// Simple value provider
@riverpod
String gameId(GameIdRef ref) => 'game-123';

// Async data provider
@riverpod
Future<List<Game>> games(GamesRef ref) async {
  final repository = ref.watch(gameRepositoryProvider);
  return repository.getAllGames();
}

// Stream provider (for realtime updates)
@riverpod
Stream<Game> gameStream(GameStreamRef ref, String gameId) {
  final repository = ref.watch(gameRepositoryProvider);
  return repository.watchGame(gameId);
}

// Stateful provider (for mutable state)
@riverpod
class GameNotifier extends _$GameNotifier {
  @override
  Game? build() => null;

  void loadGame(String id) async {
    final repository = ref.read(gameRepositoryProvider);
    state = await repository.getGame(id);
  }

  void addPlay(Play play) {
    if (state == null) return;
    state = state!.copyWith(
      plays: [...state!.plays, play],
    );
  }
}
```

### Provider Dependencies

Providers can depend on other providers:

```dart
@riverpod
class PlayNotifier extends _$PlayNotifier {
  @override
  List<Play> build() => [];

  void addPlay(Play play) {
    state = [...state, play];

    // Update game score based on play
    ref.read(gameNotifierProvider.notifier).updateFromPlay(play);
  }
}
```

## Data Persistence

### Local Storage: Hive

Hive provides fast, offline-first local storage:

```dart
@HiveType(typeId: 0)
class GameModel {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String homeTeamId;

  @HiveField(2)
  final int homeScore;

  // ...
}

// Initialize Hive
await Hive.initFlutter();
Hive.registerAdapter(GameModelAdapter());
final gamesBox = await Hive.openBox<GameModel>('games');
```

### Remote Storage: Supabase

Supabase provides PostgreSQL with realtime subscriptions:

```dart
// Query
final games = await supabase
  .from('games')
  .select('*, home_team(*), away_team(*)')
  .eq('status', 'in_progress')
  .order('created_at');

// Realtime subscription
final subscription = supabase
  .from('games:id=eq.${gameId}')
  .stream(primaryKey: ['id'])
  .listen((data) {
    // Update local state
  });
```

## Offline-First Strategy

1. **Write-through cache**: All writes go to Hive immediately
2. **Background sync**: Queue failed remote writes for retry
3. **Conflict resolution**: Last-write-wins for now, CRDT for Phase 3
4. **Optimistic UI**: Update UI immediately, rollback on sync failure

```dart
Future<void> savePlay(Play play) async {
  // 1. Update local state immediately
  await _localDataSource.savePlay(play);

  // 2. Update UI via provider
  ref.read(playsProvider.notifier).addPlay(play);

  // 3. Attempt remote sync (non-blocking)
  _syncQueue.add(() => _remoteDataSource.savePlay(play));
}
```

## Dependency Injection

Riverpod handles dependency injection:

```dart
// Define providers for dependencies
@riverpod
GameRepository gameRepository(GameRepositoryRef ref) {
  return GameRepositoryImpl(
    localDataSource: ref.watch(localGameDataSourceProvider),
    remoteDataSource: ref.watch(remoteGameDataSourceProvider),
  );
}

// Use in widgets
class GameScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final game = ref.watch(currentGameProvider);
    // ...
  }
}
```

## Testing Strategy

### Unit Tests (Domain Layer)

Test business logic in isolation:

```dart
test('Game should track score correctly', () {
  final game = Game(
    homeScore: 0,
    awayScore: 0,
    // ...
  );

  final updatedGame = game.copyWith(homeScore: 1);

  expect(updatedGame.homeScore, 1);
  expect(updatedGame.awayScore, 0);
});
```

### Widget Tests (Presentation Layer)

Test UI components:

```dart
testWidgets('ScoreBoard displays correct scores', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        gameProvider.overrideWith((ref) => mockGame),
      ],
      child: MaterialApp(home: ScoreBoard()),
    ),
  );

  expect(find.text('15'), findsOneWidget);
  expect(find.text('12'), findsOneWidget);
});
```

### Integration Tests

Test complete user flows with real providers and repositories.

## Code Generation

Run after modifying annotated files:

```bash
dart run build_runner build --delete-conflicting-outputs
```

This generates:
- `*.freezed.dart` - Immutable classes with copyWith, equality
- `*.g.dart` - JSON serialization, Hive adapters, Riverpod providers

## Performance Considerations

1. **Lazy loading**: Use `ref.watch` only for data you need
2. **Selective rebuilds**: Use `select` to watch specific fields
3. **Debouncing**: Debounce rapid user inputs (e.g., stat buttons)
4. **List virtualization**: Use `ListView.builder` for long lists
5. **Image optimization**: Cache and resize images appropriately

## Security

1. **Row Level Security (RLS)**: Supabase policies enforce access control
2. **API keys**: Never commit Supabase keys to git
3. **Input validation**: Validate all user input in domain layer
4. **Sanitization**: Sanitize data before storage

## Next Steps

- Review [Development Guide](Development-Guide) for daily workflow
- Explore [Features](Features) to see implemented functionality
- Check [Database Schema](Database-Schema) for data model details
