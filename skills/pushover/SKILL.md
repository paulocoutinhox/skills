---
name: pushover
description: Send push notifications to a phone, tablet, watch or desktop through the Pushover API, right away, at an exact date and time, or on a recurring schedule. Use when the user asks to be notified, reminded, alerted or paged, wants a message when a task ends or fails, wants daily, weekly or monthly messages, needs an alert that repeats until it is confirmed, or wants to list, change or cancel scheduled messages.
license: MIT
---

# Pushover

Send the right message, to the right devices, at the agreed moment, and prove what happened. Pushover delivers messages but does not schedule them, because the API has no field for a future send. Every "tomorrow at 9:00" or "every Monday" needs a scheduler that runs at that time and calls the API.

## What the user can ask

These are examples, not a limit. Any request that means "tell me on my phone" fits.

| Request | What to do |
| --- | --- |
| "Send me: the package arrived" | Send now |
| "Remind me in 20 minutes to turn off the oven" | One-time schedule, with the exact time computed from the current clock |
| "On December 24 at 9:00, remind me to call Ana" | One-time schedule with date, year and time zone |
| "Every weekday at 8:30, remind me of the stand-up" | Recurring schedule, Monday to Friday |
| "Every 2 hours between 9:00 and 18:00, drink water" | Recurring schedule with a time window |
| "On the last day of each month, send the invoice reminder" | Recurring schedule with a date check |
| "Remind me every day until January 10" | Recurring schedule that removes itself after the last day |
| "Tell me when the build ends, and if it failed" | Run the task, then send the real result |
| "Warn me only if the site goes down" | Recurring check that sends when the state changes |
| "Wake me up, repeat until I confirm" | Emergency priority, then read the receipt |
| "Send it without sound" | Low priority |
| "Send this photo", "Send the link" | Attachment, or a link with a title |
| "Send it only to my iPad", "Send it to the family" | A device name, or a group key |
| "What is scheduled?", "Change it to 10:00", "Cancel it" | List, replace or remove the schedule |

[Requests by type](references/requests.md) has the fields, a sample message and the traps of each one.

## Find the keys

| Variable | What it is |
| --- | --- |
| `PUSHOVER_USER_KEY` | Who receives the message: the user key, or a group key |
| `PUSHOVER_API_TOKEN` | Who sends it: the token of an application in the user's Pushover account |

Look first in the environment, then in the shell profile, such as `~/.zshrc`, `~/.bashrc` or the user environment variables on Windows. Load the profile in the same command that sends, because an agent's shell can be older than the last edit of the profile. Check that the values exist without showing them:

```bash
source ~/.zshrc >/dev/null 2>&1; for name in PUSHOVER_USER_KEY PUSHOVER_API_TOKEN; do [ -n "$(printenv $name)" ] && echo "$name is set" || echo "$name is missing"; done
```

The API refuses a message that has only the user key. When the application token is missing, the user creates one for free at `https://pushover.net/apps/build` and adds it to the profile as `PUSHOVER_API_TOKEN`. Until then, prepare the text and the schedule, name the missing variable and say that nothing was sent.

Both values are private. Never ask for them in the chat, and keep them out of messages, logs, repositories and schedule files.

## Agree on the message

Use what the request already says, choose defaults for the rest, and ask only when a wrong guess would send the wrong thing, at the wrong time or to the wrong person.

| Decision | Default | Ask when |
| --- | --- | --- |
| Text | The user's own words, short, in the user's language | The content is missing |
| Recipient | The user, on every active device | Another person is named and there is no key for them |
| Moment | Now, when no time is given | The time has two readings, such as "Friday" said on a Friday |
| Time zone | The zone of the machine | The user is traveling or names another place |
| End of a repetition | No end | The subject clearly ends, such as a medicine course |
| Priority | Normal | The user seems to need a repeating alert but did not say so |
| Sound | The user's own choice in the app, so leave the field out | Never |

A clear request to notify the user is enough permission to send to the user's own devices. Get a clear yes before sending to other people and before a schedule that sends more often than every 15 minutes. Do not send an extra test message unless the user asked for one, because it rings a real phone.

Write for a lock screen. Put the subject in the title and the fact in the first words: "Backup failed: disk full on nas01", not "There was a problem". Write a natural message that never mentions agents or tools. Leave out passwords, codes and private details, because anyone nearby can read a lock screen.

## Send now

The keys go through standard input, so they never show in the process list. Text uses `--form-string`, because `--form` reads a value that starts with `@` or `<` as a file name.

```bash
source ~/.zshrc >/dev/null 2>&1
printf 'form-string = "token=%s"\nform-string = "user=%s"\n' "$PUSHOVER_API_TOKEN" "$PUSHOVER_USER_KEY" | curl --silent --show-error --max-time 30 --config - --form-string "title=Package" --form-string "message=The package arrived at the front desk." --write-out '\nHTTP %{http_code}\n' https://api.pushover.net/1/messages.json
```

Add only the fields that the request needs, such as `--form-string "priority=1"`. For a line break, put a real line break inside the quotes. [The API reference](references/api.md) has every field, limit, priority and sound.

| Answer | Meaning | Next step |
| --- | --- | --- |
| HTTP 200 with `"status":1` | Accepted and queued | Report it with the `request` ID |
| HTTP 429 | The monthly quota is used up | Report the reset date. Do not retry |
| Any other HTTP 4xx | The input is wrong, and `errors` says why | Fix the cause. The same request fails every time |
| HTTP 5xx or no connection | A temporary problem | Wait at least 5 seconds and try again, three times at most |
| Timeout after sending | Unknown, because the message may be queued | Say so before a second send that could repeat it |

Accepted means queued, not read. Only an emergency message has a receipt that shows who confirmed it.

## Schedule for later or repeat

1. **Read the clock** with `date '+%Y-%m-%d %H:%M %Z %z'`. Turn "tomorrow" or "in 40 minutes" into a full date, time and zone.
2. **Choose the scheduler** with the table below.
3. **List what exists,** so that a change replaces a schedule and does not add a second one.
4. **Create it** under a clear name, such as `local.pushover.stand-up`, with no key inside.
5. **Read it back** from the scheduler and compare it with the agreed time. This sends nothing.
6. **Confirm** the text, the first run with date and zone, the repetition, the end and the limit of the scheduler.

| Scheduler | Closed session | Computer off | Best for |
| --- | --- | --- | --- |
| The operating system: launchd, systemd or Task Scheduler | Works | Does not send | The default for a fixed text, one time or recurring |
| Scheduled tasks of the agent client, in the open session | Stops | Does not send | A reminder during the current work session |
| A cloud task of the agent client, or a server the user already has | Works | Works | Messages that must not depend on the computer |

Tell the user the limit, such as "The Mac must be on. If it is asleep at 9:00, the message goes out when it wakes." For an alarm that matters, such as a medicine or a flight, offer the option that does not depend on the computer.

[Scheduling](references/scheduling.md) has the steps for each system, time zones, end dates and rules such as "every two weeks". On a Mac, copy [the launchd template](assets/scheduled-message.plist).

## List, change and cancel

- **List:** Read the real scheduler and show the name, text, next run, repetition and end.
- **Change:** Remove the old schedule, create the new one under the same name and read it back.
- **Cancel:** Remove only the schedule that was named, then list again to prove that it is gone.
- **Stop an emergency that is ringing:** Cancel its receipt. Removing the schedule does not stop it.

An accepted message cannot be edited or called back. Send a correction.

## Worked example

On Wednesday, December 23, 2026, in São Paulo, the user writes: "Every Friday at 17:00 remind me to send the timesheet, until the end of January."

1. The first run is Friday, December 25, which is Christmas Day. The last Friday of January is the 29th.
2. The text is fixed and the computer is a Mac, so launchd fits, with weekday 5, hour 17, minute 0 and January 29 as the last day.
3. The agent creates `local.pushover.timesheet`, reads it back and sends nothing now.
4. It confirms: "Every Friday at 17:00 (São Paulo), from December 25 to January 29: 'Send this week's timesheet before you leave.' The Mac must be on. The first one falls on Christmas Day, so tell me if you want to skip it."

With no `PUSHOVER_API_TOKEN`, the agent stops before step 3, names the variable and says that no reminder is active yet.

## Mistakes to avoid

| Mistake | Fix |
| --- | --- |
| Using `timestamp` to send later | It changes only the time shown. The message goes out at once |
| A background `sleep` as a reminder | It dies with the session. Use a scheduler |
| High priority for routine reminders | It ignores quiet hours. Use normal priority |
| Emergency priority "to make sure" | It rings again and again. Use it only when the user must confirm |
| A check that sends on every run | Save the last state and send only when it changes |
| Saying "delivered" after HTTP 200 | Say "sent". Only a receipt proves that someone confirmed it |

## Resources

| Read | When |
| --- | --- |
| [Requests by type](references/requests.md) | Turning a request into fields, a schedule and a good message |
| [API reference](references/api.md) | Fields, limits, priorities, sounds, images, receipts, groups, quota, or a phone that stays silent |
| [Scheduling](references/scheduling.md) | Any message that is not sent now, and any list, change or cancellation |
| [The launchd template](assets/scheduled-message.plist) | Creating a schedule on a Mac |
| [Sources](references/sources.md) | Where each rule comes from |

## Done means

- The message was accepted, with its `request` ID, or the schedule was read back with the agreed next run.
- The user knows the text, the time and zone, the repetition, the end and what would stop it from arriving.
- No key appeared in a file, a log or the conversation.
- Anything not done is stated plainly. A prepared message is never reported as sent.

See the [license](LICENSE.md).
