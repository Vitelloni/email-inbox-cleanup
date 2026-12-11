# Email inbox manager skill

A Claude skill for cleaning up an overloaded email inbox and keeping it tidy: audit, unsubscribe, spam safety, bulk archive, labels with filters, settings, security check, upkeep, and an optional weekly check with a short briefing on the day you choose.

Provider-neutral, with a Gmail section. Built from a real cleanup.

## Use

Install with `npx skills add Vitelloni/email-inbox-manager`, or copy `email-inbox-manager/SKILL.md` into your skills folder (or upload it as a skill in Claude), then ask Claude to clean up your inbox or set up a weekly check.

## Principles

The user decides, Claude previews before acting, archives rather than deletes, and works one stage at a time. Claude never types passwords.
