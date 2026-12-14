# Replies it could send on its own

Before an owner lets a Dozal send safe replies by itself, `get-dozal-auto-send-preview` shows, from that Dozal's own approval history, how many past replies would have gone out alone and which would still have waited for a person. It groups them by kind of reply and by how much the owner lets it send, with real examples of each. It only reads; nothing changes.

```sh
dozaldevs get-dozal-auto-send-preview "$DOZAL" --days 30
```

Only the owner turns sending on, from the Dozal's page.
