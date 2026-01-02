# Welcome to Ultimate Hub (Huckr) Wiki

**Ultimate Hub** is the all-in-one platform for ultimate frisbee tournament management and live game tracking, built with Flutter and Supabase.

## What is Ultimate Hub?

Ultimate Hub fills the gap left by abandoned apps (UltiAnalytics removed from Google Play March 2024), clunky governing body software (USA Ultimate Score Reporter), and persistent spreadsheet workflows. We're building the platform ultimate frisbee deserves.

**Target Market**: 63,000+ USA Ultimate members, 3+ million casual players, highly educated demographic (90% attended university), spending ~$1,000 annually on the sport.

## Quick Links

### For Developers
- [Getting Started](Getting-Started) - Install and run the app
- [Architecture](Architecture) - Understand the codebase structure
- [Development Guide](Development-Guide) - Daily workflow and conventions
- [Contributing](Contributing) - How to contribute to the project

### For Players & TDs
- [Ultimate Frisbee Rules](Ultimate-Frisbee-Rules) - Sport-specific knowledge
- [Features](Features) - What Ultimate Hub can do
- [Design System](Design-System) - Golden Hour theme and UI principles

### Technical Documentation
- [Database Schema](Database-Schema) - Supabase structure and relationships
- [Testing Strategy](Testing-Strategy) - Quality assurance approach

## Technology Stack

- **Frontend**: Flutter (cross-platform mobile)
- **Backend**: Supabase (PostgreSQL + Realtime + Auth + Storage)
- **State Management**: Riverpod 2.0 with code generation
- **Local Storage**: Hive (offline-first critical for field use)
- **Code Generation**: Freezed, json_serializable, riverpod_generator, hive_generator

## Development Phases

### Phase 1: Live Game Tracking (Current)
Single-user stat tracking that works offline with offline-first design.

### Phase 2: Team & Player Management
Authentication, rosters, player profiles, Spirit of the Game scoring.

### Phase 3: Tournament Management
Tournament Director dashboard, schedule builder, live spectator experience.

## Project Status

This is an active development project. Check the [Features](Features) page for current progress and roadmap.

## Contributing

We welcome contributions! See our [Contributing Guide](Contributing) for details on our development process and how to submit pull requests.

## License

[Add license information]

## Contact

[Add contact/community links]

