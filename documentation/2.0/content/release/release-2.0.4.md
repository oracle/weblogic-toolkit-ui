---
title: "Release 2.0.4"
weight: 78
pre: "<b> </b>"
---

### Changes in Release 2.0.4
- [Major New Features](#major-new-features)
- [Other Changes](#other-changes)
- [Bugs Fixes](#bug-fixes)
- [Known Issues](#known-issues)

#### Major New Features
None

#### Other Changes
None

#### Bug Fixes
- #503 - Fixed issue with Traefik ingress controller installation due to helm chart structure change.

#### Known Issues
- When using an RPM or DEB installation, the Auto Update dialog appears but the `Update Now` and `Update On Exit` buttons
  do not work unless the user has handled the authentication problem. For example, starting the application using 
  `sudo wktui --no-sandbox` or using an authentication agent like `polkit` allows the updates to function properly.
