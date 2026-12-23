                          ━━━━━━━━━━━━━━━━━━━
                           ORG AGENDA-NOTIFY
                          ━━━━━━━━━━━━━━━━━━━


Get desktop notifications for Org agenda events.

This package also has the ability to show a persistent notification for
clocking in and out, send a notification for daily events without a
specified time, and repeat notifications for old events which have not
been completed yet.


1 Installation
══════════════

  First, [download the latest release] (`org-agenda-notify-x.y.z.el')

  Then, `M-x package-install-file RET org-agenda-notify-x.y.z.el RET'

  Or add [my package archive] and install with `package-install RET
  org-agenda-notify'.

  Enable it with `M-x org-agenda-notify-mode' or by adding

  ┌────
  │ (org-agenda-notify-mode)
  └────

  To your init file.

  If you are using termux, to allow notification clicks to launch Emacs,
  add `allow-external-apps' to `~/.termux/termux.properties':

  ┌────
  │ allow-external-apps = true
  └────

  (you may have to create the file and/or directory)

  Then install and configure the Termux:API addon package, and install
  termux-api from the pkg manager:

  ┌────
  │ pkg install termux-api
  └────


[download the latest release]
<https://codeberg.org/strawburster/org-agenda-notify/releases/latest>

[my package archive] <https://packages.amypillow.net/>


2 Summary
═════════

  Customize the `org-agenda-notify' group in order to see all available
  options.  By default, you will be notified for all scheduled headings
  (`org-agenda-notify-include-scheduled') and headings with a deadline
  (`org-agenda-notify-include-deadline') within your agenda files.  If a
  heading only includes the date, you will be notified at 09:00 on that
  date (`org-agenda-notify-daily-alert').  If you don't mark a heading
  as done, you will be repeatedly notified every 30 minutes after the
  heading was due (`org-agenda-notify-overdue-alerts').


3 Time & Date Specification
═══════════════════════════

  The time and date can be specified together in either a SCHEDULED or
  DEADLINE cookie:

  ┌────
  │ * Some event
  │   SCHEDULED: <2022-09-08 Thu 15:00>
  │ * Some deadline
  │   DEADLINE: <2022-09-08 Thu 08:30>
  └────

  If a date is given without a time, the alert will be sent according to
  `org-agenda-notify-daily-alert' or `ALERT_TIME' (9am by default). For
  example:

  ┌────
  │ * TODO Something due on Wednesday
  │   DEADLINE: <2022-09-07 Wed>
  └────

  Will be alerted once a day from Sep 7 onward until it is marked
  `DONE'.

  `SCHEDULED' and `DEADLINE' headings can also use the diary format to
  specify which days they should be alerted:

  ┌────
  │ * Diary sexp alert
  │   SCHEDULED: <%%(diary-cyclic 7 9 7 2022)>
  └────

  In this case the heading will be alerted every Wednesday from Sep 7
  onward. Note that overdue alerts cannot occur for diary headings, so
  marking an diary heading as `DONE' will prevent all future alerts.

  The time can also be specified plainly in the heading itself. For
  example:

  ┌────
  │ * TODO Dentist at 3pm with Dr. Gates
  │   SCHEDULED: <2022-09-07 Wed>
  └────

  Will be alerted at 3pm on Sep 7.

  You can turn off plain style time specifications, in which case the
  entry will be treated as a daily alert, by setting
  `org-agenda-search-headline-for-time' to nil.

  Plain style time specifications are useful for diary-style
  headings. For a complete example, consider a workout schedule from
  7:30am-8am everyday consisting of walking on Mondays, Wednesdays, and
  Fridays, stretching on Tuesdays Thursdays and Saturdays, and a core
  workout on Sundays.

  ┌────
  │ * Go for a walk 7:30am-8am
  │   SCHEDULED: <%%(or (diary-cyclic 7 9 5 2022) (diary-cyclic 7 9 7 2022) (diary-cyclic 7 9 9 2022)>
  │ 
  │ * Stretch 7:30am-8am
  │   SCHEDULED: <%%(or (diary-cyclic 7 9 6 2022) (diary-cyclic 7 9 8 2022) (diary-cyclic 7 9 10 2022)>
  │ 
  │ * Core workout 7:30am-8am
  │   SCHEDULED: <%%(diary-cyclic 7 9 4 2022)>
  └────

  Every day you will be alerted at 7:30am (depending on
  `org-agenda-notify-alert-before' or `ALERT_BEFORE') with the type of
  workout to do that day.


4 Options
═════════

4.1 `org-agenda-notify-daemon-idle-time'
────────────────────────────────────────

  Default is `5' (seconds)

  This is the amount of idle time to wait after the start of each minute
  before calculating notifications. If nil, run the alerts immediately
  at the top of each minute without regard for user interruption.


4.2 `org-agenda-notify-persistent-clock'
────────────────────────────────────────

  Default is `nil'

  If non-nil, send a persistent notification when clocking in and remove
  it when clocking out.


4.3 `org-agenda-notify-include-deadline'
────────────────────────────────────────

  Default is `t' (true)

  Whether or not to show alerts for headings that have a deadline.


4.4 `org-agenda-notify-include-scheduled'
─────────────────────────────────────────

  Default is `t' (true)

  Whether or not to show alerts for scheduled headings.


4.5 `org-agenda-notify-alert-title' OR `ALERT_TITLE'
────────────────────────────────────────────────────

  Default is `Agenda'

  The message of each alert will be the title of the heading. The title
  will be this value. Can be set globally with
  `org-agenda-notify-alert-title' and can be overridden for each heading
  like

  ┌────
  │ * Custom title
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_TITLE: My new title
  │   :END:
  └────


4.6 `org-agenda-notify-alert-severity' OR `ALERT_SEVERITY'
──────────────────────────────────────────────────────────

  Default is `nil'

  The severity of each alert. Can be `critical', `normal', or `low'. Can
  be set globally with `org-agenda-notify-alert-severity' and can be
  overridden for each heading like

  ┌────
  │ * Critical alert
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_SEVERITY: critical
  │   :END:
  └────


4.7 `org-agenda-notify-alert-before' OR `ALERT_BEFORE'
──────────────────────────────────────────────────────

  Default is `0' (minutes)

  Number of minutes before a heading is due for which an alert will be
  sent. If this is a list, each element represents an alert which will
  be sent. Can be set globally with `org-agenda-notify-alert-before' and
  can be overridden for each heading like

  ┌────
  │ * Alert 10 and 20 minutes before
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_BEFORE: 10 20
  │   :END:
  │ * Don't alert
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_BEFORE: nil
  │   :END:
  └────


4.8 `org-agenda-notify-alert-timeout' OR `ALERT_TIMEOUT'
────────────────────────────────────────────────────────

  Default is `-1'

  Number of milliseconds that the alerts are visible for. Default `-1'
  lets the notification daemon decide. Can be set globally with
  `org-agenda-notify-alert-timeout' and can be overridden for each
  heading like

  ┌────
  │ * Alert will disappear after 10 seconds
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_TIMEOUT: 10000
  │   :END:
  │ * Alert will not automatically disappear
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_TIMEOUT: 0
  │   :END:
  └────


4.9 `org-agenda-notify-daily-alert' OR `ALERT_TIME'
───────────────────────────────────────────────────

  Default is `9' (am)

  If a heading's DEADLINE or SCHEDULED property does not have a time
  specified, an alert will be sent at this time. Can be set to nil to
  not see alerts for these headings, a single number which will be the
  top of the hour for which the alert will be sent, or a list of two
  numbers which will be the hour and minute, respectively, of when the
  alert will be set.

  Can be set globally with `org-agenda-notify-daily-alert' and can be
  overridden for each heading like

  ┌────
  │ * Don't alert
  │   SCHEDULED: <2021-10-23 Sat>
  │   :PROPERTIES:
  │   :ALERT_TIME: nil
  │   :END:
  │ * Alert at 7:30pm
  │   SCHEDULED: <2021-10-23 Sat>
  │   :PROPERTIES:
  │   :ALERT_TIME: 19 30
  │   :END:
  └────


4.10 `org-agenda-notify-todo-only'
──────────────────────────────────

  Default is `nil'

  Only alert headings which have a todo keyword.


4.11 `org-agenda-notify-exclude-done'
─────────────────────────────────────

  Default is `t' (true)

  Don't alert headings which have a done keyword.


4.12 `org-agenda-notify-overdue-alerts' OR `ALERT_OVERDUE'
──────────────────────────────────────────────────────────

  Default is `30' (minutes)

  (requires that `org-agenda-notify-exclude-done' is non-nil)

  Alert overdue headings at this interval, in minutes. If nil, don't
  alert overdue headings. If it is a list, each element represents an
  alert that many minutes after the heading was due. Can be set globally
  with `org-agenda-notify-overdue-alerts' and can be overridden for each
  heading like

  ┌────
  │ * Alert every five minutes after event
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_OVERDUE: 5
  │   :END:
  │ * Alert 20 and 40 minutes after event
  │   SCHEDULED: <2021-10-23 Sat 08:00>
  │   :PROPERTIES:
  │   :ALERT_OVERDUE: 20 40
  │   :END:
  └────


4.13 `org-agenda-notify-include-tags'
─────────────────────────────────────

  Default is `nil'

  If `org-agenda-notify-todo-only' is non-nil, this is a list of tags to
  include on top of headings which are in a todo state.


4.14 `org-agenda-notify-exclude-tags'
─────────────────────────────────────

  Default is `nil'

  List of tags to exclude from alerts.


4.15 `org-agenda-notify-only-tags'
──────────────────────────────────

  Default is `nil'

  If non-nil, alerts will only be sent for headings with a tag in this
  list.


4.16 `org-agenda-notify-alert-keywords'
───────────────────────────────────────

  Default is `nil'

  If non-nil, alerts will only be sent for headings with an todo keyword
  in this list. For instance, if the value of the variable is
  `'("FUTURE")', the behaviour will be as follows:

  ┌────
  │ * FUTURE Alert will be sent
  │    SCHEDULED: <2021-10-23 Sat 08:00>
  │ * TODO Alert will not be sent
  │    SCHEDULED: <2021-10-23 Sat 08:00>
  └────


4.17 `org-agenda-notify-max-actions'
────────────────────────────────────

  Maximum number of additional actions to display below a notification.

  Each action will be mapped to a Org todo keyword that the headline can
  be changed to.

  The `org-done-keywords' actions are displayed first, followed by any
  other todo keywords as space allows.


4.18 `org-agenda-notify-save-buffer'
────────────────────────────────────

  If non-nil, save any buffers changed by a notification action.


5 As a background process
═════════════════════════

  Look at the [example script] for a demonstration of how to run
  org-agenda-notify in a separate Emacs instance. For example, to run
  your script as a user systemd service, create a service file at
  `~/.config/systemd/user/org-agenda-notify.service':

  ┌────
  │ [Unit]
  │ Description=Org Agenda-Notify
  │ 
  │ [Service]
  │ ExecStart=<abolute path to org-agenda-notify script>
  │ Restart=on-failure
  │ 
  │ [Install]
  │ WantedBy=default.target
  └────

  Launch this service with the commands:

  ┌────
  │ systemctl --user enable org-agenda-notify
  │ systemctl --user start org-agenda-notify
  └────


[example script] <file:org-agenda-notify-script>


6 License
═════════

  GPLv3


7 Development
═════════════

7.1 Setup
─────────

  Install [eldev]


[eldev] <https://github.com/doublep/eldev#installation>


7.2 Commands:
─────────────

7.2.1 `eldev lint'
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Lint the `org-agenda-notify.el' file


7.2.2 `eldev compile'
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Test whether ELC has any complaints


7.2.3 `eldev test'
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Run all tests in `tests' folder


7.2.4 `eldev package'
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Creates a dist folder with `org-agenda-notify-<version>.el'


7.2.5 `eldev release'
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Release the next version of this package.

  Should be run from the main branch.

  This command prompts for the next version to be released and asks for
  release notes. It will update all package headers and the NEWS file
  with the newest version and release notes. It will create a commit
  with the new changes and an annotated tag.

  Push the new changes with `git push && git push --tags'. This will
  create a new release on codeberg.
