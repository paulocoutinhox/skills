# Requests by type

Each row gives the fields to add to the basic call in the entrypoint. A field that is not listed stays out, so the user's own settings apply. The examples show the pattern, and the user's words always win.

## One message now

| Request | Fields | Sample |
| --- | --- | --- |
| A note or a list | `title`, `message` | "Shopping" · "Milk, bread and coffee", with one item per line |
| A link | `url`, `url_title` | "Contract ready" · "Read it before the 15:00 call." |
| A call button | `url=tel:+5511999990000`, `url_title=Call the clinic` | "Clinic" · "Confirm tomorrow's appointment." |
| An image | `attachment` | "Front door" · "Someone rang the bell at 14:02." |
| Formatted text | `html=1` | "Report" · `<b>Sales:</b> 128 orders` |
| Aligned numbers or a log | `monospace=1` | The last lines of the log |
| Silent | `priority=-1` | It appears without sound or vibration |
| Only in the app | `priority=-2` | No notification at all |
| Important, even in quiet hours | `priority=1` | "Flight changed" · "Gate 12, boarding at 18:40." |
| Until it is confirmed | `priority=2`, `retry`, `expire` | "Take the medicine" · "Confirm after you take it." |
| Useful for a short time | `ttl` in seconds | "Delivery" · "The driver is 10 minutes away.", with `ttl=3600` |

Escape `&`, `<` and `>` in text that comes from another source when `html=1` is on.

## One message later

| Request | How to read it |
| --- | --- |
| "In 20 minutes", "in 2 hours" | Add to the current clock and confirm the exact minute |
| "Tomorrow at 9:00" | The next calendar day in the user's zone |
| "On the 24th at 9:00" | The next 24th that is still ahead, with month and year in the confirmation |
| "Tonight", "in the morning" | Ask for the hour, or propose one, such as 20:00 or 8:00 |
| "Friday", said on a Friday | Ask whether it is today or next week |
| "One hour before the meeting at 15:00" | Compute 14:00 and say both times |
| "The day before the trip and again 3 hours before" | Two one-time schedules with two texts |
| A time that has passed | Say so and ask for the next one. Never send it at once instead |

## Repeating messages

| Request | Rule |
| --- | --- |
| "Every day at 7:00" | One time each day |
| "Every weekday", "every Monday and Thursday" | One trigger for each weekday. Holidays count as normal days unless the user gives the dates to skip |
| "Three times a day" | Ask for the three times, or propose 8:00, 14:00 and 20:00 |
| "Every 2 hours from 9:00 to 18:00" | Fixed hours: 9, 11, 13, 15 and 17 |
| "Every 2 weeks" | A weekly trigger that counts weeks from the first date |
| "The first Monday of the month" | Every Monday, sent only when the day is 1 to 7 |
| "The last day of the month" | Days 28 to 31, sent only when tomorrow is day 1 |
| "On the 31st of each month" | Ask what to do in shorter months |
| "Every year on March 3" | Month and day. The year may appear in the text |
| "For 10 days", "until January 10" | Count the last day and say whether it is included |
| "10 days left, 9 days left" | The text is computed from the final date on each run |
| "Every minute" | Warn about the noise and the quota, and ask for a clear yes |

A medicine reminder repeats only what the user wrote. Never choose or change a dose or an interval. Use emergency priority when the user wants to confirm each one, and set the end of the treatment.

## When a task ends

Run the task, keep its real result, then send. Load the profile before the task, so that a missing key shows up at the start.

```bash
source ~/.zshrc >/dev/null 2>&1; started=$SECONDS; make build; code=$?; [ $code -eq 0 ] && title="Build passed" || title="Build failed"; message="Exit code $code after $(((SECONDS - started) / 60)) minutes."
```

Then send `$title` and `$message` with the basic call. The user can also ask for only failures, only when it takes more than 10 minutes, or each stage of a long job. Send one message per stage that matters, not one per step. When the agent itself does the work, it sends at the end of that work, and also when it stops because it needs the user, if the user asked to be told.

## Watch something and warn

Agree on five things: what to read, the limit, how often, when to warn again, and whether to tell when it is back to normal.

| Request | Condition | Message |
| --- | --- | --- |
| "Tell me if the site goes down" | Two failed checks in a row | "Site down" · "example.com answered 503 at 10:42." |
| "Tell me when the disk is almost full" | Used space goes above the limit | "Disk 91% full" · "nas01 has 38 GB left." |
| "Tell me when the price drops below 500" | The value crosses the limit | "Price: 479" · "It was 529 yesterday." |
| "Tell me when the file arrives" | The file exists and its size has stopped changing | "File received" · "report.csv, 2.4 MB." |
| "Tell me if the backup did not run" | No new success by the agreed hour | "No backup today" · "The last one ended yesterday at 02:14." |

Save the last state in a file and send only when it changes. Keep "could not check" apart from "it is down". A check on the computer cannot warn that the computer itself is off, so that needs another machine.

A watch needs a small program. Write it only when the user asks for it, in Python run with uv, with the keys read from the environment.

## Summaries and texts written at that moment

"Every morning send me the weather and my agenda" needs fresh content on each run. A fixed schedule cannot write it. Use a scheduled task of the agent client, or a program that reads the sources. Keep the message under 1,024 characters, put the most important fact first and link to the rest. When a source fails, send what is known and name what is missing.

## Other people

- One person: send with that person's own user key, after the user confirms the recipient.
- Several people: use a group key as the user key. Each member counts as one message of the quota.
- One alert that anyone can take: an emergency to a group. The first person who confirms it stops it for everyone.
- Someone without Pushover: they need the app, an account and to share their key. An e-mail address or a phone number is not enough.
