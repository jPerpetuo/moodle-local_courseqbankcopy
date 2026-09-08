# Contributing

Thank you for helping improve Question Bank Copy for Course Import.

## Before opening a change

- Check the existing issues and documentation first.
- Keep the change focused and avoid unrelated formatting changes.
- Do not modify Moodle core files. The plugin must use Moodle extension points
  and public APIs.
- Do not include production data, course exports, database dumps, credentials,
  or local deployment archives.

## Code and documentation

- Follow the Moodle coding style and PHP compatibility of the supported Moodle
  versions.
- Keep public documentation and code comments in English.
- Keep the Brazilian Portuguese language pack under `lang/pt_br` when updating
  translated strings.
- Update `CHANGES.md` when a user-visible change is included.

## Validation

Before opening a pull request, run the checks that apply to the change:

- PHP lint and Moodle coding-style checks;
- PHPUnit tests for changed logic;
- Behat scenarios for import-flow changes;
- documentation and `git diff --check` validation.

GitHub Actions runs the repository's Moodle Plugin CI matrix. A green pipeline
does not replace acceptance testing on a representative Moodle site when the
change affects backup, restore, permissions, database behavior, or performance.

## Pull requests

Describe the problem, the proposed change, the affected Moodle versions, and
the validation performed. Include compatibility or migration notes when the
change affects installation or upgrade behavior.
