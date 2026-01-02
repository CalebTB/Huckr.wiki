# Testing Strategy

Ultimate Hub follows a comprehensive testing approach to ensure reliability, especially critical for offline-first functionality.

## Testing Philosophy

1. **Test Early, Test Often**: Write tests alongside features
2. **Test the Right Things**: Focus on business logic and user flows
3. **Fast Feedback**: Unit tests should run in milliseconds
4. **Maintainable Tests**: Tests should be easy to understand and update
5. **Realistic Scenarios**: Test with real-world data and edge cases

## Test Pyramid

```
        /\
       /  \       E2E Tests (Few)
      /----\
     /      \     Integration Tests (Some)
    /--------\
   /          \   Unit Tests (Many)
  /------------\
```

### Distribution Goal

- **70%** Unit Tests (business logic, entities, utilities)
- **20%** Widget Tests (UI components, screens)
- **10%** Integration Tests (full user flows, database operations)

## Unit Tests

Test pure business logic in isolation.

### What to Test

- **Entities**: Immutable models, equality, JSON serialization
- **Use Cases**: Business rules and validation
- **Utilities**: Helper functions, calculations
- **Repositories**: Data transformation (with mocks)

### Example: Entity Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:ultimate_hub/features/live_game/domain/entities/game.dart';

void main() {
  group('Game Entity', () {
    test('should create game with default scores of 0', () {
      final game = Game(
        id: 'game-1',
        homeTeam: TestFactories.createTeam(name: 'Home'),
        awayTeam: TestFactories.createTeam(name: 'Away'),
      );

      expect(game.homeScore, 0);
      expect(game.awayScore, 0);
      expect(game.status, GameStatus.notStarted);
    });

    test('should update score correctly with copyWith', () {
      final game = TestFactories.createGame();
      final updated = game.copyWith(homeScore: 5, awayScore: 3);

      expect(updated.homeScore, 5);
      expect(updated.awayScore, 3);
      expect(game.homeScore, 0);  // Original unchanged
    });

    test('should serialize to and from JSON', () {
      final game = TestFactories.createGame(homeScore: 10);
      final json = game.toJson();
      final deserialized = Game.fromJson(json);

      expect(deserialized, game);
      expect(deserialized.homeScore, 10);
    });

    test('should calculate winner correctly', () {
      final game = TestFactories.createGame(
        homeScore: 15,
        awayScore: 12,
        status: GameStatus.completed,
      );

      expect(game.winner, game.homeTeam);
      expect(game.isHomeWinner, true);
    });

    group('Game Rules', () {
      test('should identify game over when team reaches points to win', () {
        final game = TestFactories.createGame(
          homeScore: 15,
          awayScore: 10,
          pointsToWin: 15,
          winByTwo: false,
        );

        expect(game.isGameOver, true);
      });

      test('should require win by two when enabled', () {
        final game = TestFactories.createGame(
          homeScore: 15,
          awayScore: 14,
          pointsToWin: 15,
          winByTwo: true,
        );

        expect(game.isGameOver, false);  // Not won by 2

        final gameWithWinByTwo = game.copyWith(homeScore: 16);
        expect(gameWithWinByTwo.isGameOver, true);  // 16-14 wins by 2
      });

      test('should calculate soft cap point-to-win correctly', () {
        final game = TestFactories.createGame(
          homeScore: 12,
          awayScore: 10,
          softCapTriggered: true,
        );

        // Soft cap: higher score + 1
        expect(game.pointsToWinAfterCap, 13);
      });
    });
  });
}
```

### Example: Use Case Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockGameRepository extends Mock implements GameRepository {}

void main() {
  group('RecordGoalUseCase', () {
    late RecordGoalUseCase useCase;
    late MockGameRepository repository;

    setUp(() {
      repository = MockGameRepository();
      useCase = RecordGoalUseCase(repository);
    });

    test('should record goal and update score', () async {
      final game = TestFactories.createGame(homeScore: 5);
      final goal = Play.goal(
        scoringTeam: game.homeTeam,
        scoringPlayer: TestFactories.createPlayer(),
        assistingPlayer: TestFactories.createPlayer(),
      );

      when(() => repository.saveGame(any()))
          .thenAnswer((_) async => game.copyWith(homeScore: 6));

      final result = await useCase.execute(game, goal);

      expect(result.isSuccess, true);
      expect(result.value.homeScore, 6);
      verify(() => repository.saveGame(any())).called(1);
    });

    test('should reject goal if game is already completed', () async {
      final game = TestFactories.createGame(
        status: GameStatus.completed,
      );
      final goal = Play.goal(
        scoringTeam: game.homeTeam,
        scoringPlayer: TestFactories.createPlayer(),
      );

      final result = await useCase.execute(game, goal);

      expect(result.isFailure, true);
      expect(result.error, GameError.gameAlreadyCompleted);
      verifyNever(() => repository.saveGame(any()));
    });
  });
}
```

### Running Unit Tests

```bash
# All unit tests
flutter test

# Specific file
flutter test test/features/live_game/domain/entities/game_test.dart

# With coverage
flutter test --coverage

# Watch mode (re-run on file changes)
flutter test --watch
```

---

## Widget Tests

Test UI components and screens.

### What to Test

- **Widgets**: Rendering, user interaction, state changes
- **Screens**: Layout, navigation, error states
- **Forms**: Validation, submission
- **Lists**: Rendering items, infinite scroll

### Example: Widget Test

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:ultimate_hub/features/live_game/presentation/widgets/scoreboard.dart';

void main() {
  group('ScoreBoard Widget', () {
    testWidgets('should display team scores correctly', (tester) async {
      final game = TestFactories.createGame(
        homeScore: 12,
        awayScore: 9,
      );

      await tester.pumpWidget(
        ProviderScope(
          overrides: [
            currentGameProvider.overrideWith((ref) => game),
          ],
          child: MaterialApp(
            home: Scaffold(body: ScoreBoard()),
          ),
        ),
      );

      // Verify scores are displayed
      expect(find.text('12'), findsOneWidget);
      expect(find.text('9'), findsOneWidget);

      // Verify team names
      expect(find.text(game.homeTeam.name), findsOneWidget);
      expect(find.text(game.awayTeam.name), findsOneWidget);
    });

    testWidgets('should highlight winning team when game over', (tester) async {
      final game = TestFactories.createGame(
        homeScore: 15,
        awayScore: 12,
        status: GameStatus.completed,
      );

      await tester.pumpWidget(
        ProviderScope(
          overrides: [
            currentGameProvider.overrideWith((ref) => game),
          ],
          child: MaterialApp(home: Scaffold(body: ScoreBoard())),
        ),
      );

      // Find the winning team's score container
      final winnerContainer = find.ancestor(
        of: find.text('15'),
        matching: find.byType(Container),
      );

      // Verify it has highlight decoration
      final container = tester.widget<Container>(winnerContainer.first);
      final decoration = container.decoration as BoxDecoration?;
      expect(decoration?.color, AppTheme.successColor);
    });

    testWidgets('should update when score changes', (tester) async {
      final game = TestFactories.createGame(homeScore: 10);

      await tester.pumpWidget(
        ProviderScope(
          overrides: [
            currentGameProvider.overrideWith((ref) => game),
          ],
          child: MaterialApp(home: Scaffold(body: ScoreBoard())),
        ),
      );

      expect(find.text('10'), findsOneWidget);

      // Update the game
      await tester.pumpWidget(
        ProviderScope(
          overrides: [
            currentGameProvider.overrideWith(
              (ref) => game.copyWith(homeScore: 11),
            ),
          ],
          child: MaterialApp(home: Scaffold(body: ScoreBoard())),
        ),
      );

      expect(find.text('11'), findsOneWidget);
      expect(find.text('10'), findsNothing);
    });
  });
}
```

### Example: Screen Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  group('GameSetupScreen', () {
    testWidgets('should display team name inputs', (tester) async {
      await tester.pumpWidget(
        ProviderScope(
          child: MaterialApp(home: GameSetupScreen()),
        ),
      );

      expect(find.byType(TextField), findsNWidgets(2));
      expect(find.text('Home Team'), findsOneWidget);
      expect(find.text('Away Team'), findsOneWidget);
    });

    testWidgets('should validate required fields', (tester) async {
      await tester.pumpWidget(
        ProviderScope(
          child: MaterialApp(home: GameSetupScreen()),
        ),
      );

      // Try to start game without entering team names
      await tester.tap(find.text('Start Game'));
      await tester.pump();

      expect(find.text('Please enter team names'), findsOneWidget);
    });

    testWidgets('should navigate to live tracking on valid submission',
        (tester) async {
      await tester.pumpWidget(
        ProviderScope(
          child: MaterialApp(
            home: GameSetupScreen(),
            routes: {
              '/live-tracking': (context) => LiveTrackingScreen(),
            },
          ),
        ),
      );

      // Enter team names
      await tester.enterText(
        find.byType(TextField).first,
        'Team A',
      );
      await tester.enterText(
        find.byType(TextField).last,
        'Team B',
      );

      // Start game
      await tester.tap(find.text('Start Game'));
      await tester.pumpAndSettle();

      // Verify navigation occurred
      expect(find.byType(LiveTrackingScreen), findsOneWidget);
    });
  });
}
```

### Widget Test Best Practices

1. **Use `pumpWidget` for initial render**
2. **Use `pump()` for single frame**
3. **Use `pumpAndSettle()` for animations to complete**
4. **Override providers for predictable state**
5. **Test accessibility** with `semantics` finder

---

## Integration Tests

Test complete user flows end-to-end.

### What to Test

- **Critical User Paths**: Game setup → tracking → summary
- **Data Persistence**: Save game, reload app, verify data
- **Offline Functionality**: Airplane mode scenarios
- **Sync Behavior**: Offline → online transitions

### Example: Integration Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:ultimate_hub/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('Live Game Tracking Flow', () {
    testWidgets('should track a complete game', (tester) async {
      app.main();
      await tester.pumpAndSettle();

      // 1. Navigate to new game
      await tester.tap(find.text('New Game'));
      await tester.pumpAndSettle();

      // 2. Set up teams
      await tester.enterText(
        find.byKey(Key('home_team_input')),
        'Revolver',
      );
      await tester.enterText(
        find.byKey(Key('away_team_input')),
        'Ironside',
      );

      // 3. Start game
      await tester.tap(find.text('Start Game'));
      await tester.pumpAndSettle();

      // 4. Verify live tracking screen loaded
      expect(find.byKey(Key('live_tracking_screen')), findsOneWidget);
      expect(find.text('0'), findsNWidgets(2));  // Both scores at 0

      // 5. Record a goal
      await tester.tap(find.byKey(Key('score_goal_button')));
      await tester.pumpAndSettle();

      // Select scorer
      await tester.tap(find.text('Player #1'));
      await tester.tap(find.text('Confirm'));
      await tester.pumpAndSettle();

      // 6. Verify score updated
      expect(find.text('1'), findsOneWidget);

      // 7. Record multiple points to end game
      for (int i = 0; i < 14; i++) {
        await tester.tap(find.byKey(Key('score_goal_button')));
        await tester.pumpAndSettle();
        await tester.tap(find.text('Player #1'));
        await tester.tap(find.text('Confirm'));
        await tester.pumpAndSettle();
      }

      // 8. Verify game completed
      await tester.pumpAndSettle(Duration(seconds: 2));
      expect(find.byKey(Key('game_summary_screen')), findsOneWidget);
      expect(find.text('15'), findsOneWidget);  // Final score

      // 9. Verify stats displayed
      expect(find.text('Player #1'), findsOneWidget);
      expect(find.textContaining('15 goals'), findsOneWidget);
    });

    testWidgets('should persist game data after app restart', (tester) async {
      // 1. Create and save a game
      app.main();
      await tester.pumpAndSettle();

      await tester.tap(find.text('New Game'));
      await tester.pumpAndSettle();

      await tester.enterText(find.byKey(Key('home_team_input')), 'Team A');
      await tester.enterText(find.byKey(Key('away_team_input')), 'Team B');

      await tester.tap(find.text('Start Game'));
      await tester.pumpAndSettle();

      await tester.tap(find.byKey(Key('score_goal_button')));
      await tester.pumpAndSettle();
      await tester.tap(find.text('Player #1'));
      await tester.tap(find.text('Confirm'));
      await tester.pumpAndSettle();

      // 2. Save and go home
      await tester.tap(find.byKey(Key('save_button')));
      await tester.pumpAndSettle();
      await tester.tap(find.byIcon(Icons.home));
      await tester.pumpAndSettle();

      // 3. Restart app (simulate)
      await tester.restartAndRestore();
      await tester.pumpAndSettle();

      // 4. Verify game appears in history
      await tester.tap(find.text('Game History'));
      await tester.pumpAndSettle();

      expect(find.text('Team A vs Team B'), findsOneWidget);
      expect(find.text('1 - 0'), findsOneWidget);
    });
  });
}
```

### Running Integration Tests

```bash
# Run integration tests
flutter test integration_test/

# Run on specific device
flutter test integration_test/ -d <device-id>

# With performance profiling
flutter drive \
  --driver=test_driver/integration_test.dart \
  --target=integration_test/app_test.dart \
  --profile
```

---

## Test Utilities

### Test Factories

Create consistent test data:

```dart
// test/helpers/test_factories.dart
class TestFactories {
  static Team createTeam({
    String? id,
    String name = 'Test Team',
    Division division = Division.open,
  }) {
    return Team(
      id: id ?? 'team-${_randomId()}',
      name: name,
      division: division,
      players: [],
    );
  }

  static Player createPlayer({
    String? id,
    String name = 'Test Player',
    int jerseyNumber = 1,
  }) {
    return Player(
      id: id ?? 'player-${_randomId()}',
      name: name,
      jerseyNumber: jerseyNumber,
    );
  }

  static Game createGame({
    String? id,
    Team? homeTeam,
    Team? awayTeam,
    int homeScore = 0,
    int awayScore = 0,
    GameStatus status = GameStatus.notStarted,
    int pointsToWin = 15,
    bool winByTwo = true,
    bool softCapTriggered = false,
  }) {
    return Game(
      id: id ?? 'game-${_randomId()}',
      homeTeam: homeTeam ?? createTeam(name: 'Home'),
      awayTeam: awayTeam ?? createTeam(name: 'Away'),
      homeScore: homeScore,
      awayScore: awayScore,
      status: status,
      pointsToWin: pointsToWin,
      winByTwo: winByTwo,
      softCapTriggered: softCapTriggered,
      plays: [],
    );
  }

  static String _randomId() => DateTime.now().millisecondsSinceEpoch.toString();
}
```

### Mocks with Mocktail

```dart
import 'package:mocktail/mocktail.dart';

class MockGameRepository extends Mock implements GameRepository {}
class MockGameNotifier extends Mock implements GameNotifier {}

void main() {
  late MockGameRepository repository;

  setUp(() {
    repository = MockGameRepository();

    // Register fallback values for any() matchers
    registerFallbackValue(TestFactories.createGame());
  });

  test('example test', () {
    when(() => repository.saveGame(any()))
        .thenAnswer((_) async => TestFactories.createGame());

    // Test code...

    verify(() => repository.saveGame(any())).called(1);
  });
}
```

---

## Coverage Goals

### Target Coverage

- **Overall**: 80%+ line coverage
- **Domain Layer**: 95%+ (critical business logic)
- **Data Layer**: 80%+ (repository implementations)
- **Presentation Layer**: 70%+ (UI logic)

### Generating Coverage Report

```bash
# Generate coverage
flutter test --coverage

# View in browser (requires lcov)
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

### CI/CD Coverage Enforcement

```yaml
# .github/workflows/test.yml
- name: Test with coverage
  run: flutter test --coverage

- name: Check coverage threshold
  run: |
    COVERAGE=$(lcov --summary coverage/lcov.info | grep lines | awk '{print $2}' | sed 's/%//')
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "Coverage $COVERAGE% is below threshold 80%"
      exit 1
    fi
```

---

## Testing Checklist

Before submitting a PR, ensure:

- [ ] All new features have unit tests
- [ ] Critical UI components have widget tests
- [ ] Complex flows have integration tests
- [ ] All tests pass locally
- [ ] Coverage meets threshold (80%+)
- [ ] Tests are readable and well-documented
- [ ] No flaky tests (run multiple times to verify)
- [ ] Test data uses factories for consistency

---

## Best Practices

1. **Arrange-Act-Assert**: Structure tests clearly
2. **One Assertion Per Test**: Keep tests focused
3. **Descriptive Names**: `test('should X when Y')`
4. **Test Edge Cases**: Null values, empty lists, boundary conditions
5. **Avoid Test Interdependence**: Each test should be independent
6. **Mock External Dependencies**: Isolate the code under test
7. **Test User Flows, Not Implementation**: Focus on behavior
8. **Keep Tests Fast**: Unit tests should run in milliseconds

---

## Next Steps

- Review [Architecture](Architecture) for testable design patterns
- Check [Development Guide](Development-Guide) for test execution commands
- See [Contributing](Contributing) for PR requirements including tests
