# GitHub accounts

An organization can link several GitHub accounts. `list-github-repos` names each one under `accounts`. `disconnect-github-account --installation-id "$ID"` unlinks only that one; `disconnect-github` unlinks them all.

GitHub's "link an installation that already exists" is a person's job (`403 PERSON_ONLY`).
