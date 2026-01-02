# Contributing to Ultimate Hub

Thank you for your interest in contributing to Ultimate Hub! This guide will help you get started.

## Ways to Contribute

### Code Contributions
- Implement new features
- Fix bugs
- Improve performance
- Refactor code
- Add tests

### Non-Code Contributions
- Report bugs
- Suggest features
- Improve documentation
- Design UI mockups
- Provide ultimate frisbee expertise

### Community
- Help other contributors
- Answer questions in Discussions
- Share the project with ultimate players

## Getting Started

### 1. Fork the Repository

Click the "Fork" button at the top of the [Huckr repository](https://github.com/CalebTB/Huckr).

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/Huckr.git
cd Huckr
```

### 3. Set Up Development Environment

Follow the [Getting Started](Getting-Started) guide to install dependencies and run the app.

### 4. Create a Branch

```bash
git checkout -b feat/123-your-feature-name
```

See [Development Guide](Development-Guide) for branch naming conventions.

## Finding Something to Work On

### Good First Issues

Look for issues labeled `good first issue`:

```bash
gh issue list --label "good first issue"
```

These are beginner-friendly tasks with clear requirements.

### Help Wanted

Issues labeled `help wanted` are ready for contribution and need volunteers.

### Feature Requests

Check the [Features](Features) page and project board for planned work.

## Development Workflow

### 1. Understand the Issue

- Read the issue description carefully
- Ask questions if anything is unclear
- Review related documentation and code

### 2. Design Your Solution

- Consider the architecture and existing patterns
- Discuss your approach in the issue comments
- Review [Architecture](Architecture) for design patterns

### 3. Implement

Follow these guidelines:

#### Code Style

**Dart Style Guide**: Follow [Effective Dart](https://dart.dev/guides/language/effective-dart)

**Formatting**:
```bash
# Auto-format before committing
dart format lib/ test/
```

**Naming Conventions**:
- Files: `snake_case.dart`
- Classes: `PascalCase`
- Variables/Functions: `camelCase`
- Constants: `camelCase` or `SCREAMING_SNAKE_CASE`
- Private members: `_prefixWithUnderscore`

**Imports**:
```dart
// Group imports: Dart SDK, Flutter SDK, packages, internal
import 'dart:async';

import 'package:flutter/material.dart';

import 'package:riverpod/riverpod.dart';

import 'package:ultimate_hub/core/theme/app_theme.dart';
```

#### Architecture Patterns

- **Follow Clean Architecture**: Separate data, domain, and presentation
- **Use Riverpod for state**: Don't use setState for complex state
- **Freezed for entities**: All domain entities should be immutable
- **Repository pattern**: Data access through repository interfaces

See [Architecture](Architecture) for detailed patterns.

#### Testing

**Required**:
- Unit tests for all business logic
- Widget tests for new UI components
- Integration tests for complex flows

**Running Tests**:
```bash
flutter test
flutter test --coverage
```

See [Testing Strategy](Testing-Strategy) for examples.

#### Documentation

**Code Comments**:
```dart
/// Calculates the point-to-win after soft cap is triggered.
///
/// Soft cap adds 1 to the higher score at the time cap is triggered.
/// Example: If score is 12-10, game goes to 13.
int calculateSoftCapPointToWin() {
  return max(homeScore, awayScore) + 1;
}
```

**README Updates**: Update relevant documentation when adding features.

### 4. Commit Your Changes

**Commit Messages**: Use Conventional Commits

Format: `type(scope): description (#issue-number)`

```bash
git commit -m "feat(live-game): add pull hang time tracking (#142)"
git commit -m "fix(scoreboard): correct overtime score display (#287)"
git commit -m "test(game): add unit tests for cap calculations (#142)"
```

**Types**:
- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code refactoring
- `docs` - Documentation
- `test` - Tests
- `chore` - Maintenance
- `perf` - Performance

**Quality Gates** (before every commit):
```bash
dart run build_runner build --delete-conflicting-outputs  # If needed
flutter test
flutter analyze
dart format lib/ test/
```

### 5. Push Your Branch

```bash
git push origin feat/123-your-feature-name
```

### 6. Create a Pull Request

#### PR Title

Format: `[TYPE] Brief description (closes #issue)`

Examples:
- `[FEAT] Pull hang time tracking (closes #142)`
- `[FIX] Scoreboard overtime display (closes #287)`
- `[REFACTOR] Extract play validation to domain layer (closes #301)`

#### PR Description

Use this template:

```markdown
## Summary
Brief description of what this PR does and why.

## Related Issues
Closes #123

## Changes Made
- Added pull hang time measurement
- Updated UI to display hang time stats
- Added unit tests for pull calculations

## Testing Done
- [x] Unit tests added/updated
- [x] Widget tests added
- [x] Manual testing completed
- [x] Tested on iOS simulator
- [x] Tested on Android emulator

## Screenshots
[Add screenshots for UI changes]

## Deployment Notes
None / [Special considerations]

## Checklist
- [x] Code follows project style guidelines
- [x] All tests pass
- [x] No lint errors
- [x] Documentation updated
- [x] Branch is up to date with main
```

#### PR Best Practices

1. **Keep PRs focused**: One feature or fix per PR
2. **Small, reviewable size**: Aim for <400 lines changed
3. **Self-review first**: Review your own diff before requesting review
4. **Link issues**: Use `closes #123` to auto-close issues
5. **Add screenshots**: For UI changes, include before/after
6. **Respond to feedback**: Address all review comments
7. **Don't merge your own PR**: Wait for maintainer approval

### 7. Code Review

#### During Review

- **Be responsive**: Respond to comments within 24-48 hours
- **Be open to feedback**: Reviews make code better
- **Ask questions**: If feedback is unclear, ask for clarification
- **Make requested changes**: Push new commits to the same branch
- **Resolve conversations**: Mark conversations as resolved when addressed

#### What Reviewers Look For

- Correctness (does it work?)
- Tests (is it tested?)
- Architecture (does it fit the design?)
- Readability (is it clear?)
- Performance (is it efficient?)
- Security (is it safe?)

### 8. After Merge

Your PR has been merged! Thank you!

**Cleanup**:
```bash
git checkout main
git pull origin main
git branch -d feat/123-your-feature-name
```

**Celebrate**: You've contributed to Ultimate Hub!

## Issue Guidelines

### Reporting Bugs

Use the bug report template:

```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
If applicable, add screenshots.

**Environment**
- Device: [e.g. iPhone 12, Pixel 5]
- OS: [e.g. iOS 15, Android 12]
- App version: [e.g. 1.0.0]

**Additional context**
Any other context about the problem.
```

### Requesting Features

Use the feature request template:

```markdown
**Is your feature request related to a problem?**
A clear description of the problem. Ex. I'm frustrated when [...]

**Describe the solution you'd like**
A clear description of what you want to happen.

**Describe alternatives you've considered**
Other solutions or features you've considered.

**Additional context**
Mockups, screenshots, or examples from other apps.

**Ultimate frisbee context**
How this relates to the sport (if applicable).
```

## Community Guidelines

### Code of Conduct

Be respectful, inclusive, and professional:

- **Be welcoming**: Encourage new contributors
- **Be respectful**: Disagree politely, focus on ideas not people
- **Be constructive**: Offer solutions, not just criticism
- **Be patient**: Remember everyone was new once
- **Be collaborative**: We're building this together

### Communication

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: Questions, ideas, community chat
- **Pull Request Comments**: Code-specific discussions
- **Email**: For private/sensitive matters only

### Response Times

- **Issues**: We aim to respond within 3 days
- **PRs**: Initial review within 1 week
- **Questions**: Community usually responds within 24 hours

## Recognition

Contributors are recognized in:

- **Contributors page**: Automatically generated by GitHub
- **Release notes**: Mentioned in version releases
- **README**: Top contributors may be highlighted

## Development Environment Tips

### VS Code Setup

Recommended extensions:
- Flutter
- Dart
- GitLens
- Error Lens
- Prettier (for markdown)

### Android Studio Setup

Enable:
- Flutter plugin
- Dart plugin
- GitToolBox plugin

### Git Aliases

Speed up your workflow:

```bash
# ~/.gitconfig
[alias]
  co = checkout
  br = branch
  ci = commit
  st = status
  unstage = reset HEAD --
  last = log -1 HEAD
  visual = log --oneline --graph --decorate --all
```

## Getting Help

Stuck? We're here to help:

1. **Check the wiki**: Most questions are answered here
2. **Search issues**: Someone may have had the same question
3. **Ask in Discussions**: Community Q&A
4. **Comment on the issue**: Ask for clarification
5. **Reach out to maintainers**: Tag `@CalebTB` in comments

## Legal

### License Agreement

By contributing, you agree that your contributions will be licensed under the same license as the project (see LICENSE file).

### Sign Your Commits (Optional)

For verified commits:

```bash
git config --global user.signingkey YOUR_GPG_KEY
git config --global commit.gpgSign true
```

## Advanced Topics

### Working with Dependencies

**Adding a dependency**:
```bash
flutter pub add package_name
```

**Updating dependencies**:
```bash
flutter pub upgrade
```

**Only add dependencies after discussion** in the related issue.

### Database Migrations

For Supabase schema changes (Phase 2+):

1. Create migration SQL file
2. Test locally
3. Document in PR
4. Maintainers will apply to production

### Performance Profiling

```bash
# Run in profile mode
flutter run --profile

# Use DevTools
flutter pub global activate devtools
flutter pub global run devtools
```

## Resources

### Documentation
- [Getting Started](Getting-Started) - Setup guide
- [Architecture](Architecture) - Code structure
- [Development Guide](Development-Guide) - Daily workflow
- [Testing Strategy](Testing-Strategy) - Testing practices
- [Design System](Design-System) - UI guidelines

### External Resources
- [Flutter Docs](https://docs.flutter.dev/)
- [Riverpod Docs](https://riverpod.dev/)
- [Effective Dart](https://dart.dev/guides/language/effective-dart)
- [Material Design](https://m3.material.io/)

### Ultimate Frisbee
- [WFDF Rules](https://rules.wfdf.org/)
- [USAU Rules](https://usaultimate.org/rules/)
- [Ultimate Frisbee Rules](Ultimate-Frisbee-Rules) (wiki)

## Questions?

If anything is unclear or you need help:

- **Open a Discussion**: [GitHub Discussions](https://github.com/CalebTB/Huckr/discussions)
- **Comment on Issues**: Ask in the issue you're working on
- **Reach Out**: Tag maintainers in comments

Thank you for contributing to Ultimate Hub! Together we're building the ultimate frisbee app the sport deserves.
