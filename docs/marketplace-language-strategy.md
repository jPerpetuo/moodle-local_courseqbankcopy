# Language packaging strategy

## Current packaging model

The repository retains the Brazilian Portuguese language pack for institutions
that need a local translation. English remains the bundled source language for
the public plugin package.

The official Marketplace ZIP is generated with `git archive`. The repository's
`.gitattributes` excludes `lang/pt_br` from that distributable package, leaving
English as the bundled source language while preserving the translation in
version control.

## Marketplace translation

The plugin is published in the Moodle Marketplace. Brazilian Portuguese
strings may be maintained through AMOS, Moodle's translation platform, when
the translation is accepted into the official language pack.

Until then, institutions may deploy the repository translation separately when
their internal distribution process requires it. The Marketplace package is
still usable without it because English is the supported source language.

The repository translation is excluded from the Marketplace ZIP intentionally;
this keeps the public package aligned with Moodle's normal language-pack
distribution model.
