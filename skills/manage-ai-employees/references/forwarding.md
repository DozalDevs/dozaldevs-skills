# Email forwarding

When the business email can't be connected as an app (iCloud, Yahoo, a work mail server), forwarding
is the backup. `set-email-forwarding` gives the organization its private forwarding address and picks
the Dozal that answers mail sent to it; `get-email-forwarding` shows the address and that Dozal.

```sh
dozaldevs get-email-forwarding
dozaldevs set-email-forwarding --data archetype_id="$DOZAL"
```

The person then sets their own email to forward there. Gmail and Outlook send a confirmation email
first; it shows up as a notification with its link or code, and the Dozal doesn't answer it.
