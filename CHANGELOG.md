# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

---

## [1.11.0] - 2026-11-30

### Added

- Add character limit in text mode (32 chars)

### Changed

- Rewrite resizing algorithm

### Fixed

- Prevent keyboard shortcuts from bubbling up

### Security

- Update npm package versions

## [1.10.4] - 2026-09-06

### Fixed

- Participant numbers updated when mode is off

## [1.10.3] - 2026-09-06

### Fixed

- Yet more badge size scaling

### Security

- Update npm package versions

## [1.10.2] - 2026-08-28

### Fixed

- Even more improved badge size scaling

## [1.10.1] - 2026-08-22

### Fixed

- Improved badge size scaling

## [1.10.0] - 2026-08-16

### Added

- Add feature to copy responses to clipboard

### Security

- Update npm package versions

## [1.9.1] - 2026-06-01

### Fixed

- Trim whitespace and turn off autocapitalisation on homepage input
- Adjust viewport height when showing virtual keyboard on mobile

## [1.9.0] - 2026-05-08

### Added

- Add ability to show dummy responses, for demo purposes
- Implement "close room" (not currently usable from frontend)

### Security

- Enforce owner check for certain actions
- Pre-read HTML files on startup, to avoid disk access for each request
- Pin CI dependencies
- Update npm package versions

## [1.8.0] - 2026-04-23

### Changed

- Change logo and styling to use new Chalmers' colours
- Add logo to teacher page as home link

## [1.7.5] - 2026-04-20

### Fixed

- Bug when hitting enter on homepage

### Security

- Pin Docker base images with SHA
- Disallow period in room name

## [1.7.4] - 2026-04-13

### Changed

- Use winston for logging

### Security

- Handle URI errors by sending 400 response
- Generate cryptographically-secure room secrets
- Improve room name validation
- npm audit fix

## [1.7.3] - 2026-02-23

### Changed

- Only show alerts when using keyboard shortcuts
- Tweaks to transition animations

## [1.7.2] - 2026-02-19

### Added

- Add alert messages for UI controls

## [1.7.1] - 2026-02-12

### Added

- Validate room names

### Security

- npm audit fix

## [1.7.0] - 2025-12-08

### Added

- Add auto-hide feature
- Add shortcut meta+enter to create room

### Changed

- Always unpause when setting mode
- Error messages do not float over content
- Move display buttons to separate menu

## [1.6.0] - 2025-10-25

### Added

- Add light theme
- Add multiple choice modes with 2-5 options

## [1.5.3] - 2025-10-10

### Fixed

- z-index of messages

## [1.5.2] - 2025-09-27

### Added

- Add participant count to QR view
- Indicate keyboard shortcuts with underline, in button titles

### Fixed

- Clearing of buttons in mobile browsers

## [1.5.1] - 2025-09-10

### Added

- Add quick start guide

## [1.5.0] - 2025-09-10

### Changed

- Rooms are now only created via the `/create` paths; `/:room` will only join existing rooms

## [1.4.2] - 2025-09-09

### Added

- Add privacy policy

### Changed

- Make server log messages consistent

## [1.4.1] - 2025-08-30

### Added

- Optionally show response counts & percentages

### Changed

- Do no autocapitalize text responses
- Hiding responses still shows boxes, with ellipsis

### Fixed

- Improve responsiveness of navbar
- Automatically unpick on clear/mode change
- Avoid messages overlapping QR code/URL
- Recompute badge sizes on window resize

## [1.4.0] - 2025-06-17

### Added

- Play notification sound when picked
- Add number mode

### Changed

- Show icon instead of "waiting"
- Vary background opacity by hashing response

### Fixed

- Collapse menu buttons more aggressively
- Unpick on clear

## [1.3.0] - 2025-05-14

### Added

- Zen mode to completely hide controls in teacher view

### Changed

- Move link to usage guide

## [1.2.2] - 2025-05-13

### Changed

- Minor UI adjustments

## [1.2.1] - 2025-05-09

### Changed

- Change keyboard shortcuts
- Animate changes in response size

## [1.2.0] - 2025-05-08

### Added

- Pick function
- Keyboard shortcuts

### Fixed

- Redraw QR code and responses on window resize

## [1.1.0] - 2025-04-24

### Added

- Off mode
- Icons in teacher view
- Pause/resume function
- Normalise whitespace in responses

### Changed

- Folder structure in client
- Use Alpine store instead of data (teacher view)

### Removed

- Small QR code

### Fixed

- Show/hide button
- Rendering bug

## [1.0.0] - 2025-04-11

Initial release & world premiere at Chalmers FP talk!

- Backend server with Express and Socket.IO.
- Client-side Alpine.js state management for teacher and student views.
- Endpoints:
  - `/new` for generating room names.
  - `/join/:room` for joining existing room.
  - `/:room` for creating named room.
- Free-text and yes/no/maybe modes.
- Hide and clear buttons in teacher view.
- QR code generation for student view URLs.
- Backend testsuite and client simulation script.
