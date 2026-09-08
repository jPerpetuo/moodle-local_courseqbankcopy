# Frontend decision: early loading

## Situation

The **Copy question banks to this course** option must appear with the initial
import settings instead of appearing after the form has already been rendered.
The plugin must also remain compatible with Moodle 5.1.1 and 5.2.1.

## Considered alternatives

### ESM module in `amd/src`

This is the recommended pattern for new JavaScript compatible with Moodle 5.1.
The source file uses ESM syntax, is compiled to AMD by Grunt, and is normally
started by `$PAGE->requires->js_call_amd()`.

In Moodle 5.1.1, the RequireJS loader and calls registered by `js_call_amd()`
are emitted in the footer. When the module starts executing, the form has
already been rendered. This brings back the visual shift observed before early
loading was implemented.

### Standard module with a hidden form

The settings could be hidden until the module finishes loading. This avoids the
checkbox shifting, but delays the display of the entire form and worsens the
user experience.

### Manual module loading in the header

Manually moving RequireJS earlier, loading source files directly, or duplicating
the core module configuration would create a dependency on Moodle internals.
This alternative would have a higher incompatibility risk than the current
small script.

## Decision

Keep `js/import_options_early.js` as a small, independent script loaded in the
header only on `/backup/import.php`.

This is a deliberate exception to the modular pattern, justified by the
following controls:

- the script is included only on the native import page;
- it does not depend on jQuery, YUI, RequireJS, or third-party libraries;
- it uses stable browser APIs and Moodle's native visual classes;
- it receives text and permission data prepared by the backend;
- the backend keeps copy mode as the default even without JavaScript;
- the Behat test covers native import on versions 5.1.1 and 5.2.1.

## When to reassess

The conversion should be reconsidered when one of these conditions occurs:

1. the plugin no longer supports Moodle 5.1;
2. Moodle provides a public API for starting a module in the header;
3. the native import form provides a dedicated server-side hook for adding the
   field;
4. a change in the native flow makes early loading unnecessary.

Until then, converting only to satisfy the ESM structure would introduce a
visual regression without an equivalent functional benefit.
