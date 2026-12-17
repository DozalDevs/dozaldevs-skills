# Schedule estimates and Slack tag starts

> Reference for the `manage-ai-employees` skill. Load `operate-ai-employees` first.

## What a schedule costs

`get-dozal-schedule` also answers `schedule_estimate`: runs a day and what that costs a day and a month (30 days), from the employee's own recent runs. Tell the human in plain words ("about 6 runs a day, around $1.20 a day, around $36 a month"). To compare schedules before choosing one, `estimate-dozal-schedules` prices each candidate without saving anything.

## A schedule above 24 runs a day

A schedule that runs more than once an hour (over 24 runs a day) needs the human's yes. If the change comes back `422` `FREQUENT_SCHEDULE_NEEDS_CONFIRM`, show them the `schedule_estimate` it carries, and only when they agree send the same change again with `--data confirm_frequent_schedule:=true`. Never add it up front. A change that leaves the schedule alone, like a rename, is never asked.

## Starting from a Slack tag

An employee can also start when someone tags the Slack app in a channel. Turn it on by setting `trigger_sources` with `slack_mention.channel_id`, and off by saving `trigger_sources` again without that key (calls in `../../operate-ai-employees/references/customer-api.md`). Read the answer's `warnings`: if the app isn't in the channel, the human has to add it (`/invite @<the app>` for a private one) before anything starts. Anyone in that channel can start it, so name the channel: a tag there works like starting it from the dashboard, and the Dozal's own approval setting decides what waits for the owner. A channel shared with another company (Slack Connect) is the exception: until the owner accepts it (`slack_mention.outside_ok: true`, set from the Dozal's page, never by you on their behalf), what the Dozal would do outside its own thread waits for the owner's OK. `slack_mention.public_ok` records that the owner accepted a public channel and changes nothing else. Changing the channel clears both.
