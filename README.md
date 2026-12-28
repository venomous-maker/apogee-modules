# apogee-modules

An [Apogee](https://github.com/venomous-maker/apogee-framework) app split into
modules, the way [nwidart/laravel-modules](https://nwidart.com/laravel-modules)
splits a Laravel app. Each module lives in `modules/<Name>/`, describes itself
in `module.json`, and is switched on or off in `modules_statuses.json` with no
rebuild. A module that is off has no routes, migrations, seeders, commands or
declarations.

```
modules/
  all.grav                 imports every module (module:make keeps it)
  Crm/
    module.json            {"name": "Crm", "priority": 10, "requires": ["Core"]}
    module.grav            class CrmModule extends ApogeeModule
    app/  database/  routes/
modules_statuses.json      {"Core": true, "Crm": true, "Reports": false}
```

```typescript
import "std"
import "apogee-framework"
import "apogee-modules"
use apogee.*

class CrmModule extends ApogeeModule {
    constructor() {}
    fn name() -> string { return "Crm" }
    fn apiRoutes(r: Router) {                                     // under /api, the "api" group
        r.get::<LeadController>("/v1/crm/leads", "index").middleware(["auth:sanctum"])
    }
    fn migrations() -> Array<any> { return [new CreateLeadsTable() as any] }
    fn seeders() -> Array<any> { return [new PipelineSeeder() as any] }
    fn declare(d: ModuleDeclarations) {
        d.unit("leads", "Leads", "view", "create", "update", "assign", "convert").group("CRM")   // leads.view, leads.create, …
        d.role("sales", "leads.*", "contacts.view")                 // wildcards: "leads.*", "*.view", "*"
        d.menu(new MenuItem("Leads", "/crm/leads").icon("users").permission("leads.view").group("CRM").order(50))
        d.setting(new SettingDefinition("crm_lead_prefix", "Lead number prefix").under("CRM").defaultTo("LD"))
        d.add("dashboard.widgets", new LeadsByStageWidget())   // any named list the app reads
    }
}
```

Importing the package is enough: `ModulesPackage` (an apogee-package) finds
every class extending `ApogeeModule`, orders them (what a module `requires`
first, then `priority`, then name), and for the enabled ones applies their
defaults, registers and boots them, mounts their routes and adds their
migrations to `migrate`. Seeders are the app's to run:
`.withSeeders(...)` with `Modules.seeders()`.

| Hook | What |
|---|---|
| `defaults()` | settings the app's configuration leaves out |
| `register(app)` / `boot(app)` | bindings, then listeners, schedules, middleware |
| `apiRoutes(r)` / `webRoutes(r)` | routes under `modules.api_prefix` (`api`) / with the `web` group |
| `migrations()` / `seeders()` / `commands()` | grav-orbit and apogee-console objects |
| `declare(d)` | permission units, role assignments, menu items, settings, named lists |

### Permission units

A unit is one thing the app guards and the actions it allows: `d.unit("invoices",
"Invoices", "view", "create", "send", "refund")` declares `invoices.view`,
`invoices.create`, `invoices.send` and `invoices.refund`. `units` keeps them in
order with labels (`PermissionUnit.toMap()`), so a role editor can draw a grid of
units by actions. Role assignments take wildcards, which `expand(names)` turns
into the declared permissions they match. `d.permissions(group, ...names)` still
declares plain names. Each list can be an array too.

`Modules.declarations()` (also bound in the container as `ModuleDeclarations`)
holds what the enabled modules declared: `allPermissions()`,
`units`, `findUnit(key)`, `roleAssignments`, `expand(names)`, `menuFor(can)`, `settings`, `findSetting(key)`,
`categories()`, `items(list)`.

## Commands

| Command | |
|---|---|
| `module:list` | every module, on or off, in boot order |
| `module:enable Crm Sms` / `module:disable Crm` | writes `modules_statuses.json` |
| `module:make Loan --requires=Core` | the folder, `module.json`, stubs, and `modules/all.grav` |
| `module:permissions` | what the enabled modules declare |

Settings: `modules.path` (`modules`), `modules.statuses`
(`modules_statuses.json`), `modules.api_prefix` (`api`); `.env`:
`MODULES_PATH`, `MODULES_STATUSES`, `MODULES_API_PREFIX`.

## License

MIT
