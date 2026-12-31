moodle-local_maintenance_livecheck
==================================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-18 - Bugfix: Support live check time slots which span midnight (i.e. where the end time is earlier than the start time). Up to now, the live check was silently never performed with such a configuration. Such a time slot belongs to the weekday on which it starts.
* 2026-11-18 - Bugfix: Evaluate the configured live check weekdays and the live check time slot in the server timezone as documented, instead of in the timezone of the current user.
* 2026-11-18 - Bugfix: Ship the strings of the maintenance announcement with the page instead of fetching them with a separate request after page load. Up to now, the maintenance announcement was shown as empty box if the CLI maintenance mode was started before this request had been answered.
* 2026-11-17 - Bugfix: Detect an active CLI maintenance mode on sites which are served over HTTP/2 or HTTP/3 as well. Up to now, the maintenance announcement was not shown or not updated there if the CLI maintenance mode was enabled immediately, because these protocol versions do not transmit the HTTP reason phrase which the live check relied on.
* 2026-11-17 - Bugfix: The live check polling does not keep the user's session alive anymore. Up to now, the user's session did not time out as long as a Moodle page with a running live check was open in the browser, regardless of the configured session timeout.
* 2026-11-17 - Improvement: Fall back to the default back off time if the back off setting is not set yet, instead of triggering a PHP warning.

### v5.3-r2

* 2026-10-30 - Improvement: Insert the live check JavaScript code with Moodle core's before_footer_html_generation output hook instead of abusing the *_extend_navigation() callback, so the maintenance announcement is also shown on pages which do not build the navigation, like the login page.
* 2026-10-30 - Improvement: Do not run the live check a second time within an iframe if the parent Moodle page already runs it.
* 2026-10-30 - Tests: Add Behat scenarios which verify that the maintenance announcement is shown on the login page and on pages with a popup layout.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r2

* 2026-10-19 - Bugfix: The maintenance announcement box kept the alert-danger class when the countdown went back above 30 seconds, resolves #8.

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r2

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r2

* 2025-05-11 - Improvement: Adopt upstream change of the maintenance banner appearance from Moodle core in MDL-81655, resolves #5

### v4.5-r1

* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - Slightly adapt the look of the banner to Moodle 4.0.
* 2022-07-12 - $.now() is deprecated, replace with Date.now()
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r5

* 2022-07-30 - Make codechecker happy again

### v3.11-r4

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r3

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r2

* 2021-10-27 - Adapt the maintenance window to the look & feel of Moodle core again

### v3.11-r1

* 2021-10-26 - Prepare compatibility for Moodle 3.11
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-07-16 - Prepare compatibility for Moodle 3.9.

### v3.8-r1

* 2020-02-14 - Prepare compatibility for Moodle 3.8.

### v3.7-r1

* 2019-07-02 - Added automated behat tests.
* 2019-07-01 - Prepare compatibility for Moodle 3.7.

### v3.6-r1

* 2019-01-21 - Check compatibility for Moodle 3.6, no functionality change.
* 2018-12-05 - Changed travis.yml due to upstream changes.

### v3.5-r1

* 2018-05-29 - Check compatibility for Moodle 3.5, no functionality change.

### v3.4-r2

* 2018-05-16 - Implement Privacy API.

### v3.4-r1

* 2017-12-21 - Check compatibility for Moodle 3.4, no functionality change.
* 2017-12-05 - Added Workaround to travis.yml for fixing Behat tests with TravisCI.

### v3.3-r1

* 2017-11-24 - Check compatibility for Moodle 3.3, no functionality change.
* 2017-11-08 - Updated travis.yml to use newer node version for fixing TravisCI error.

### v3.2-r6

* 2017-05-29 - Add Travis CI support

### v3.2-r5

* 2017-05-19 - Bugfix: Plugin didn't work for Moodle installed in subdirectories - Credits to David Mudrák

### v3.2-r4

* 2017-05-16 - Handle cached answers of the AJAX request and try to prevent caching
* 2017-05-16 - Restructure init function in JS
* 2017-05-15 - Some very minor code improvements

### v3.2-r3

* 2017-05-05 - Improve README.md

### v3.2-r2

* 2017-04-25 - Some improvements from the Moodle plugin repo prechecker results

### v3.2-r1

* 2017-04-25 - Initial version
