# Ultimate Frisbee Rules

This page documents ultimate frisbee rules and sport-specific knowledge relevant to Ultimate Hub development.

## What is Ultimate Frisbee?

Ultimate (also called Ultimate Frisbee) is a non-contact team sport played with a flying disc (frisbee). Two teams of seven players compete on a field similar to soccer/football, with the objective of catching the disc in the opposing team's end zone to score points.

**Key Characteristics**:
- Self-officiated at all levels (even World Championships)
- Emphasizes "Spirit of the Game" - honesty and sportsmanship
- No referees - players make their own calls
- Continuous play with minimal stoppages
- Combines elements of soccer, basketball, and football

## Field Dimensions

### WFDF (International) Standard

```
Total Field: 100m long × 37m wide
End Zones: 18m deep (each end)
Playing Field: 64m (between end zones)
Brick Mark: 18m from goal line
```

### USAU (USA Ultimate) Standard

```
Total Field: 70 yards long × 40 yards wide
End Zones: 20 yards deep (each end)
Playing Field: 30 yards (between end zones)
Brick Mark: 20 yards from goal line
```

**Ultimate Hub Implementation**: Support both field standards with settings toggle.

## Basic Game Rules

### Starting Play

1. **Pull**: The defensive team throws (pulls) the disc to the offense to start play
2. **Check**: Players signal readiness before each pull
3. **In Bounds**: Receiver must catch the pull in bounds or establish possession

### Movement

- **Pivot Foot**: Player with disc must keep one foot planted (pivot foot)
- **No Running**: Cannot run with the disc (traveling violation)
- **Throws**: Can throw in any direction
- **Stall Count**: Defender counts to 10 seconds (disc must be thrown)

### Scoring

- **Goal**: Catch the disc in the opponent's end zone
- **Point Value**: Each goal = 1 point
- **After Goal**: Scoring team pulls to the other team

### Turnovers

Possession changes on:
- **Incomplete Pass**: Disc hits ground
- **Out of Bounds**: Disc or receiver goes out
- **Drop**: Receiver drops catchable disc
- **Block**: Defender knocks down pass
- **Stall Out**: Thrower holds disc for 10+ seconds
- **Interception**: Defender catches the disc

### Fouls and Violations

- **Contact**: Ultimate is non-contact; any contact is a foul
- **Travel**: Moving pivot foot or catching while running and not stopping
- **Pick**: Defensive player is obstructed by another player
- **Strip**: Knocking disc from opponent's hand

**Self-Officiation**: Players call their own fouls and discuss disputed calls.

## Game Formats

### Standard Game

- **Points to Win**: 15 (or 13 for some formats)
- **Win By**: 2 points (no cap)
- **Halftime**: At 8 points (for game to 15)

### Time Caps

When time expires, caps modify game-to-point:

#### Soft Cap
- Triggered when game time expires
- Add 1 to higher score to set point-to-win
- Example: Score is 12-10 when soft cap hits → game to 13

#### Hard Cap
- Triggered after soft cap time window
- Current point is last point (finish the point)
- Highest score wins when point completes

**Ultimate Hub Implementation**: Automatic cap calculation and point-to-win updates.

## Divisions

### By Gender

- **Open**: Traditionally male-dominated, but open to all
- **Women's**: Female-matching players only
- **Mixed**: Combination of male-matching and female-matching players

### By Age

- **Youth**: Under 20 (U20), Under 17 (U17), etc.
- **College**: University students
- **Club**: Post-college adult division
- **Masters**: 33+ years old
- **Grandmasters**: 40+ years old
- **Great Grandmasters**: 50+ years old

### By Skill Level

- **Elite/Championship**: Top-tier competition
- **Competitive**: Intermediate skill
- **Recreational**: Social/beginner level

## Mixed Division Rules

### Gender Ratio

Teams must declare ratio for each point:

- **4-3 Ratio**: 4 male-matching, 3 female-matching players (or vice versa)
- **5-2 Ratio**: 5 male-matching, 2 female-matching players (or vice versa)

Rules vary by organization:
- **WFDF**: Offensive team chooses ratio
- **USAU**: Ratio alternates each point (or matches opponent's ratio in some formats)

**Ultimate Hub Implementation**: Track gender ratio per point, enforce ratio rules based on division.

## Lines (Offense vs Defense)

### O-Line (Offensive Line)

- Specializes in possession and scoring
- Takes the field when team has possession
- Focuses on handler skills and continuation

### D-Line (Defensive Line)

- Specializes in getting turnovers
- Takes the field when team is on defense
- Focuses on aggressive defense and quick transitions

**Ultimate Hub Implementation**: Track line type per point, player stats by line.

## Spirit of the Game (SOTG)

Ultimate's defining characteristic - honesty, respect, and sportsmanship.

### WFDF Spirit Scoring (5 Categories, 0-4 points each)

After each game, teams rate opponents in:

1. **Rules Knowledge and Use**
   - Did they know the rules?
   - Did they apply them correctly?

2. **Fouls and Body Contact**
   - Did they avoid fouling?
   - Did they avoid dangerous plays?

3. **Fair-Mindedness**
   - Did they make fair calls?
   - Did they retract incorrect calls?

4. **Positive Attitude and Self-Control**
   - Did they maintain composure?
   - Did they encourage good play?

5. **Communication**
   - Did they communicate clearly and respectfully?
   - Did they resolve conflicts calmly?

**Scoring**: 0 (poor) to 4 (excellent) per category, max 20 points total.

**Ultimate Hub Implementation**: Post-game Spirit scoring form with 5 sliders (Phase 2).

## Pull Tracking

The pull is ultimate's equivalent of a kickoff.

### Pull Metrics

- **Distance**: How far the pull traveled
- **Hang Time**: Time disc is in the air
- **In/Out**: Did it stay in bounds?
- **Landing Position**: Where on field (e.g., end zone, brick mark, sideline)

**Good Pull**: Long distance, high hang time, in bounds, pinning offense deep.

**Ultimate Hub Implementation**: Pull timer with auto-calculation of hang time and distance (Phase 1).

## Stall Count

Defender counts aloud when marking the thrower:

```
"Stalling one... two... three... four... five... six... seven... eight... nine... ten!"
```

- **Speed**: Approximately 1 count per second
- **Audible**: Must be heard by thrower
- **Stall Out**: If disc not released by "ten", turnover occurs
- **Restart**: Stall count resets on change of possession

**Ultimate Hub Implementation**: Visual stall timer for tracking purposes (optional feature).

## Timeouts

### Standard Timeouts

- **Duration**: 70 seconds (USAU) or 90 seconds (WFDF)
- **Quantity**: 2 per half (or 1 per half in some formats)
- **Floaters**: Some formats give 1 timeout that can be used in either half

### Injury Timeouts

- Unlimited for injuries
- Player must sit out specified time (often 2 points) after injury timeout

**Ultimate Hub Implementation**: Timeout tracking with countdown timer (Phase 2).

## Tournament Formats

### Pool Play

- Teams divided into pools (groups)
- Round-robin within pool
- Top teams advance to bracket

### Bracket Play

- Single or double elimination
- Seeding based on pool play results
- Championship bracket determines winner

### Swiss Format

- Teams play multiple rounds
- Pairings based on record (similar records play each other)
- No elimination

**Ultimate Hub Implementation**: Full tournament scheduling and bracket management (Phase 3).

## Tiebreakers

When teams have identical records, tiebreakers determine seeding:

### USAU Standard Tiebreakers (in order)

1. **Head-to-head**: Result of game between tied teams
2. **Point differential**: Total points scored minus points allowed (capped per game)
3. **Least goals allowed**: Defensive performance
4. **Coin flip**: Last resort

**Ultimate Hub Implementation**: Automatic tiebreaker calculation (Phase 3).

## Common Terms

### Offensive Terms

- **Handler**: Player who handles the disc near the thrower
- **Cutter**: Player who runs to create throwing lanes
- **Dump**: Backwards or lateral safety pass
- **Swing**: Lateral pass to change field position
- **Huck**: Long throw downfield
- **Reset**: Pass to handler to reset stall count

### Defensive Terms

- **Force**: Direction defender pushes thrower to throw
- **Mark**: Defender guarding the thrower
- **Poach**: Leaving assigned player to help elsewhere
- **Zone Defense**: Defenders cover areas, not specific players
- **Person Defense**: Each defender guards a specific offensive player

### Stats Terms

- **Assist**: Final pass before a goal
- **Hockey Assist**: Pass before the assist (unique to ultimate)
- **D-Block**: Defender blocks or intercepts pass
- **Callahan**: Defensive player scores by intercepting in opponent's end zone
- **Layout**: Diving catch or block

**Ultimate Hub Implementation**: Track all standard stats plus hockey assists and Callahan goals.

## Wind Conditions

Ultimate is heavily affected by wind:

- **Upwind**: Throwing into wind (harder, requires more power)
- **Downwind**: Throwing with wind (easier, disc floats)
- **Crosswind**: Wind perpendicular to throw (causes drift)

**Ultimate Hub Implementation**: Wind direction and speed tracking affects pull distance calculations.

## Resources for Developers

### Official Rules

- **WFDF Rules**: https://rules.wfdf.org/
- **USAU Rules**: https://usaultimate.org/rules/

### Terminology

- **WFDF Glossary**: https://rules.wfdf.org/glossary
- **USAU Glossary**: https://usaultimate.org/rules/

### Statistics Standards

- **AUDL Stats**: https://theaudl.com/stats
- **MLU Stats**: (defunct, but was comprehensive)

## Implementation Notes for Developers

### Sport-Specific Validation

```dart
// Game score validation
const int maxRealisticScore = 25;  // Extremely high score
const int minPointsToWin = 11;     // Short game
const int standardPointsToWin = 15; // Standard game

// Player validation
const int minPlayersPerTeam = 5;   // Minimum to play
const int standardPlayersPerTeam = 7; // Standard
const int maxRosterSize = 28;       // Tournament roster limit

// Time validation
const int standardGameMinutes = 90;
const int softCapWindowMinutes = 15;
const int hardCapMinutes = 5;       // After soft cap
```

### Gender Ratio Enforcement

```dart
enum GenderRatio {
  fourThree,  // 4 male-matching, 3 female-matching (or vice versa)
  fiveTwo,    // 5 male-matching, 2 female-matching (or vice versa)
}

void validateMixedRoster(List<Player> activePlayers) {
  final maleCount = activePlayers.where((p) => p.gender == Gender.male).length;
  final femaleCount = activePlayers.where((p) => p.gender == Gender.female).length;

  assert(maleCount + femaleCount == 7, 'Mixed requires 7 players');
  assert(
    (maleCount == 4 && femaleCount == 3) ||
    (maleCount == 3 && femaleCount == 4) ||
    (maleCount == 5 && femaleCount == 2) ||
    (maleCount == 2 && femaleCount == 5),
    'Invalid gender ratio'
  );
}
```

## Next Steps

- Review [Features](Features) to see how these rules are implemented
- Check [Architecture](Architecture) for domain modeling of rules
- See [Design System](Design-System) for field visualization
