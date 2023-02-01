## Migration

After seven years, we moved hosting for `library.ucsf.edu`  from Flywheel/WP Engine to Pantheon starting the end of Dec. 2022. The main reason was because [UCSF has an account](https://pantheon.io/plans/agency-preferred-pricing) and many other campus sites are hosted there.

## Overview

Pantheon is structured like this:
- Dev environment
- Test environment
- Live environment

see [code vs content](https://pantheon.io/docs/pantheon-workflow#content)

[Commit Code in Dev](https://pantheon.io/docs/pantheon-workflow#commit-code-in-dev)
- Code is writable in the Dev (or a Multidev) environment, but is locked in Test and Live. After changes are pushed to Dev, the Deploys panel in the Test tab will prompt you to commit the changes to Test

[Combine Code from Dev and Content from Live in Test](https://pantheon.io/docs/pantheon-workflow#combine-code-from-dev-and-content-from-live-in-test)
- When you're ready to test a new set of changes, deploy your code from Dev to Test. At this point, you will be prompted to clone your content down from the Live environment. 

[Deploy Code to Live](https://pantheon.io/docs/pantheon-workflow#deploy-code-to-live).
- Deploying code from Test to Live will immediately update your public website

## Workflow
### WordPress dashboard
- Most day-to-day edits will be done via WordPress login in the Live environment. That includes all news posts, page content edits, etc.
custom CSS changes can be done via the Simple CSS plugin
### Pantheon dashboard
- Code updates must be done in the Dev environment. This includes core, theme, and plugin updates. It does not include CSS changes, code snippets in the Snippets plugin, etc.
#### Autopilot
Autopilot automatically detects and applies CMS updates, including modules, plugins, and themes. Visual regression testing (VRT) checks for errors before deploying to your chosen environment.

### SFTP or Git
