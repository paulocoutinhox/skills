# API reference

The base address is `https://api.pushover.net/1/`. Messages use `POST`, over HTTPS, with form fields or JSON.

## Message fields

Send to `messages.json`.

| Field | Rule |
| --- | --- |
| `token` | Required. The application token, 30 letters and digits |
| `user` | Required. A user key or a group key, 30 letters and digits, or up to 50 user keys separated by commas without spaces |
| `message` | Required. Up to 1,024 characters |
| `title` | Up to 250 characters. Without it, the name of the application shows |
| `device` | One device name, or several separated by commas. An unknown or disabled name sends to every device |
| `priority` | From -2 to 2. The default is 0 |
| `retry`, `expire` | Required with priority 2, in seconds. `retry` is at least 30 and `expire` at most 10,800 |
| `sound` | A sound name. Leave it out to use the user's choice |
| `url`, `url_title` | Up to 512 and 100 characters |
| `ttl` | Seconds until the message is deleted from the devices. Ignored with priority 2 |
| `timestamp` | Unix time to show on the message. It does not delay the send |
| `html`, `monospace` | Set one of them to 1, never both |
| `attachment` | One image, up to 5,242,880 bytes |
| `tags` | With priority 2, labels separated by commas that can cancel the alert later |
| `callback` | With priority 2, a public address that Pushover calls when the alert is confirmed |

Split a longer text into numbered messages, or send a summary with a link. Never cut it silently.

HTML accepts `<b>`, `<i>`, `<u>`, `<font color="#0000ff">` and `<a href="...">`. The notification itself shows plain text, and the format appears inside the app.

Send an image as a file, because the API does not fetch an image from an address:

```bash
--form "attachment=@/full/path/photo.jpg;type=image/jpeg"
```

## Priorities

| Value | Name | What happens |
| --- | --- | --- |
| -2 | Lowest | No notification. On iOS only the badge number changes |
| -1 | Low | A notification without sound or vibration |
| 0 | Normal | Sound and vibration, but silent during the user's quiet hours |
| 1 | High | Always with sound, even in quiet hours, and shown in red |
| 2 | Emergency | Like high, and repeated until someone confirms it or it expires |

Quiet hours belong to the Pushover app. The Do Not Disturb or Focus mode of the phone is separate, and the user allows Pushover there.

An emergency repeats every `retry` seconds until `expire`, with at most 50 repeats. With `retry=60` and `expire=1800` it rings every minute for 30 minutes. With `retry=30` it ends after 25 minutes, whatever `expire` says.

## Sounds

- **Short:** `pushover`, `bike`, `bugle`, `cashregister`, `classical`, `cosmic`, `falling`, `gamelan`, `incoming`, `intermission`, `magic`, `mechanical`, `pianobar`, `siren`, `spacealarm`, `tugboat`.
- **Long:** `alien`, `climb`, `persistent`, `echo`, `updown`.
- **Without tone:** `vibrate` and `none`.

The user can upload custom sounds on the Pushover site. The address `sounds.json?token=...` lists every sound that the application can use.

## Confirm and cancel an emergency

The answer to a priority 2 message has a `receipt`. Keep it with the message, because it works for one week.

| Action | Call |
| --- | --- |
| Read the state | `GET receipts/<receipt>.json?token=...`, at most once every 5 seconds |
| Stop the repeats | `POST receipts/<receipt>/cancel.json` with `token` |
| Stop every alert with a tag | `POST receipts/cancel_by_tag/<tag>.json` with `token` |

In the state, `acknowledged` is 1 after someone confirms, with `acknowledged_at` and `acknowledged_by_device`. When `expired` is 1 and `acknowledged` is 0, nobody confirmed, and the user should hear that.

## Other calls

| Action | Call |
| --- | --- |
| Check a key without sending | `POST users/validate.json` with `token`, `user` and an optional `device`. The answer lists the device names |
| Read the quota | `GET apps/limits.json?token=...`, which returns `limit`, `remaining` and `reset` |
| List groups | `GET groups.json?token=...` |
| See who is in a group | `GET groups/<group>.json?token=...` |
| Create a group | `POST groups.json` with `token` and `name` |
| Add or remove a person | `POST groups/<group>/add_user.json` or `remove_user.json` with `token` and `user` |
| Update the Apple Watch data | `POST glances.json` with `token`, `user` and at least one of `title`, `text`, `subtext`, `count` or `percent` |

For a `GET`, keep the token out of the process list too:

```bash
source ~/.zshrc >/dev/null 2>&1; printf 'data-urlencode = "token=%s"\n' "$PUSHOVER_API_TOKEN" | curl --silent --show-error --get --config - https://api.pushover.net/1/apps/limits.json
```

The group calls need a token from the account that owns the group. Changing who is in a group is a change to other people's alerts, so do it only on request.

The watch data makes no sound and can take 10 minutes to appear. Wait at least 20 minutes between updates, because the watch accepts about 50 a day.

## Limits

- An account sends 10,000 messages a month for free, shared by all its applications. A team sends 25,000.
- One message to one person counts as one, whatever the number of devices.
- The count returns to zero on the first day of the month, at midnight US Central Time.
- Use at most 2 connections at the same time. Send many messages one after the other.
- Receiving is free for 30 days, then needs a one-time license for each platform.

## Private content

Pushover can read a normal message on its servers until it is delivered. For private content, prefer a message that says where to look. The iOS and Android apps also accept end-to-end encryption, with `encrypted=1` and fields encrypted with a 256-bit key that the user stores in the app. Follow the scheme on the API page exactly, and only when the user asks for it.

## The message was accepted but the phone stayed silent

1. Open the Pushover app. If the message is there, sending works and the problem is in the phone.
2. Compare the priority with the quiet hours, and check Do Not Disturb, Focus and the notification settings of the app.
3. Use the validation call to see whether the device is active and its name is right.
4. Check whether the 30-day trial ended without a license.
5. On Android, turn off battery optimization for Pushover. With an Apple Watch, the alert can go only to the watch.

The same message twice in the app means two sends, so look for two schedules. The same alert ringing again is an emergency that nobody confirmed.
