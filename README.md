# AI-Project-01
Test Repos

## Opella team roster

`opella-team-roster.json` is the canonical list of who is on the Opella /
Project Horseshoe-Mustang team, intended to be loaded by Opella Doc Watch so it
can attribute document changes to known teammates instead of reporting them as
unrecognized editors.

Structure:

- `internal` — active Proviniti team members
- `external` — client and outside collaborators
- `former` — departed identities, kept deliberately so activity under them is
  flagged rather than silently accepted
- `watchGuidance` — how a watcher should treat each category

`lastUpdated` and `source` record when membership was last read from the
Microsoft Teams "Opella Internal Team" chat. Re-verify against Teams before
relying on this file for anything access-related.

Where a `role` could not be established from available evidence it is `null`
with `roleConfidence: "unknown"` rather than guessed. Roles marked
`"inferred"` were derived from observed behavior, not from a job title.
