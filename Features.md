# Features

This page documents Ultimate Hub's features across development phases.

## Development Phases Overview

Ultimate Hub is being built in three phases:

1. **Phase 1**: Live Game Tracking (offline-first, single-user)
2. **Phase 2**: Team & Player Management (authentication, multi-user)
3. **Phase 3**: Tournament Management (TD dashboard, spectator experience)

## Phase 1: Live Game Tracking

**Status**: In Development

**Goal**: Create a robust, offline-first stat tracking app that works flawlessly without internet connectivity.

### Pre-Game Setup

#### Game Configuration
- [ ] Create new game
- [ ] Select home and away teams
- [ ] Choose game format
  - Points to win (standard: 15)
  - Win by 2 toggle
  - Time cap settings (soft/hard)
- [ ] Set field dimensions (USAU vs WFDF)
- [ ] Configure wind conditions
- [ ] Choose starting side (offense/defense)

#### Team Setup
- [ ] Add team names
- [ ] Create roster (quick add with jersey numbers)
- [ ] Assign line types (O-line vs D-line)
- [ ] Set gender ratios (for mixed division)

### Live Game Tracking

#### Core Game State
- [ ] Real-time score tracking
- [ ] Current possession indicator (offense/defense)
- [ ] Point-by-point progression
- [ ] Game clock (optional, for timed games)
- [ ] Cap status (soft/hard cap triggers)

#### Contextual Actions

**Offensive Actions** (when team has possession):
- [ ] Goal scored button
- [ ] Turnover types:
  - Drop
  - Throwaway (out of bounds, blocked, etc.)
  - Stall out
- [ ] Assist tracking (who threw goal pass)
- [ ] Hockey assist (pass before assist)

**Defensive Actions** (when opposing team has possession):
- [ ] D-block (knock down or intercept)
- [ ] Callahan goal (score on interception in end zone)
- [ ] Force turnover events

**Both States**:
- [ ] Timeout called
- [ ] Injury timeout
- [ ] Substitutions

#### Field Visualization
- [ ] Interactive field canvas
- [ ] Touch-based position marking
- [ ] Pull landing position
- [ ] Turnover location tracking
- [ ] Goal location (near side vs far side)

#### Pull Tracking
- [ ] Pull timer (automatic hang time measurement)
- [ ] Pull distance calculation
- [ ] In/out of bounds marking
- [ ] Landing position on field
- [ ] Pull statistics per player

#### Play-by-Play Log
- [ ] Chronological event list
- [ ] Undo last action
- [ ] Edit historical plays
- [ ] Filter by event type
- [ ] Export play log (CSV/JSON)

### Post-Game Summary

#### Game Statistics
- [ ] Final score
- [ ] Total points played
- [ ] Game duration
- [ ] Possession percentage
- [ ] Turnover differential

#### Player Statistics

**Offensive Stats**:
- Goals scored
- Assists
- Hockey assists
- Turnovers (drops, throwaways, stalls)
- Plus/minus (point differential when on field)

**Defensive Stats**:
- D-blocks (knockdowns + interceptions)
- Callahan goals
- Forced turnovers

**Pull Stats**:
- Total pulls
- Average hang time
- Average distance
- In-bounds percentage
- Brick rate (pulls landing near brick mark)

#### Top Performers
- [ ] Leading scorer
- [ ] Most assists
- [ ] Most D-blocks
- [ ] Best plus/minus
- [ ] Best pull average

#### Data Export
- [ ] Export game summary (PDF)
- [ ] Export detailed stats (CSV)
- [ ] Share via social media
- [ ] Save to local storage (Hive)

### Offline Capabilities

- [ ] 100% offline functionality
- [ ] Local storage with Hive
- [ ] No internet required during game
- [ ] Background sync when online (optional)

---

## Phase 2: Team & Player Management

**Status**: Planned

**Goal**: Add authentication, persistent teams, player profiles, and cross-game statistics.

### Authentication

#### User Accounts
- [ ] Supabase Auth integration
- [ ] Email/password signup
- [ ] Google OAuth (social login)
- [ ] Apple Sign In (iOS requirement)
- [ ] Password reset flow
- [ ] Email verification

#### User Profiles
- [ ] Display name
- [ ] Profile photo
- [ ] Default teams
- [ ] Preferred positions
- [ ] Settings and preferences

### Team Management

#### Team Creation
- [ ] Create team with name, logo, colors
- [ ] Set team type (club, college, rec, etc.)
- [ ] Choose division (open, women's, mixed)
- [ ] Set season/year

#### Roster Management
- [ ] Add players to roster
- [ ] Assign jersey numbers
- [ ] Set player positions (handler, cutter, hybrid)
- [ ] Designate O-line vs D-line players
- [ ] Track gender (for mixed division)
- [ ] Player status (active, injured, suspended)

#### Team Settings
- [ ] Default game settings
- [ ] Preferred field dimensions
- [ ] Line configurations
- [ ] Captain designations

### Player Profiles

#### Basic Information
- [ ] Name and photo
- [ ] Jersey number(s)
- [ ] Position preferences
- [ ] Teams played for
- [ ] Years of experience

#### Career Statistics

**Lifetime Stats** (across all games):
- Total games played
- Total goals scored
- Total assists
- Total D-blocks
- Career plus/minus
- Turnover rate
- Goal conversion percentage

**Season Stats** (filterable by season/team):
- Games this season
- Points per game
- Assists per game
- D-blocks per game
- Season plus/minus

**Advanced Metrics**:
- Offensive efficiency rating
- Defensive efficiency rating
- Completion percentage
- Pull statistics

#### Game History
- [ ] List of all games played
- [ ] Stats per game
- [ ] Filter by team, season, opponent
- [ ] Highlight reel (best games)

### Spirit of the Game Scoring

#### WFDF Spirit System
- [ ] Post-game Spirit score entry
- [ ] 5 categories (0-4 points each):
  - Rules Knowledge and Use
  - Fouls and Body Contact
  - Fair-Mindedness
  - Positive Attitude and Self-Control
  - Communication
- [ ] Optional comments per category
- [ ] Team Spirit average (across tournament)

#### Spirit Leaderboards
- [ ] Tournament Spirit rankings
- [ ] Season Spirit scores
- [ ] Most Spirited Team award tracking

### Game Library

#### Game Management
- [ ] View all past games
- [ ] Filter by team, date, opponent, tournament
- [ ] Search games
- [ ] Archive old games
- [ ] Delete games

#### Sync & Backup
- [ ] Automatic cloud sync (Supabase)
- [ ] Manual backup/restore
- [ ] Conflict resolution (offline edits)
- [ ] Export all data

---

## Phase 3: Tournament Management

**Status**: Planned

**Goal**: Full tournament director tools and live spectator experience.

### Tournament Creation

#### Tournament Setup
- [ ] Create tournament (name, dates, location)
- [ ] Set tournament type (club, college, hat, etc.)
- [ ] Choose format (pool play, bracket, swiss)
- [ ] Define divisions
- [ ] Set field count and locations
- [ ] Configure game length and caps

#### Team Registration
- [ ] Team registration portal
- [ ] Roster submission
- [ ] Payment integration (Stripe)
- [ ] Registration approval workflow
- [ ] Waitlist management

### Schedule Builder

#### Pool Play
- [ ] Automatic pool generation
- [ ] Round-robin scheduling
- [ ] Constraint satisfaction (field conflicts, rest time)
- [ ] Manual schedule adjustments
- [ ] Print/export schedules

#### Bracket Generation
- [ ] Automatic bracket creation from pool results
- [ ] Manual seeding adjustments
- [ ] Single or double elimination
- [ ] Consolation brackets
- [ ] Championship bracket

#### Swiss Format
- [ ] Round-based pairings
- [ ] Record-based matching
- [ ] Strength of schedule calculations

### Live Scoring Integration

#### Score Entry
- [ ] TD can enter scores from sideline
- [ ] Players can report scores (verified by TD)
- [ ] Automatic bracket advancement
- [ ] Real-time schedule updates

#### Automatic Tiebreakers
- [ ] Head-to-head comparison
- [ ] Point differential (with caps)
- [ ] Goals allowed
- [ ] Coin flip (manual)

### Tournament Director Dashboard

#### Overview
- [ ] Current game status (all fields)
- [ ] Upcoming games
- [ ] Delayed games
- [ ] Field assignments
- [ ] Schedule adherence metrics

#### Controls
- [ ] Start/stop games
- [ ] Reassign fields
- [ ] Adjust schedule
- [ ] Manage timeouts/delays
- [ ] Weather delays
- [ ] Emergency announcements

#### Reports
- [ ] Live standings
- [ ] Spirit scores
- [ ] Injury reports
- [ ] Export tournament data

### Spectator Experience

#### Live Field View
- [ ] ESPN-style field visualization
- [ ] Real-time score updates
- [ ] Play-by-play updates
- [ ] Pull tracking display
- [ ] Possession indicator

#### Tournament Brackets
- [ ] Live bracket updates
- [ ] Clickable games for details
- [ ] Predicted advancement
- [ ] Historical bracket data

#### Team/Player Profiles
- [ ] Public team pages
- [ ] Player stats during tournament
- [ ] Head-to-head records
- [ ] MVP tracking

#### Notifications
- [ ] Game start alerts
- [ ] Score updates
- [ ] Bracket advancement
- [ ] Favorites tracking (follow specific teams)

### Social Features

#### Live Feed
- [ ] Tournament activity feed
- [ ] Photo sharing
- [ ] Game highlights
- [ ] Comments and reactions

#### Media Integration
- [ ] Video streaming links
- [ ] Photo galleries
- [ ] Highlight clips
- [ ] Post-game interviews

---

## Future Enhancements

These features may be added in later phases or as community requests:

### Analytics & Insights
- [ ] Advanced statistics (SCOBEL, o-d%, etc.)
- [ ] Predictive models (win probability)
- [ ] Performance trends over time
- [ ] Opponent scouting reports

### Team Collaboration
- [ ] Team chat/messaging
- [ ] Practice planning
- [ ] Play diagramming
- [ ] Film review integration

### Coaching Tools
- [ ] Substitution planning
- [ ] Line optimization
- [ ] Matchup analysis
- [ ] Practice drill library

### Integration & API
- [ ] Public API for stats access
- [ ] Third-party integrations (Ultiworld, USAU)
- [ ] USAU Score Reporter import/export
- [ ] Video platform integration (Ultiworld, YouTube)

### Gamification
- [ ] Achievements and badges
- [ ] Leaderboards (regional, national)
- [ ] Player rankings
- [ ] Fantasy ultimate integration

### Accessibility
- [ ] Voice commands for stat entry
- [ ] High contrast mode (for sunlight)
- [ ] Large text mode
- [ ] Screen reader optimization

### Internationalization
- [ ] Multi-language support
- [ ] Metric/Imperial unit toggle
- [ ] Currency localization
- [ ] Regional rule variations

---

## Feature Requests

Have an idea for Ultimate Hub? We'd love to hear it!

- **GitHub Issues**: [Submit a feature request](https://github.com/CalebTB/Huckr/issues/new?labels=enhancement)
- **Discussions**: [Join the conversation](https://github.com/CalebTB/Huckr/discussions)

## Implementation Status

Check the [project board](https://github.com/CalebTB/Huckr/projects) for current development status and roadmap.

## Next Steps

- Review [Architecture](Architecture) to understand how features are built
- Check [Development Guide](Development-Guide) to contribute
- Read [Ultimate Frisbee Rules](Ultimate-Frisbee-Rules) for sport context
