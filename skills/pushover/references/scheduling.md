# Scheduling

Pushover sends at once, so a scheduler makes the call at the agreed time. Use one schedule per message, under a clear name such as `local.pushover.timesheet`.

## Dates and time zones

- Read the machine's clock and zone before computing any date. On macOS, `date -v+20M '+%Y-%m-%d %H:%M %Z'` adds 20 minutes. On Linux, use `date -d '+20 minutes' '+%Y-%m-%d %H:%M %Z'`.
- The schedulers below use the machine's zone. When the user names another place, convert the time and state both.
- A computer that travels changes its zone, and the message moves with it. Say so when the user is about to travel.
- Avoid times between 1:00 and 3:00 in places with daylight saving time, because that hour can be skipped or repeated twice a year.

## macOS with launchd

Use launchd, not cron. When the Mac is asleep at the agreed time, launchd runs the job on wake, and cron skips it. A Mac that is off, or with no one logged in, sends nothing.

1. Copy [the template](../assets/scheduled-message.plist) to `~/Library/LaunchAgents/local.pushover.<name>.plist`.
2. Replace `replace-name` everywhere and `replace-user` in the log path. Write the title and the text, with `&amp;`, `&lt;` and `&gt;` for `&`, `<` and `>`.
3. Set `FIRST_DAY` and `LAST_DAY`. A one-time message has the same date in both. A message with no end uses `9999-12-31`.
4. Set the trigger with the table below, and remove the keys that it does not name.
5. Check the file, load it and read it back:

```bash
name=timesheet
plutil -lint ~/Library/LaunchAgents/local.pushover.$name.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.pushover.$name.plist
launchctl print gui/$(id -u)/local.pushover.$name
```

| Repetition | `StartCalendarInterval` |
| --- | --- |
| Once, on December 24 at 9:00 | `Month` 12, `Day` 24, `Hour` 9, `Minute` 0 |
| Every day at 7:00 | `Hour` 7, `Minute` 0 |
| Every Friday at 17:00 | `Weekday` 5, `Hour` 17, `Minute` 0 |
| Monday to Friday at 8:30 | A list of five entries, with `Weekday` 1 to 5 |
| 9:00, 11:00 and 13:00 each day | A list of three entries |
| Day 5 of each month at 10:00 | `Day` 5, `Hour` 10, `Minute` 0 |

Always write `Minute`, because a missing key means "every one". Sunday is 0 or 7.

The template loads the keys from `~/.zshrc`, sends, writes the answer to `~/Library/Logs`, and removes itself after the last day. A failed send keeps the job and its log. When a one-time job wakes up after its last day, it removes itself without sending, so read the log before you say that a past message went out.

| Action | Command |
| --- | --- |
| List | `launchctl list \| grep local.pushover`, then read each file in `~/Library/LaunchAgents` |
| Cancel | `launchctl bootout gui/$(id -u)/local.pushover.<name>`, then delete that one file |
| Change | Cancel, edit the file and load it again |
| Pause and resume | `launchctl bootout` without deleting the file, then `launchctl bootstrap`. A paused file loads again at the next login |

## Linux with systemd

Put the keys in `~/.config/pushover/env`, with one `NAME=value` per line and permission 600. Many `~/.bashrc` files stop early in a session that is not interactive, so a job cannot count on them.

The file `~/.config/systemd/user/pushover-timesheet.service`:

```ini
[Service]
Type=oneshot
EnvironmentFile=%h/.config/pushover/env
ExecStart=/usr/bin/curl --silent --show-error --fail-with-body --max-time 30 --retry 3 --retry-delay 10 --variable %%PUSHOVER_API_TOKEN --variable %%PUSHOVER_USER_KEY --expand-form-string "token={{PUSHOVER_API_TOKEN}}" --expand-form-string "user={{PUSHOVER_USER_KEY}}" --form-string "title=Timesheet" --form-string "message=Send this week's timesheet before you leave." https://api.pushover.net/1/messages.json
```

The file `~/.config/systemd/user/pushover-timesheet.timer`:

```ini
[Timer]
OnCalendar=Fri *-*-* 17:00:00 America/Sao_Paulo
AccuracySec=1s
Persistent=true

[Install]
WantedBy=timers.target
```

The `--variable` option needs curl 8.3 or newer. In a unit file, write `%%` for a percent sign and `$$` for a dollar sign.

Check the rule with `systemd-analyze calendar "Fri *-*-* 17:00:00"`, then run `systemctl --user daemon-reload` and `systemctl --user enable --now pushover-timesheet.timer`. List with `systemctl --user list-timers`, and read the answers with `journalctl --user -u pushover-timesheet`. Cancel with `systemctl --user disable --now pushover-timesheet.timer`, then delete the two files.

A one-time message uses a full date, such as `OnCalendar=2026-12-24 09:00:00`. The `Persistent=true` line sends a missed message after the machine starts. The user's timers stop at logout unless `loginctl enable-linger` is on, which is a system setting to agree on first.

A server that has only cron works for a machine that is always on. Load the keys from the private file, and write `\%` for each percent sign, because cron treats `%` as a line break.

## Windows with Task Scheduler

The keys are user environment variables, which a task of the same user can read.

```powershell
$send = '$body = @{ token = $env:PUSHOVER_API_TOKEN; user = $env:PUSHOVER_USER_KEY; title = "Timesheet"; message = "Send the timesheet before you leave." }; Invoke-RestMethod -Method Post -Uri https://api.pushover.net/1/messages.json -Body $body'
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($send))
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -EncodedCommand $encoded"
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Friday -At "17:00"
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable
Register-ScheduledTask -TaskName "Pushover timesheet" -Action $action -Trigger $trigger -Settings $settings
```

Use `-Once -At "2026-12-24 09:00"` for one time and `-Daily -At "07:00"` for every day. Set an end with `$trigger.EndBoundary = "2027-01-29T23:59:59"` before registering. The `-StartWhenAvailable` setting sends a missed message when the computer is back. Read it back with `Get-ScheduledTaskInfo -TaskName "Pushover timesheet"`, and cancel with `Unregister-ScheduledTask`.

## The agent client's own schedules

Use these when the agent must write the text at that time, such as a summary of the day. Give the task a complete prompt: what to read, how to write the message, the title, the priority, what to do when a source fails, and to send once with this skill.

In Claude Code:

| Kind | Limits that matter |
| --- | --- |
| Task in the open session | Runs only while the session is open and idle. A recurring task ends 30 days after it is created. A one-time task set for minute 00 or 30 can run up to 90 seconds early, and a recurring one can run up to 30 minutes late |
| Desktop scheduled task | Runs on the user's computer, which must be on |
| Cloud scheduled task | Runs with the computer off, at most once per hour. A plain cron expression is in UTC. Its environment must allow `api.pushover.net` and hold both keys as secrets |

For an exact minute, use the scheduler of the operating system. For another client, read its own documentation for the same four points: open session, computer on, shortest interval and time zone. The user decides whether to store the keys in a cloud service.

## Rules that a trigger cannot express

Use a wider trigger, and let the command stop on the wrong days. Put the check before the send.

| Rule | Trigger | Check on macOS |
| --- | --- | --- |
| Last day of the month | Days 28, 29, 30 and 31 | `[[ $(date -v+1d +%d) == 01 ]] \|\| exit 0` |
| First Monday of the month | Every Monday | `(( $(date +%-d) <= 7 )) \|\| exit 0` |
| Every two weeks | Every week on that day | `(( ($(date -j -f '%F %T' "$(date +%F) 12:00:00" +%s) - $(date -j -f '%F %T' "$FIRST_DAY 12:00:00" +%s) + 43200) / 86400 % 14 == 0 )) \|\| exit 0` |
| Skip some dates | The normal trigger | `[[ " 2026-12-25 2027-01-01 " == *" $today "* ]] && exit 0` |

In the template, place the check inside the block that sends, just before `source`. Choose a `LAST_DAY` on which the message really goes out, so that the job reaches the step that removes it. On Linux, use `date -d` for the same dates.

## Before you confirm

- The scheduler shows the job, and its next run matches the agreed date, hour and zone.
- The keys load in the job's environment, checked without showing them and without sending.
- No older schedule sends the same message.
- The user knows whether the computer must be on, and how to cancel.
