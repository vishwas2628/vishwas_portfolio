---
title: Real-Time Collaboration
category: Web application
featured: true
order: 2
github: https://github.com/vishwas2628/Real-TimeCollaboration
tech_stack: [React, Vite, Express, Hocuspocus, Yjs, MongoDB]
summary: Lets people edit and share plain text together through a room link.
description: A link-based collaborative text editor with conflict-free syncing and persistent rooms.
---
I rebuilt an earlier internship project as Collab Rooms, an anonymous plain-text editor. A user creates a room and shares its unlisted URL; anyone with the link can join and edit without signing up. The React interface uses Vite and includes a shared title, collaborator presence, connection and save status, and a plain-text download.

Yjs merges concurrent edits, while Hocuspocus synchronizes each room over WebSockets. An Express server handles room creation and serves the app and WebSocket endpoint on one port. Room state is saved to MongoDB so collaborators can return to their text after the server restarts. Unknown room links return an error instead of creating a room.
