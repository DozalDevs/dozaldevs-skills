# What each job needs, and where to read it

Generated from the platform's own list of jobs. Do not edit by hand.
Find the job, load the skill, read the section it names. Every command runs as `dozaldevs` followed by the command and its ids.
A command a job does not list yet is still callable: `dozaldevs help` lists them all.

| Job | Skill | Section | Commands |
| --- | --- | --- | --- |
| Hire a Dozal by chatting with the Hiring Dozal | `hire-ai-employee` | SKILL.md, "How the chat works" | `get-hiring-chat` `send-hiring-message` `start-hiring-chat` |
| Change what a Dozal does by chatting in an edit chat | `manage-ai-employees` | SKILL.md, "Pause, reactivate, rename, edit" | `get-open-hiring-change-chat` `start-hiring-chat` |
| Ask the assistant a question | `operate-ai-employees` | SKILL.md, "7. Routing: pick the right job skill" | none yet |
| Change a website by chatting with the assistant | `manage-ai-employees` | references/site-drafts.md, "Live drafts of a website" | none yet |
| Call a command and read one run or the list of Dozals | `operate-ai-employees` | SKILL.md, "3. How to call" | `get-task` `list-dozals` |
| Check which apps are connected after a person approves a connect | `operate-ai-employees` | SKILL.md, "6. What only a person can do" | `list-app-connections` |
| Read or change something in a connected app without a Dozal | `operate-ai-employees` | SKILL.md, "7. Routing: pick the right job skill" | `run-app-action` |
| Read what a photo, PDF, spreadsheet or text file says | `operate-ai-employees` | references/customer-api.md, "Reading a photo or a file" | `get-sent-photo-picture` `get-voice-message` `hand-over-file` `read-file` `view-sent-file` |
| Get a website's saved login from the organization's connected 1Password | `operate-ai-employees` | references/customer-api.md, "Signing in with a login saved in 1Password" | `get-saved-login` |
| Get one field of a saved item (card, note, key) from the organization's connected 1Password | `operate-ai-employees` | references/customer-api.md, "Signing in with a login saved in 1Password" | `get-saved-item-field` |
| Name the 1Password vaults the organization's connection reads (names only, no items) | `operate-ai-employees` | references/customer-api.md, "Signing in with a login saved in 1Password" | `list-saved-login-vaults` |
| Make a picture (a flyer, a post, an illustration) without a Dozal | `operate-ai-employees` | SKILL.md, "3. How to call" | `make-picture` |
| Send DozalDevs feedback about a failed call, with the person's yes | `operate-ai-employees` | references/2026-10-31-2230-feedback.md, "When something goes wrong: send feedback" | `check-feedback-for-dozal` `confirm-feedback-item` `get-feedback-item` `preview-feedback-item` |
| Tell a person which real dashboard page and button to use | `operate-ai-employees` | references/customer-api.md, "Telling a person where to click" | `check-dashboard-steps` `get-dashboard-map` |
| Decide a run that is waiting for an action | `operate-ai-employees` | references/customer-api.md, "Runs take time" | `decide-wait-action` `get-wait` `start-wait-file-upload` |
| Find and call a connected app's actions directly | `operate-ai-employees` | references/customer-api.md, "Using your connected apps directly" | `get-app-action` `list-app-actions` `list-app-calls` `search-actions` |
| List the executions of a run | `operate-ai-employees` | references/customer-api.md, "The run's logs" | `list-executions` |
| Make a chart, diagram or document into a picture, PDF or Word file | `operate-ai-employees` | references/customer-api.md, "Charts, diagrams and documents as pictures and files" | `download-assistant-chat-card` `make-card-file` `report-assistant-chat-card-render-failure` |
| Share a page at a link anyone can open | `operate-ai-employees` | references/customer-api.md, "Sharing a page at a public link" | `get-page` `publish-page` `update-page` |
| Change a Dozal's settings (such as the Slack tag that starts it) | `operate-ai-employees` | references/customer-api.md, "Starting a run from a Slack tag" | `update-dozal` |
| See whether a change to a running Dozal is in use, waits for its safety check or was refused | `operate-ai-employees` | references/customer-api.md, "Saving a change to a running Dozal" | `update-dozal` `list-waiting-dozal-saves` `dismiss-refused-dozal-save` |
| Start a Dozal when someone tags the DozalDevs bot in Discord | `operate-ai-employees` | references/customer-api.md, "Starting a run from a Discord tag" | `connect-discord-server` `get-discord-server` |
| Check the held change, then hire from the chat or throw it away | `hire-ai-employee` | SKILL.md, "Hiring the Dozal" | `discard-hiring-chat` `get-wait-dozal-change` `hire-from-hiring-chat` `submit-wait-decisions` |
| List the abilities a Dozal can have | `hire-ai-employee` | SKILL.md, "What a Dozal can do" | `list-dozal-abilities` |
| Restart a hiring chat that refuses a send | `hire-ai-employee` | SKILL.md, "When a send is refused" | `restart-hiring-chat` |
| Run a Dozal (dry run first) | `run-ai-employee` | SKILL.md, "Check first with a dry run" | `run-dozal` |
| Send news to a run that is still going | `run-ai-employee` | SKILL.md, "Send news to a run that is still going" | `send-task-message` |
| Save, preview and apply an organization's setup | `manage-ai-employees` | SKILL.md, "Saved setups" | `apply-latest-org-snapshot` `apply-org-snapshot` `delete-org-snapshot` `get-org-snapshot` `get-org-snapshot-apply` `list-org-snapshots` `preview-org-snapshot-apply` `save-org-snapshot` |
| Publish the setup folder an organization's Dozals get on their machines | `manage-ai-employees` | SKILL.md, "Setup bundle" | `create-setup-bundle-upload` `publish-setup-bundle` |
| Hand one Dozal's work to another | `manage-ai-employees` | SKILL.md, "Handoffs" | `create-handoff` `delete-handoff` `get-handoff-graph` `list-dozal-handoffs` `update-handoff` |
| Copy a Dozal's code to this computer with git | `manage-ai-employees` | references/copying-code.md, "Copying a Dozal's code" | `create-code-access` |
| Name and follow a change your own AI proposed | `manage-ai-employees` | references/copying-code.md, "Following your suggestion" | `get-code-proposal` `list-code-proposals` `update-code-proposal` |
| Remove a Dozal | `manage-ai-employees` | SKILL.md, "Removing an employee" | `delete-dozal` |
| Read what runs cost and the bill | `manage-ai-employees` | SKILL.md, "Usage and bills" | `get-billing` `get-cost` `get-run-cost` `list-run-costs` `list-job-costs` |
| Read, resume and run a Dozal's schedule | `manage-ai-employees` | SKILL.md, "Schedules" | `estimate-dozal-schedules` `get-dozal-schedule` `list-schedules` `resume-dozal-schedule` `run-schedule-now` |
| Give a Dozal the tools of an app its steps need | `manage-ai-employees` | references/app-access.md, "Giving an employee an app it needs" | `give-dozal-app-access` |
| Connect Slack, GitHub and other apps | `manage-ai-employees` | SKILL.md, "Connections" | `disconnect-github-account` `list-connect-way-needs` `list-integrations` `list-integrations-needing-attention` `start-app-connection` `start-github-install` `start-slack-install` |
| Choose which of several accounts of one app a Dozal uses | `manage-ai-employees` | SKILL.md, "Connections" | `choose-dozal-app-account` `list-dozal-app-accounts` |
| Forward business email to a Dozal when the mailbox can't be connected | `manage-ai-employees` | SKILL.md, "Connections" | `get-email-forwarding` `set-email-forwarding` |
| Look up the person's business on Google to fill in its details | `hire-ai-employee` | SKILL.md, "How the chat works" | `search-google-business` |
| List members and invitations, and revoke an invitation | `manage-ai-employees` | SKILL.md, "Members and invitations" | `list-invitations` `list-members` `revoke-invitation` |
| List the organization's custom roles and the record of role changes | `manage-ai-employees` | references/roles.md, "Custom roles and role changes" | `list-custom-roles` `list-role-changes` |
| List recent runs | `manage-ai-employees` | SKILL.md, "Review recent runs" | `list-tasks` |
| Open, read and close a website's live draft | `manage-ai-employees` | references/site-drafts.md, "Live drafts of a website" | `close-site-draft` `get-site-draft` `list-site-draft-changes` `open-site-draft` `publish-site-draft` `redo-site-draft-change` `undo-site-draft-change` |
| Start, open and stop an agent box | `manage-ai-employees` | references/agent-boxes.md, "Agent boxes" | `create-agent-box-link` `get-agent-box` `get-agent-box-availability` `list-agent-boxes` `start-agent-box` `stop-agent-box` `stop-agent-boxes` |
| Turn a Dozal's access to the organization's API on or off | `manage-ai-employees` | references/agent-boxes.md, "Organization access for a Dozal" | `set-dozal-org-access` |
| Turn on or off whether a Dozal uses the organization's own AI address | `manage-ai-employees` | references/agent-boxes.md, "Organization access for a Dozal" | `set-dozal-own-ai` |
| Save an edit chat and read what the save changed | `manage-ai-employees` | references/checking-and-undoing.md, "What a save changed" | `apply-hiring-chat` |
| List a Dozal's edits and revert one | `manage-ai-employees` | references/checking-and-undoing.md, "Undo a change" | `list-dozal-edits` `revert-dozal-edit` |
| See what teammates suggested for a Dozal, and approve or decline it | `manage-ai-employees` | references/checking-and-undoing.md, "Review what teammates suggested" | `get-dozal-looked-after-by` `list-dozal-team-suggestions` `decide-dozal-proposal` |
| See exactly what a Dozal is told | `manage-ai-employees` | references/checking-and-undoing.md, "See exactly what it's told" | `preview-dozal-brain` |
| See which past replies a Dozal could have sent on its own | `monitor-and-review-ai-employee-work` | references/auto-send-preview.md, "Replies it could send on its own" | `get-dozal-auto-send-preview` |
| See activity, deliverables, track record and what waits for approval | `monitor-and-review-ai-employee-work` | SKILL.md, "Activity and live status" | `count-tasks` `create-assistant-chat-browser-live-view-ticket` `create-run-browser-live-view-ticket` `get-assistant-chat-browser-status` `get-question-match-rates` `get-run-browser-status` `get-track-record` `list-assistant-chat-browser-steps` `list-deliverables` `list-no-reply-messages` `list-recent-decisions` `list-run-browser-steps` `list-silent-dozals` `list-task-pending-approvals` |
| See how long a Dozal's runs usually take | `monitor-and-review-ai-employee-work` | references/run-times.md, "How long its runs usually take" | `get-usual-run-time` |
| Approve or reject a run that waits for a person | `monitor-and-review-ai-employee-work` | SKILL.md, "Approve or reject (when awaiting_human)" | `decide-task` |
| Read, write, search and restore the organization's documents | `manage-ai-employees` | references/documents.md, "The organization's documents" | `create-document` `delete-document` `edit-document` `get-document` `get-document-version` `list-document-versions` `list-documents` `move-document` `restore-document` `restore-document-version` `search-documents` `attach-document-file` `list-document-attachments` `get-document-attachment-file` `remove-document-attachment` |
| Try again a finished run's report and summary that never arrived | `monitor-and-review-ai-employee-work` | references/follow-up-work.md, "A finished run's report or summary never arrived" | `rerun-end-of-run-work` |
| Read a run's conversation, events and status log | `monitor-and-review-ai-employee-work` | SKILL.md, "Why a run went wrong: read the run's logs" | `get-task-conversation` `get-task-events` `get-task-status-log` `list-run-browser-videos` |
| Read pages of a website with its saved sign-in | `operate-ai-employees` | references/customer-api.md, "Reading a website with its saved sign-in" | `read-browser-site-pages` `get-browser-site-read` `run-browser-keep-alive-visit` `set-browser-site-daily-page-limit` |
| Look, click and type on a website with its saved sign-in | `operate-ai-employees` | references/customer-api.md, "Browsing a website with its saved sign-in" | `open-browser-site-session` `take-browse-session-step` `end-browse-session` |
| Save a website sign-in from a login saved in 1Password | `operate-ai-employees` | references/customer-api.md, "Saving a website sign-in from a login in 1Password" | `sign-in-with-saved-login` |
| Turn a short recording of speech into text | `operate-ai-employees` | references/customer-api.md, "Turning speech into text" | `transcribe-dictation` |
| Talk out loud with the chat: hear a spoken turn, speak a reply, read an answer aloud | `operate-ai-employees` | references/customer-api.md, "Talking out loud with the chat" | `get-assistant-chat-turn-read-aloud-words` `get-live-voice` `hear-live-voice` `judge-live-voice-language` `read-assistant-chat-turn-aloud` `speak-assistant-chat` `speak-live-voice` `stream-assistant-chat-turn-aloud` |
| Read a sign-in code a website texted the owner | `operate-ai-employees` | references/customer-api.md, "Reading a sign-in code a website texted" | `get-sign-in-codes-inbox` `get-newest-sign-in-code` |
| See the page a failed website sign-in stopped on | `manage-ai-employees` | references/sign-in-evidence.md, "When a website sign-in could not be renewed" | `get-platform-app-call-evidence` |
| Mark all of the person's messages with DozalDevs as read | `operate-ai-employees` | references/2026-10-31-2230-feedback.md, "Mark your messages as read" | `mark-all-feedback-items-read` |
