# Design System

Ultimate Hub uses the "Golden Hour" design system - inspired by the warm sunset and amber glow of late-afternoon ultimate frisbee games.

## Theme Philosophy

Ultimate is often played during golden hour - the magical time of day when the sun bathes fields in warm, amber light. Our design system captures this feeling while prioritizing **field-ready usability**.

### Design Principles

1. **Field-Ready First**: Works with gloves, sunlight, and divided attention
2. **High Contrast**: Readable in bright outdoor conditions
3. **Large Touch Targets**: Minimum 48x48dp for critical actions
4. **Progressive Disclosure**: Simple by default, powerful when needed
5. **Contextual Actions**: Show relevant controls based on game state

## Color Palette

### Dark Mode (Default)

Dark mode is the default because it works better in outdoor sunlight and conserves battery on OLED screens.

#### Background Colors

```dart
backgroundColor: Color(0xFF0D0906)      // Almost black with warm undertone
surfaceColor: Color(0xFF1E1810)        // Slightly lighter for cards
cardColor: Color(0xFF2A2318)           // Even lighter for elevated elements
```

#### Accent Colors

```dart
primaryColor: Color(0xFFF59E0B)        // Amber 500 - primary actions
primaryLight: Color(0xFFFBBF24)        // Amber 400 - hover states
primaryDark: Color(0xFFD97706)         // Amber 600 - pressed states
```

#### Semantic Colors

```dart
successColor: Color(0xFF22C55E)        // Green 500 - goals scored
errorColor: Color(0xFFEF4444)          // Red 500 - turnovers
warningColor: Color(0xFFFB923C)        // Orange 400 - warnings
infoColor: Color(0xFF3B82F6)           // Blue 500 - informational
```

#### Text Colors

```dart
textPrimary: Color(0xFFFAFAFA)         // Almost white
textSecondary: Color(0xFFA1A1AA)       // Gray 400
textDisabled: Color(0xFF52525B)        // Gray 600
```

#### Game State Colors

```dart
offenseColor: Color(0xFF22C55E)        // Green - when on offense
defenseColor: Color(0xFF3B82F6)        // Blue - when on defense
neutralColor: Color(0xFF71717A)        // Gray 500 - neither
```

### Light Mode (Optional)

Light mode available for indoor use or user preference.

```dart
backgroundColor: Color(0xFFFAF8F6)     // Warm off-white
surfaceColor: Color(0xFFFFFFFF)        // Pure white
textPrimary: Color(0xFF0D0906)         // Dark brown-black
```

## Typography

### Font Family

**Primary**: System default (San Francisco on iOS, Roboto on Android)

Rationale: System fonts are optimized for each platform and load instantly.

### Type Scale

```dart
displayLarge: TextStyle(
  fontSize: 57,
  fontWeight: FontWeight.w700,
  letterSpacing: -0.25,
)  // Score displays

displayMedium: TextStyle(
  fontSize: 45,
  fontWeight: FontWeight.w700,
)  // Large numbers

displaySmall: TextStyle(
  fontSize: 36,
  fontWeight: FontWeight.w700,
)  // Section headers

headlineLarge: TextStyle(
  fontSize: 32,
  fontWeight: FontWeight.w600,
)  // Page titles

headlineMedium: TextStyle(
  fontSize: 28,
  fontWeight: FontWeight.w600,
)  // Card headers

headlineSmall: TextStyle(
  fontSize: 24,
  fontWeight: FontWeight.w600,
)  // Subsection headers

titleLarge: TextStyle(
  fontSize: 22,
  fontWeight: FontWeight.w500,
)  // List tiles

titleMedium: TextStyle(
  fontSize: 16,
  fontWeight: FontWeight.w500,
  letterSpacing: 0.15,
)  // Button text

bodyLarge: TextStyle(
  fontSize: 16,
  fontWeight: FontWeight.w400,
)  // Body text

bodyMedium: TextStyle(
  fontSize: 14,
  fontWeight: FontWeight.w400,
)  // Secondary body text

labelLarge: TextStyle(
  fontSize: 14,
  fontWeight: FontWeight.w500,
  letterSpacing: 0.1,
)  // Labels, captions
```

### Field-Ready Typography Rules

1. **Minimum text size**: 16px for body text (outdoor readability)
2. **High contrast ratios**: WCAG AAA (7:1 for normal text)
3. **Bold for critical info**: Scores, time remaining, point-to-win
4. **Tabular numbers**: Use for scores and stats (monospace digits)

## Spacing System

Based on 8px grid for consistency.

```dart
const double spacing4 = 4.0;
const double spacing8 = 8.0;
const double spacing12 = 12.0;
const double spacing16 = 16.0;
const double spacing24 = 24.0;
const double spacing32 = 32.0;
const double spacing48 = 48.0;
const double spacing64 = 64.0;
```

### Usage Guidelines

- **Tight spacing** (4-8px): Related elements (icon + label)
- **Standard spacing** (16-24px): Component padding, list items
- **Loose spacing** (32-48px): Section separation
- **Extra loose** (64px+): Major sections

## Elevation & Shadows

Material Design 3 elevation system with warm tones.

```dart
elevation1: BoxShadow(
  color: Color(0x1A000000),
  blurRadius: 2,
  offset: Offset(0, 1),
)  // Subtle lift (cards)

elevation2: BoxShadow(
  color: Color(0x26000000),
  blurRadius: 4,
  offset: Offset(0, 2),
)  // Buttons, FABs

elevation3: BoxShadow(
  color: Color(0x33000000),
  blurRadius: 8,
  offset: Offset(0, 4),
)  // Modals, dialogs

elevation4: BoxShadow(
  color: Color(0x40000000),
  blurRadius: 16,
  offset: Offset(0, 8),
)  // Bottom sheets, app bars
```

## Border Radius

Consistent rounding for all components.

```dart
const double radiusSmall = 8.0;     // Chips, small buttons
const double radiusMedium = 12.0;   // Cards, buttons
const double radiusLarge = 16.0;    // Bottom sheets, modals
const double radiusXLarge = 24.0;   // Full-screen modals
const double radiusCircular = 999.0; // Circular elements
```

## Components

### Buttons

#### Primary Button (Call-to-Action)

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: AppTheme.primaryColor,
    foregroundColor: AppTheme.textPrimary,
    minimumSize: Size(120, 56),           // Large touch target
    padding: EdgeInsets.symmetric(
      horizontal: spacing24,
      vertical: spacing16,
    ),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(radiusMedium),
    ),
    elevation: 2,
  ),
  child: Text('Score Goal'),
)
```

**Usage**: Primary actions (score goal, save game, start game)

#### Secondary Button

```dart
OutlinedButton(
  style: OutlinedButton.styleFrom(
    foregroundColor: AppTheme.primaryColor,
    minimumSize: Size(120, 56),
    padding: EdgeInsets.symmetric(
      horizontal: spacing24,
      vertical: spacing16,
    ),
    side: BorderSide(color: AppTheme.primaryColor, width: 2),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(radiusMedium),
    ),
  ),
  child: Text('Cancel'),
)
```

**Usage**: Secondary actions (cancel, back, skip)

#### Destructive Button

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: AppTheme.errorColor,
    foregroundColor: Colors.white,
    // Same sizing as primary
  ),
  child: Text('Turnover'),
)
```

**Usage**: Negative actions (turnovers, delete, discard)

#### Icon Button

```dart
IconButton(
  icon: Icon(Icons.add),
  iconSize: 32,                          // Large enough for gloves
  padding: EdgeInsets.all(spacing12),
  constraints: BoxConstraints(
    minWidth: 48,
    minHeight: 48,
  ),
  onPressed: () {},
)
```

**Usage**: Undo, edit, delete actions

### Cards

#### Standard Card

```dart
Card(
  color: AppTheme.surfaceColor,
  elevation: 1,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(radiusMedium),
  ),
  child: Padding(
    padding: EdgeInsets.all(spacing16),
    child: // Card content
  ),
)
```

**Usage**: Game summaries, player stats, team info

#### Highlighted Card (Active State)

```dart
Card(
  color: AppTheme.primaryColor.withOpacity(0.1),
  elevation: 2,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(radiusMedium),
    side: BorderSide(
      color: AppTheme.primaryColor,
      width: 2,
    ),
  ),
  // ...
)
```

**Usage**: Currently selected item, active game

### Input Fields

```dart
TextField(
  style: TextStyle(fontSize: 18),        // Larger for outdoor use
  decoration: InputDecoration(
    labelText: 'Team Name',
    filled: true,
    fillColor: AppTheme.surfaceColor,
    border: OutlineInputBorder(
      borderRadius: BorderRadius.circular(radiusMedium),
      borderSide: BorderSide.none,
    ),
    focusedBorder: OutlineInputBorder(
      borderRadius: BorderRadius.circular(radiusMedium),
      borderSide: BorderSide(
        color: AppTheme.primaryColor,
        width: 2,
      ),
    ),
    contentPadding: EdgeInsets.all(spacing16),
  ),
)
```

### Bottom Sheets

```dart
showModalBottomSheet(
  context: context,
  backgroundColor: AppTheme.surfaceColor,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.vertical(
      top: Radius.circular(radiusLarge),
    ),
  ),
  builder: (context) => // Content
)
```

**Usage**: Action menus, detailed stats, filters

### Snackbars

```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(
    content: Text('Goal scored!'),
    backgroundColor: AppTheme.successColor,
    behavior: SnackBarBehavior.floating,
    margin: EdgeInsets.all(spacing16),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(radiusMedium),
    ),
    duration: Duration(seconds: 2),
  ),
)
```

**Usage**: Feedback for actions (score recorded, undo success)

## Field Visualization

### Field Canvas

```dart
CustomPaint(
  painter: FieldPainter(
    fieldDimensions: FieldDimensions.wfdf(),
    backgroundColor: Color(0xFF1A4D2E),   // Grass green
    lineColor: Colors.white,
    lineWidth: 2.0,
  ),
  size: Size(double.infinity, 400),
)
```

**Field Elements**:
- End zone shading (slightly darker)
- Goal line (bold white)
- Brick mark (dashed line)
- Sidelines and back lines
- Center line (optional)

### Position Markers

```dart
Container(
  width: 16,
  height: 16,
  decoration: BoxDecoration(
    color: AppTheme.errorColor,           // Red for turnover
    shape: BoxShape.circle,
    border: Border.all(
      color: Colors.white,
      width: 2,
    ),
  ),
)
```

**Marker Types**:
- Pull landing (amber)
- Turnover location (red)
- Goal location (green)
- Player position (blue)

## Icons

Use Material Icons for consistency:

```dart
// Game actions
Icons.sports_handball         // Goal
Icons.cancel                  // Turnover
Icons.timer                   // Clock
Icons.swap_horiz              // Substitution
Icons.pause                   // Timeout

// Navigation
Icons.home
Icons.groups                  // Teams
Icons.person                  // Players
Icons.event                   // Tournament

// Stats
Icons.bar_chart
Icons.trending_up
Icons.emoji_events            // Trophy
```

### Custom Icons (Future)

For ultimate-specific actions:
- Pull icon (disc with arc)
- Layout icon (diving player)
- Huck icon (long throw arrow)

## Animations

### Duration Standards

```dart
const Duration durationShort = Duration(milliseconds: 150);
const Duration durationMedium = Duration(milliseconds: 300);
const Duration durationLong = Duration(milliseconds: 500);
```

### Common Animations

**Button Press** (150ms):
```dart
AnimatedScale(
  scale: pressed ? 0.95 : 1.0,
  duration: durationShort,
  child: button,
)
```

**Card Appearance** (300ms):
```dart
AnimatedOpacity(
  opacity: visible ? 1.0 : 0.0,
  duration: durationMedium,
  child: card,
)
```

**Score Update** (500ms):
```dart
AnimatedSwitcher(
  duration: durationLong,
  transitionBuilder: (child, animation) => ScaleTransition(
    scale: animation,
    child: child,
  ),
  child: Text(
    '$score',
    key: ValueKey(score),
  ),
)
```

## Accessibility

### Touch Targets

Minimum 48x48dp for all interactive elements (WCAG 2.1 Level AAA).

```dart
const double minTouchTarget = 48.0;

// Ensure all buttons meet minimum
MaterialButton(
  minWidth: minTouchTarget,
  height: minTouchTarget,
  // ...
)
```

### Color Contrast

- **Normal text**: 7:1 contrast ratio (AAA)
- **Large text**: 4.5:1 contrast ratio (AA)
- **Interactive elements**: Clear focus indicators

### Screen Reader Support

```dart
Semantics(
  label: 'Score goal for home team',
  hint: 'Double tap to record goal',
  button: true,
  enabled: true,
  child: goalButton,
)
```

## Responsive Design

### Breakpoints

```dart
const double mobileBreakpoint = 600;
const double tabletBreakpoint = 900;
const double desktopBreakpoint = 1200;
```

### Layout Adaptation

```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth < mobileBreakpoint) {
      return MobileLayout();
    } else if (constraints.maxWidth < tabletBreakpoint) {
      return TabletLayout();
    } else {
      return DesktopLayout();
    }
  },
)
```

## Implementation

The complete theme is implemented in `/lib/core/theme/app_theme.dart`.

See also: `mock_designs/GoldenHourThemeGuide.md` for additional design specifications.

## Next Steps

- Review [Architecture](Architecture) for theme implementation
- Check [Features](Features) for component usage examples
- See [Development Guide](Development-Guide) for theme customization
