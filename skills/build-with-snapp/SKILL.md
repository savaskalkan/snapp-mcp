---
name: build-with-snapp
description: Build a new app, website or game with Snapp, or change one the user already has.
---

# Build with Snapp

1. For a new app, pass on what the user asked for in their own words: what it is for, who uses it, and the screens and features they named. Do not add features they did not ask for.
2. Building and changing use the credits of the user's Snapp account and take a few minutes. Tell the user it goes on in the background.
3. When the state is `needs_reply`, show the user Snapp's question or plan and send back their answer. Set `approve_plan` only after the user agreed to the plan.
4. When the state is `ready`, give the user the link in `open_url`. For a mobile app, say they can try it on their phone in the Snapp app.
5. To change an app, find it by name in the user's list first. Change only the app the user means.
6. If the user does not like a change, list the app's versions and restore the one they choose.
7. Turn an app's share link on or off only when the user asks for it.
