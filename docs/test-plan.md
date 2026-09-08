# Test plan

## Preparation

- Restore the official core files before installing this version.
- Update the plugin and purge all caches.
- Run cron at least once to confirm that the scheduled task is registered.
- Enable debugging messages in a development environment.

## Compatibility matrix

- Moodle 5.0.0 with PHP 8.2 and MySQL 8.4.
- The current Moodle 5.0 stable branch with PHP 8.4 and MariaDB 10.11.
- Moodle 5.1 and 5.2 in the combinations maintained by GitHub Actions.
- The complete basic scenario on Moodle 5.0 remains recommended, but was not
  executed for version 1.1.0 because no Moodle 5.0 environment was available.
  Compatibility was validated by the automated matrix.

## Basic scenario

1. Create course X with a question bank, categories, subcategories, and questions.
2. Create quizzes with fixed and random questions.
3. Import all content from X to Y in copy mode.
4. Confirm that the question banks appear in Y.
5. Edit questions in X and verify that Y does not change.
6. Edit questions in Y and verify that X does not change.
7. Delete X and confirm that Y remains functional.

## Required cases

- A bank with questions not used by any quiz.
- Multiple versions of the same bank entry.
- Questions with images and embedded files.
- Empty and deeply nested categories.
- Random questions with category and tag filters.
- More than one `qbank` in the same course.
- Import into an empty course and into a course that already has content.
- Two simultaneous imports executed by different users.
- An attempt to uncheck a `qbank` in copy mode.
- Reuse mode with and without the corresponding capability.

## Question types

Test all question types installed at the institution. At minimum:

- multiple choice;
- true/false;
- short answer;
- numerical;
- matching;
- essay;
- calculated and simple calculated;
- drag and drop;
- embedded answers;
- additional third-party types.

## Technical verification

After the import, query `question_references` and `question_set_references` to
confirm that the contexts used by the imported modules do not point to entries
or categories in the source course.

Also confirm that the corresponding operation in
`local_courseqbankcopy_ops` finished with status `complete`.
