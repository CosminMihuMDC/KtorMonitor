# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.18.2]
### Added
* Keyboard navigation for the detail screen, hand cursor on clickable elements and tooltip icon buttons.

### Changed
* UI state now persists across configuration changes using `rememberSaveable`.
* Android modules now compile against SDK 37.2 (`compileSdk` minor version).
* Updated dependencies:
  * Compose Multiplatform 1.13.0
  * Compose Material3 1.13.0
  * Ktor 3.6.2
  * OkHttp 5.5.1
  * kotlinx-serialization 1.13.0
  * kotlinx-collections-immutable 0.5.2
  * Navigation3 1.2.0
  * KSP 2.3.14
  * Koin plugin 1.2.4
  * AGP 9.5.3
  * Dokka 2.3.1
  * BuildKonfig 0.24.1
* Added Kotlin archives publication format.

### Fixed
* Request capture now works with older Android framework SQLite versions by avoiding UPSERT syntax. [#71](https://github.com/CosminMihuMDC/KtorMonitor/issues/71).

## [1.18.1]
### Added
* MCP companion: support for fallback WebSocket ports.

### Changed
* MCP companion: default WebSocket port is now `2991`.
* MCP API usage refactored from `KtorMonitorMcp` to `KtorMonitor.MCP`.
* Improved MCP setup, configuration and troubleshooting documentation.

## [1.18.0]
### Added
* MCP support: new artifact `ktor-monitor-mcp` (and `-no-op`).

### Fixed
* Recent calls observer now retries after a transient database error and logs it, so notifications and old-call retention keep working for the rest of the session. Fixes for [#68](https://github.com/CosminMihuMDC/KtorMonitor/issues/68).

## [1.17.0] - 2026-10-15
### Added
* WebSocket and SSE stream recording and viewer.
* Markdown share functionality.
* Support for streaming responses and updated HTTP URL handling.

### Changed
* Migrated the database from SQLDelight to Room 3 (KMP), updating related data access methods and removing SQLDelight dependencies.
* Updated Gradle and library versions to the latest stable releases.
* Renamed `ClientSource` to `NetworkClient` and updated all references.
* Added the OkHttp client dependency for JVM and removed the CIO client dependency.
* Updated the web storage layer to use SQLite WASM worker for JS/Wasm targets.

### Fixed
* Fixed SSE monitoring for Ktor, OkHttp, and http4k.
* Improved stream handling for real-time request/response monitoring.

## [1.16.0] - 2026-08-30
### Added
* Bulk Share.

## [1.15.0] - 2026-08-29
### Changed
* Set JVM target and JVM toolchain to 17 for published modules (improves runtime compatibility).

### Added
* Add `llms.txt` and AI skill docs.

## [1.14.4] - 2026-07-15
### Fixed
* Fixes for [#59](https://github.com/CosminMihuMDC/KtorMonitor/issues/59).
* Fixes for [#60](https://github.com/CosminMihuMDC/KtorMonitor/issues/60).

## [1.14.3] - 2026-07-09
### Fixed
* Stability fixes for the 1.14.x line.

## [1.14.2] - 2026-07-09
### Changed
* Remove `material-icons-extended` dependency ([#64](https://github.com/CosminMihuMDC/KtorMonitor/issues/64)).

### Fixed
* Fix StrictMode DiskWriteViolation from response logging ([#63](https://github.com/CosminMihuMDC/KtorMonitor/issues/63)).

## [1.14.1] - 2026-06-13
* Enhance Share as file for gzip body
* Support for Markdown
* Support for YAML
* Copy to clipboard for body

## [1.13.0] - 2026-05-01
* Add Filter By Host, Duration and Content-Type, Method, Status Code and Response Size
* Wrap Code Viewer in a scrollable container
* Support for http4k Filter

## [1.12.0] - 2026-05-01
* Context7 Integration
* UI improvements: client source, viewer enhancements, lines number, display mode buttons
* Support for JavaScript display mode
* Support for Multipart content type
* HexViewer Improvements: show offset, support for more content types, and enhance hex formatting

## [1.11.2] - 2026-04-20
* Add RetentionPeriod and ContentLength for no-op core library

## [1.11.1] - 2026-04-19
* Decode GZIP body

## [1.11.0] - 2026-04-19
* Support for OkHttp
* Replace BackHandler with NavigationEventHandler

## [1.10.3] - 2026-04-11
* Set JVM toolchain language version to 11 for library-no-op

## [1.10.2] - 2026-04-11
* Update Gradle Wrapper to 9.4.1 
* Update AGP to 9.1.1
* Remove iosX64 target
* Set JVM toolchain language version to 11 for library

## [1.10.1] - 2026-03-10
* iOS: Fix Overriding UNUserNotificationCenterDeletage https://github.com/CosminMihuMDC/KtorMonitor/issues/51

## [1.10.0] - 2026-02-01
* Support for WebSocket
* Support for Server-Sent Events

## [1.9.7] - 2026-01-30
* Fix Library File Provider for Android

## [1.9.6] - 2026-01-29
* Remove Core Library Desugaring from requirement
* Create Library File Provider to fix Manifest merger conflict

## [1.9.5] - 2026-01-29
* Support for Android 24+

## [1.9.4] - 2026-01-20
* Strings Enhancements

## [1.9.3] - 2026-01-10
* Fix Web build

## [1.9.2] - 2025-12-31 - CANCELED
* Add JavaScript target

## [1.9.1] - 2025-12-31
* Change secure icon
* Emphasize error in summary 
* Simplify body preview: IMG, CODE, TXT, HEX
* Fix Body content padding

## [1.9.0] - 2025-12-30
* Add new CSS, FORM, XML body visualization
* Fix Navigation on clear calls
* Add SVG support
* Clean up sample calls
* Show only failed calls

## [1.8.3] - 2025-12-29
* Enhance json body visualization

## [1.8.2] - 2025-12-23
* Add new json formatter
* Add headers and body sections

## [1.8.1] - 2025-12-22
* Share as file

## [1.8.0] - 2025-12-22
* Add theme injection for KtorMonitorWindow [desktop].
* Change default theme to monochrome 
* Export to clipboard

## [1.7.5] - 2025-10-09
* Add support for additional XML and JSON content types in CodeFormatter
* Enhance callIdentifier to include UUID and hash for improved uniqueness
* Enhance JSON regex to support decimal and scientific notation

## [1.7.4] - 2025-09-19
* Remove Notification Sound

## [1.7.3] - 2025-05-25
* Update to compose 1.9.0-alpha
* Enable Vertical Drag

## [1.7.2] - 2025-05-25
* Support for text selection 
* Update versions for androidx-lifecycle, compose-adaptive, and compose-multiplatform

## [1.7.1] - 2025-05-20
* Add WebAssembly target

## [1.7.0] - 2025-05-20
* Add WebAssembly target

## [1.6.1] - 2025-04-25
* Make Res public
* Support for Android 16 

## [1.6.0] - 2025-04-07
* Implement Ktor Monitor Logging No-Op Library

## [1.5.0] - 2025-03-02
* Enable gif preview for Android
* Add BackHandler to navigate back
* Enhance ContentType with more media types

## [1.4.0] - 2025-02-27
* Adjust pane expansion anchors and add drag handle interaction.

## [1.3.0] - 2025-02-15
* Support for JavaScript body format

## [1.2.0] - 2025-02-10
* Add iOS Notification Permission Banner

## [1.1.0] - 2025-02-10
* Enable iOS edge to edge
* Add KtorMonitorViewController for iOS

## [1.0.0] - 2025-02-09
* Initial release
* Targets: Android, iOS, Desktop.
