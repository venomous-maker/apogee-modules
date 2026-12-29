# Changelog

Every release of apogee-modules, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

Needs grav 1.24.0 or later.

- Written-out lists: `d.unit("leads", "Leads", "view", "create")`,
  `d.permissions("leads", "view leads")`, `d.role("sales", "leads.*")` and
  `anyOf("a", "b")`. Arrays still work; `make:module` writes the new form.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.1 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own, and with 1.15.0 a dependency's
  named import (grav-cache's `RateLimiter`) outranked the tests' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-config 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-console 0.2.5, apogee-package 0.1.3.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-console, apogee-package.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-console, apogee-package.

## 0.2.0 (2026-11-26)

- Permission units: `d.unit(key, label, actions)` declares `<unit>.<action>`
  permissions (`invoices.refund`), kept in order with labels for a role editor's
  grid (`units`, `findUnit`, `PermissionUnit.toMap()`).
- Role assignments take wildcards (`"leads.*"`, `"*.view"`, `"*"`);
  `expand(names)` resolves them to the declared permissions.
- `module:make` writes a unit with view, create, update and delete.

## 0.1.0 (2026-11-26)

- An app split into modules, like nwidart/laravel-modules: `modules/<Name>/`
  with a `module.json` manifest (description, priority, requires) and one class
  extending `ApogeeModule` (defaults, register, boot, API and web routes,
  migrations, seeders, commands).
- `modules_statuses.json` switches modules on and off without a rebuild; a
  module whose requirement is off is off too. Boot order follows `requires`,
  then `priority`, then the name.
- `ModuleDeclarations`: permissions (by group, with role assignments), menu
  items, setting definitions (masked, public, select options), and named lists
  of anything else, from the enabled modules only.
- `ModulesPackage` connects itself to an apogee-framework app; commands
  `module:list`, `module:enable`, `module:disable`, `module:make` (writes the
  folder and keeps `modules/all.grav` importing every module),
  `module:permissions`.

### Dependencies

- Uses apogee-config 0.2.0, apogee-http 0.3.0, apogee-routing 0.3.0, apogee-console 0.2.2, apogee-package 0.1.0 (from their GitHub tags).
