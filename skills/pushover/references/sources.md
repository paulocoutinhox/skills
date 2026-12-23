# Sources

Verified on 2026-12-23.

| Source | What it decides |
| --- | --- |
| [Message API](https://pushover.net/api) | Fields, limits, priorities, sounds, images, encryption, answers, quota, retry rules and key validation. It has no field for a future send |
| [Receipts API](https://pushover.net/api/receipts) | Reading, cancelling and tagging emergency messages |
| [Groups API](https://pushover.net/api/groups) | Groups, their members and which token can manage them |
| [Glances API](https://pushover.net/api/glances) | Apple Watch data and its update limits |
| [Application tokens](https://support.pushover.net/i175-how-to-get-a-pushover-api-or-pushover-application-token) | One token can send to many user keys, and stays private |
| [Message quota](https://support.pushover.net/i12-message-size-and-frequency-limitations) | How messages count toward the monthly quota |
| [Price](https://support.pushover.net/i8-how-much-does-pushover-cost-is-there-a-subscription) | The trial and the one-time license for each platform |
| [Missing notifications](https://support.pushover.net/i15-receiving-pushover-messages-but-no-push-notifications) | The checks for a phone that stays silent |
| The `launchd.plist` manual page of macOS | Calendar triggers, missing keys and what happens after sleep |
| [The systemd.timer manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) | `OnCalendar`, `AccuracySec` and `Persistent` |
| [Register-ScheduledTask](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/register-scheduledtask) | Windows tasks, triggers and settings |
| [curl manual](https://curl.se/docs/manpage.html) | `--form-string`, `--config`, `--variable` and the retry options |
| [Claude Code scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks) and [cloud tasks](https://code.claude.com/docs/en/routines) | Session, desktop and cloud limits, early and late runs, and time zones |

The variable names `PUSHOVER_USER_KEY` and `PUSHOVER_API_TOKEN`, the job names and the 15-minute rule are conventions of this skill. Client limits change often, so read the client's page again before promising an exact minute.
