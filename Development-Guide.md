# Development Guide

This guide covers daily development workflows, conventions, and best practices for contributing to Ultimate Hub.

## Git Workflow

### Branch Naming Convention

Format: `type/issue-number-brief-description`

**Types**:
- `feat/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `test/` - Test additions/modifications
- `chore/` - Maintenance tasks (dependencies, config)
- `hotfix/` - Critical production fixes

**Examples**:
```bash
feat/142-oauth-google-login
fix/287-cart-quantity-race-condition
refactor/301-api-validation-middleware
docs/45-update-getting-started-guide
test/89-add-game-entity-tests
```

### Creating a Branch

```bash
# Create and checkout new branch
git checkout -b feat/123-live-game-tracking

# Push to remote and set upstream
git push -u origin feat/123-live-game-tracking
```

### Commit Message Convention

Follow Conventional Commits with issue references:

Format: `type(scope): description (#issue-number)`

**Types**:
- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code refactoring
- `docs` - Documentation changes
- `test` - Test additions/changes
- `chore` - Maintenance tasks
- `perf` - Performance improvements
- `style` - Code style changes (formatting, etc.)

**Examples**:
```bash
git commit -m "feat(live-game): add pull tracking with hang time (#142)"
git commit -m "fix(scoreboard): correct score display logic (#287)"
git commit -m "refactor(game): extract play validation to domain layer (#301)"
git commit -m "test(game): add unit tests for score calculation (#142)"
git commit -m "docs(readme): update installation instructions (#45)"
```

**Commit Best Practices**:
- Make atomic commits (one logical change per commit)
- Write clear, descriptive messages
- Reference the issue number
- Use present tense ("add" not "added")
- Keep first line under 72 characters

## Code Quality Gates

Before EVERY commit, you MUST ensure:

### 1. Code Generation (if applicable)

If you modified files with annotations:

```bash
dart run build_runner build --delete-conflicting-outputs
```

### 2. Tests Pass

```bash
flutter test
```

All tests must pass. If tests fail:
- Fix the failing tests
- Do NOT commit broken code
- Do NOT disable tests to make them pass

### 3. No Lint Errors

```bash
flutter analyze
```

Fix all errors and warnings before committing.

### 4. Code Formatting

```bash
dart format lib/ test/
```

Auto-format your code to maintain consistency.

### Pre-Commit Checklist

```bash
# Run all quality checks in sequence
dart run build_runner build --delete-conflicting-outputs && \
flutter test && \
flutter analyze && \
dart format lib/ test/
```

Only commit if all commands succeed.

## Code Generation Workflow

Ultimate Hub uses code generation extensively. You'll need to regenerate code when modifying:

### When to Regenerate

**Freezed Classes** (`@freezed`):
```dart
@freezed
class Game with _$Game {
  const factory Game({
    required String id,
    required int homeScore,
  }) = _Game;

  factory Game.fromJson(Map<String, dynamic> json) => _$GameFromJson(json);
}
```

**JSON Serialization** (`@JsonSerializable()`):
```dart
@JsonSerializable()
class GameModel {
  final String id;
  final int homeScore;

  factory GameModel.fromJson(Map<String, dynamic> json) =>
      _$GameModelFromJson(json);
}
```

**Riverpod Providers** (`@riverpod`):
```dart
@riverpod
class GameNotifier extends _$GameNotifier {
  @override
  Game? build() => null;
}
```

**Hive Type Adapters** (`@HiveType`):
```dart
@HiveType(typeId: 0)
class GameModel {
  @HiveField(0)
  final String id;
}
```

### Generation Commands

```bash
# Full rebuild (use after pulling changes)
dart run build_runner build --delete-conflicting-outputs

# Watch mode (auto-regenerate on file changes)
dart run build_runner watch --delete-conflicting-outputs

# Clean generated files
dart run build_runner clean
```

**Pro Tip**: Use watch mode during active development:
```bash
# In a separate terminal
dart run build_runner watch --delete-conflicting-outputs
```

## Project Structure Guidelines

### Feature Organization

Each feature follows Clean Architecture:

```
lib/features/your_feature/
├── data/
│   ├── models/
│   │   └── your_model.dart
│   ├── datasources/
│   │   ├── local_datasource.dart
│   │   └── remote_datasource.dart
│   └── repositories/
│       └── your_repository_impl.dart
├── domain/
│   ├── entities/
│   │   └── your_entity.dart
│   ├── repositories/
│   │   └── your_repository.dart
│   └── usecases/           # Optional
│       └── your_usecase.dart
└── presentation/
    ├── providers/
    │   └── your_provider.dart
    ├── screens/
    │   └── your_screen.dart
    └── widgets/
        └── your_widget.dart
```

### File Naming

- **Dart files**: `snake_case.dart`
- **Classes**: `PascalCase`
- **Variables/functions**: `camelCase`
- **Constants**: `camelCase` or `SCREAMING_SNAKE_CASE` for compile-time constants
- **Private members**: prefix with `_`

### Import Organization

Group imports in this order:

```dart
// 1. Dart SDK
import 'dart:async';
import 'dart:math';

// 2. Flutter SDK
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// 3. External packages (alphabetically)
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

// 4. Internal imports (alphabetically)
import 'package:ultimate_hub/core/theme/app_theme.dart';
import 'package:ultimate_hub/features/live_game/domain/entities/game.dart';

// 5. Part files (generated code)
part 'game.freezed.dart';
part 'game.g.dart';
```

## Coding Conventions

### Entities (Domain Layer)

Always use Freezed for immutability:

```dart
@freezed
class Game with _$Game {
  const factory Game({
    required String id,
    required Team homeTeam,
    required Team awayTeam,
    @Default(0) int homeScore,
    @Default(0) int awayScore,
    @Default(GameStatus.notStarted) GameStatus status,
    @Default([]) List<Play> plays,
  }) = _Game;

  factory Game.fromJson(Map<String, dynamic> json) => _$GameFromJson(json);
}
```

**Benefits**:
- Immutability by default
- `copyWith` for updates
- Equality and hashCode
- toString for debugging
- JSON serialization

### State Management (Riverpod)

Use code generation for type safety:

```dart
@riverpod
class GameNotifier extends _$GameNotifier {
  @override
  Game? build() {
    // Initial state
    return null;
  }

  void loadGame(String id) async {
    final repository = ref.read(gameRepositoryProvider);
    state = await repository.getGame(id);
  }

  void updateScore(int home, int away) {
    if (state == null) return;
    state = state!.copyWith(homeScore: home, awayScore: away);
  }
}
```

**Usage in widgets**:
```dart
class GameScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final game = ref.watch(gameNotifierProvider);

    if (game == null) {
      return CircularProgressIndicator();
    }

    return Text('${game.homeScore} - ${game.awayScore}');
  }
}
```

### Error Handling

Use Result type or exceptions appropriately:

```dart
// For expected failures (use Result type)
Future<Result<Game, GameError>> loadGame(String id) async {
  try {
    final game = await repository.getGame(id);
    return Result.success(game);
  } on GameNotFoundException {
    return Result.failure(GameError.notFound);
  }
}

// For unexpected failures (throw exceptions)
Future<Game> loadGame(String id) async {
  final game = await repository.getGame(id);
  if (game == null) {
    throw GameNotFoundException('Game $id not found');
  }
  return game;
}
```

### Widget Composition

Break down complex widgets:

```dart
// Bad: One giant widget
class GameScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(...),
      body: Column(
        children: [
          // 100+ lines of UI code
        ],
      ),
    );
  }
}

// Good: Composed widgets
class GameScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: GameAppBar(),
      body: Column(
        children: [
          ScoreBoard(),
          FieldCanvas(),
          ActionButtons(),
        ],
      ),
    );
  }
}
```

## Testing Guidelines

### Test File Structure

Mirror the lib/ structure in test/:

```
test/
├── features/
│   └── live_game/
│       ├── data/
│       │   └── repositories/
│       │       └── game_repository_impl_test.dart
│       ├── domain/
│       │   └── entities/
│       │       └── game_test.dart
│       └── presentation/
│           └── widgets/
│               └── scoreboard_test.dart
```

### Unit Tests

Test business logic and entities:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:ultimate_hub/features/live_game/domain/entities/game.dart';

void main() {
  group('Game', () {
    test('should create game with initial scores of 0', () {
      final game = Game(
        id: '1',
        homeTeam: mockHomeTeam,
        awayTeam: mockAwayTeam,
      );

      expect(game.homeScore, 0);
      expect(game.awayScore, 0);
    });

    test('should update score correctly', () {
      final game = Game(id: '1', ...);
      final updated = game.copyWith(homeScore: 5);

      expect(updated.homeScore, 5);
      expect(updated.awayScore, 0);
    });
  });
}
```

### Widget Tests

Test UI components:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  testWidgets('ScoreBoard displays correct scores', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          gameProvider.overrideWith((ref) => mockGame),
        ],
        child: MaterialApp(
          home: Scaffold(body: ScoreBoard()),
        ),
      ),
    );

    expect(find.text('15'), findsOneWidget);
    expect(find.text('12'), findsOneWidget);
  });
}
```

### Mock Data

Create test factories for consistency:

```dart
// test/helpers/test_factories.dart
class TestFactories {
  static Game createGame({
    String id = 'test-game',
    int homeScore = 0,
    int awayScore = 0,
  }) {
    return Game(
      id: id,
      homeTeam: createTeam(name: 'Home Team'),
      awayTeam: createTeam(name: 'Away Team'),
      homeScore: homeScore,
      awayScore: awayScore,
    );
  }

  static Team createTeam({String name = 'Test Team'}) {
    return Team(id: 'team-1', name: name);
  }
}
```

## Pull Request Process

### 1. Create PR

```bash
# Push your branch
git push origin feat/123-your-feature

# Create PR via GitHub CLI
gh pr create --title "[FEAT] Your feature description" --body "Description of changes"
```

### 2. PR Title Format

Format: `[TYPE] Brief description (closes #issue)`

Examples:
- `[FEAT] Live game tracking with pull analytics (closes #142)`
- `[FIX] Score calculation bug in overtime (closes #287)`
- `[REFACTOR] Extract play validation to domain layer (closes #301)`

### 3. PR Description Template

```markdown
## Summary
Brief description of what this PR does and why.

## Related Issues
Closes #123

## Changes Made
- Added pull tracking feature
- Implemented hang time measurement
- Updated UI to show pull statistics

## Testing Done
- [ ] Unit tests added/updated
- [ ] Widget tests pass
- [ ] Manual testing completed
- [ ] Tested on iOS
- [ ] Tested on Android

## Screenshots
[Add screenshots for UI changes]

## Deployment Notes
None / [Special considerations]
```

### 4. Code Review

- Address all review comments
- Push updates to the same branch
- Request re-review when ready
- Do NOT merge your own PRs

### 5. After Merge

```bash
# Switch to main
git checkout main

# Pull latest
git pull origin main

# Delete local branch
git branch -d feat/123-your-feature

# Delete remote branch (if not auto-deleted)
git push origin --delete feat/123-your-feature
```

## Common Commands Reference

```bash
# Development
flutter run                          # Run app
flutter run -d chrome                # Run on web (dev only)
flutter test                         # Run all tests
flutter analyze                      # Lint code
dart format lib/ test/               # Format code

# Code Generation
dart run build_runner build --delete-conflicting-outputs
dart run build_runner watch --delete-conflicting-outputs
dart run build_runner clean

# Git
git checkout -b feat/123-feature     # Create branch
git add .                            # Stage changes
git commit -m "feat(scope): msg"     # Commit
git push origin feat/123-feature     # Push branch
git pull origin main                 # Update from main

# GitHub CLI
gh pr create                         # Create PR
gh pr view                           # View current PR
gh pr checks                         # View PR checks
gh issue list                        # List issues
```

## Tips & Best Practices

1. **Pull frequently**: `git pull origin main` daily to avoid conflicts
2. **Small commits**: Commit logical units, not giant changesets
3. **Test as you go**: Write tests alongside features, not at the end
4. **Read errors carefully**: Flutter error messages are usually helpful
5. **Use hot reload**: Speeds up development significantly
6. **Ask questions**: Better to ask than make wrong assumptions
7. **Document decisions**: Add comments for non-obvious code
8. **Review your own code**: Before creating PR, review your own diff

## Getting Help

- Check [Architecture](Architecture) for design patterns
- Review existing code for examples
- Search [GitHub Issues](https://github.com/CalebTB/Huckr/issues)
- Ask in [Discussions](https://github.com/CalebTB/Huckr/discussions)

## Next Steps

- Review [Testing Strategy](Testing-Strategy) for testing best practices
- Check [Features](Features) to see what's being worked on
- Read [Contributing](Contributing) for contribution guidelines
