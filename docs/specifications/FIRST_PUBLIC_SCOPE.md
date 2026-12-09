# CardSpoke First Public Scope

## Purpose

This document defines the intended scope for CardSpoke's first public version.

CardSpoke is a local-first notebook app for desktop and mobile. The public repository should focus on the core CardSpoke experience on desktop and mobile, which are equal priorities, with the web app kept as a supported secondary platform. It should not currently carry roadmap, code, tests, or documentation for unrelated spin-offs, OS-specific products, or alternate apps built on CardSpoke as a base.

## Product Definition

CardSpoke is a private, local-first notebook where every note is a card, organized in flexible card trees.

It should help users:

- Capture ideas and notes as cards
- Nest cards into parent/child structures
- Link related cards together
- Find information through search, tags, bookmarks, backlinks, and recent cards
- Keep control of their data through local storage and export/import
- Extend the app through optional plugins without bloating the default experience

## Platform Priority

1. **Desktop** (Windows, macOS, Linux) and **mobile** (iOS, Android), equally
2. **Web app**: supported, and the zero-install way to try CardSpoke and the main development surface, but secondary

CardSpoke is meant to be lightweight and customizable on every platform. The web app came first only because it was the easiest place to develop; it is not being abandoned. Desktop and mobile run the same core app and are not separate product lines in this repository.

When a decision trades one platform against another, desktop and mobile win. Features must still work in the web app unless they depend on something only a native shell can provide (such as a chosen data folder or folder-based sync), and docs must say so when they don't.

The [Desktop & Mobile Plan](./DESKTOP_MOBILE_PLAN.md) describes the work that follows from this priority: Tauri shells, device-to-device sync, theme tokens, platform-neutral plugin UI and a minified bundle.

## Included in the First Public Version

### Core App

- Card CRUD
- Parent/child hierarchy
- Card duplication
- Bookmarks
- Recent cards
- Card links with `[[Card Title]]`
- Backlinks
- Related cards
- Tags and tag management
- Search and advanced search
- Rich text / Markdown-style editing
- Grid, list, and compact views
- Dark/light theme
- High contrast mode
- Typography presets
- Keyboard shortcuts
- Undo/redo
- Trash recovery

### Data Ownership

- Local-first storage
- JSON export/import
- TXT import/export
- Markdown export
- CSV export
- No required account
- No required server
- No telemetry by default
- No hosted sync in the public preview (sync between a user's own devices without a server is planned; see the Desktop & Mobile Plan)

### Plugin System

- Plugin Manager
- Theme, Feature, and App plugin layers
- Permission prompts
- Risk assessment
- Safe Mode
- Plugin lifecycle: install, enable, suspend, delete
- Sample plugins
- Plugin developer documentation

### Release Hygiene

- Clear README
- Feature catalog aligned with the current app
- Release checklist
- Known limitations
- Security and privacy docs
- Tests for core app and plugin behavior

## Explicitly Out of Scope

The first public version does not include:

- OS-specific shells
- OS-native information suite work
- Alternate app modes such as Notes, Projects, Decks, Contacts, Plant Pal, or Repository
- Typed-card platform/domain systems
- Runtime profiles such as `full`, `lite`, or `os`
- A standalone core-only build target
- Cloud storage drivers such as Google Drive, OneDrive, or WebDAV
- Hosted sync
- Real-time collaboration
- Full PowerPoint replacement features
- PPTX import/export
- Full contacts sync
- Full project manager UI
- Full Plant Pal tracking UI
- Full reminder/notification engine

These may become future projects or separate repositories, but they should not shape the first public CardSpoke app release.

## Future-Version Parking Lot

The following are valid ideas, but they should be tracked outside the first public scope:

- Cloud/off-device storage
- Device-to-device sync without a server (planned in the Desktop & Mobile Plan)
- Desktop-specific polish
- Mobile-specific security hardening
- Advanced plugin marketplace/gallery workflows
- Optional encrypted exports
- Larger data integrity tools
- More sophisticated onboarding

## Release Rule

A public release should not advertise a capability unless it is implemented, tested, documented, and visible in the main CardSpoke app.
