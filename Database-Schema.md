# Database Schema

Ultimate Hub uses Supabase (PostgreSQL) for remote storage and Hive for local offline storage.

## Storage Strategy

### Offline-First Architecture

1. **All writes go to Hive first** (immediate local persistence)
2. **Background sync to Supabase** (when online)
3. **Conflict resolution** via timestamps (last-write-wins for Phase 1-2, CRDTs for Phase 3)
4. **Pull-based sync** when app opens (fetch remote updates)

### Phase Rollout

- **Phase 1**: Hive only (no Supabase required)
- **Phase 2**: Hive + Supabase (with authentication)
- **Phase 3**: Supabase with Realtime subscriptions (live tournament updates)

---

## Supabase Schema (Phase 2+)

### users

User accounts (managed by Supabase Auth).

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE NOT NULL,
  display_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policies
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update their own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id);
```

### teams

Teams with roster and settings.

```sql
CREATE TABLE teams (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  logo_url TEXT,
  primary_color TEXT DEFAULT '#F59E0B',
  secondary_color TEXT DEFAULT '#1E1810',
  division TEXT NOT NULL CHECK (division IN ('open', 'womens', 'mixed')),
  team_type TEXT NOT NULL CHECK (team_type IN ('club', 'college', 'rec', 'youth', 'masters')),
  season TEXT,
  owner_id UUID REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_teams_owner ON teams(owner_id);
CREATE INDEX idx_teams_division ON teams(division);

-- RLS Policies
ALTER TABLE teams ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view teams"
  ON teams FOR SELECT
  TO authenticated
  USING (true);

CREATE POLICY "Team owners can update their teams"
  ON teams FOR UPDATE
  USING (auth.uid() = owner_id);

CREATE POLICY "Authenticated users can create teams"
  ON teams FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = owner_id);
```

### players

Player profiles with career stats.

```sql
CREATE TABLE players (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,  -- Optional link to user account
  name TEXT NOT NULL,
  jersey_number INTEGER,
  position TEXT CHECK (position IN ('handler', 'cutter', 'hybrid')),
  gender TEXT CHECK (gender IN ('male', 'female', 'other')),
  height_cm INTEGER,
  years_experience INTEGER,
  bio TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_players_user ON players(user_id);

-- RLS Policies
ALTER TABLE players ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view players"
  ON players FOR SELECT
  TO authenticated
  USING (true);

CREATE POLICY "Users can manage their own player profile"
  ON players FOR ALL
  USING (auth.uid() = user_id);
```

### team_rosters

Many-to-many relationship between teams and players.

```sql
CREATE TABLE team_rosters (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  player_id UUID REFERENCES players(id) ON DELETE CASCADE,
  jersey_number INTEGER NOT NULL,
  line_type TEXT CHECK (line_type IN ('o-line', 'd-line', 'both')),
  is_captain BOOLEAN DEFAULT false,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'injured', 'suspended', 'inactive')),
  joined_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(team_id, player_id),
  UNIQUE(team_id, jersey_number)
);

CREATE INDEX idx_roster_team ON team_rosters(team_id);
CREATE INDEX idx_roster_player ON team_rosters(player_id);

-- RLS Policies
ALTER TABLE team_rosters ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view team rosters"
  ON team_rosters FOR SELECT
  TO authenticated
  USING (true);

CREATE POLICY "Team owners can manage rosters"
  ON team_rosters FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM teams
      WHERE teams.id = team_rosters.team_id
      AND teams.owner_id = auth.uid()
    )
  );
```

### games

Game records with metadata.

```sql
CREATE TABLE games (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  home_team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  away_team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  tournament_id UUID REFERENCES tournaments(id) ON DELETE SET NULL,  -- Optional

  -- Game Configuration
  points_to_win INTEGER DEFAULT 15,
  win_by_two BOOLEAN DEFAULT true,
  soft_cap_minutes INTEGER,
  hard_cap_minutes INTEGER,
  field_type TEXT DEFAULT 'wfdf' CHECK (field_type IN ('wfdf', 'usau')),

  -- Game State
  status TEXT DEFAULT 'not_started' CHECK (status IN ('not_started', 'in_progress', 'completed', 'cancelled')),
  home_score INTEGER DEFAULT 0,
  away_score INTEGER DEFAULT 0,
  current_possession TEXT CHECK (current_possession IN ('home', 'away', NULL)),

  -- Timing
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  duration_minutes INTEGER,
  soft_cap_triggered_at TIMESTAMPTZ,
  hard_cap_triggered_at TIMESTAMPTZ,

  -- Metadata
  location TEXT,
  field_number INTEGER,
  wind_speed_kph REAL,
  wind_direction_degrees INTEGER,
  notes TEXT,

  -- Ownership
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),

  CONSTRAINT different_teams CHECK (home_team_id != away_team_id)
);

CREATE INDEX idx_games_home_team ON games(home_team_id);
CREATE INDEX idx_games_away_team ON games(away_team_id);
CREATE INDEX idx_games_tournament ON games(tournament_id);
CREATE INDEX idx_games_status ON games(status);
CREATE INDEX idx_games_created_at ON games(created_at DESC);

-- RLS Policies
ALTER TABLE games ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view completed games"
  ON games FOR SELECT
  TO authenticated
  USING (status = 'completed' OR created_by = auth.uid());

CREATE POLICY "Game creators can manage their games"
  ON games FOR ALL
  USING (created_by = auth.uid());
```

### plays

Play-by-play event log.

```sql
CREATE TABLE plays (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  game_id UUID REFERENCES games(id) ON DELETE CASCADE,

  -- Play Identification
  point_number INTEGER NOT NULL,
  play_sequence INTEGER NOT NULL,  -- Order within point
  play_type TEXT NOT NULL CHECK (play_type IN (
    'pull', 'goal', 'assist', 'hockey_assist', 'turnover',
    'd_block', 'callahan', 'timeout', 'injury_timeout', 'substitution'
  )),

  -- Players Involved
  primary_player_id UUID REFERENCES players(id),    -- Main actor
  secondary_player_id UUID REFERENCES players(id),  -- Assist recipient, etc.

  -- Play Details
  team_id UUID REFERENCES teams(id),  -- Team that performed action
  possession TEXT CHECK (possession IN ('home', 'away')),
  line_type TEXT CHECK (line_type IN ('o-line', 'd-line')),

  -- Turnover Details (if applicable)
  turnover_type TEXT CHECK (turnover_type IN (
    'drop', 'throwaway', 'stall', 'block', 'interception', 'out_of_bounds', NULL
  )),

  -- Location (optional)
  field_position_x REAL,  -- Percentage 0-100 (0 = own goal line, 100 = far goal line)
  field_position_y REAL,  -- Percentage 0-100 (0 = left sideline, 100 = right sideline)

  -- Pull-Specific Data
  pull_hang_time_ms INTEGER,
  pull_distance_meters REAL,
  pull_in_bounds BOOLEAN,

  -- Timing
  timestamp TIMESTAMPTZ DEFAULT NOW(),
  game_clock_seconds INTEGER,

  -- Metadata
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(game_id, point_number, play_sequence)
);

CREATE INDEX idx_plays_game ON plays(game_id);
CREATE INDEX idx_plays_point ON plays(game_id, point_number);
CREATE INDEX idx_plays_player ON plays(primary_player_id);
CREATE INDEX idx_plays_type ON plays(play_type);

-- RLS Policies
ALTER TABLE plays ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view plays for visible games"
  ON plays FOR SELECT
  TO authenticated
  USING (
    EXISTS (
      SELECT 1 FROM games
      WHERE games.id = plays.game_id
      AND (games.status = 'completed' OR games.created_by = auth.uid())
    )
  );

CREATE POLICY "Game creators can manage plays"
  ON plays FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM games
      WHERE games.id = plays.game_id
      AND games.created_by = auth.uid()
    )
  );
```

### spirit_scores

Spirit of the Game scoring (WFDF system).

```sql
CREATE TABLE spirit_scores (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  game_id UUID REFERENCES games(id) ON DELETE CASCADE,
  rating_team_id UUID REFERENCES teams(id) ON DELETE CASCADE,  -- Team giving rating
  rated_team_id UUID REFERENCES teams(id) ON DELETE CASCADE,   -- Team being rated

  -- WFDF Spirit Categories (0-4 each)
  rules_knowledge INTEGER CHECK (rules_knowledge BETWEEN 0 AND 4),
  fouls_and_contact INTEGER CHECK (fouls_and_contact BETWEEN 0 AND 4),
  fair_mindedness INTEGER CHECK (fair_mindedness BETWEEN 0 AND 4),
  positive_attitude INTEGER CHECK (positive_attitude BETWEEN 0 AND 4),
  communication INTEGER CHECK (communication BETWEEN 0 AND 4),

  -- Calculated Total
  total_score INTEGER GENERATED ALWAYS AS (
    rules_knowledge + fouls_and_contact + fair_mindedness +
    positive_attitude + communication
  ) STORED,

  -- Optional Comments
  comments TEXT,

  created_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(game_id, rating_team_id, rated_team_id)
);

CREATE INDEX idx_spirit_game ON spirit_scores(game_id);
CREATE INDEX idx_spirit_rated_team ON spirit_scores(rated_team_id);

-- RLS Policies
ALTER TABLE spirit_scores ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Team members can view spirit scores for their games"
  ON spirit_scores FOR SELECT
  TO authenticated
  USING (
    EXISTS (
      SELECT 1 FROM teams
      WHERE teams.id = spirit_scores.rated_team_id
      AND teams.owner_id = auth.uid()
    )
  );
```

### tournaments (Phase 3)

Tournament configuration and management.

```sql
CREATE TABLE tournaments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  location TEXT,
  tournament_type TEXT CHECK (tournament_type IN ('club', 'college', 'hat', 'rec', 'youth')),
  format TEXT CHECK (format IN ('pool_play', 'bracket', 'swiss', 'round_robin')),

  -- Configuration
  divisions TEXT[] DEFAULT ARRAY['open', 'womens', 'mixed'],
  field_count INTEGER DEFAULT 4,
  game_duration_minutes INTEGER DEFAULT 90,
  soft_cap_minutes INTEGER,
  hard_cap_minutes INTEGER,
  points_to_win INTEGER DEFAULT 15,

  -- Status
  status TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'registration_open', 'in_progress', 'completed')),

  -- Ownership
  director_id UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_tournaments_director ON tournaments(director_id);
CREATE INDEX idx_tournaments_dates ON tournaments(start_date, end_date);
```

---

## Hive Schema (Local Storage)

### Game Model

```dart
@HiveType(typeId: 0)
class GameModel extends HiveObject {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String homeTeamId;

  @HiveField(2)
  final String awayTeamId;

  @HiveField(3)
  final int homeScore;

  @HiveField(4)
  final int awayScore;

  @HiveField(5)
  final String status;  // 'not_started', 'in_progress', 'completed'

  @HiveField(6)
  final int? pointsToWin;

  @HiveField(7)
  final bool? winByTwo;

  @HiveField(8)
  final DateTime? startedAt;

  @HiveField(9)
  final DateTime? completedAt;

  @HiveField(10)
  final List<String> playIds;  // References to Play models

  @HiveField(11)
  final DateTime createdAt;

  @HiveField(12)
  final DateTime updatedAt;

  @HiveField(13)
  final bool isSynced;  // Has been synced to Supabase

  GameModel({...});
}
```

### Play Model

```dart
@HiveType(typeId: 1)
class PlayModel extends HiveObject {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String gameId;

  @HiveField(2)
  final int pointNumber;

  @HiveField(3)
  final int playSequence;

  @HiveField(4)
  final String playType;  // 'goal', 'assist', 'turnover', etc.

  @HiveField(5)
  final String? primaryPlayerId;

  @HiveField(6)
  final String? secondaryPlayerId;

  @HiveField(7)
  final String? turnoverType;

  @HiveField(8)
  final double? fieldPositionX;

  @HiveField(9)
  final double? fieldPositionY;

  @HiveField(10)
  final int? pullHangTimeMs;

  @HiveField(11)
  final double? pullDistanceMeters;

  @HiveField(12)
  final DateTime timestamp;

  @HiveField(13)
  final bool isSynced;

  PlayModel({...});
}
```

### Team Model

```dart
@HiveType(typeId: 2)
class TeamModel extends HiveObject {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String name;

  @HiveField(2)
  final String? logoUrl;

  @HiveField(3)
  final String division;

  @HiveField(4)
  final List<String> playerIds;

  @HiveField(5)
  final DateTime createdAt;

  @HiveField(6)
  final bool isSynced;

  TeamModel({...});
}
```

### Player Model

```dart
@HiveType(typeId: 3)
class PlayerModel extends HiveObject {
  @HiveField(0)
  final String id;

  @HiveField(1)
  final String name;

  @HiveField(2)
  final int jerseyNumber;

  @HiveField(3)
  final String? position;

  @HiveField(4)
  final String? gender;

  @HiveField(5)
  final DateTime createdAt;

  @HiveField(6)
  final bool isSynced;

  PlayerModel({...});
}
```

---

## Sync Strategy

### Initial Sync (App Open)

```dart
Future<void> syncOnAppOpen() async {
  // 1. Pull remote updates
  final remoteGames = await supabase.from('games').select();
  for (final remoteGame in remoteGames) {
    final localGame = await gamesBox.get(remoteGame['id']);
    if (localGame == null || remoteGame['updated_at'] > localGame.updatedAt) {
      // Remote is newer, update local
      await gamesBox.put(remoteGame['id'], GameModel.fromJson(remoteGame));
    }
  }

  // 2. Push local changes
  final unsyncedGames = gamesBox.values.where((g) => !g.isSynced);
  for (final game in unsyncedGames) {
    await supabase.from('games').upsert(game.toJson());
    game.isSynced = true;
    await game.save();
  }
}
```

### Background Sync (After Action)

```dart
Future<void> saveGame(Game game) async {
  // 1. Save to Hive immediately
  final model = game.toModel();
  await gamesBox.put(game.id, model);

  // 2. Attempt remote sync (non-blocking)
  try {
    await supabase.from('games').upsert(model.toJson());
    model.isSynced = true;
    await model.save();
  } catch (e) {
    // Log error, will sync later
    print('Sync failed: $e');
  }
}
```

### Conflict Resolution

```dart
Future<void> resolveConflict(GameModel local, Map<String, dynamic> remote) async {
  final localUpdatedAt = local.updatedAt;
  final remoteUpdatedAt = DateTime.parse(remote['updated_at']);

  if (remoteUpdatedAt.isAfter(localUpdatedAt)) {
    // Remote wins (last-write-wins)
    await gamesBox.put(local.id, GameModel.fromJson(remote));
  } else {
    // Local wins, push to remote
    await supabase.from('games').upsert(local.toJson());
  }
}
```

---

## Indexes & Performance

### Database Indexes

All foreign keys automatically indexed. Additional composite indexes:

```sql
-- Games by team and status
CREATE INDEX idx_games_team_status ON games(home_team_id, status);
CREATE INDEX idx_games_team_status_away ON games(away_team_id, status);

-- Plays by game and point (for efficient point loading)
CREATE INDEX idx_plays_game_point ON plays(game_id, point_number, play_sequence);

-- Player stats queries
CREATE INDEX idx_plays_player_type ON plays(primary_player_id, play_type);
```

### Hive Optimization

```dart
// Lazy box for large datasets (Phase 3)
final lazyGamesBox = await Hive.openLazyBox<GameModel>('games');

// Only load when needed
final game = await lazyGamesBox.get(gameId);
```

---

## Next Steps

- Review [Architecture](Architecture) for repository implementation
- Check [Development Guide](Development-Guide) for database setup
- See [Features](Features) for feature-to-schema mapping
