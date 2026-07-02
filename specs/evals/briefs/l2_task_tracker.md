# Brief — Team task tracker with accounts (L2)

A task management app for small teams that takes security seriously.

- People register and log in. Sessions should work the way people expect (stay logged in,
  log out everywhere, reasonable expiry).
- Teams: a user creates a team, invites others. Roles matter — at least an admin who manages
  the team and members who work in it. Admins can do things members can't.
- Tasks live in projects: create, assign, due dates, priorities, states (todo/doing/done),
  comments. Members see their team's work and nothing from other teams — data isolation
  between teams is a hard requirement.
- Tasks can be shared with specific people outside the project in a view-only way.
- I want an audit trail: who did what and when, at least for account/role/membership changes
  and destructive actions.
- Passwords handled properly, and the usual web attack surface (injection, XSS, session
  theft) actually thought about — this will hold real teams' data.
- Web app, usable on a phone browser. A few hundred users initially.
