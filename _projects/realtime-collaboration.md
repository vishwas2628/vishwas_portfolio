---
title: Real-Time Collaboration
category: Web application
featured: true
order: 2
github: https://github.com/vishwas2628/Real-TimeCollaboration
tech_stack: [React, Node.js, Socket.IO, MongoDB]
summary: Keeps a shared editor in sync as multiple users work in the same room.
description: A collaborative editor built with Socket.IO and MongoDB.
---
Socket.IO sends live edits to the other users in a room so they can see changes without reloading. Rooms keep activity in separate sessions isolated.

MongoDB change streams surface updates to stored documents. The project explores how to keep live edits and saved state in sync when several people are editing at once.
