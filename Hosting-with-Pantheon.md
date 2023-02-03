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

## Workflow methods
### WordPress dashboard
- Most day-to-day edits will be done via WordPress login in the Live environment. That includes all news posts, page content edits, etc.
Custom CSS changes can be done here via the Simple CSS plugin.
### Pantheon dashboard
- Code updates must be done in the Dev environment. This includes core, theme, and plugin updates. It does not include CSS changes, code snippets in the Snippets plugin, etc.
#### Autopilot
Autopilot automatically detects and applies CMS updates, including modules, plugins, and themes. Visual regression testing (VRT) checks for errors before deploying to your chosen environment.

### SFTP or Git
- changes can also be done via Git, but switch back to SFTP to do app updates

### Multidev
- how should this be used?

## Updating core and plugins manually
- WordPress core: Pantheon Dev tab for `There are no updates
This site is running the latest version of WordPress. When updates are available, they will appear here.`
- Plugins: Pantheon dashboard for ucsf-library > Dev tab > Site Admin to get to WP dashboard and check updates. Once some are updated, return to Pantheon dashboard and write a good commit comment with list of plugins
```
Plugin maintenance:
- Delete WP Migrate Lite
- Delete Yoast Test Helper
- Update Yoast SEO
- Update Auto Image Attributes From Filename With Bulk Updater
- Update Disable Comments
- Update Relevanssi
```
- Go to Test tab and deploy what you just pushed including the same commit message. Do any testing before deploying on Live.
- Go to Live tab and deploy what you just pushed, and it will push only the code to the live site. Same commit message.

## Using Autopilot
TBD

## Key Pantheon support documentation
- [Using WordPress with Pantheon](https://pantheon.io/docs/develop-wordpress)
- [Use the Pantheon WebOps Workflow](https://pantheon.io/docs/pantheon-workflow#commit-code-in-dev)
- [Install Plugins](https://pantheon.io/docs/guides/wordpress-git/plugins/)
- [Develop](https://pantheon.io/docs/develop)
- [Keep Your Sites Up-To-Date Automatically](https://dashboard.pantheon.io/workspace/12cdc6fd-bdc3-4708-b1f5-e74725902744/autopilot/splash)

