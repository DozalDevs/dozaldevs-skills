# Copying a Dozal's code

`dozaldevs code clone <dozal|app|site> <id> [dir]` copies a Dozal's toolbox, an app or a website to this computer with plain `git`. Needs **Admin**. It calls `create-code-access` for a one-hour credential, waits while the code is checked for secrets, clones, and points the copy at `dozaldevs code credential` so every later `git` command gets a fresh credential on its own.

```sh
dozaldevs code clone dozal "$DOZAL"
dozaldevs create-code-access --data target_kind=dozal --data target_id="$DOZAL"   # the raw call: clone_url, username, token, expires_at
```

Push a change only to a branch named `proposals/<short-name>`; live branches refuse pushes. A `409 CODE_SCAN_PENDING` means the secret check is still running (try again in a minute); `423 CODE_HAS_SECRETS` means it found something that looks like a key, and the owner has to clear it first.

## How a change goes live

- **A Dozal's toolbox**: by itself, as soon as every check passes, also when the person who pushed it isn't the owner. Nobody has to say yes, so push only what may be used right away. A bad change can be undone in DozalDevs.
- **An app or a website**: only after the owner approves it in DozalDevs. A key can't approve.

## Following your suggestion

DozalDevs lists each push to a `proposals/<short-name>` branch. Give it a title and summary in plain words, then watch its checks:

```sh
dozaldevs list-code-proposals --archetype_id "$DOZAL"       # newest first: id, branch, title, status
dozaldevs update-code-proposal "$PROPOSAL" --data title="Reply in the guest's language" --data summary="..."
dozaldevs get-code-proposal "$PROPOSAL"                      # status and each check's result
```

| `status` | A Dozal's toolbox | An app or a website |
| --- | --- | --- |
| `checking` | The checks are running. | The same. |
| `failed` | A check found a problem: push a fix to the same branch. | The same. |
| `ready` | Every check passed: it goes live by itself in a moment, whoever pushed it. If it is still `ready` later, the owner can approve it. | Every check passed: it waits for the owner. |
| `applied` | It is live. | It is live. |
