# Notification prompts

Push messages to your own devices, now or on a schedule. Read [how to use the prompts](../task-prompts.md) before you copy one.

## Send or schedule a message

```text
Use pushover from paulocoutinhox/skills.
Read [SKILLS_ROOT]/pushover/SKILL.md and the references that apply to this task.
Name the path really loaded. If it is missing, say so. Do not use a skill with the same name instead.

Send this message to my phone: [TEXT_OR_WHAT_IT_SHOULD_SAY].
When: [NOW, DATE_AND_TIME, OR_REPETITION_WITH_ITS_END].
Time zone, device, priority, link or image: [DETAILS_OR_DEFAULTS].

Read PUSHOVER_USER_KEY and PUSHOVER_API_TOKEN from the environment or my shell profile, and never show
them. If one is missing, name it and stop before sending. For a schedule, list what already exists,
create it without sending anything now and read it back. Confirm the text, the first run with date and
zone, the repetition, the end, and whether my computer must be on. Report the request ID of a sent
message, and say plainly what was not done.
```

## Review scheduled messages

```text
Use pushover from paulocoutinhox/skills.
Read [SKILLS_ROOT]/pushover/SKILL.md and its scheduling reference.
Name the path really loaded, or say it is missing.

List every Pushover message scheduled on this computer, with its text, next run, repetition and end.
Then make these changes: [CHANGES_OR_NONE].

Read the real scheduler, not only notes. Touch only the schedules I name, keep their names when you
change them, and list again to prove the result. Send nothing and show no key.
```
