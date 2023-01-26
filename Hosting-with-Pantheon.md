## Migration

After seven years, we moved hosting for `library.ucsf.edu`  from Flywheel/WP Engine to Pantheon starting the end of Dec. 2022. The main reason was because [UCSF has an account](https://pantheon.io/plans/agency-preferred-pricing) and many other campus sites are hosted there.

## Overview

Pantheon is structured like this:
- Dev environment
- Test environment
- Live environment

see [code vs content](https://pantheon.io/docs/pantheon-workflow#content)

## Workflow

- Most day-to-day edits will be done via WordPress login in the Live environment. That includes all news posts, page content edits, etc.
- Code updates must be done in the Dev environment. This includes core, theme, and plugin updates. It does **not** include CSS changes, code snippets in the Snippets plugin, etc.