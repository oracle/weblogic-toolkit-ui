---
title: "Release Notes"
weight: 77
pre: "<b> </b>"
---

### Changes in Release 2.0.5
- [Major New Features](#major-new-features)
- [Other Changes](#other-changes)
- [Bugs Fixes](#bug-fixes)
- [Known Issues](#known-issues)

#### Major New Features
None

#### Other Changes
- #504 - Added Model Editor support for the `FeatureCompatibility` and `BatchConfig` MBeans.
- #505 - Added Model Editor support for WebLogic Server 26.1.
- #512 - Added context menus to the Archive Editor.

#### Bug Fixes
- #506 - Upgraded to Electron 45.1.0 to mitigate Node.js CVEs.
- #507 - Fixed a bug that suppressed WKT tool installation failures.
- #508 - Fixed an issue with `ForeignServer` file chooser tests mishandling Windows paths.
- #509 - Fixed an issue in the Preferences dialog that was preventing the use of copy, paste, undo, and redo.
- #510 - Added GitHub token-based authentication when installing WKT tools to work around GitHub rate limits.

#### Known Issues
- When using an RPM or DEB installation, the Auto Update dialog appears but the `Update Now` and `Update On Exit` buttons
  do not work unless the user has handled the authentication problem. For example, starting the application using 
  `sudo wktui --no-sandbox` or using an authentication agent like `polkit` allows the updates to function properly.
